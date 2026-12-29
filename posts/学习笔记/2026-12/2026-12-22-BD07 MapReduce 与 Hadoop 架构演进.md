---
title: BD07 MapReduce 与 Hadoop 架构演进
date: 2026-12-22
category: 学习笔记
summary: 跟着词频统计追踪数据从输入分片到 Shuffle 和归约的过程，再看 HDFS 如何实现主备切换与命名空间扩展，以及 YARN 如何分配集群资源。
tags: 大数据计算系统, MapReduce, Hadoop, HDFS, Shuffle, Combiner, 高可用, Federation, YARN
---

# MapReduce 与 Hadoop 架构演进

## 第 7 章　MapReduce

### 分布式批处理与键值对

#### 7.1.1 分布式并行编程

**问题：在MapReduce出现之前，已经有像MPI这样非常成熟的并行计算框架了，那么为什么Google还需要MapReduce？MapReduce相较于传统的并行计算框架有什么优势？**

|比较项|传统并行计算框架|MapReduce|
|---|---|---|
|集群架构/容错性|共享式(共享内存/共享存储)，容错性差|非共享式，容错性好|
|硬件/价格/扩展性|刀片服务器、高速网、SAN，价格贵，扩展性差|普通PC机，便宜，扩展性好|
|编程/学习难度|what-how，难|what，简单|
|适用场景|实时、细粒度计算、计算密集型|批处理、非实时、数据密集型|

#### 7.1.2 MapReduce模型简介

MapReduce将复杂的、运行于大规模集群上的并行计算过程高度地抽象到了两个函数：Map和Reduce。

1. 编程容易，不需要掌握分布式并行编程细节，也可以很容易把自己的程序运行在分布式系统上，完成海量数据的计算。
2. MapReduce采用“分而治之”策略，一个存储在分布式文件系统中的大规模数据集，会被切分成许多独立的分片（split），这些分片可以被多个Map任务并行处理。
3. MapReduce设计的一个理念就是“计算向数据靠拢”，而不是“数据向计算靠拢”，因为，移动数据需要大量的网络传输开销。
4. MapReduce框架采用了Master/Slave架构，包括一个Master和若干个Slave。Master上运行JobTracker，Slave上运行TaskTracker。
5. Hadoop框架是用Java实现的，但是，MapReduce应用程序则不一定要用Java来写。

#### 7.1.3 Map和Reduce函数

| 函数     | 输入                                   | 输出                                                 | 说明                                                                                                |
| ------ | ------------------------------------ | -------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Map    | `<k1,v1>`<br>如：`<行号,”a b c”>`        | `List(<k2,v2>)`<br>如：`<“a”,1>`、`<“b”,1>`、`<“c”,1>` | 1. 将小数据集进一步解析成一批`<key,value>`对，输入Map函数中进行处理<br>2. 每一个输入的`<k1,v1>`会输出一批`<k2,v2>`。`<k2,v2>`是计算的中间结果 |
| Reduce | `<k2,List(v2)>`<br>如：`<“a”,<1,1,1>>` | `<k3,v3>`<br>`<“a”,3>`                             | 输入的中间结果`<k2,List(v2)>`中的`List(v2)`表示是一批属于同一个k2的value                                              |


**MapReduce** 是 Google 提出的分布式并行编程模型，Hadoop MapReduce 是它的开源实现。它适合一次处理一大批已收集的数据。与显式编写进程间消息收发的程序相比，开发者主要决定每条记录产生哪些中间结果、同组记录怎样汇总。框架承担输入划分、调度、跨节点传输和失败重试。任务启动、排序和读写磁盘都有开销，因此频繁交互、要求极低延迟或反复迭代同一批数据时，这些开销可能成为主要限制。

把一条数据写成 `(key, value)`，即**键值对**。键是用来标识、分组或匹配的字段，值是随键传递的数据。输入键、中间键和输出键可以不同。

|环节|接收什么|做什么|词频统计中的例子|
|---|---|---|---|
|Map 映射|一条输入记录 $(k_1,v_1)$|调用一次 `map`，产生零到多对 $(k_2,v_2)$|读取一行，每遇到一个词就输出 `(单词,1)`|
|Shuffle 数据重分布|所有 Map 的中间结果|把同一中间键的值送到同一个 Reduce 任务，按键排序、分组|把各处的 `Hello` 计数组织为 `Hello → [1,1,1]`|
|Reduce 归约|一个键 $k_2$ 及其对应的一组值|调用一次 `reduce`，产生零到多条最终结果 $(k_3,v_3)$|对三个 1 求和，输出 `(Hello,3)`|

一次提交的计算叫**作业**（Job），作业拆成若干可调度的**任务**（Task）。一个 Map 任务可对成千上万条记录反复调用 `map`，一个 Reduce 任务也可依次处理许多不同键。函数调用次数、任务数和机器数是三个不同的量。通常各 Map 任务彼此独立，各 Reduce 任务也彼此独立，跨阶段的数据交换由框架完成。

### 从 HDFS 读入数据

#### 7.3.1 工作流程概述

1. 不同的Map任务之间不会进行通信。
2. 不同的Reduce任务之间也不会发生任何信息交换。
3. 用户不能显式地从一台机器向另一台机器发送消息。
4. 所有的数据交换都是通过MapReduce框架自身去实现的。

**关于Split（分片）**

HDFS 以固定大小的block 为基本单位存储数据，而对于MapReduce 而言，其处理单位是split。split 是一个逻辑概念，它只包含一些元数据信息，比如数据起始位置、数据长度、数据所在节点等。它由 `InputFormat` 根据文件大小、块大小以及最小和最大分片参数等生成，用户可以通过配置或自定义 `InputFormat` 影响划分结果。

**Map任务的数量**

Hadoop为每个split创建一个Map任务，split 的多少决定了Map任务的数目。大多数情况下，理想的分片大小是一个HDFS块。

**Reduce任务的数量**

Reduce任务个数由作业配置，实际应综合输入规模、每个Reduce的计算量、集群并行度、数据倾斜和容错需求确定。Hadoop 1.0 中可以参考可用的reduce slot，但不能把 slot 数量当作唯一依据。

在 Hadoop 1.0 的固定 slot 模型中，历史上常把 Reduce 数量设为略小于可用 Reduce slot 的数量，以预留故障重试和推测执行的资源。这个经验不适用于所有版本和集群配置。

**块、分片和记录的边界**

|对象|由谁确定|实际含义|
|---|---|---|
|Block，块|HDFS|文件在存储层划分的单位，块的副本分布在 DataNode 上|
|InputSplit，输入分片|输入格式 `InputFormat`|描述一个 Map 任务负责读取的范围。文件类分片一般记录文件路径、起点、长度及位置提示|
|Record，输入记录|记录读取器 `RecordReader`|一次交给 `map` 的键值对。通常的文本输入以行为记录，键是行首的文件字节偏移，值是行内容|

![存储块与逻辑分片的边界](../../../assets/BD07-块和分片.png)

以上图为例，一个文件有 **6 个 Block，却划为 4 个 Split**。框架为每个 Split 创建一个逻辑 Map 任务，所以共 4 个。增加块副本只增加可从哪些节点读取的选择。若一个任务失败后重试，增加的是执行尝试次数。

分片边界可能落在一行中间。对普通未压缩的按行文本，前一个读取器会读完已经开始的行，后一个读取器跳过开头的残行，避免把同一行算两次。调度器优先把 Map 安排到已有输入块副本的节点，其次考虑同一机架，尽量减少跨机传输。这就是**数据本地性**。
### 词频统计的完整执行过程

#### 7.4.1 WordCount程序任务

|项目|WordCount程序任务|
|---|---|
|程序|WordCount|
|输入|一个包含大量单词的文本文件|
|输出|文件中每个单词及其出现次数（频数）。在使用一个 Reduce 任务时，结果通常按 Hadoop 的键比较器排序，每个单词和其频数占一行，单词和频数之间有间隔|

**一个WordCount的输入和输出实例**

|输入|输出|
|---|---|
|Hello World<br>Hello Hadoop<br>Hello MapReduce|Hadoop 1<br>Hello 3<br>MapReduce 1<br>World 1|

#### 7.4.2 WordCount设计思路

1. 需要检查WordCount程序任务是否可以采用MapReduce来实现
2. 确定MapReduce程序的设计思路
3. 确定MapReduce程序的执行过程

**两份输入分片和一次归约**

为展示跨分片合并，假定前两行交给 M0，第三行交给 M1，使用一个 Reduce 任务。按空白分词，保留大小写。

|任务|输入行|每次出现一个词，立即输出一对|
|---|---|---|
|M0|`Hello World`|`(Hello,1) (World,1)`|
|M0|`Hello Hadoop`|`(Hello,1) (Hadoop,1)`|
|M1|`Hello MapReduce`|`(Hello,1) (MapReduce,1)`|

两个 Map 任务共调用三次 `map`，输出六对。先假设没有本地预聚合。Shuffle 把相同单词的计数分在一组，单个 Reduce 任务按键的顺序调用四次 `reduce`。

|键|来自 M0 的值|来自 M1 的值|分组后的值|求和输出|
|---|---|---|---|---|
|`Hadoop`|1|无|`[1]`|`Hadoop 1`|
|`Hello`|1、1|1|`[1,1,1]`|`Hello 3`|
|`MapReduce`|无|1|`[1]`|`MapReduce 1`|
|`World`|1|无|`[1]`|`World 1`|

总词频为 $1+3+1+1=6$，等于输入的单词总数。若在 M0 内部先把两个 `(Hello,1)` 合成 `(Hello,2)`，传到 Reduce 的值就变成 `[2,1]`，最终仍为 3。这个可选的本地预聚合由 **Combiner** 完成。

本例只有一个 Reduce 任务，程序直接用中间键作为输出键，所以最终文件按单词有序。若使用多个 Reduce 并按哈希分区，每个任务的输入按键有序，但把几个结果文件直接拼接通常得不到全局有序序列。若程序改写了输出键，按中间键的排序也未必保留。

### Shuffle 的分区、溢写和归并

#### 7.3.3 Shuffle过程详解

**Map端的Shuffle过程**

- 每个Map任务分配一个缓存
- 100MB 和 0.8 是部分 Hadoop 版本中 `mapreduce.task.io.sort.mb` 与 `mapreduce.map.sort.spill.percent` 的默认值，实际值以集群配置为准
- 分区默认采用哈希函数
- 排序是默认的操作
- 排序后可以合并（Combine）
- 合并不能改变最终结果
- 在Map任务全部结束之前进行归并
- 归并得到一个大的文件，放在本地磁盘
- 文件归并时，框架可能再次调用 Combiner。Combiner 是否执行以及执行次数没有固定保证，`io.sort.factor` 只控制一次归并可处理的段数
- 在 Hadoop 1.0 中，JobTracker 负责监测 Map 任务并提供 Map 输出位置；在 YARN 上由 MapReduce ApplicationMaster 负责作业协调

**合并（Combine）和归并（Merge）的区别：**

两个键值对`<“a”,1>`和`<“a”,1>`，如果合并，会得到`<“a”,2>`，如果归并，会得到`<“a”,<1,1>>`。

**Reduce端的Shuffle过程**

1. Reduce任务从已完成的Map任务中拉取自己负责的分区。Hadoop 1.0 中由 JobTracker 提供任务状态和输出位置信息，YARN 上由 MapReduce ApplicationMaster 协调。
2. Reduce领取数据后可先放入内存，数据较多时写入磁盘并进行归并。Combiner 是可选的 Map 端局部聚合，不是 Reduce 端必经步骤。
3. 多个溢写文件归并成一个或多个大文件，文件中的键值对是排序的。
4. 当数据很少时，不需要溢写到磁盘，直接在缓存中归并，然后输出给Reduce。

**补充讲解 · 跟踪每一条记录的去向**

这里采用广义的 Shuffle 定义，从 Map 写出中间键值对讲到 Reduce 获得完整分组。排序用来让同一键的记录相邻。分区用来决定这些记录由哪个 Reduce 任务处理。

1. **分区并缓冲。** 设有 $R>0$ 个 Reduce 任务。分区器（Partitioner）给每条中间记录确定一个 $0$ 到 $R-1$ 的分区编号。通常将键的哈希值处理成非负数再对 $R$ 取余。同一键必须进入同一分区，不同键可以进入同一分区。记录先进入 Map 任务的内存缓冲区。
2. **溢写（Spill）。** 达到阈值后，后台将缓冲区中的记录按分区排列，分区内按键排序，可执行 Combiner，再写到本地磁盘。
3. **Map 端归并（Merge）。** 一个 Map 可能多次溢写。任务结束前把这些有序文件归并，形成按分区组织的本地中间文件及索引。归并时还有可能运行 Combiner。
4. **Reduce 端拉取（Copy）。** 每个 Reduce 任务从所有已完成的 Map 任务中拉取自己负责的分区。一次拉取只取所需分区。其他 Map 尚在计算时，已完成部分可以开始传输。
5. **归并与分组。** 接收的数据可以暂存在内存，较多时写到磁盘。拉取过程中可以同时归并已有的有序数据。收齐所需分区并完成排序分组后，依次把每个键及其值序列交给 `reduce`。同一键下各值的顺序一般没有保证。
6. **输出。** 常规文件输出中，每个 Reduce 任务一般向 HDFS 写一个结果文件。Map 中间数据则通常只存本地，若随工作机故障丢失，可从 HDFS 重新读取输入并重跑相应 Map。

Shuffle 的主要成本包括排序、内存与磁盘之间的读写以及网络传输。减少不必要的中间字段、在正确的前提下预聚合，都能减少传输量。

![Shuffle 的两端与跨节点的数据传输](../../../assets/BD07-Shuffle.png)

图中从左向右看一个 Map 的输出，会分到多个 Reduce 任务。反过来看右侧的一个 Reduce，它还要从其他 Map 拉取相应的分区。图中“合并”表示可选的局部计算。

### 归并与预聚合的边界

**Merge** 把多段有序记录整理成有序序列，保留原来的值。两条 `(a,1)` 经归并、分组后可读为 `a → [1,1]`。**Combine** 执行用户指定的局部聚合逻辑，求和时可以把它们改写成一条 `(a,2)`。

假定每行单独交给一个 Map 任务，每个任务内相同的词充分合并。

|输入行|本地合并后的键值对|
|---|---|
|`Hello World Bye World`|`(Bye,1) (Hello,1) (World,2)`|
|`Hello Hadoop Bye Hadoop`|`(Bye,1) (Hadoop,2) (Hello,1)`|
|`Bye Hadoop Hello Hadoop`|`(Bye,1) (Hadoop,2) (Hello,1)`|

传输的中间记录由 12 条变为 9 条。最终输出为 `Bye 3`、`Hadoop 4`、`Hello 3`、`World 2`。例如 `Hadoop` 的两个局部计数是 2 和 2，应对值求和，若只数值的个数就会错算成 2。

框架可能执行零次、一次或多次 Combiner。**任何局部合并方式都必须得到相同的最终结果**，而且合并后的记录还要能作为后续合并的输入。整数求和、求最大值都满足这些条件。

给同一统计对象使用同一个键，Map 的值改成 `(数值,1)`。若第 $i$ 组的和为 $s_i$、数量为 $n_i$，Combiner 分别累加两个分量，Reduce 最后才做除法。

$$
\bar x=\frac{\sum_i s_i}{\sum_i n_i}
=\frac{6+12}{2+1}=6.
$$

**数据倾斜。** 若某一个键占全部记录的 90%，增加 Reduce 数量通常仍会把这 90% 分给同一个任务。对能分步求和的任务，可给这个键附加若干不同的编号，第一轮按“原键和编号”分别求和，第二轮去掉编号再按原键求总和。

### 关系运算中的键值设计

MapReduce可以很好地应用于各种计算问题：

1. 关系代数运算（选择、投影、并、交、差、连接）
2. 分组与聚合运算
3. 矩阵-向量乘法
4. 矩阵乘法

**用MapReduce实现关系的自然连接：**

1. 假设有关系R(A，B)和S(B,C)，对二者进行自然连接操作。
2. 使用Map过程，把来自R的每个元组`<a,b>`转换成一个键值对`<b,<R,a>>`，其中的键就是属性B的值。把关系R包含到值中，这样做使得我们可以在Reduce阶段，只把那些来自R的元组和来自S的元组进行匹配。类似地，使用Map过程，把来自S的每个元组`<b,c>`，转换成一个键值对`<b,<S,c>>`。
3. 所有具有相同B值的元组被发送到同一个Reduce进程中，Reduce进程的任务是，把来自关系R和S的、具有相同属性B值的元组进行合并。
4. Reduce进程的输出则是连接后的元组`<a,b,c>`，输出被写到一个单独的输出文件中。

**补充讲解 · 按不同运算确定分组键**

以下按关系代数的集合语义整理，重复元组只保留一次。设计时先找出必须一起处理的记录，把它们的共同字段作为键，再把计算还需要的字段放入值中。

| 运算        | Map 怎样输出               | Reduce 怎样处理                                    |
| --------- | ---------------------- | ---------------------------------------------- |
| 选择满足条件的行  | 例如金额大于 100 就输出原行       | 单纯过滤可以省略                                       |
| 投影到指定列并去重 | 把保留的几列组合作键，值可为空        | 每个出现过的键只输出一次                                   |
| 并、交、差     | 把整行作键，用表名 $R$ 或 $S$ 作值 | 并集保留所有键，交集要求两种标记都出现，差集 $R-S$ 只保留有 $R$ 无 $S$ 的键 |
| 分组聚合      | 例如以学院为键、消费金额为值         | 同学院内求和或用总和与数量求平均                               |
| 自然连接      | 共同属性作键，来源表名及剩余字段作值     | 同一键下，分别取两张表的记录做两两匹配                            |

### 矩阵运算中的两次分组

**矩阵乘向量。** 设 $A$ 有 $m$ 行 $n$ 列，列向量 $x$ 有 $n$ 项。第 $i$ 个结果是 $y_i=\sum_{j=1}^n A_{ij}x_j$。若每个 Map 任务都能读入完整的 $x$，读到矩阵元素 $(i,j,A_{ij})$ 就输出 $(i,A_{ij}x_j)$。同一行的乘积需要相加，所以键取行号 $i$。

**矩阵乘矩阵。** 设 $A$ 为 $m\times n$，$B$ 为 $n\times p$。乘积 $C$ 有 $m$ 行 $p$ 列，第 $(i,k)$ 项为

$$
C_{ik}=\sum_{j=1}^n A_{ij}B_{jk}.
$$

两个分组依据不同。要相乘，左边的列号必须等于右边的行号，先按 $j$ 配对。要相加，乘积必须属于同一个输出位置，再按 $(i,k)$ 分组。例如

$$
A=\begin{bmatrix}1&2\\3&4\end{bmatrix},\qquad
B=\begin{bmatrix}5&6\\7&8\end{bmatrix}.
$$

**第一轮作业按 $j$ 连接。** 左表发 $(j,(A,i,A_{ij}))$，右表发 $(j,(B,k,B_{jk}))$。每组内左右两两相乘，输出 $((i,k),A_{ij}B_{jk})$。例如 $j=1$ 时，左边第 1 列是 1、3，右边第 1 行是 5、6，产生四个乘积。

| 第一轮的分组键 | 发到 $(1,1)$    | 发到 $(1,2)$    | 发到 $(2,1)$    | 发到 $(2,2)$    |
| ------- | ------------- | ------------- | ------------- | ------------- |
| $j=1$   | $1\times5=5$  | $1\times6=6$  | $3\times5=15$ | $3\times6=18$ |
| $j=2$   | $2\times7=14$ | $2\times8=16$ | $4\times7=28$ | $4\times8=32$ |

**第二轮作业按 $(i,k)$ 求和。** Map 保留第一轮的输出位置和部分乘积，Shuffle 把上表每列的值分到同一组。Reduce 分别求和，得到

$$
C=\begin{bmatrix}5+14&6+16\\15+28&18+32\end{bmatrix}
=\begin{bmatrix}19&22\\43&50\end{bmatrix}.
$$

### 词频统计程序的读法与检验

实验步骤：

1. 使用java编译程序，生成.class文件
2. 将.class文件打包为jar包
3. 运行jar包（需要启动Hadoop）
4. 查看结果

```java
import java.io.IOException;
import java.util.StringTokenizer;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.IntWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapreduce.Mapper;
import org.apache.hadoop.mapreduce.Reducer;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;
import org.apache.hadoop.util.GenericOptionsParser;
public class WordCount{
    public static class MyMapper extends Mapper<Object,Text,Text,IntWritable>{
        private final static IntWritable one = new IntWritable(1);
        private Text word = new Text();
        public void map(Object key, Text value, Context context) throws IOException,InterruptedException{
            StringTokenizer itr = new StringTokenizer(value.toString());
            while (itr.hasMoreTokens()){
                word.set(itr.nextToken());
                context.write(word,one);
            }
        }
    }
    public static class MyReducer extends Reducer<Text,IntWritable,Text,IntWritable>{
        private IntWritable result = new IntWritable();
        public void reduce(Text key, Iterable<IntWritable> values, Context context) throws IOException,InterruptedException{
            int sum = 0;
            for (IntWritable val : values)
            {
                sum += val.get();
            }
            result.set(sum);
            context.write(key,result);
        }
    }
    public static void main(String[] args) throws Exception{
        Configuration conf = new Configuration();
        String[] otherArgs = new GenericOptionsParser(conf,args).getRemainingArgs();
        if (otherArgs.length != 2)
        {
            System.err.println("Usage: wordcount <in> <out>");
            System.exit(2);
        }
        Job job = new Job(conf,"word count");
        job.setJarByClass(WordCount.class);
        job.setMapperClass(MyMapper.class);
        job.setReducerClass(MyReducer.class);
        job.setOutputKeyClass(Text.class);
        job.setOutputValueClass(IntWritable.class);
        FileInputFormat.addInputPath(job,new Path(otherArgs[0]));
        FileOutputFormat.setOutputPath(job,new Path(otherArgs[1]));
        System.exit(job.waitForCompletion(true)?0:1);
     }
}
```

**补充讲解 · 代码逐项解释与例题复算**

Java 的 `Mapper` 和 `Reducer` 类名后各有四个类型参数，依次是输入键、输入值、输出键、输出值。`Text` 和 `IntWritable` 是 Hadoop 用来存储和传输文本、整数的类型。

|代码位置|执行含义|
|---|---|
|`Mapper<Object, Text, Text, IntWritable>`|不使用行首偏移的具体数值。读取一行 `Text`，输出文本单词和整数计数|
|`StringTokenizer` 与 `context.write(word, one)`|按默认空白字符逐词读取，每次取词就写出 1。未额外处理大小写和标点|
|`Reducer<Text, IntWritable, Text, IntWritable>`|输入值类型写单个整数类型，实际调用 `reduce` 时用 `Iterable<IntWritable>` 遍历同键的多个值|
|`sum += val.get()`|把包装对象中的整数取出并相加。每次处理新键从 0 开始，最后写一次结果|
|`main` 中的 `Job`|指定打包类、Mapper、Reducer、输出类型和输入输出路径。`waitForCompletion(true)` 提交并等待作业完成|

下面按命令行方式列出主要操作。假定在已配置 Hadoop 的 Linux 环境下，当前目录已有不带包名的 `WordCount.java`，HDFS 中的 `input` 已存放输入文件，`output_wc` 尚不存在。

```bash
javac -cp "$(hadoop classpath)" WordCount.java
jar -cvf WordCount.jar WordCount*.class
hadoop jar WordCount.jar WordCount input output_wc
hdfs dfs -cat 'output_wc/part-*'
```

四行依次完成编译、打包、指定主类并运行、读取结果。常规文件输出会拒绝覆盖已有目录，重复运行可换一个新的输出路径。

## 第 8 章　Hadoop 再探讨

### Hadoop 1.0 的分工和限制

MapReduce主要有以下4个部分组成：

**1）Client**

- 用户编写的MapReduce程序通过Client提交到JobTracker端。
- 用户可通过Client提供的一些接口查看作业运行状态。

**2）JobTracker**

- JobTracker负责资源监控和作业调度。
- JobTracker 监控所有TaskTracker与Job的健康状况，一旦发现失败，就将相应的任务转移到其他节点。
- JobTracker 会跟踪任务的执行进度、资源使用量等信息，并将这些信息告诉任务调度器（TaskScheduler），而调度器会在资源出现空闲时，选择合适的任务去使用这些资源。

**3）TaskTracker**

- TaskTracker 会周期性地通过“心跳”将本节点上资源的使用情况和任务的运行进度汇报给JobTracker，同时接收JobTracker 发送过来的命令并执行相应的操作（如启动新任务、杀死任务等）。
- TaskTracker 使用“slot”等量划分本节点上的资源量（CPU、内存等）。一个Task 获取到一个slot 后才有机会运行，而Hadoop调度器的作用就是将各个TaskTracker上的空闲slot分配给Task使用。slot 分为Map slot 和Reduce slot 两种，分别供MapTask 和Reduce Task 使用。

**4）Task**

Task 分为Map Task 和Reduce Task 两种，均由TaskTracker 启动。

**补充讲解 · 在一次词频作业里区分四种角色**

Hadoop 1.0 中，HDFS 的 NameNode 管目录和块的元数据，DataNode 存文件块。计算侧的 MapReduce 1.0 有另一套管理进程。

| 组成                | 职责                       | 一次词频作业中的动作                      |
| ----------------- | ------------------------ | ------------------------------- |
| Client，客户端        | 提交作业、查询状态                | 提交程序、配置及输入输出路径                  |
| JobTracker，作业跟踪器  | 管理全局资源、调度作业与任务、跟踪进度并处理失败 | 选择有空闲资源且尽量靠近输入的节点。任务失败时安排重试     |
| TaskTracker，任务跟踪器 | 管理本机执行槽和中间文件，启动并监控任务     | 定期用心跳报告空闲槽、任务进度和异常，接收启动或停止任务的命令 |
| Task，任务           | 实际执行 Map 或 Reduce        | 读取分片、分词，或按键汇总并写出结果              |

NameNode 与 JobTracker 可以部署在同一台机器上，DataNode 与 TaskTracker 也可以共用工作机。它们分别管理存储和计算。例如 Map 临时文件丢失需要重算，HDFS 文件块缺少副本则需要补复制。

Hadoop 1.0 的核心限制可以按故障或负载发生的位置区分。

#### 8.1.1 Hadoop的局限与不足

Hadoop1.0的核心组件（仅指MapReduce和HDFS，不包括Hadoop生态系统内的Pig、Hive、HBase等其他组件），主要存在以下不足：

1. 抽象层次低，需人工编码
2. 开发者自己管理作业（Job）之间的依赖关系
3. 难以看到程序整体逻辑
4. 执行迭代操作效率低
5. 资源利用率受限（MapReduce 的阶段边界和中间结果落盘会带来额外开销，Reduce 可以在 Map 尚未全部结束时拉取已完成的输出）
6. 实时性差（适合批处理，不支持实时交互式）

#### 8.1.2 针对Hadoop的改进与提升

Hadoop的优化与发展主要体现在两个方面：

1. 一方面是Hadoop自身两大核心组件MapReduce和HDFS的架构设计改进。
2. 另一方面是Hadoop生态系统其它组件的不断丰富，加入了Pig、Tez、Spark和Kafka等新组件。

**Hadoop框架自身的改进：从1.0到2.0**

|组件|Hadoop1.0的问题|Hadoop2.0的改进|
|---|---|---|
|HDFS|单一名称节点，存在单点失效问题|设计了HDFS HA(High Availability)，提供名称节点热备机制|
|HDFS|单一命名空间，无法实现资源隔离|设计了HDFS Federation，管理多个命名空间|
|MapReduce|资源管理效率低|设计了新的资源管理框架YARN|

**不断完善的Hadoop生态系统**

|组件|功能|解决Hadoop中存在的问题|
|---|---|---|
|Pig|处理大规模数据的脚本语言，用户只需要编写几条简单的语句，系统会自动转换为MapReduce作业|抽象层次低，需要手工编写大量代码|
|Spark|基于内存的分布式并行编程框架，具有较高的实时性，并且较好支持迭代计算|延迟高，而且不适合执行迭代计算|
|Oozie|工作流和协作服务引擎，协调Hadoop上运行的不同任务|没有提供作业（Job）之间依赖关系管理机制，需要用户自己处理作业之间依赖关系|
|Tez|支持DAG作业的计算框架，对作业的操作进行重新分解和组合，形成一个大的DAG作业，减少不必要操作|不同的MapReduce任务之间存在重复操作，降低了效率|
|Kafka|分布式发布订阅消息系统，一般作为企业大数据分析平台的数据交换枢纽，不同类型的分布式系统可以统一接入到Kafka，实现和Hadoop各个组件之间的不同类型数据的实时高效交换|Hadoop生态系统中各个组件和其他产品之间缺乏统一的、高效的数据交换中介|

#### MapReduce 结构

**JobTracker的功能（Hadoop 1.0 计算侧 Master）：**

1. 接收任务
2. 任务拆分
3. 任务调度
4. 资源分配
5. 状态监控
6. 容错处理

**TaskTracker的功能（Hadoop 1.0 计算侧工作节点）：**

1. 向JobTracker 发送心跳，
2. 接收任务启动并运行MapTask、Reduce
3. 监控本机任务，上报进度和异常，汇报
4. 管理Map 的中间临时文件

#### 8.3.1 MapReduce1.0的缺陷

1. 存在单点故障。
2. JobTracker“大包大揽”导致任务过重（任务和节点规模增大时内存及调度开销集中在单个服务，4000 节点只是历史规模经验值，不是固定上限）。
3. 资源模型以固定 slot 为主，难以精确反映每个任务的 CPU 和内存需求，容易造成资源利用率不高。
4. 资源划分不合理（强制划分为slot ，包括Map slot和Reduce slot）。

**补充讲解 · 按故障或负载发生的位置分类**

|遇到的问题|直接原因|Hadoop 2.0 的对应机制|
|---|---|---|
|数据块还有副本，客户端却不能正常查找文件|唯一 NameNode 故障，目录和块位置服务中断|HDFS HA，高可用|
|小文件数量不断增长，目录查询压力集中|一个 NameNode 的内存容量与请求处理能力有限|HDFS Federation，联邦|
|作业增多时调度负担重，一部分资源却闲置|JobTracker 同时负责全局资源和所有任务，Map 与 Reduce 槽固定划分|YARN，统一管理资源并拆分任务管理职责|

### 高可用机制与名称节点切换

**HDFS 1.0存在单点故障问题**

第二名称节点（SecondaryNameNode）无法解决单点故障问题。

1. SecondaryNameNode会定期和NameNode通信
2. 从NameNode上获取到FsImage和EditLog文件，并下载到本地的相应目录下
3. 执行EditLog和FsImage文件合并
4. 将新的FsImage文件发送到NameNode节点上
5. NameNode用新的检查点 FsImage 替换旧镜像，并继续保留检查点之后的 EditLog。这样名称节点重启时需要重放的日志更少。

**第二名称节点用途：**

- 不是热备份
- 主要是防止日志文件EditLog过大，导致名称节点失败恢复时消耗过多时间
- 检查点文件可以作为过时的恢复材料，但不能替代真正的备份或故障转移机制

**HDFS 1.0存在单点故障问题**

1. HDFS HA（High Availability）是为了解决单点故障问题。
2. HA集群设置两个名称节点，“活跃（Active）”和“待命（Standby）”。
3. 两种名称节点的状态同步，可以借助于一个共享存储系统来实现。
4. 一旦活跃名称节点出现故障，就可以立即切换到待命名称节点。
5. ZooKeeper 和故障转移控制器参与 Active 选举与故障检测，配合隔离机制避免两个名称节点同时对外写入。
6. 名称节点维护映射信息，数据节点同时向两个名称节点汇报信息。

**HDFS HA架构**

- Zookeeper ↔ 心跳 ↔ 故障恢复控制器（活跃）、故障恢复控制器（待命）。
- 控制器监控名称节点健康状态，向名称节点（活跃）、名称节点（待命）发出命令。
- 共享编辑日志系统（NFS 或 QJM）。ZooKeeper 用于自动故障转移中的故障检测和 Active 选举，不负责保存 HDFS 编辑日志。
- 数据节点向名称节点汇报自己保存的块信息。

**补充讲解 · 切换时要保留哪些状态**

**命名空间**是文件和目录组成的层次结构。假设客户端刚在目录中创建并写完一个文件。要在当前 NameNode 故障后继续访问，接手的节点既要知道这个文件已创建、包含哪些块，又要知道这些块有哪些可读副本。

旧架构中的 **SecondaryNameNode** 定期下载命名空间镜像 `FsImage` 和编辑日志 `EditLog`，合并成新检查点并送回 NameNode。这样恢复时需要重放的日志较少。但它没有持续跟进所有最新修改，也不负责自动接管服务。

**HDFS HA**（High Availability）为同一个命名空间安排能接管的 NameNode。以一主一备、使用共享编辑日志的配置为例。

1. 活跃节点 Active 对外处理请求，把创建、重命名等修改写入共享编辑日志。采用 QJM 方案时，日志由多个 JournalNode 保存，写入要得到多数确认。例如 3 个日志节点至少需要 2 个确认。
2. 待命节点 Standby 持续读取并应用这些日志。DataNode 同时向两边发心跳和块报告，让双方都知道块副本所在位置。编辑日志同步目录修改，块报告更新副本位置。
3. 配置自动故障转移时，故障转移控制器监测本机 NameNode 的健康状态，借助 ZooKeeper 协调活跃节点的选举。切换时要阻止旧主继续写入，避免两个节点同时修改同一份元数据。
4. 待命节点补齐尚未应用的已提交日志，转为 Active，继续对外服务。文件内容仍保存在原有 DataNode 上，无须因名称节点切换而搬迁所有文件块。

### 联邦与命名空间扩展
#### 8.2.2 HDFS Federation

**HDFS1.0中存在的问题**

1. 单点故障问题
2. 不可以水平扩展
3. 系统整体性能受限于单个名称节点的吞吐量
4. 单个名称节点难以提供不同程序之间的隔离性
5. HDFS HA是热备份，提供高可用性，但是无法解决可扩展性、系统性能和隔离性

**HDFS Federation的设计**

1. 在HDFS Federation中，设计了多个相互独立的名称节点，使得HDFS的命名服务能够水平扩展，这些名称节点分别进行各自命名空间和块的管理，相互之间是联盟（Federation）关系，不需要彼此协调。并且向后兼容。
2. HDFS Federation中，所有名称节点会共享底层的数据节点存储资源，数据节点向所有名称节点汇报。
3. 属于同一个命名空间的块构成一个“块池”。

**HDFS Federation的访问方式**

1. 对于Federation中的多个命名空间，可以采用客户端挂载表（Client Side Mount Table）方式进行数据共享和访问。
2. 客户可以访问不同的挂载点来访问不同的子命名空间。
3. 把各个命名空间挂载到全局“挂载表”（mount-table）中，实现数据全局共享。
4. 同样的命名空间挂载到个人的挂载表中，就成为应用程序可见的命名空间。

**HDFS Federation相对于HDFS1.0的优势**

HDFS Federation设计可解决单名称节点存在的以下几个问题：

1. **HDFS集群扩展性**　多个名称节点各自分管一部分目录，使得一个集群可以扩展到更多节点，不再像HDFS1.0中那样由于内存的限制制约文件存储数目。
2. **性能更高效**　多个名称节点管理不同的数据，且同时对外提供服务，将为用户提供更高的读写吞吐率。
3. **良好的隔离性**　用户可根据需要将不同业务数据交由不同名称节点管理，这样不同业务之间影响很小。

需要注意的，HDFS Federation并不能解决单点故障问题，也就是说，每个名称节点都存在在单点故障问题，需要为每个名称节点部署一个后备名称节点，以应对名称节点挂掉对业务产生的影响。

**补充讲解 · 不同命名空间如何同时使用 HA**

一组 HA 主备都维护同一个命名空间，每台仍需容纳该空间的元数据。要进一步扩大可管理的文件总量，可以把不同目录交给**多套独立的名称服务**。每套管理自己的命名空间，属于它的所有块构成一个**块池**（Block Pool）。多套名称服务可共享底层 DataNode。每个 DataNode 分别注册、发送心跳，并按所属块池报告块信息。

例如客户端挂载表把 `/teaching` 映射到教学命名空间，把 `/research` 映射到科研命名空间。用户可以从同一目录视图访问二者，后台的目录查询却由两套 NameNode 分担。这样能扩展元数据容量、提高总吞吐量，并减少两类业务在名称服务上的相互干扰。

若教学 NameNode 失效，科研 NameNode 只掌握科研目录，无法接管教学目录。两套命名空间可以各自再配一组 HA。此时有 4 个 NameNode，正常运行时每组各 1 个 Active、1 个 Standby。**联邦决定哪些节点分管哪些目录，HA 决定同一目录由谁接管。**

### 从固定执行槽到 YARN 容器

#### 8.3.2 YARN设计思路

MapReduce1.0既是一个计算框架，也是一个资源管理调度框架。

到了Hadoop2.0以后，MapReduce1.0中的资源管理调度功能，被单独分离出来形成了YARN，它是一个纯粹的资源管理调度框架，而不是一个计算框架。

被剥离了资源管理调度功能的MapReduce 框架就变成了MapReduce2.0，它是运行在YARN之上的一个纯粹的计算框架，不再自己负责资源调度管理服务，而是由YARN为其提供资源管理调度服务。

**YARN设计思路：将原JobTracker三大功能拆分**

|原组件|功能|拆分后|
|---|---|---|
|Master端原JobTracker|资源管理|ResourceManager（Scheduler、Applications Manager）|
|Master端原JobTracker|任务调度、任务监控|ApplicationMaster|
|Slave端原TaskTracker|节点侧管理|NodeManager|

**ResourceManager**

- 处理客户端请求
- 启动/监控ApplicationMaster
- 监控NodeManager
- 资源分配与调度

**NodeManager**

- 单个节点上的资源管理
- 处理来自ResourceManger的命令
- 处理来自ApplicationMaster的命令

**ApplicationMaster**

- 为应用程序申请资源，并分配给内部任务
- 任务调度、监控与容错

#### TaskTracker Vs. NodeManager

|比较项|TaskTracker|NodeManager|
|---|---|---|
|1. 资源模型|固定slot（map 槽、reduce 槽），资源粒度粗，难以按任务动态调整|Container 容器，按配置申请内存、虚拟 CPU 等资源，隔离效果取决于集群配置|
|2. 对接的主节点|TaskTracker ↔ JobTracker（一个JobTracker 管所有任务）|NodeManager ↔ ResourceManager；任务细节由ApplicationMaster（每个应用一个）管理|
|3. 适用框架|只给MapReduce 用|通用，支持MapReduce 、Spark、Flink 等多种计算框架|
|4. 任务监控|自己上报task 进度给JobTracker|只管container 资源；任务进度、失败重试交给ApplicationMaster|

#### 8.3.2 YARN设计思路

**ResourceManager**

1. ResourceManager（RM）是一个全局的资源管理器，负责整个系统的资源管理和分配，主要包括两个组件，即调度器（Scheduler）和应用程序管理器（Applications Manager）。
2. 调度器接收来自ApplicationMaster的应用程序资源请求，把集群中的资源以“容器”的形式分配给提出申请的应用程序，容器的选择通常会考虑应用程序所要处理的数据的位置，进行就近选择，从而实现“计算向数据靠拢”。
3. 容器（Container）作为动态资源分配单位，每个容器中都封装了一定数量的CPU、内存、磁盘等资源，从而限定每个应用程序可以使用的资源量。
4. 调度器被设计成是一个可插拔的组件，YARN不仅自身提供了许多种直接可用的调度器，也允许用户根据自己的需求重新设计调度器。
5. 应用程序管理器（Applications Manager）负责系统中所有应用程序的管理工作，主要包括应用程序提交、与调度器协商资源以启动ApplicationMaster、监控ApplicationMaster运行状态并在失败时重新启动等。

**ApplicationMaster**

ResourceManager接收用户提交的作业，按照作业的上下文信息以及从NodeManager收集来的容器状态信息，启动调度过程，为用户作业启动一个ApplicationMaster。

ApplicationMaster的主要功能是：

1. 当用户作业提交时，ApplicationMaster与ResourceManager协商获取资源，ResourceManager会以容器的形式为ApplicationMaster分配资源。
2. 把获得的资源进一步分配给内部的各个任务（Map任务或Reduce任务），实现资源的“二次分配”。
3. 与NodeManager保持交互通信进行应用程序的启动、运行、监控和停止，监控申请到的资源的使用情况，对所有任务的执行进度和状态进行监控，并在任务发生失败时执行失败恢复（即重新申请资源重启任务）。
4. 定时向ResourceManager发送“心跳”消息，报告资源的使用情况和应用的进度信息。
5. 当作业完成时，ApplicationMaster向ResourceManager注销容器，执行周期完成。

**NodeManager**

NodeManager是驻留在一个YARN集群中的每个节点上的代理，主要负责：

1. 容器生命周期管理
2. 监控每个容器的资源（CPU、内存等）使用情况
3. 跟踪节点健康状况
4. 以“心跳”的方式与ResourceManager保持通信
5. 向ResourceManager汇报作业的资源使用情况和每个容器的运行状态
6. 接收来自ApplicationMaster的启动/停止容器的各种请求

需要说明的是，NodeManager主要负责管理抽象的容器，只处理与容器相关的事情，而不具体负责每个任务（Map任务或Reduce任务）自身状态的管理，因为这些管理工作是由ApplicationMaster完成的，ApplicationMaster会通过不断与NodeManager通信来掌握各个任务的执行状态。

**补充讲解 · 用一个节点计算可并行运行的任务数**

旧版 TaskTracker 将本机资源划为固定的 Map 槽和 Reduce 槽。假设一台机器有 4 个 Map 槽和 4 个 Reduce 槽，当前只需执行 Map，即使还有许多 Map 排队，4 个 Reduce 槽也会闲置。槽位数量还难以反映每项任务实际需要的内存和处理器资源。所有任务的进度、失败与调度又都集中在 JobTracker 上，它本身也存在单点故障风险。

Hadoop 2.0 把资源管理从原有 MapReduce 中分离出来。**YARN** 管理集群资源，MapReduce 2.0 负责具体计算。原 JobTracker 的工作分给全局 ResourceManager 和各应用的 ApplicationMaster，工作节点由 NodeManager 管理容器。

|组件|范围|负责的事情|
|---|---|---|
|ResourceManager，RM|整个集群|接收应用，掌握各节点资源，决定将哪些容器分给哪些应用|
|ApplicationMaster，AM|一个应用|请求资源，把获批资源安排给具体任务，跟踪进度，处理任务失败和重试|
|NodeManager，NM|一台工作节点|启动和停止本机容器，监测资源使用与节点健康，通过心跳向 RM 汇报|
|Container，容器|某节点上的一次资源分配|给出可使用的内存、虚拟 CPU 等额度及运行环境，可承载 AM 或计算任务|

RM 内的**调度器**（Scheduler）根据资源、队列策略和数据位置等条件分配容器。RM 内的**应用程序管理器**（Applications Manager）处理提交，协调首个容器的分配，管理 AM 的启动及失败后的重启。这个管理器服务于集群中的全部应用。**ApplicationMaster** 则针对某一个应用，了解其中哪些 Map 已完成、哪个 Reduce 需要重试。

### 一个 MapReduce 作业在 YARN 上的执行顺序

#### 8.3.4 YARN工作流程

1. 用户编写客户端应用程序，向YARN提交应用程序，提交的内容包括ApplicationMaster程序、启动ApplicationMaster的命令、用户程序等
2. YARN中的ResourceManager负责接收和处理来自客户端的请求，为应用程序分配一个容器，在该容器中启动一个ApplicationMaster
3. ApplicationMaster被创建后会首先向ResourceManager注册
4. ApplicationMaster采用轮询的方式向ResourceManager申请资源
5. ResourceManager以“容器”的形式向提出申请的ApplicationMaster分配资源
6. 在容器中启动任务（运行环境、脚本）
7. 各个任务向ApplicationMaster汇报自己的状态和进度
8. 应用程序运行完成后，ApplicationMaster向ResourceManager的应用程序管理器注销并关闭自己

**补充讲解 · 用词频统计理解资源分配**

![YARN 资源申请、任务启动和状态汇报](../../../assets/BD07-YARN.png)

图中 MR App Mstr 是该作业的 ApplicationMaster。图上 1–8 是消息编号，下面按六个步骤归纳。

1. **提交应用。** Client 向 RM 提交程序、配置、启动 AM 所需的命令与资源信息。
2. **启动 AM。** RM 为应用安排首个容器，由所在节点的 NM 启动 MapReduce 的 AM。AM 向 RM 注册。
3. **申请任务资源。** AM 根据输入分片与任务需求申请容器，可以说明优先使用哪些节点或机架。RM 的调度器按集群情况授予容器。
4. **启动具体任务。** AM 将所获容器分给自己的任务，联系相应节点的 NM 启动进程。词频作业此时才实际开始读取输入、输出中间键值对并汇总。
5. **跟踪和重试。** 任务把进度和状态报告给 AM。AM 定期向 RM 汇报应用进度并按需申请资源，NM 通过心跳向 RM 汇报本机资源与容器状态。若某个任务失败，AM 根据重试策略重新安排执行，必要时重新申请容器。
6. **结束应用。** 结果写入 HDFS，任务结束，资源释放。AM 向 RM 注销并退出。

这一过程中有两次分配。第一次由 RM 把集群资源分给应用，第二次由 AM 把资源安排给具体任务。若只知道“一个任务失败了”，负责决定重试的是 AM。若失败的是 AM 本身，才由 RM 管理应用尝试的重启。

### YARN 的三项优势与设计目标

#### 8.3.5 YARN框架与MapReduce1.0框架的对比分析

从MapReduce1.0框架发展到YARN框架，客户端的大部分调用 API 和接口保持兼容。原来针对 Hadoop 1.0 开发的代码通常不需要大幅改写，但一般仍需针对目标 Hadoop 版本重新编译并验证依赖。

总体而言，YARN相对于MapReduce1.0来说具有以下优势：

**1. 减少资源能耗**

- 大大减少了承担中心服务功能的ResourceManager的资源消耗。
- ApplicationMaster来完成需要大量资源消耗的任务调度和监控
- 多个作业对应多个ApplicationMaster，实现了监控分布化

**2. 可以运行不同类型的计算框架**

MapReduce1.0既是一个计算框架，又是一个资源管理调度框架，但是，只能支持MapReduce编程模型。而YARN则是一个纯粹的资源调度管理框架，在它上面可以运行包括MapReduce在内的不同类型的计算框架，只要编程实现相应的ApplicationMaster。

**3. 更高效**

- YARN中的资源管理比MapReduce1.0更加高效
- 以容器为单位，而不是以slot为单位
#### 8.3.6 YARN的发展目标

YARN的目标就是实现“一个集群多个框架”，为什么？

**一个企业当中同时存在各种不同的业务应用场景，需要采用不同的计算框架**

- MapReduce实现离线批处理
- 使用Impala实现实时交互式查询分析（Impala 通常以独立常驻服务运行，不是典型的 YARN Application）
- 使用Storm实现流式数据实时分析
- 使用Spark实现迭代计算

**产品通常来自不同的开发团队，具有各自的资源调度管理机制**

- 这些产品通常来自不同的开发团队，具有各自的资源调度管理机制
- 为了避免不同类型应用之间互相干扰，企业就需要把内部的服务器拆分成多个集群，分别安装运行不同的计算框架，即“一个框架一个集群”

**导致问题**

- 集群资源利用率低
- 数据无法共享
- 维护代价高

**YARN上部署各种计算框架**

1. YARN的目标就是实现“一个集群多个框架”，即在一个集群上部署一个统一的资源调度管理框架YARN，在YARN之上可以部署其他各种计算框架。
2. 由YARN为这些计算框架提供统一的资源调度管理服务，并且能够根据各种计算框架的负载需求，调整各自占用的资源，实现集群资源共享和资源弹性收缩。
3. 可以实现一个集群上的不同应用负载混搭，有效提高了集群的利用率。
4. 不同计算框架可以共享底层存储，避免了数据集跨集群移动。
