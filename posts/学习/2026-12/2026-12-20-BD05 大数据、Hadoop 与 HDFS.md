---
title: BD05 大数据、Hadoop 与 HDFS
date: 2026-12-21
category: 学习
summary: 从大数据的处理模式讲到 Hadoop 的组件和部署，再用实例说明 HDFS 的分块、副本、检查点及文件读写。
tags: 大数据计算系统, Hadoop, HDFS, YARN, MapReduce, 分布式文件系统, 副本, 检查点
---

# 大数据、Hadoop 与 HDFS

教材第 1、2、3 章 · 学习强国第 1、2、3 讲

## 第 1 章　大数据概述

### 数据的来源、结构和规模

大数据通常指规模、到达速度或复杂性超出了常规工具在规定时间和成本内采集、管理和分析能力的数据集合。判断条件包含**处理任务和时间要求**。同一批日志用一夜做一次报表可能很容易，要求每次点击后立即更新全部用户的推荐就困难得多。

同一条记录可以同时含有结构化的时间戳和非结构化的正文。**数据结构**描述组织形式，**4V** 概括处理大数据时遇到的四类特征。

|特征|实质|对系统的要求|
|---|---|---|
|Volume，数据量大|历史累积后超出单机容量或扫描能力|把数据分散保存，多台机器并行处理|
|Variety，类型繁多|表、文本、图像、日志的结构和含义各异|解析数据，统一标识、时间和计量单位|
|Velocity，处理速度快|持续到达，部分结果需尽快给出|接入速度跟上产生速度，限制处理延迟|
|Value，价值密度低|大量记录中可能只有少数与目标有关|先定义任务，再筛选信号、评估收益|

单位时间完成的工作量叫**吞吐量**，一条请求从发出到返回所用的时间叫**时延**。批量处理可以提高总吞吐量，但一条刚到的记录可能要等下一批才得到结果。

### 数据分析的目标与结论边界

数据密集型研究从大量观测中发现规律，与实验、理论推导、计算模拟并列，常被称作科学研究的第四范式。大数据对企业运营和公共服务的影响，也体现在能按更细的对象和时间粒度做分析。

|课程讨论的思维变化|成立的原因|应用时的限制|
|---|---|---|
|尽可能利用全量数据|可在分析中保留罕见事件和小群体|全站日志只覆盖被记录的访问，漏报和人群偏差仍存在|
|在一定条件下接受混杂和近似|近似统计能以更少时间回答一些趋势问题|随机误差和系统性偏差要分开看。重复上报造成的高估不会随样本变大而自行消失|
|通过相关关系做预测|历史共现有时足以改善预测|改变某因素是否引起结果改变，需要实验或适当的因果识别条件|

因此第 1 章的全量分析与 [01 的抽样方法](https://hamster-zc.github.io/#/post/2026-12-16-BD01%20%E6%8A%BD%E6%A0%B7%E3%80%81%E7%BC%A9%E6%94%BE%E4%B8%8E%E6%B8%85%E6%B4%97) 可以同时使用。例如精确结算覆盖每笔有效订单，探索分布则可以先取有代表性的样本。

### 从采集到应用的技术环节

1. **采集与预处理**。接收日志、数据库记录或传感器读数，去掉重复上报，统一时间和单位，提取需要的字段。
2. **存储与管理**。确定分区、备份和索引方式。历史明细需便于扫描，个人记录需按标识快速检索。
3. **处理与分析**。将查询或算法分解为多项计算，统计、建模或挖掘关系。
4. **展示与使用**。把结果交给报表、推荐服务或调度系统，再用后续数据检验实际效果。数据质量、访问权限与隐私约束贯穿各环节。

计算模式由主要任务决定，四类模式可以用于同一个业务。

|模式|输入和运算特点|物流中的例子|
|---|---|---|
|批处理|输入范围已确定，集中处理大量记录|每天结束后按站点统计签收量|
|流计算|输入不断到达，按事件或时间窗口持续更新|每分钟更新最近十分钟待处理量|
|图计算|用顶点表示实体，边表示关系，沿连接计算|在站点及运输线路组成的图中求最短路径|
|查询分析计算|按临时查询条件筛选、关联或汇总|临时查询上周延误率最高的十条线路|

**产业与技术分工。** 基础设施提供服务器、存储和网络，平台软件管理数据与计算，分析工具提供统计、建模和可视化，行业应用将结果用于决策。同一家机构可以同时承担多种角色。

**物联网**通过传感器、网络和应用系统感知并传输物体状态。**云计算**把计算、存储等资源集中管理并按需提供。**大数据技术**负责组织、处理和利用这些记录。例如温度传感器上报仓库读数，云平台提供弹性资源，分析程序估计异常时段。大数据任务也可运行在自建集群。

|云服务层次|服务方主要提供|使用者负责的工作|
|---|---|---|
|IaaS，基础设施即服务|虚拟机、网络、磁盘|配置操作系统和运行环境，部署应用|
|PaaS，平台即服务|托管的运行环境、开发部署平台|上传并维护应用代码和数据|
|SaaS，软件即服务|可直接使用的应用|配置业务参数、使用软件|

## 第 2 章　大数据处理架构 Hadoop

#### Hadoop 简介

Hadoop是Apache软件基金会旗下的一个开源分布式计算平台，为用户提供了系统底层细节透明的分布式基础架构。

Hadoop是基于Java语言开发的，具有很好的跨平台特性，并且可以部署在廉价的计算机集群中。

Hadoop 早期的核心是分布式文件系统 HDFS（Hadoop Distributed File System）和 MapReduce。Hadoop 2.x 起由 YARN 负责集群资源管理。

### 集群与并行计算

一台参与工作的机器称为**节点**，通过网络连接、协同工作的节点集合称为**集群**。同一台机器可以运行多个服务进程。提高单台机器的配置叫纵向扩展，增加共同工作的节点叫横向扩展。分布式强调数据或任务分布在多台机器上，并行强调有多项工作在同一时间进行。

分布式系统既需要**负载均衡**，也需要**数据本地性**。后者指优先把任务放到已有输入副本的机器上运行，其次考虑同机架的机器，减少跨网传输。统计页面访问次数时可先在本机得到局部计数，同一页面的数据分散在各处，最终仍需要交换局部结果。

### Hadoop 核心组件与生态

Hadoop 是 Apache 的开源分布式处理框架，主要用 Java 开发。Doug Cutting 创建的 Lucene 是全文检索库，Nutch 是开源搜索引擎。为了存储抓取到的大量网页并批量建立索引，Nutch 开发了分布式文件系统 NDFS 和 MapReduce 实现。这两部分在 2006 年独立为 Hadoop，NDFS 演变为 HDFS。2008 年 Hadoop 成为 Apache 顶级项目。

Google 的 GFS、MapReduce、Bigtable 分别提供了分布式文件系统、并行计算模型、分布式宽列存储的设计思路，对应的开源项目分别为 HDFS、Hadoop MapReduce 和 HBase。

|Hadoop 核心模块|职责|处理访问日志时的工作|
|---|---|---|
|Common|公共库、配置、文件系统接口等|各模块读取配置、处理路径|
|HDFS|按块存文件，保存副本并恢复丢失的冗余|保存输入日志和最终统计文件|
|YARN|统一管理集群资源|分配运行任务需要的 CPU 和内存|
|MapReduce|执行分布式批处理|从每条日志提取页面编号，按编号汇总次数|

Hadoop是一个能够对大量数据进行分布式处理的软件框架，并且是以一种可靠、高效、可伸缩的方式进行处理的，它具有以下几个方面的特性：

1. **高可靠性**
2. **高效性**
3. **高可扩展性**
4. **高容错性**
5. **成本低**
6. **运行在Linux平台上**
7. **支持多种编程语言**

**七项特性怎样解释。** 课件第 2、11 页把“可靠”和“容错”分开列举。可靠性是希望数据能持久保存、任务能正确完成。容错性是部分节点失败后系统仍能继续工作，例如改读健康副本、重新执行失败任务。

| 其余特性          | 实现条件或原因                                               |
| ------------- | ----------------------------------------------------- |
| 可靠性           | 希望数据能持久保存、任务能正确完成                                     |
| 高效性           | 多台机器并行读取和处理，把计算尽量放在数据所在机器附近                           |
| 高可扩展性         | 增加节点可增加存储容量和计算资源。任务倾斜、网络拥塞会限制提速                       |
| 容错性           | 部分节点失败后系统仍能继续工作，例如改读健康副本、重新执行失败任务                     |
| 成本低           | 可以用普通服务器组建集群，仍需承担多副本、网络和运维成本                          |
| 运行在 Linux 平台上 | Java 提供跨平台能力，脚本和本地库还要适配运行环境                           |
| 支持多种编程语言      | 框架主要用 Java 实现，用户可通过 Hadoop Streaming 等接口用其他语言编写数据处理程序 |

#### 早期应用案例与组件表

1. **雅虎**　2007 年，雅虎公布 M45 研究集群，配有 500 个节点、4,000 个处理器核心和 1.5 PB 的磁盘容量。[Yahoo 的 USENIX 讲稿](https://www.usenix.org/legacy/events/usenix08/tech/slides/anand.pdf#page=38)
2. **Facebook**　Facebook 曾将 Hadoop 用于日志处理、推荐系统和数据仓库等任务。
3. **国内公司**　课件列举了百度、淘宝、网易、华为、中国移动等早期应用案例。

下表介绍课件所列组件的用途。Sqoop、Chukwa 和 Oozie 已由 Apache 宣布退役。[Apache 项目退役时间表](https://attic.apache.org/timeline.html)

| 组件        | 功能                                         |
| --------- | ------------------------------------------ |
| HDFS      | 分布式文件系统                                    |
| MapReduce | 分布式并行编程模型                                  |
| YARN      | 资源管理和调度器                                   |
| Tez       | 运行在YARN之上的下一代Hadoop查询处理框架                  |
| Hive      | Hadoop上的数据仓库                               |
| HBase     | Hadoop上的非关系型的分布式数据库                        |
| Pig       | 一个基于Hadoop的大规模数据分析平台，提供类似SQL的查询语言Pig Latin |
| Sqoop     | 用于在Hadoop与传统数据库之间进行数据传递                    |
| Oozie     | Hadoop上的工作流管理系统                            |
| Zookeeper | 提供分布式协调一致性服务                               |
| Storm     | 流计算框架                                      |
| Flume     | 一个高可用的，高可靠的，分布式的海量日志采集、聚合和传输的系统            |
| Ambari    | Hadoop快速部署工具，支持Apache Hadoop集群的供应、管理和监控    |
| Kafka     | 一种高吞吐量的分布式发布订阅消息系统，可以处理消费者规模的网站中的所有动作流数据   |
| Spark     | 类似于Hadoop MapReduce的通用并行框架                 |

### Hadoop 三代架构

以下按 Hadoop 1.x、2.x 和 3.x 三个主要版本系列梳理架构。

1. **第一代 Hadoop**　0.20.x 分支演化出 1.0.x。1.x 的 MapReduce 同时负责计算、资源管理和任务调度。
2. **第二代 Hadoop**　0.23.0 引入 HDFS Federation 和 YARN（Yet Another Resource Negotiator），HDFS HA 从 2.0.0 开始提供。早期 2.x 支持 Java 6，2.7 将最低版本提高到 Java 7。Oracle 于 2015 年 4 月结束 Java 7 的公开更新。[Apache 发行记录](https://hadoop.apache.org/release/page/10.html) · [HDFS HA 指南](https://hadoop.apache.org/docs/r3.3.5/hadoop-project-dist/hadoop-hdfs/HDFSHighAvailabilityWithQJM.html) · [Hadoop Java 版本表](https://cwiki.apache.org/confluence/spaces/HADOOP2/pages/120729978/HadoopJavaVersions) · [Oracle Java 7 更新说明](https://www.oracle.com/java/technologies/autoupdatejre7tojre8.html)
3. **第三代 Hadoop**　3.0 将最低 Java 版本提高到 Java 8，引入 HDFS 纠删码，并允许同一个 HA 命名空间配置两个以上的 NameNode，其中一个为 Active。MapReduce 增加了可选的原生 Map 输出收集器，适用于 Shuffle 开销较大的作业。[Hadoop 3.0 发行说明](https://hadoop.apache.org/docs/r3.0.0/)

|版本|解决的问题|看到题目时怎样判断|
|---|---|---|
|1.x|HDFS 保存文件，MapReduce 既执行批处理又负责资源与任务管理|JobTracker 分配任务，TaskTracker 执行任务|
|2.x|把资源管理交给 YARN，MapReduce 成为运行在 YARN 上的计算框架。HDFS 引入高可用和联邦机制|主节点故障切换看 HA，命名空间扩展看 Federation，多种计算框架共享资源看 YARN|
|3.0|发布时的最低运行环境提高到 Java 8，HDFS 支持纠删码和多个备用名称节点|纠删码用数据单元和计算得到的校验单元恢复缺失内容，可降低冗余存储开销|

### 从采集到报表的组件分工

![《Hadoop课件》第 5 页，橙色箭头是实时处理，蓝色箭头是离线处理](../../../assets/BD05-实时与离线处理.png)

假设每次打开页面都会产生一条日志。图中左侧的 **Flume** 从多台服务器收集日志。接下来，同一批访问记录能回答两个时间要求不同的问题。

- **过去一分钟有多少人访问？** 沿橙色箭头，日志先进入 Kafka 消息队列，再由 Spark Streaming 持续处理，结果写入 MySQL 或 HBase，展示端据此更新实时统计。若统计人数，需在时间窗口内按用户去重。
- **昨天各页面一共被打开多少次？** 沿蓝色箭头，先保存历史明细，再用 MapReduce、Hive 或 Spark 汇总，结果交给报表程序。统计次数时，同一用户的多次访问都要计入。图中的多种离线工具可以按任务选择。

|任务|组件与区别|
|---|---|
|把数据送入系统|Flume 采集和转发日志，Sqoop 在关系数据库与 Hadoop 之间批量传输数据，Kafka 让生产者发布消息、消费者按需读取|
|保存和查询|HDFS 提供文件，HBase 按行键访问记录，Hive 用类似 SQL 的语句分析数据仓库中的表|
|描述或执行计算|Pig Latin 描述数据处理步骤，Tez 在 YARN 上执行有依赖关系的计算任务，Storm 处理持续到达的数据，Spark 支持批处理和迭代计算|
|协调、调度与运维|ZooKeeper 提供分布式协调，Oozie 按依赖顺序启动作业，Ambari 辅助部署和监控。负责分配集群资源的是 YARN|
|其他课件名称|Mahout 提供机器学习工具，Avro 用于数据序列化，Chukwa 用于采集分布式系统监控数据|

### 三种部署方式与配置

1. **Linux虚拟机安装**
2. **创建Hadoop用户**
3. **更新apt，安装Vim编辑器**
4. **安装SSH，配置SSH无密码登录**
5. **安装Java环境**
6. **安装单机Hadoop**
7. **Hadoop伪分布式安装**
8. **Hadoop集群安装**

**配置 SSH 的原因**

使用 `start-dfs.sh` 等脚本批量启动服务时，运行脚本的机器通过 SSH 在配置指定的节点上启动守护进程。免密 SSH 便于脚本非交互运行。也可以在目标节点分别启动守护进程。[Hadoop 集群部署指南](https://hadoop.apache.org/docs/r3.3.5/hadoop-project-dist/hadoop-common/ClusterSetup.html)

|方式|进程与文件系统|能观察到什么|
|---|---|---|
|本地模式|常用单个 Java 进程、本地文件系统|先检验处理逻辑|
|伪分布式|一台机器运行多个独立进程，可以使用 HDFS|学习服务通信、目录操作与作业提交|
|完全分布式|多台机器分担存储和计算|跨机复制、并发、节点故障恢复|

- `JAVA_HOME` 指向 Java 开发工具包（JDK）的安装目录，`PATH` 决定在命令行中去哪里找程序。修改 `~/.bashrc` 后用 `source ~/.bashrc` 使设置在当前终端生效。`java -version` 和 `bin/hadoop version` 分别验证 Java 和 Hadoop 能否启动。
- **先确定在哪个文件系统找路径。** `file:/` 指向本地文件系统。`hdfs://localhost:9000` 指向课件配置的 HDFS 服务。两个文件系统中都可以有名叫 `input` 的目录，内容各自独立。

|配置文件|课件中的配置|含义|
|---|---|---|
|`core-site.xml`|`fs.defaultFS=hdfs://localhost:9000`|只写路径时默认访问哪个文件系统，9000 是本例的 NameNode 客户端通信端口|
|`core-site.xml`|`hadoop.tmp.dir=file:/usr/local/hadoop/tmp`|多个目录的本地基础路径|
|`hdfs-site.xml`|`dfs.replication=1`|伪分布式只有一个 DataNode，只能在它上面放一份。多进程无法提供跨机容错|
|`hdfs-site.xml`|`dfs.namenode.name.dir`、`dfs.datanode.data.dir`|本例在上述本地基础路径下分别使用 `dfs/name` 和 `dfs/data`，前者保存名称节点元数据，后者保存块数据|

若要把计算任务交给 YARN，另看 `mapred-site.xml` 中的执行框架和 `yarn-site.xml` 中的资源服务配置。`workers` 供集群管理脚本确定操作哪些工作节点。**成功读写 HDFS 只能证明存储服务可用**，计算任务仍可能在本地执行。

### 同一个 Grep 程序在两种模式下怎样运行

下面两个实验分别采用各自的配置。假定当前用户为 `hadoop`，安装目录为 `/usr/local/hadoop`，相应文件系统的输出目录事先不存在。

**第一遍，在默认单机模式运行。** 使用 Linux 命令复制输入并读取输出。这里的 `grep` 是 Hadoop 示例包中的程序。

```bash
cd /usr/local/hadoop
mkdir -p input
cp etc/hadoop/*.xml input/
bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-3.3.5.jar grep input output 'dfs[a-z.]+'
cat output/part-*
```

**第二遍，在伪分布式环境运行。** 按上表配置好两个 XML 文件。`bin/hdfs namenode -format` 用于首次初始化全新的名称节点存储目录，已有文件系统日常重启时不能重复格式化。完成初始化后，启动 HDFS，再把本地文件上传到 HDFS。

```bash
cd /usr/local/hadoop
sbin/start-dfs.sh
jps
bin/hdfs dfs -mkdir -p /user/hadoop/input
bin/hdfs dfs -put etc/hadoop/*.xml /user/hadoop/input/
bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-3.3.5.jar grep input output 'dfs[a-z.]+'
bin/hdfs dfs -cat 'output/part-*'
```

1. **看进程。** 在该伪分布式示例中，`jps` 能列出 NameNode、DataNode、SecondaryNameNode 等 Java 进程。浏览器访问 `http://localhost:9870` 查看名称节点状态。9870 是 Web 页面端口，和配置中的 9000 用途不同。
2. **看路径。** 同一条 `hadoop jar` 命令，单机的 `input` 指本地 `/usr/local/hadoop/input`，伪分布式的 `input` 默认指 HDFS 的 `/user/hadoop/input`。`-put` 的源在本地，目标在 HDFS。结果写入 HDFS 的 `/user/hadoop/output`，所以要用 `hdfs dfs -cat` 查看。
3. **读结果。** `dfs[a-z.]+` 要求 `dfs` 后面紧跟至少一个小写字母或英文句点。单独的 `dfs` 不匹配，`dfsadmin` 和 `dfs.replication` 都能匹配。若两份输入各含一次 `dfs.replication`，输出就是 `2 dfs.replication`。左侧的 2 是**匹配次数**，即使配置项的值为 1 也一样。
## 第 3 章　分布式文件系统 HDFS

### 文件、块与副本

**文件系统**给文件命名，管理目录、权限和内容的位置。使用 HDFS（Hadoop Distributed File System）时，程序仍通过路径打开文件，但文件的不同部分可以存放在不同机器。

总体而言，HDFS要实现以下目标：

1. 兼容廉价的硬件设备
2. 流数据读写
3. 大数据集
4. 简单的文件模型
5. 强大的跨平台兼容性

HDFS特殊的设计，在实现上述优良特性的同时，也使得自身具有一些应用局限性，主要包括以下几个方面：

1. 不适合低延迟数据访问
2. 无法高效存储大量小文件
3. 同一文件在同一时刻只允许一个写入者，支持追加和截断，不支持任意位置的覆盖修改

HDFS 3.3.5 新文件的默认块大小为 128 MiB（134,217,728 字节），可通过配置调整。较大的块有利于降低顺序读写时的寻址和元数据管理开销。

HDFS采用抽象的块概念可以带来以下几个明显的好处：

1. **支持大规模文件存储**：文件以块为单位进行存储，一个大规模文件可以被分拆成若干个文件块，不同的文件块可以被分发到不同的节点上，因此，一个文件的大小不会受到单个节点的存储容量的限制，可以远远大于网络中任意节点的存储容量。
2. **简化系统设计**：按块分配和调度数据便于管理存储。文件的目标块大小可以配置，末块只占用实际数据和相关校验信息所需的空间。名称节点统一维护文件到块的映射。
3. **支持多副本冗余**：文件块可在多个节点保存副本，部分节点失效时可从健康副本继续读取。


HDFS 的常见用法是先写好一份数据，之后由多个任务反复读取。它支持追加等操作，同一文件在同一时刻只允许一个写入者。频繁原地修改一行、海量小文件、要求每次查询都在极短时间内返回的在线请求，都不适合直接用 HDFS 处理。

- **块**（Block）是文件在存储层的切分单位。一份文件按偏移量划分为一串有序块，最后一块可以较短。分块允许文件跨盘、跨节点存储，故障后也只需补齐受影响的块。
- **副本**（Replica）是同一个块保存的不同物理拷贝。副本系数 3 表示该块总共目标保存 3 份。副本可提供不同的读取位置，并在部分节点失效时维持可读性。


### 名称节点、数据节点和客户端

**元数据**是描述文件的信息。例如 `/logs/day1` 有哪些块、谁能读、每块在哪里。**文件数据**是日志中的实际字节。两者的管理和传输路径不同。

| 角色                       | 管理的对象                               | 与其他角色的交互                      |
| ------------------------ | ----------------------------------- | ----------------------------- |
| NameNode，名称节点            | 命名空间，即目录树、文件名、权限等，以及文件到块的映射、内存中的块位置 | 处理打开文件、创建文件、分配块等请求，安排复制和删除    |
| DataNode，数据节点            | 本机实际保存的块及校验信息                       | 直接为客户端传输块，向 NameNode 发送心跳和块报告 |
| Client，客户端               | 应用所用的文件输入流或输出流、已知的块位置               | 先获取位置或写入目标，再与 DataNode 传输内容   |
| SecondaryNameNode，第二名称节点 | 生成检查点所需的文件系统镜像和编辑日志                 | 定期合并镜像和日志，缩短重启时回放日志所需的时间      |

#### **HDFS 主要组件的功能**

|NameNode|DataNode|
|---|---|
|存储元数据|存储文件内容|
|运行时维护内存中的元数据，使用镜像和日志持久化命名空间|文件内容保存在磁盘|
|保存文件，block,datanode 之间的映射关系|维护了block id到datanode本地文件的映射关系|

##### **名称节点的数据结构**

在HDFS中，名称节点（NameNode）负责管理分布式文件系统的命名空间（Namespace），保存了两个核心的数据结构，即FsImage和EditLog。

- FsImage用于维护文件系统树以及文件树中所有的文件和文件夹的元数据。
- 操作日志文件EditLog中记录了所有针对文件的创建、删除、重命名等操作。

名称节点记录了每个文件中各个块所在的数据节点的位置信息。
##### **FsImage文件**

FsImage文件包含文件系统中所有目录和文件inode的序列化形式。每个inode是一个文件或目录的元数据的内部表示，并包含此类信息：文件的复制等级、修改和访问时间、访问权限、块大小以及组成文件的块。对于目录，则存储修改时间、权限和配额元数据。

FsImage文件没有记录每个块存储在哪个数据节点。而是由名称节点把这些映射信息保留在内存中，当数据节点加入HDFS集群时，数据节点会把自己所包含的块列表告知给名称节点，此后会定期执行这种告知操作，以确保名称节点的块映射是最新的。

#### **数据节点（DataNode）**

- 数据节点是分布式文件系统HDFS的工作节点，负责数据的存储和读取，会根据客户端或者是名称节点的调度来进行数据的存储和检索，并且向名称节点定期发送自己所存储的块的列表。
- 每个数据节点中的数据会被保存在各自节点的本地Linux文件系统中。

传统单 NameNode 部署由一个名称节点（NameNode）和若干数据节点（DataNode）组成。同一命名空间可通过 HA 配置 Active 和 Standby NameNode，Federation 可让多个独立命名空间共享 DataNode。

1. 名称节点作为中心服务器，负责管理文件系统的命名空间及客户端对文件的访问。
2. 数据节点一般是一个节点运行一个数据节点进程，负责处理文件系统客户端的读/写请求。数据节点在名称节点的统一调度下进行数据块的创建、删除和复制等操作。每个数据节点的数据实际上是保存在本地Linux文件系统中的。
##### 命名空间

1. HDFS 的命名空间组织目录和文件，文件元数据记录组成文件的块。
2. 在HDFS1.0体系结构中，在整个HDFS集群中只有一个命名空间，并且只有唯一一个名称节点，该节点负责对这个命名空间进行管理
3. HDFS使用的是传统的分级文件体系，因此，用户可以像使用普通文件系统一样，创建、删除目录和文件，在目录间转移文件，重命名文件等

HDFS是一个部署在集群上的分布式文件系统，因此，很多数据需要通过网络进行传输。所有的HDFS通信协议都是构建在TCP/IP协议基础之上的。

1. 客户端通过 Hadoop RPC 调用 NameNode 的 `ClientProtocol`，例如查询块位置或申请新块。
2. DataNode 通过 Hadoop RPC 调用 NameNode 的 `DatanodeProtocol`，主动发送心跳和块报告。NameNode 可在响应中返回复制或删除指令。
3. 客户端与 DataNode 之间的常规块读写使用 `DataTransferProtocol`，写入管线中的 DataNode 也使用该协议转发数据和确认信息。[数据传输协议源码](https://github.com/apache/hadoop/blob/rel/release-3.3.5/hadoop-hdfs-project/hadoop-hdfs-client/src/main/java/org/apache/hadoop/hdfs/protocol/datatransfer/DataTransferProtocol.java)

#### 客户端

1. 客户端是用户操作HDFS最常用的方式，HDFS在部署时都提供了客户端。
2. HDFS客户端是一个库，暴露了HDFS文件系统接口，这些接口隐藏了HDFS实现中的大部分复杂性。
3. 客户端库运行在应用进程中，可部署在集群节点或外部机器上。
4. 客户端可以支持打开、读取、写入等常见的操作，并且提供了类似Shell的命令行方式来访问HDFS中的数据。
5. 此外，HDFS也提供了Java API，作为应用程序访问文件系统的客户端编程接口。

传统单 NameNode、单命名空间部署有以下局限。

1. **命名空间容量**　NameNode 在内存中维护文件、目录和块等对象，容量受其可用内存限制。
2. **元数据操作吞吐量**　打开文件、列目录和分配块等请求集中在一个 NameNode。块数据由 DataNode 直接传输。
3. **命名空间隔离**　不同应用共享同一个命名空间及其元数据服务。Federation 可为不同应用划分独立命名空间。
4. **可用性**　唯一的 NameNode 故障时，命名空间服务需要等待恢复。配置 HA 后可由 Standby NameNode 接管。[HDFS Federation 指南](https://hadoop.apache.org/docs/r3.3.5/hadoop-project-dist/hadoop-hdfs/Federation.html)

**从路径找到字节要经过三层映射。**

1. **路径 → 文件和有序块列表。** HDFS 使用分级目录。文件或目录在系统内部对应一条元数据记录，叫作 `inode`。文件记录含权限、时间、副本系数、块大小和块列表等。目录记录含权限、配额等。用户通过目录和文件名访问，块由系统管理。
2. **块编号 → 哪些 DataNode 有副本。** NameNode 把位置保存在内存中。**心跳**说明节点仍在联系名称节点，并报告容量等状态。**块报告**说明节点实际存了哪些块。只收到心跳无法判断该节点有没有 B1。
3. **块编号 → 该节点上的本地文件。** DataNode 在自己的本地文件系统中保存块数据和校验信息。客户端取得地址后可以直接向它读写。

**谁主动联系谁？**

|通信双方|传什么|一次具体操作|
|---|---|---|
|客户端 → NameNode|通过 `ClientProtocol` 发起元数据 RPC|用 `getBlockLocations` 查询一段文件对应的块和副本位置|
|DataNode → NameNode|通过 `DatanodeProtocol` 汇报节点状态和块清单|DataNode 主动发心跳，NameNode 可在响应中下达复制或删除指令|
|客户端 ↔ DataNode，或 DataNode ↔ DataNode|传输实际块数据和确认信息|读块时向选中的节点取数据，写块时沿管线转发|

**NameNode 负责选位置和调度，文件字节不经过它。**

### 为什么要合并镜像与日志

假设目录里已有上百万个文件，今天只把 `b` 改名为 `c`。每改一个名字就重写整棵目录树，代价会很高。HDFS 把恢复所需的信息分开记录。

|对象|保存什么|重启时的作用|
|---|---|---|
|`FsImage`，文件系统镜像|某一时刻的目录树、文件属性和文件到块的映射|作为恢复的起点。它没有保存每个块此刻在哪些 DataNode 上|
|`EditLog`，编辑日志|此后发生的创建、删除、改名等元数据变更|按原顺序重放，更新到较新的命名空间状态|
|块报告|各 DataNode 实际持有的块|恢复内存中的块位置映射，确定可以去哪里读|

**名称节点的启动**

1. NameNode 将最近可用的 `FsImage` 加载到内存，再按事务顺序重放后续 `EditLog`，恢复命名空间。
2. 启动时是否保存新镜像取决于启动状态和检查点条件。可写的 NameNode 将后续命名空间变更追加到编辑日志。
3. DataNode 发送块报告，NameNode 据此重建块位置映射。启动安全模式期间，系统等待达到必要的块报告条件，并限制命名空间修改和常规副本调度。

**名称节点运行期间的检查点**

如果长时间没有生成新检查点，重启时就要重放更多日志。非 HA 部署中的 SecondaryNameNode 会定期合并旧镜像和已完成的日志段，生成包含这些变更的新镜像。它可运行在单独的机器上。

1. SecondaryNameNode 请求 NameNode 滚动编辑日志。NameNode 结束当前日志段，把此后的变更写入新段。Hadoop 3.3.5 的日志段按事务 ID 命名。
2. SecondaryNameNode 通过 HTTP GET 下载合并所需的镜像和已完成的日志段，加载镜像并重放日志。
3. SecondaryNameNode 通过 HTTP PUT 上传生成的新镜像。NameNode 保存该检查点并保留检查点之后的日志，以供下次启动重放。[HDFS 用户指南](https://hadoop.apache.org/docs/r3.3.5/hadoop-project-dist/hadoop-hdfs/HdfsUserGuide.html) · [镜像传输源码](https://github.com/apache/hadoop/blob/rel/release-3.3.5/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/TransferFsImage.java)

![《HDFS课件》第 7 页，左侧为 NameNode，右侧为生成检查点的 SecondaryNameNode](../../../assets/BD05-检查点.png)

按图中的编号看一次没有配置高可用（HA）时的检查点过程。为了看清合并期间的写入去了哪里，假设旧镜像只有文件 `a`，旧日志依次记录了“创建 `b`、删除 `a`”。

1. **切换日志。** NameNode 结束旧日志段，新变更写入新段，图中的 `edits.new` 是旧版示意用名。假如此时把 `b` 改名为 `c`，改名操作会进入新段。
2. **取回旧文件。** SecondaryNameNode 取回旧镜像和已经结束的日志段。
3. **重放与合并。** 载入旧镜像后先得到 `a`，创建 `b` 后有 `a` 和 `b`，删除 `a` 后只剩 `b`。生成的新镜像记录的是 `b`。
4. **传回检查点。** SecondaryNameNode 把合并好的镜像送回 NameNode。
5. **使用新镜像，保留后续日志。** 此时若重启，只需从新镜像中的 `b` 出发，重放新段中的改名操作，得到 `c`。若误把新日志一起丢掉，恢复结果就会落后一次修改。

**启动安全模式。** NameNode 启动时加载镜像、重放日志，在启动安全模式下等待足够的块报告，限制修改和常规副本调度。检查点缩短日志重放时间，块报告帮助确认副本是否可用。二者解决不同问题。


### 副本放置与故障处理

作为一个分布式文件系统，为了保证系统的容错性和可用性，HDFS采用了多副本方式对数据进行冗余存储，通常一个数据块的多个副本会被分布到不同的数据节点上，这种多副本方式具有以下几个优点：

1. 加快数据传输速度
2. 容易检查数据错误
3. 保证数据可靠性

**数据存放**

1. **第一步**　如果是在集群内发起写操作请求，则把第1个副本放置在发起写操作请求的数据节点上，实现就近写入数据。如果是在集群外发起写操作请求，则从集群内部挑选一台**磁盘空间较为充足、CPU不太忙**的数据节点，作为第1个副本的存放地。
2. **第二步**　第2个副本会被放置在与第1个副本**不同**的机架的数据节点上。
3. **第三步**　第3个副本会被放置在与第2个副本**相同**的机架的其他节点上。
4. **第四步**　如果还有更多的副本，则继续从集群中随机选择数据节点进行存放，限制每个节点不超过一个副本，同时保持每个机架的副本数量低于上限（(副本数量－1)/机架数量+ 2）。

**数据读取**

1. HDFS提供了一个API可以确定一个数据节点所属的机架ID，客户端也可以调用API获取自己所属的机架ID
2. 当客户端读取数据时，从名称节点获得数据块不同副本的存放位置列表，列表中包含了副本所在的数据节点，可以调用API来确定客户端和这些数据节点所属的机架ID。
3. 当发现某个数据块副本对应的机架ID和客户端对应的机架ID相同时，就优先选择该副本读取数据，如果没有发现，就随机选择一个副本读取数据。


**先读懂两副本示意图。** 每个数字代表一个逻辑块，重复出现表示同一块有多个副本。图上方列出文件的块顺序，实际副本在下方的 A、B、C。

![《HDFS课件》第 10 页，两个文件共用三个数据节点，每块各存两份](../../../assets/BD05-两副本分布.png)

- 文件 `foo` 按顺序包含块 1、2、4，文件 `bar` 包含块 3、5。下方一共画了 10 份块内容，对应 5 个逻辑块。
- **如果 A 离线，能否读完 `foo`？** 逐块检查。块 1 还在 C，块 2 还在 B，块 4 还在 C，所以按 C → B → C 依次读取就能读完整个文件。`bar` 的块 3 在 B、C，块 5 在 B，也可读。
- 若 A 和 C 同时离线，B 上只有 2、3、5。`bar` 仍然完整，`foo` 缺少 1 和 4。判断文件能否读全，必须检查**每一个逻辑块是否至少还有一份可读副本**。

**再看默认三副本。** 同一机架内的机器通常共用交换设备和部分供电设施。一次机架故障可能使整架机器都不可用。

1. **第一份就近放。** 写入者本身是符合条件的 DataNode 时优先本机。集群外的客户端没有本地 DataNode，从可用空间充足、负载较低的节点中选。
2. **第二份跨机架。** 选择与第一份不同的机架。这样任一机架整体离线时仍有可读副本。
3. **第三份与第二份同机架、不同节点。** 从第二个节点向第三个节点转发时只经过机架内部网络。三份共占三个节点、两个机架，副本间的转发只需跨一次机架。

若题设要求更多副本，同一块在同一 DataNode 最多放一份，还要遵守机架分布限制。设 $r$ 为目标副本数，$m$ 为机架数。在多机架、多副本情形下，每机架**上限**按整数除法计算为 $\lfloor(r-1)/m\rfloor+2$。[3.3.5 的默认放置策略](https://raw.githubusercontent.com/apache/hadoop/rel/release-3.3.5/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/blockmanagement/BlockPlacementPolicyDefault.java)还会在初算上限等于 $r$ 时将其减 1。例如 3 份副本、2 个机架时，初算 $\lfloor2/2\rfloor+2=3$，调整后每架至多 2 份。参见 [Apache HDFS 的副本放置与选择](https://hadoop.apache.org/docs/r3.3.5/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)。


### 怎样区分三类故障

|现象|系统掌握的信息|处理方式|
|---|---|---|
|长时间收不到某节点心跳|该节点可能失联，其块暂时不可用|避免选择该节点，从健康副本补复制|
|有节点能响应，读出的块校验失败|该副本内容可能损坏|改读另一副本，报告损坏信息并恢复冗余|
|NameNode 服务中断|客户端难以取得新的文件映射|恢复元数据服务，或由 HA 备用节点接管|

HDFS具有较高的容错性，可以兼容廉价的硬件，它把硬件出错看作一种常态，而不是异常，并设计了相应的机制检测数据错误和进行自动恢复，主要包括以下几种情形：名称节点出错、数据节点出错和数据出错。

**名称节点出错**

NameNode 依靠 `FsImage` 和 `EditLog` 恢复命名空间。如果本地元数据损坏，可以从可用的镜像和日志副本恢复。非 HA 部署可用 SecondaryNameNode 保留的检查点做人工恢复，能恢复到的时间取决于是否还保留了检查点之后的日志。

配置了 HA 的集群可由 Standby NameNode 接管。以 QJM 架构为例，Active 将编辑日志写入 JournalNode，Standby 持续读取共享日志以更新命名空间状态。[HDFS HA 指南](https://hadoop.apache.org/docs/r3.3.5/hadoop-project-dist/hadoop-hdfs/HDFSHighAvailabilityWithQJM.html)

**数据节点出错**

每个数据节点会定期向名称节点发送“心跳”信息，向名称节点报告自己的状态。

1. 当数据节点发生故障，或者网络发生断网时，名称节点就无法收到来自一些数据节点的心跳信息。
2. 超过心跳超时阈值后，NameNode 将该 DataNode 标记为失联，并在选择可用副本时排除它。
3. 这时，有可能出现一种情形，即由于一些数据节点的不可用，会导致一些数据块的副本数量小于冗余因子
4. 对于副本数不足的块，NameNode 在有健康源副本和合适目标节点时安排补复制。

HDFS 按机架感知策略选择补复制的目标，使新副本分布到符合条件的 DataNode 上。

**数据出错**

网络传输和磁盘错误等因素，都会造成数据错误。

1. 写入时，客户端分段计算校验值并将其随数据发送。Hadoop 3.3.5 默认每 512 字节计算一次 CRC32C。[HDFS 默认配置](https://github.com/apache/hadoop/blob/rel/release-3.3.5/hadoop-hdfs-project/hadoop-hdfs/src/main/resources/hdfs-default.xml)
2. DataNode 在本地保存块数据，并将校验信息保存在与块对应的 `.meta` 文件中。
3. 读取时，客户端对收到的数据重新计算校验值并与收到的校验值比较。校验失败时，客户端可以改读其他可用副本并报告坏副本，NameNode 可从健康副本安排补复制。

**误删文件能靠副本找回来吗？** 删除是一次有效的命名空间操作，副本也会受到影响。恢复误删的文件依赖回收站、快照或独立备份等已有措施。

**心跳正常，仍可能读到坏数据。** 写入时对数据计算校验值并随块保存校验信息。读出时重新计算并比较，发现不一致就换副本、报告损坏，再从健康副本补齐。校验负责发现错误，副本提供恢复所需的正确内容。若某块所有副本都不可用，仅靠校验值无法还原原文。


### 读文件的完整过程

```java
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.FileSystem;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.fs.FSDataInputStream;

// 方法体中的片段，uri 是待打开的文件路径。
Configuration conf = new Configuration();
FileSystem fs = FileSystem.get(conf);
FSDataInputStream in = fs.open(new Path(uri));
```

1. 客户端通过 `ClientProtocol.getBlockLocations()` 向 NameNode 请求文件开头一批块的位置。NameNode 返回各块的可用副本位置，通常按网络距离等因素排序。
2. `FSDataInputStream` 封装 HDFS 的底层输入流 `DFSInputStream`。
3. 调用 `read()` 时，底层输入流从当前块的候选节点中选择一个 DataNode，直接读取并校验数据。
4. 读完一个块后，底层输入流切换到下一个块，优先使用已缓存的位置，缺少有效位置时再向 NameNode 查询。[DFSInputStream 源码](https://github.com/apache/hadoop/blob/rel/release-3.3.5/hadoop-hdfs-project/hadoop-hdfs-client/src/main/java/org/apache/hadoop/hdfs/DFSInputStream.java)

**补充理解**　下例把图中的各次读操作对应到文件的三个逻辑块。

假设 `/logs/day1` 按顺序包含 B0、B1、B2 三个块。客户端运行在 DataNode A 上，A 和 B 同机架，C 和 D 在另一机架。B0、B2 的副本在 A、C、D，B1 的副本在 B、C、D。

![《数据库简介》第 1 页，HDFS 客户端取块位置与读取内容的路径](../../../assets/BD05-HDFS读取.png)

图中第 2、5 步用 `getBlockLocations` 查询位置，第 4、6 步从数据节点读取内容。图中接口名拼作 ClientProtocal，实际接口名为 `ClientProtocol`。

1. 客户端调用 `open`。HDFS 客户端向 NameNode 请求文件开头一批块的位置，名称节点检查路径和权限，返回各块的多个可选节点。位置通常按网络距离等因素安排。
2. 第一次调用 `read` 时，客户端为 B0 选择合适的副本，例如 A，直接从该 DataNode 接收数据并校验。NameNode 无须中转 128 MiB 的内容。
3. B0 结束后，B1 的候选节点是 B、C、D。可以优先从同机架的 B 读取。若 B 不可读就从其他副本继续。位置缓存用完或失效时，再查 NameNode。
4. 读完 B2 后到达文件结尾，关闭输入流。应用看到的是一个连续字节流，跨块切换由客户端库完成。

**就近读取怎样判断？** 对某一块，优先选本机可用副本，其次是与客户端同机架的副本，再从其他可用节点中选择。

### 写文件的完整过程

```java
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.FileSystem;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.fs.FSDataOutputStream;

// 方法体中的片段，uri 是要创建的文件路径。
Configuration conf = new Configuration();
FileSystem fs = FileSystem.get(conf);
FSDataOutputStream out = fs.create(new Path(uri));
```

1. RPC远程调用名称节点，在文件系统的命名空间中新建一个文件。名称节点会执行一些检查（文件是否存在，客户端权限）
2. FSDataOutputStream封装了DFSOutputStream
3. 数据被分成一个个分包。分包被放入DFSOutputStream对象的内部队列
4. DFSOutputStream向名称节点申请保存数据块的若干数据节点
5. 这些数据节点形成一个数据流管道。队列中的分包最后被打包成数据包发往数据流管道中的第一个数据节点。第一个数据节点将数据包发送到第二个节点。依此类推，形成“流水线复制”
6. 为了保证节点数据准确，接收到数据的数据节点要向发送者发送“确认包”。确认包沿着数据流管道逆流而上，经过各个节点最终到达客户端。客户端收到应答时，它将对应的分包从内部队列移除
7. 客户端关闭输出流时，通过 `ClientProtocol.complete()` 请求 NameNode 完成文件。

**补充理解**　这里的 create、输出流、复制管道与确认包对应写入。图中把 `ClientProtocol` 拼作 ClientProtocal。

![《HDFS课件》第 13 页右上，文件创建、流水线写入、确认与关闭](../../../assets/BD05-HDFS写入.png)

图中的 `create`、`FSDataOutputStream` 和逆向确认包都表明这里讲的是**写入**。把图中三个数据节点依次记为 A、C、D，就能分清向名称节点发请求和向数据节点发内容的两条路径。

```text
创建文件、申请块     Client ───────────────→ NameNode
返回目标节点         Client ←─────────────── NameNode
传送数据包           Client ──→ A ──→ C ──→ D
逐级返回确认         Client ←── A ←── C ←── D
```

1. 客户端调用 `create`，NameNode 检查父目录、权限和是否存在冲突，登记正在写入的文件。
2. 应用调用 `write`，`FSDataOutputStream` 封装的 `DFSOutputStream` 组织分包并排队。写到一个新块时，客户端向 NameNode 申请目标 DataNode 列表，建立写入管线。客户端把第一个包发给 A，A 一边保存一边转发给 C，C 再转发给 D。第一个包传往 D 时，后续包已经可以发往 A。
3. 下游成功接收后，确认信息（ACK）沿 D → C → A → 客户端逐级返回。收到成功确认后，客户端从等待确认的队列移除对应包。若某节点失败，客户端按恢复策略重建管线，继续发送未确认的数据，缺少的副本由系统恢复。
4. 块写满后申请下一块。最后调用 `close`，等待剩余数据送完并满足完成条件，由客户端库调用 `ClientProtocol.complete` 通知 NameNode 完成文件。

**读和写的差别。** 读某块时选一份可用副本，写某块时通过管线建立多份副本。写入正常时各节点依次转发，客户端无须独立发送三遍。目标副本数、当前有效管线和故障后的实际副本数需要分开看。

### Shell 命令与 Java 读文件

HDFS有很多shell命令，其中，fs命令可以说是HDFS最常用的命令。利用该命令可以查看HDFS文件系统的目录结构、上传和下载数据、创建文件等。该命令的用法为：

`hadoop fs [genericOptions] [commandOptions]`

`hadoop fs` 和 `hdfs dfs` 都调用通用文件系统 Shell。它们可根据默认配置或路径中的 URI 访问相应的文件系统，例如用 `file:///` 访问本地文件系统。`hadoop dfs` 是已弃用的兼容入口，会转调 `hdfs dfs`。[文件系统 Shell 指南](https://hadoop.apache.org/docs/r3.3.5/hadoop-project-dist/hadoop-common/FileSystemShell.html) · [Hadoop 启动脚本](https://github.com/apache/hadoop/blob/rel/release-3.3.5/hadoop-common-project/hadoop-common/src/main/bin/hadoop)

| 命令                                                               | 说明                                                                                         |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `hadoop fs -ls <path>`                                           | 显示`<path>`指定的文件的详细信息。                                                                      |
| `hadoop fs -ls -R <path>`                                        | ls命令的递归版本。                                                                                 |
| `hadoop fs -cat <path>`                                          | 将`<path>`指定的文件的内容输出到标准输出（stdout）。                                                          |
| `hadoop fs -mkdir [-p] <paths>`                                  | 创建`<paths>`指定的一个或多个文件夹，-p选项用于递归创建子文件夹。                                                     |
| `hadoop fs -copyFromLocal <localsrc> <dst>`                      | 将本地源文件`<localsrc>`复制到路径`<dst>`指定的文件或文件夹中。                                                  |
| `hadoop fs -copyToLocal [-ignorecrc] [-crc] <target> <localdst>` | 将目标文件`<target>`复制到本地文件或文件夹`<localdst>`中，可用-ignorecrc选项复制CRC校验失败的文件，使用-crc选项复制文件以及CRC信息。    |
| `hadoop fs -cp <src> <dst>`                                      | 将文件从源路径`<src>`复制到目标路径`<dst>`。                                                              |
| `hadoop fs -get [-ignorecrc] [-crc] <src> <localdst>`            | 复制`<src>`指定的文件到本地文件系统`<localdst>`指定的文件或文件夹，可用-ignorecrc选项复制CRC校验失败的文件，使用-crc选项复制文件以及CRC信息。 |
| `hadoop fs -rm <path>`                                           | 删除文件。删除空目录可用 `-rmdir`，递归删除目录用 `-rm -r`。                                                                |
| `hadoop fs -rm -r <path>`                                        | 删除`<path>`指定的文件夹及其下的所有文件，-r选项表示递归删除子目录。                                                    |

**写入文件**

1. `FileSystem` 是 Hadoop 提供的通用文件系统抽象基类。
2. Hadoop为FileSystem这个抽象类提供了多种具体实现。
3. DistributedFileSystem就是FileSystem在HDFS文件系统中的具体实现。
4. FileSystem的open()方法返回的是一个输入流FSDataInputStream对象，在HDFS文件系统中，具体的输入流就是DFSInputStream；FileSystem中的create()方法返回的是一个输出流FSDataOutputStream对象，在HDFS文件系统中，具体的输出流就是DFSOutputStream。


`hadoop fs` 是通用文件系统命令，在操作 HDFS 时常用等价写法 `hdfs dfs`。`hadoop dfs` 是旧写法。以下假定已连接 HDFS，有目录写权限，本地 `day1.txt` 存在，上传目标目录尚无同名文件。

```bash
hdfs dfs -mkdir -p /course/logs
hdfs dfs -put day1.txt /course/logs/
hdfs dfs -ls /course/logs
hdfs dfs -cat /course/logs/day1.txt
hdfs dfs -get /course/logs/day1.txt day1-copy.txt
```

|要做的操作|命令或选项|如何看路径|
|---|---|---|
|建目录、列出内容|`-mkdir -p`、`-ls`、`-ls -R`|`-p` 连同缺少的上级目录一起创建，`-R` 递归列出子目录|
|上传|`-put` 或 `-copyFromLocal`|本地源文件 → HDFS 目标路径|
|下载|`-get` 或 `-copyToLocal`|HDFS 源文件 → 本地目标路径。`-crc` 一并复制校验信息，`-ignorecrc` 忽略校验错误，不能修复错误|
|查看内容和占用|`-cat`、`-du`|前者把内容输出到终端，后者查看长度和空间占用|
|复制和移动|`-cp`、`-mv`|本例中在 HDFS 内复制、移动或改名|
|删除|`-rm`、`-rm -r`|前者用于文件，后者会连同目标目录内的内容递归删除|


演示向 `test` 写入 `Hello world` 再读第一行。`FileSystem` 是抽象基类，HDFS 的具体实现是 `DistributedFileSystem`。`fs.defaultFS` 决定默认访问地址，课件的 `fs.hdfs.impl` 显式指定 HDFS 实现类。下例沿用配置中注册的实现，省略导包和外层方法。假设目录 `/user/hadoop` 已存在、可写且没有同名文件。

```java
Configuration conf = new Configuration();
conf.set("fs.defaultFS", "hdfs://localhost:9000");
Path file = new Path("/user/hadoop/test");
try (FileSystem fs = FileSystem.get(conf)) {
    try (FSDataOutputStream out = fs.create(file, false)) {
        out.write("Hello world".getBytes(StandardCharsets.UTF_8));
    }
    try (FSDataInputStream in = fs.open(file);
         BufferedReader reader = new BufferedReader(
             new InputStreamReader(in, StandardCharsets.UTF_8))) {
        String line = reader.readLine();
        if (line != null) System.out.println(line);
    }
}
```

`Configuration` 读配置，`FileSystem.get` 取得对应实现。`create(file, false)` 创建文件，若已存在则拒绝覆盖。第一个内层 `try` 结束时输出流自动关闭，完成写入。随后 `open` 返回字节输入流。HDFS 的 `FSDataInputStream` 封装底层读逻辑，`DFSInputStream` 处理定位和换块。`InputStreamReader` 把字节解码成字符，`BufferedReader` 提供按行读取。`readLine()` 读到文件末尾且没有更多字符时返回 `null`，代码块结束后自动关闭资源。

### 文件过滤与合并

现在要执行的任务是：

假设在目录“hdfs://localhost:9000/user/hadoop”下面有几个文件，分别是file1.txt、file2.txt、file3.txt、file4.abc和file5.abc。这里需要从该目录中过滤出所有后缀名不为“.abc”的文件。

对过滤之后的文件进行读取，并将这些文件的内容合并到文件“hdfs://localhost:9000/user/hadoop/merge.txt”

**编译运行程序**

在开始编译运行程序之前，请一定确保Hadoop已经启动运行。

然后，要确保HDFS的“/user/hadoop”目录下已经存在file1.txt、file2.txt、file3.txt、file4.abc和file5.abc，每个文件里面有内容。

这里，假设文件内容如下表所示。

|文件名称|文件内容|
|---|---|
|file1.txt|this is file1.txt|
|file2.txt|this is file2.txt|
|file3.txt|this is file3.txt|
|file4.abc|this is file4.abc|
|file5.abc|this is file5.abc|

1. **列目录并筛选。** `listStatus` 返回每个目录项的 `FileStatus`，可查看路径、长度和权限。`PathFilter.accept` 返回 `true` 才保留该路径。课件的 Java 正则 `".*\\.abc"` 匹配以字面量 `.abc` 结尾的名字，过滤时要把匹配结果取反。
2. **先得到输入清单，再创建一个输出流。** 输出也在输入目录中，要避免把已生成的 `merge.txt` 当成输入。目录项也要排除，只有普通文件才能直接打开读取。
3. **逐个读，连续写。** 每个输入流分别打开、读到末尾、关闭。输出流在整个循环中保持打开。如果每次读一个文件就重新创建输出文件，先前写入的内容可能丢失。

下面按题意改写课件的 `MergeFile` 核心逻辑，假设 `fs` 已连接 HDFS。为使结果可重复，明确按文件名排序。用 `endsWith` 表达后缀判断，与本题的正则筛选目的相同。

```java
Path dir = new Path("/user/hadoop");
Path target = new Path(dir, "merge.txt");
PathFilter keep = p -> !p.getName().endsWith(".abc")
                    && !p.getName().equals(target.getName());
FileStatus[] files = fs.listStatus(dir, keep);
java.util.Arrays.sort(files, java.util.Comparator.comparing(
    (FileStatus s) -> s.getPath().getName()));

byte[] buf = new byte[1024];
try (FSDataOutputStream out = fs.create(target, false)) {
    for (FileStatus s : files) {
        if (!s.isFile()) continue;
        try (FSDataInputStream in = fs.open(s.getPath())) {
            int n;
            while ((n = in.read(buf)) != -1) {
                out.write(buf, 0, n);
            }
        }
    }
}
```

**为什么写 `n` 个字节？** 假设一个文件有 1500 字节，第一次读出 1024 字节，第二次只剩 476 字节。第二次若仍把整个数组写出去，就会把上次残留的 $1024-476=548$ 字节也写入（`read(buf)` 只把新读到的 476 字节放进 `buf` 的前 476 个位置，不会清空数组后面的部分）。`read` 返回的 `n` 才是这次有效的长度。

**结果核对。** 若目录中只有题设五个文件，各文件末尾都有换行符，读取 `merge.txt` 应得到下面三行。按字节合并不会自动添加换行符。如果先做过上一节的 `test` 实验，`test` 也符合“后缀不是 `.abc`”，会多出内容。

```text
this is file1.txt
this is file2.txt
this is file3.txt
```


---

上一篇　[BD04 可视化与读图](https://hamster-zc.github.io/#/post/2026-12-19-BD04%20%E5%8F%AF%E8%A7%86%E5%8C%96%E4%B8%8E%E8%AF%BB%E5%9B%BE)
