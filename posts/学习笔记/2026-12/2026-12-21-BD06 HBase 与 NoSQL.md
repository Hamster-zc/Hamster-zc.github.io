---
title: BD06 HBase 与 NoSQL
date: 2026-12-21
category: 学习笔记
summary: 跟踪一次成绩更新，了解 HBase 如何定位分区、写入和恢复数据，再用库存和副本读写示例解释 CAP、BASE 与一致性。
tags: 大数据计算系统, HBase, NoSQL, HDFS, 分布式数据库, CAP, BASE, 一致性
---

# HBase 与 NoSQL

## 第 4 章　分布式数据库 HBase

### 从数据库到按键读写

**数据库**（DB）是按一定模型组织的数据集合。**数据库管理系统**（DBMS）是负责存取和管理这些数据的软件，提供增删改查、并发控制、权限管理、备份恢复等服务。数据库、DBMS、应用程序和用户共同构成数据库系统。

关系数据库把数据组织为二维表，每行是一条记录，每列是有名称和类型的字段。建表时定义字段和约束，这组规定叫表的模式（Schema）。**主键**唯一标识本表的一行，不能重复或为空。**外键**引用本表或另一张表中符合要求的主键或唯一键，用于维护引用完整性。

#### 数据库的演变与组成

**01 数据库发展历史**

|时期|主要发展|
|---|---|
|1950 年代前期|数据主要由应用程序自行管理。|
|1950 年代末至 1960 年代|文件系统逐渐普及，不同应用之间仍容易出现数据冗余和不一致。|
|1960 年代后期|层次型和网状数据库兴起。IBM 于 1968 年发布 [IMS](https://www.ibm.com/history/information-management-system)。|
|1970 年代|关系模型提出，关系数据库开始商业化。[Oracle V2](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/introduction-to-oracle-database.html) 于 1979 年推出。|
|1980 年代|关系数据库逐渐普及，SQL 走向标准化。|
|2000 年代以后|互联网应用推动分布式存储和 NoSQL 数据库发展。|

**规律**　每次发展都是因为“旧方案满足不了需求”——数据量更大、并发更高、需求更灵活，倒逼新技术出现。

今天学的HBase，就是2000年代互联网海量数据背景下诞生的。

**02. 数据库系统的组成**

|组成|说明|
|---|---|
|数据库（DB）|数据本身，按模型组织存储|
|DBMS|管理软件，如MySQL|
|应用程序|业务系统，如外卖APP|
|用户|开发、DBA、业务用户|

**核心能力**　持久存储 · CRUD增删改查 · 并发访问 · 权限控制 · 备份恢复 · 事务保障

**数据库系统 = 数据库 + DBMS + 应用程序 + 用户**

**03. 关系型数据库**

数据存放在二维表格中，每一行是一条记录，每一列是一个字段。

预先定义表结构（Schema），表和表之间通过主键、外键关联，使用SQL 操作。

|id|姓名|邮箱|年龄|籍贯|
|---|---|---|---|---|
|1|张三|zhangsan@example.com|25|北京|
|2|李四|lisi@example.com|30|上海|

**代表**　MySQL、Oracle、PostgreSQL、SQL Server、SQLite

**核心特点**　结构清晰、支持SQL、支持ACID强事务、适合交易类业务

**关系型数据库的核心要素：行、列、主键**

- **行（Row / Record）**　一行 = 一条记录。比如一个用户、一笔订单、一门课程。
- **列（Column / Field）**　一列 = 一个字段。比如姓名、邮箱、年龄，每列有固定数据类型。
- **主键（Primary Key）**　唯一标识一行记录。比如用户ID，不能重复、不能为空。

|user_id（主键）|user_name|email|age|
|---|---|---|---|
|1001|张三|zhangsan@example.com|25|
|1002|李四|lisi@example.com|30|

**表与表怎么关联？主键与外键**

关系型数据库的核心能力：多张表通过“关联”组合成完整的业务数据。

**用户表（user）**

|user_id（PK）|user_name|city|
|---|---|---|
|1001|张三|北京|
|1002|李四|上海|

**订单表（order）**

|order_id(PK）|user_id（FK）|amount|
|---|---|---|
|50001|1001|¥299|
|50002|1002|¥59|

本例中，用户表的主键 `user_id` 唯一标识用户，订单表的外键 `user_id` 引用该主键。

通过JOIN 查询，就能把“张三的订单”和“张三这个人”拼在一起。

**NoSQL 的兴起**

NoSQL（Not Only SQL）：非关系型数据库。

不同系统在数据模型、水平扩展和并发访问方面各有侧重，一致性保证也各不相同。例如，HBase 默认对单行读写提供强一致性。

**NoSQL 四大分类**

|类别|代表|应用|
|---|---|---|
|键值数据库|Redis|缓存、Session|
|文档数据库|MongoDB|灵活结构数据|
|宽列数据库|HBase|海量时序流水|
|图数据库|Neo4j|关系网络、图谱|

#### 根据请求选择存储方式

现在考虑两种访问请求。

- **统计全年各地区订单总额。** 大量读取后按地区汇总，适合把明细文件存入 HDFS，由 MapReduce 或 Spark 批量计算。
- **查询订单 50001 的最新状态，或修改该订单的一个字段。** 每次只访问很小一部分数据，需要按键定位、快速返回。HDFS 可以定位文件中的字节位置，但缺少按订单号查行、频繁原地改字段的接口。每次查询都启动批处理作业，又会增加调度和启动延迟。

**HBase** 是一种面向大规模稀疏表的分布式列族数据库。它在 HDFS 提供的文件存储之上，增加按行键定位、细粒度读写和版本管理，支持集群增添机器来分担存储与请求。批处理框架也可读取 HBase 中的数据。

#### Bigtable 与 HBase 的特点和应用

**4.1.1 Bigtable**

Bigtable是一个分布式存储系统，Bigtable起初用于解决典型的互联网搜索问题。

**建立互联网索引**

- 爬虫持续不断地抓取新页面，这些页面每页一行地存储到Bigtable里；
- MapReduce计算作业运行在整张表上，生成索引，为网络搜索应用做准备。

**搜索互联网**

- 用户发起网络搜索请求；
- 网络搜索应用查询建立好的索引，从Bigtable得到网页；
- 搜索结果提交给用户。

**网页在Bigtable中的存储样例**

|行键|列|值|时间戳|
|---|---|---|---|
|com.cnn.www|contents:|`"<html>..."`|t₃、t₅、t₆|
|com.cnn.www|anchor:cnnsi.com|CNN|t₉|
|com.cnn.www|anchor:my.look.ca|CNN.com|t₈|

**Bigtable的底层技术与特点**

利用谷歌提出的MapReduce分布式并行计算模型来处理海量数据；使用谷歌分布式文件系统GFS作为底层数据存储；采用Chubby提供协同服务管理；可以扩展到PB级别的数据和上千台机器，具备以下特点：

1. 广泛应用性
2. 可扩展性
3. 高性能
4. 高可用性

谷歌的许多项目都存储在Bigtable中，包括搜索、地图、财经、打印、社交网站Orkut、视频共享网站YouTube和博客网站Blogger等。

**4.1.2 HBase简介**

HBase是一个分布式数据库:

1. 高可靠
2. 高性能
3. 面向列
4. 可伸缩

HBase 是受 Google Bigtable 启发的开源宽列数据库，适合存储大规模稀疏数据。

HBase的目标是处理非常庞大的表，可以通过水平扩展的方式，利用廉价计算机集群处理由超过10亿行数据和数百万列元素组成的数据表。

Hadoop生态系统中HBase与其他部分的关系
![HBase 与 Hadoop 生态系统中其他组件的关系](../../../assets/BD06-Hadoop生态系统中HBase与其他部分的关系.png)

**HBase和Bigtable的底层技术对应关系**

|技术|Bigtable|HBase|
|---|---|---|
|文件存储系统|GFS|HDFS|
|海量数据处理|MapReduce|Hadoop MapReduce|
|协同服务管理|Chubby|ZooKeeper|

#### 引入 HBase 的四项原因与六项比较

**4.1.2 HBase简介**

**关系数据库已经流行很多年，并且Hadoop已经有了HDFS和MapReduce，为什么需要HBase?**

1. **处理延迟**　MapReduce 适合离线批处理，作业启动和调度的开销使它难以满足低延迟的交互式查询。
2. **访问粒度**　HDFS 支持按字节位置读取文件，缺少直接按行键查询和更新字段的接口。
3. **扩展成本**　传统单机关系数据库受单机资源限制。分库分表能分担负载，也会增加跨分片查询和事务协调的成本。
4. **结构变更**　增加字段的成本取决于数据库和操作类型。例如，[MySQL InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-operations.html) 在满足条件时支持即时加列。HBase 可在已有列族内按需增加列限定符，适合各行属性差异较大的数据。

因此，业界出现了一类面向半结构化数据存储和处理的高可扩展、低写入/查询延迟的系统，例如，键值数据库、文档数据库和列族数据库（如Bigtable和HBase等）。

HBase已经成功应用于互联网服务领域和传统行业的众多在线式数据分析处理系统中。

**4.1.3 HBase与传统关系数据库的对比分析**

HBase与传统的关系数据库的区别主要体现在以下几个方面：

- **数据类型**　关系数据库通常为列声明数据类型。HBase 将单元格的值视为字节数组，由应用程序决定编码和解码方式。
- **数据操作**　关系数据库通常支持 SQL 连接、聚合等操作。HBase 原生接口主要面向按键读写和范围扫描，跨表关联通常由应用或其他计算引擎完成。
- **存储模式**　关系模型不限定物理布局，常见实现有行式和列式。HBase 按行键范围分区，每个分区内按列族分别组织存储，同一列族的多个列可以共用文件。
- **数据索引**　关系数据库通常支持多个二级索引。HBase 原生访问主要依赖行键，行键设计不当可能导致写热点或大范围扫描。
- **数据维护**　关系数据库的常规查询返回当前事务可见的值，[采用 MVCC 的 PostgreSQL](https://www.postgresql.org/docs/current/routine-vacuuming.html) 会暂时保留旧行版本。HBase 可让应用按时间戳读取保留范围内的历史版本。
- **可伸缩性**　关系数据库可以纵向扩展，也可以通过分片等方式横向扩展。HBase 内置 Region 分裂与迁移机制，新增服务器后可以重新分配负载。

#### HBase 在大数据生态里的位置和三项优势

**1. HBase 在大数据生态里的位置**

HBase 不是孤立的，它运行在HDFS 之上，和整个Hadoop 生态打通：

|组件|作用|
|---|---|
|MapReduce / Spark|离线分析计算|
|HBase|分布式宽列存储|
|HDFS|底层分布式文件系统|
|ZooKeeper|协调服务|

**关键优势**

- 数据存在HDFS 上，天然支持海量数据和高可靠
- HBase 里的数据可以直接被Spark/MapReduce 离线分析
- 在线查询+ 离线分析共用同一份数据，不用搬数据

### 行键、列族、列限定符和时间戳

HBase 的一行由唯一的**行键**（RowKey）标识。列名写成 `列族:列限定符`，例如 `score:Math`。列族是组织一组相关列的单位，限定符标识族内具体的列。行键和列名确定一个逻辑单元格，**再指定时间戳，就确定该单元格的一个版本**。
![HBase 的行键、列族和单元格示例](../../../assets/BD06-HBase示例存储.png)

#### 数据模型的四条说明

**4.3.1 数据模型概述**

HBase是一个稀疏、多维度、排序的映射表，这张表的索引是行键、列族、列限定符和时间戳。

1. 值以字节数组（`byte[]`）存储，可表示文本、数值或其他二进制数据。
2. 行按行键的字节字典序排列，不同行可以拥有不同的列。
3. 建表时需要定义列族，之后增删列族属于表结构变更。同一 Region 内，每个列族分别存储。
4. 列限定符可在写入已有列族时直接指定，无需逐列修改表结构。

**版本保留。** 同一单元格使用不同时间戳写入时可形成多个版本。重复使用相同时间戳不能保留两个可独立读取的版本。从 HBase 0.96 起，列族默认最多保留 1 个版本。实际可读的版本还受 `VERSIONS`、`TTL` 和读取参数等限制。参见 [HBase 参考指南](https://hbase.apache.org/book.html)。

#### 六个概念和四维坐标

**4.3.2 数据模型相关概念**

1. **表**：HBase采用表来组织数据，表由行和列组成，列划分为若干个列族。
2. **行**：每个HBase表都由若干行组成，每个行由行键（row key）来标识。
3. **列族**：一个HBase表被分组成许多“列族”（Column Family）的集合，它是基本的访问控制单元。
4. **列限定符**：列族里的数据通过列限定符（或列）来定位。
5. **单元格**：在HBase表中，通过行、列族和列限定符确定一个“单元格”（cell），单元格中存储的数据没有数据类型，总被视为字节数组byte[]。
6. **时间戳**：标识单元格中某个值的版本。

**4.3.3 数据坐标**

行键、列族和列限定符确定一个逻辑单元格。再加上时间戳，就能定位该单元格的一个版本，可写成四维坐标 `[行键, 列族, 列限定符, 时间戳]`。

|键|值|
|---|---|
|[“201505003”, “Info”, “email”, 1174184619081]|“xie@qq.com”|
|[“201505003”, “Info”, “email”, 1174184620720]|“you@163.com”|

#### 概念视图和物理视图

**4.3.4 概念视图**

**HBase数据的概念视图**

|行键|时间戳|列族contents|列族anchor|
|---|---|---|---|
|"com.baidu.www"|t5||`anchor:xmu.edu.cn="BAIDU"`|
|"com.baidu.www"|t4||`anchor:pku.edu.cn="BAIDU.com"`|
|"com.baidu.www"|t3|`contents:html="<html>..."`||
|"com.baidu.www"|t2|`contents:html="<html>..."`||
|"com.baidu.www"|t1|`contents:html="<html>..."`||

**4.3.5 物理视图**

**列族contents**

|行键|时间戳|列族contents|
|---|---|---|
|"com.baidu.www"|t3|`contents:html="<html>..."`|
|"com.baidu.www"|t2|`contents:html="<html>..."`|
|"com.baidu.www"|t1|`contents:html="<html>..."`|

**列族anchor**

|行键|时间戳|列族anchor|
|---|---|---|
|"com.baidu.www"|t5|`anchor:xmu.edu.cn="BAIDU"`|
|"com.baidu.www"|t4|`anchor:pku.edu.cn="BAIDU.com"`|

要判断“只读取某几列能省多少工作”，先看请求涉及哪些列族。若所需字段和其他字段混在一个列族中，按族跳过文件的收益会受限制。

### 行键顺序与访问效率

HBase 按行键的**字节字典序**排列记录。按字符串编码时，`1`、`10`、`2` 依次排列，因为先比较首字符。若编号数字需要按大小排列，可以统一位数，例如 `01`、`02`、`10`。原生查询主要依赖行键。已知完整行键可用 `Get`，已知起止键可用 `Scan`。只知道普通列的值，若没有另建索引，可能需要扫描大量记录。

如果把全局递增的时间放在最前，新数据容易集中写入同一个键区间，形成**写热点**。给键加分散前缀并预先划分区间可把写入分担到多台机器。例如按学号的散列值取余分组，已知学号仍可先求前缀，但按时间查询所有学生时可能要分组扫描再合并。

### 表的分区与组件分工

**Region** 是一张表中一段连续的行键范围，包含该范围内各行的所有列族。若建表时没有预先指定分区边界，一张新表通常从一个 Region 开始。**RegionServer** 是负责读写这些分区的服务进程，一台可以管理许多 Region。每个普通主 Region 在同一时刻由一台 RegionServer 服务。

| 组件           | 具体工作                                  |
| ------------ | ------------------------------------- |
| 客户端库 Client  | 根据表名和行键查找目标服务器，缓存位置，直接发送读写请求          |
| HMaster      | 处理建表和表结构变更，分配或迁移 Region，协调负载均衡和故障恢复   |
| RegionServer | 管理分配给它的 Region，实际处理 Get、Put、Scan 等请求  |
| ZooKeeper | 协助选举活动 Master、感知服务器失联，在使用 ZooKeeper 注册发现时提供元数据表的位置入口 |
| HDFS         | 存储底层数据文件和预写日志，利用副本提高文件可靠性             |

分区后，**每个 Region 内的每个列族对应一个 Store**。一个 Store 含内存中的有序写缓冲 MemStore，以及零个或多个已持久化的 StoreFile。普通 StoreFile 底层采用 HFile 格式，存放在 HDFS 中。

![Region、RegionServer 与 HDFS 数据节点的关系](../../../assets/BD06-HBase架构.png)

图中一台 RegionServer 负责多个 Region。每个 Region 的持久化文件又分成若干 HDFS 块。负责某个 Region 的服务器和实际保存其块副本的机器可以不同。

#### 三个功能组件与分区原理

**4.4.1 HBase功能组件**

HBase的实现包括三个主要的功能组件：

1. 库函数：链接到每个客户端
2. 一个活动 Master，可配置备用 Master
3. 许多个Region服务器

- **主服务器Master**　主服务器Master负责管理和维护HBase表的分区信息，维护Region服务器列表，分配Region，负载均衡
- **Region服务器**　Region服务器负责存储和维护分配给自己的Region，处理来自客户端的读写请求
- **客户端**　客户端并不是直接从Master主服务器上读取数据，而是在获得Region的存储位置信息后，直接从Region服务器上读取数据
- **Master**　普通行读写无需经过 Master 转发。客户端启动时是否联系 Master，取决于所用的注册发现机制。

**4.4.2 表和Region**

未预分区的表通常从一个 Region 开始。也可以在建表时指定分界键，直接创建多个 Region。

分裂时，父 Region 的行键范围划分为两个子范围。子 Region 起初可以通过引用读取原有文件中各自对应的数据，后续压实再将数据写入独立文件。这样可以避免在分裂时复制全部数据，但分裂仍有协调开销，相关请求可能需要重试。

#### Region 的大小和分布

**4.4.2 表和Region**

Region 的大小和数量取决于数据规模、请求分布、内存和磁盘性能。[HBase 容量规划指南](https://hbase.apache.org/docs/operational-management/region-and-capacity/) 给出的经验范围为每个 Region 约 5～10 GB，每台 RegionServer 约 20～200 个 Region。实际部署应结合负载测试调整，这些数字并非固定的分裂阈值或数量上限。

同一个主 Region 在同一时刻由一台 RegionServer 提供服务，不同 Region 可以分布在不同的服务器上。

#### 系统架构与 Master 的四项工作

- **客户端**：客户端包含访问HBase的接口，同时在缓存中维护着已经访问过的Region位置信息，用来加快后续数据访问过程。
- **ZooKeeper 服务器**：协助集群选举活动 Master。配置备用 Master 后，活动 Master 失效时可重新选举，切换期间可能暂时没有可用的活动 Master。

ZooKeeper 提供配置管理、命名服务、分布式同步和组服务等功能。

**Master**

主服务器Master主要负责表和Region的管理工作：

- 管理表的创建、删除、结构变更和元数据查询；
- 实现不同Region服务器之间的负载均衡；
- 在Region分裂或合并后，负责重新调整Region的分布；
- 对发生故障失效的Region服务器上的Region进行迁移；

**Region服务器**

Region服务器是HBase中最核心的模块，负责维护分配给自己的Region，并响应用户的读写请求。

> **补充**　Master 管理表结构和分区，普通行数据的读写由 RegionServer 响应。

### 客户端定位 Region

**元数据表**记录业务表的行键区间及其所在的 RegionServer。客户端先查位置缓存，命中即可直连。下表比较使用 ZooKeeper 发现元数据入口时的两种历史架构。

| 版本               | 冷启动时的定位过程                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------- |
| 旧的三层结构           | ZooKeeper 给出 `-ROOT-` 的位置 → `-ROOT-` 定位 `.META.` 的分区 → `.META.` 定位业务 Region → 访问业务 RegionServer |
| 课件中从 0.96 起的两层结构 | ZooKeeper 给出 `hbase:meta` 所在服务器 → 查询 `hbase:meta` 得到业务 Region 的范围和服务器 → 直连目标 RegionServer       |

旧设计允许元数据表有很多分区，所以增设根表来记录它们的位置。课件指出实际使用时元数据表规模较小，去掉根表可以少一次定位，也减轻实现复杂度。客户端会缓存整段键范围的位置。若 Region 分裂或迁移后旧地址失效，就更新缓存并重试。**HMaster 不转发每一次数据查询。**

**版本差异。** HBase 2.x 客户端默认使用 ZooKeeper 发现元数据入口。2.5 引入 `RpcConnectionRegistry`，从 3.0 起默认通过 RPC 获取注册信息，启动时可以联系 Master。详见 [HBase 客户端架构](https://hbase.apache.org/docs/architecture/client/)。

**课件计算题。** 旧结构中，根表只有一个 Region。假设每个 Region 为 128 MB，每条映射记录约 1 KB，按课件用 $1\ \mathrm{MB}=1024\ \mathrm{KB}$ 换算。根表能容纳 $128\times1024/1=131072=2^{17}$ 条记录，即定位 $2^{17}$ 个元数据 Region。每个元数据 Region 同理能定位 $2^{17}$ 个业务 Region，因此理论可定位 $2^{17}\times2^{17}=2^{34}$ 个业务 Region。这个结果是两级映射容量相乘，单位是 Region 个数。

#### 定位表与三层结构

**4.4.3 Region的定位**

**数据定位**

- 旧设计中的元数据表 `.META.` 保存业务 Region 与 RegionServer 的映射，设计上允许将这张表划分为多个 Region。
- 根数据表，又名-ROOT-表，记录所有元数据的具体位置。
- -ROOT-表只有唯一一个Region，名字是在程序中被写死的。
- ZooKeeper 中的 znode 记录了 `-ROOT-` 表的位置。

**HBase的三层结构中各层次的名称和作用**

|层次|名称|作用|
|---|---|---|
|第一层|ZooKeeper 中的 znode|记录了 `-ROOT-` 表的位置信息|
|第二层|-ROOT-表|记录了.META.表的Region位置信息。-ROOT-表只能有一个Region。通过-ROOT-表，就可以访问.META.表中的数据|
|第三层|.META.表|记录了用户数据表的Region位置信息，.META.表可以有多个Region，保存了HBase中所有用户数据表的Region位置信息|

**4.4.3 Region的定位**

**客户端访问数据时的“三级寻址”**

在旧的三级寻址过程中，客户端从 ZooKeeper 获取根表位置，再逐级查询相应的 RegionServer。客户端会缓存查询结果，并在位置失效时重新定位。

**从 HBase 0.96 起的两层定位**

旧设计中，`.META.` 在实际部署中通常只占一个 Region，额外维护根表增加了定位和实现成本。HBase 0.96 移除了 `-ROOT-`，元数据表改名为 `hbase:meta`。以使用 ZooKeeper 发现元数据入口的客户端为例，定位过程如下。

1. 客户端先通过ZooKeeper查询到哪台Region服务器上有hbase:meta表；
2. 客户端连接含有hbase:meta表的Region服务器。hbase:meta表存储了所有Region的行键范围信息，通过这个表就可以查询出要存取的行键属于哪个Region的范围里面，以及这个Region又是属于哪个Region服务器。
3. 获取这些信息后，客户端就可以直连其中一台拥有要存取的行键的Region服务器，并直接对其操作。
4. 客户端会把定位信息缓存起来，下次操作就不需要进行以上加载hbase:meta表的步骤了。

### 一次更新从写入到恢复

接着看 1001 的数学成绩由 80 改为 92。假设 80 已经存入 HFile，使用普通同步预写日志的持久化设置。

1. **定位。** 客户端根据 1001 找到目标 RegionServer，把行键、列名和新值放入 `Put` 请求。
2. **写入。** 服务器把变更追加到预写日志 WAL（Write-Ahead Log，课件称 HLog），并更新 `score` 的 MemStore。满足日志同步要求且更新成功后才确认。WAL 便于顺序追加和故障重放，MemStore 以有序方式暂存更新，便于查询并批量生成文件。
3. **读取。** 此时 HFile 里仍只有 80，但读最新成绩应得到 92。RegionServer 要综合 MemStore 和相关 StoreFile 中的候选值，结合时间戳、删除标记、版本数等规则决定可见结果。BlockCache 缓存读过的文件块，文件索引和布隆过滤器可以减少无关文件或块的读取。
4. **刷写（Flush）。** 内存达到阈值等条件时，把一批有序更新写成新的 StoreFile。旧文件中的 80 可以继续存在，读者按版本规则取值。已安全刷写且不再用于恢复的旧日志段可以回收。

**若在第 2 步确认后、第 4 步刷写前宕机**，该服务器内存中的 92 会丢失，但已同步的日志仍在 HDFS 上。按课件的恢复过程，ZooKeeper 感知失联，HMaster 协调故障处理。原服务器上多个 Region 的更新曾共用日志，系统需按 Region 拆分日志并重新分配 Region。接管服务器读取原有文件，重放未刷写的更新，重新得到 92。共享日志使正常写入更集中，故障时则增加了拆分工作。

#### 预写日志、刷写与恢复

在普通同步 WAL 配置下，RegionServer 先将变更追加到 WAL，再更新 MemStore，满足日志同步和写入要求后才向客户端确认。读取时会综合 MemStore、其快照和相关 StoreFile 中的候选记录。即使内存中已有最新值，读取多个版本时仍可能需要查询旧文件。参见 [StoreScanner](https://hbase.apache.org/2.5/devapidocs/org/apache/hadoop/hbase/regionserver/StoreScanner.html)。

刷写时，系统将待刷写的数据写入新的 StoreFile，完成后释放对应的内存快照。系统会记录刷写进度，以便恢复时判断哪些日志记录仍需重放。

多个 Region 通常共享 WAL。WAL 会滚动生成多个文件，启用 MultiWAL 后，一台 RegionServer 还可使用多个 WAL 实例。只有在相关更新已安全持久化、日志不再用于恢复且满足其他保留条件时，旧日志文件才可清理。参见 [RegionServer 架构](https://hbase.apache.org/docs/architecture/regionserver/)。

**Region服务器发生故障后的恢复过程**

1. ZooKeeper 通过会话等机制感知 RegionServer 失联，Master 协调故障处理。
2. 系统按 Region 拆分故障服务器遗留的共享 WAL，将需要恢复的记录写入相应 Region 的恢复目录。
3. Master 将受影响的 Region 重新分配给可用的 RegionServer。
4. 接管服务器打开 Region 时，结合已有文件和刷写进度，重放尚未持久化的更新。

共享 WAL 可减少每个 Region 独立维护日志的开销，故障恢复时则需要按 Region 拆分记录。

### 刷写、压实和分裂

|操作|处理对象|触发原因与结果|
|---|---|---|
|Flush 刷写|一个 Store 的内存数据|把积累的一批更新写成新文件，释放相应写缓冲|
|Compaction 压实，课件称合并|同一 Store 内的多个文件|读取旧文件、归并有序记录、写出较少的新文件，减少后续查询要检查的文件数|
|Split 分裂|一个 Region 的行键范围|当分区达到分裂策略的条件时，选择分界键，形成两个可独立调度的子 Region|

小压实通常选部分文件合并。大压实可覆盖同一 Store 的全部文件，并按规则清理过期版本及可安全移除的删除标记。压实期间要占用读写带宽，可能增加当时的请求延迟。

### 访问接口与编程实践

#### 课件整理 · 六种访问接口的特点和使用场合

**4.2 HBase访问接口**

| 类型              | 特点                                  | 场合                                |
| --------------- | ----------------------------------- | --------------------------------- |
| Native Java API | 最常规和高效的访问方式                         | 适合Hadoop MapReduce作业并行批处理HBase表数据 |
| HBase Shell     | HBase的命令行工具，最简单的接口                  | 适合HBase管理使用                       |
| Thrift Gateway  | 利用Thrift序列化技术，支持C++、PHP、Python等多种语言 | 适合其他异构系统在线访问HBase表数据              |
| REST Gateway    | 解除了语言限制                             | 支持REST风格的Http API访问HBase          |
| Pig             | 使用Pig Latin流式编程语言来处理HBase中的数据       | 适合做数据统计                           |
| Hive            | 简单                                  | 当需要以类似SQL语言方式来访问HBase的时候          |

#### Shell 与 Java 操作示例

**Shell 示例。** 以下把前面的两次数学成绩写入同一个单元格。先定义列族 `score` 最多保留 3 个版本，后面的 `Math` 在写入时指定。

```ruby
create 'student', 'info', {NAME => 'score', VERSIONS => 3}
list
put 'student', '1001', 'score:Math', '80', 100
put 'student', '1001', 'score:Math', '92', 200
get 'student', '1001', {COLUMN => 'score:Math', VERSIONS => 2}
scan 'student', {STARTROW => '1000', STOPROW => '2000'}
```

`get` 查一行，可指定列和版本数。`scan` 按行键范围扫描，例中包含起点 1000，不包含终点 2000。若省略 `put` 的时间戳，系统会自动生成。课件第 14 页写了 `f1:c1` 后去读 `f1:c3`，读不到值，因为同一列族下的两个限定符代表不同列。管理表时，`disable` 停用表，`enable` 恢复使用，`drop` 删除已停用的表。

**Java 示例。** 下面演示如何写入和读取 `zhangsan` 的英语成绩 69。这个例子独立于前面的 Shell 示例，使用姓名作行键并假设不重名。运行前需用 `ConnectionFactory.createConnection` 建立连接，并确保 `student` 表及 `score` 列族已存在。可用 `Admin` 管理表结构，用 `Table` 操作行数据。

```java
try (Table table = connection.getTable(TableName.valueOf("student"))) {
    byte[] row = Bytes.toBytes("zhangsan");
    byte[] family = Bytes.toBytes("score");
    byte[] col = Bytes.toBytes("English");
    Put put = new Put(row);
    put.addColumn(family, col, Bytes.toBytes("69"));
    table.put(put);
    Get get = new Get(row);
    get.addColumn(family, col);
    Result result = table.get(get);
    System.out.println(Bytes.toString(result.getValue(family, col)));
}
```

`Put` 指定行键及要写入的列和值，`Get` 指定行键及要读的列，`Result` 存放查询结果。这里按字符串编码写入，按同一方式解码得到 `69`。范围扫描和删除分别使用 `Scan`、`Delete`。表、管理对象和连接使用结束后应释放。

#### 课件整理 · 四个 Shell 示例

**4.6.1 HBase常用Shell命令**

**HBase配置**

- create：创建表
- list：列出HBase中所有的表信息

**例子1**：创建一个表，该表名称为tempTable，包含3个列族f1，f2和f3

```text
hbase(main):002:0> create 'tempTable', 'f1', 'f2', 'f3'
0 row(s) in 1.3560 seconds

hbase(main):003:0> list
TABLE
tempTable
testTable
wordcount
3 row(s) in 0.0350 seconds
```

备注：后面的例子都在此基础上继续操作。

**4.6.1 HBase常用Shell命令**

**HBase配置**

- put：向表、行、列指定的单元格添加数据；一次只能为一个表的一行数据的一个列添加一个数据
- scan：浏览表的相关信息

**例子2**：继续向表tempTable中的第r1行、第“f1:c1”列，添加数据值为“hello,dblab”

```text
hbase(main):005:0> put 'tempTable', 'r1', 'f1:c1', 'hello, dblab'
0 row(s) in 0.0240 seconds

hbase(main):006:0> scan 'tempTable'
ROW                COLUMN+CELL
 r1                column=f1:c1, timestamp=1430036599391, value=hello, dblab
1 row(s) in 0.0160 seconds
```

在添加数据时，HBase会自动为添加的数据添加一个时间戳，当然，也可以在添加数据时人工指定时间戳的值

- get：按表名和行键读取数据，可指定列、时间戳、时间范围和返回的最大版本数。

**例子3**

1. 从tempTable中，获取第r1行、第“f1:c1”列的值
2. 从tempTable中，获取第r1行、第“f1:c3”列的值

备注：f1是列族，c1和c3都是列

```text
hbase(main):012:0> get 'tempTable', 'r1', {COLUMN=>'f1:c1'}
COLUMN             CELL
 f1:c1             timestamp=1430036599391, value=hello, dblab
1 row(s) in 0.0090 seconds

hbase(main):013:0> get 'tempTable', 'r1', {COLUMN=>'f1:c3'}
COLUMN             CELL
0 row(s) in 0.0030 seconds
```

从运行结果可以看出：tempTable中第r1行、第“f1:c3”列的值当前不存在

- enable/disable：使表有效或无效
- drop：删除表

**例子4**：使表tempTable无效、删除该表

```text
hbase(main):016:0> disable 'tempTable'
0 row(s) in 1.3720 seconds

hbase(main):017:0> drop 'tempTable'
0 row(s) in 1.1350 seconds

hbase(main):018:0> list
TABLE
testTable
wordcount
2 row(s) in 0.0370 seconds
```

#### 本章六项总结

1. HBase 是受 Google Bigtable 启发的开源分布式宽列数据库，适合通过水平扩展存储和访问大规模稀疏表。
2. HBase可以支持Native Java API、HBase Shell、Thrift Gateway、REST Gateway、Pig、Hive等多种访问接口，可以根据具体应用场合选择相应访问方式。
3. HBase 是稀疏、多维、持久化的有序映射。行键、列族、列限定符和时间戳共同定位一个版本，值以字节数组存储。
4. HBase采用分区存储，一个大的表会被分拆许多个Region，这些Region会被分发到不同的服务器上实现分布式存储。
5. HBase的系统架构包括客户端、ZooKeeper服务器、Master主服务器、Region服务器。客户端包含访问HBase的接口；ZooKeeper服务器负责提供稳定可靠的协同服务；Master主服务器主要负责表和Region的管理工作；Region服务器负责维护分配给自己的Region，并响应用户的读写请求
6. 本章最后详细介绍了HBase运行机制和编程实践的知识。

## 第 5 章　NoSQL 数据库

### 兴起原因与关系数据库的比较

**NoSQL** 常解释为 Not Only SQL，涵盖多种采用非关系数据模型的数据库。互联网系统的记录规模和并发读写量不断增大，商品、日志等数据的属性又常随来源变化。若访问请求主要是按键读写或按某类关系查找，采用匹配的模型，可以减少表连接、简化数据分配，并利用多台机器扩展。

|比较方面|典型关系数据库|以 HBase 为例的列族数据库|
|---|---|---|
|数据组织|预定义字段、类型、主外键与约束|先定义列族，各行可分别增加限定符，值按字节解释|
|存储与查询|常见行式存储，可建多个索引，支持 SQL 连接与聚合|按行键划分区间，区间内按列族组织文件，原生访问主要是按键取行或扫描|
|更新与事务|可将多行、多表操作放进一个事务，常规查询返回当前可见值|单行修改有原子性，可按时间戳保留多个版本，跨行事务需要额外机制|
|扩展方式|可以升级单机，也可分库分表，跨分片查询和事务需协调|通过 Region 分裂、迁移和增加服务器实现横向扩展|

**纵向扩展**提高单台机器的处理能力，**横向扩展**增加机器分担工作。**分片**把不同记录分给不同机器，主要扩大可容纳的数据量和并行度。**复制**把同一份数据保留在多个位置，主要提高容错能力。一个系统可以先分片，再为每个分片保留副本。副本间的更新能否及时传播，是后面讨论一致性的起点。

### 四类 NoSQL 数据库

NoSQL数据库虽然数量众多，但是，归结起来，典型的NoSQL数据库通常包括键值数据库、列族数据库、文档数据库和图数据库。
![键值、列族、文档和图数据库的数据组织方式](../../../assets/BD06-四种数据库图例.png)

|图中类型|图示示例|
|---|---|
|键值数据库|`Key_1` 至 `Key_8` 的值依次为 `Value_1`、`Value_2`、`Value_1`、`Value_3`、`Value_2`、`Value_1`、`Value_4`、`Value_3`|
|列族数据库|Dataset 中 Row Key-1 含 Column-Family-1 的列1、2与 Column-Family-2 的列3。Row Key-2 含 Column-Family-1 的列4、5、6。各列 Column Name-n 对应 Column Value-n|
|文档数据库|Dataset 中 `Document_id-1`、`Document_id-2`、`Document_id-3`、`Document_id-4` 分别指向 Document-1、Document-2、Document-3、Document-4|
|图数据库|Key-Value Node1 → Node3 标为 Key-Value1，Node3 → Node1 标为 Key-Value2。Node2 → Node1 标为 Key-Value1，Node2 → Node3 标为 Key-Value2|

**数据库分类**

- 关系型数据库：MySQL、Oracle、DB2、SQL Server
- 非关系型数据库：Redis、MongoDB、HBase。Memcached 是常见的分布式内存键值缓存系统。

**补充对照**　下表从数据结构、适合的请求和局限三个角度区分四类数据库。

|类型及代表|数据组织与典型请求|主要限制|
|---|---|---|
|键值数据库 Redis|按唯一键取得值，例如用会话编号获取会话状态|按值的内部属性做复杂查询需要额外设计|
|列族数据库 HBase|有序行键及稀疏列族，例如按设备号和日期范围取读数|需要事先考虑行键顺序与热点，跨表关联代价较大|
|文档数据库 MongoDB|按集合存储文档，可按内部字段查询，允许数组和嵌套对象|跨文档重复保存的数据需要维护一致性|
|图数据库 Neo4j|节点、关系及其属性，例如从一个人沿朋友关系查找二度联系人|以单键读写为主时未必需要图遍历能力|

### CAP 与网络分区

#### 怎样理解 C、A、P

设两个节点共同提供同一个库存值的读写服务。

1. **C（Consistency，一致性）** 指线性一致性。每次操作看起来都在调用和返回之间的某一时刻生效，且操作顺序符合真实时间的先后关系。若一次写入已成功返回，之后发起的读取就应看到这次写入或更新的结果。各物理副本可以暂时不同步，前提是对外读写仍满足上述语义。
2. **A（Availability，可用性）** 指非故障节点收到的每个请求最终都能得到符合操作语义的响应。因无法联系其他节点而拒绝请求不满足这项保证。经典定义没有规定固定的响应时间上限。
3. **P（Partition Tolerance，分区容忍性）** 指系统需要在节点之间的消息可能持续丢失、部分节点彼此无法通信的条件下运行。

**CAP 定理**指出，允许网络分区发生时，分布式读写服务无法在所有执行情形下同时保证线性一致性和可用性。在网络正常时，两者可以同时满足。参见 [Gilbert 与 Lynch 的原始论文](https://lass.cs.umass.edu/~shenoy/courses/spring19/readings/cap-lynch.pdf)和[后续回顾](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf)。

- **CA** 在排除网络分区的模型中讨论一致性和可用性，例如简化的单机数据库模型。
- **CP** 在发生分区时保留线性一致性，部分请求可能被拒绝或阻塞。采用多数派协议时，具备法定人数的一侧在满足协议条件后仍可继续服务。
- **AP** 在发生分区时保留可用性，允许读取旧值或产生需要后续解决的冲突。

#### 库存例子

商品库存起初为 10。节点 A 和 B 都能接收请求，此时两者之间发生网络分区。假设 A 仍有权处理写入，扣减一次库存并向用户确认成功。随后，另一位用户向 B 查询库存。B 仍保存旧值 10，无法向 A 核实最新结果。

- **CP 的处理方式**　B 等待通信恢复或拒绝这次查询，避免在已确认扣减后返回旧库存。具备写入权限的 A 仍可提供服务。
- **AP 的处理方式**　B 可直接返回本地的 10。如果两边都接受下单，还需要设计冲突处理或库存分配机制，否则可能超卖。

若系统要求 A 和 B 都确认后才能完成写入，那么在上述分区期间，第一笔扣减就无法成功返回。具体哪些请求受影响，取决于协议和部署方式。

**产品与配置**

|设计倾向|适用场景|
|---|---|
|CA|排除节点间网络分区的单机模型|
|CP|HBase 默认强一致性单行读写、采用多数派共识保障线性一致性的服务|
|AP|允许分区两侧独立处理读写、事后协调冲突的 Dynamo 风格配置|

判断时应明确部署拓扑、复制协议和读写配置。MySQL、MongoDB、Cassandra 等产品都支持不同配置。以 [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/) 为例，故障切换时可能丢失已确认的写入，不能笼统归为 CP。

### 事务的 ACID 与分布式服务的 BASE

|ACID|BASE|
|---|---|
|原子性(Atomicity)|基本可用(Basically Available)|
|一致性(Consistency)|软状态(Soft State)|
|隔离性(Isolation)|最终一致性(Eventual consistency)|
|持久性(Durability)| |

> **补充辨析**　表中按两栏分别列举各自的含义。BASE 的三项不与 ACID 的前三项逐项对应。

事务的隔离程度取决于隔离级别，持久性也有约定的故障范围。下面用转账说明 ACID，再从分布式服务的角度理解 BASE。

#### 用一次转账区分四项事务性质

事务是作为一个整体提交或撤销的一组操作。用账户甲向账户乙转 100 元说明 **ACID**。

|性质|含义|转账中的要求|
|---|---|---|
|原子性 Atomicity|事务中的修改全部完成或全部撤销|扣款和入账不能只完成其一|
|一致性 Consistency|正确事务应保持既定完整性约束|忽略手续费，两账户总额应守恒|
|隔离性 Isolation|限制并发事务之间的影响，具体强度取决于隔离级别|并发操作按所设规则访问转账中的余额|
|持久性 Durability|已提交的结果在约定故障范围内能恢复|数据库重启后仍保留已完成的转账|

ACID 的 C 关注事务前后的数据约束，CAP 的 C 关注分布式读写对外呈现的顺序。分布式系统还可按 **BASE** 思路设计服务。

- **基本可用（Basically Available）**。故障时允许部分功能降级，核心服务仍能使用。
- **软状态（Soft State）**。副本可以短暂处于不同步状态。即使无新请求，后台同步也可能改变某个节点上的值。
- **最终一致性（Eventual Consistency）**。停止产生新更新后，只要通信恢复、同步和冲突处理正常，各副本最终会收敛。

例如，DNS 记录更新后，不同递归解析器中的缓存可能在不同时间过期。若记录不再变化且解析服务正常，旧缓存逐步失效后，各解析器会陆续取得更新后的记录。

### 强一致、弱一致与最终一致

最终一致性描述停止更新后的收敛结果。收敛之前，系统还可以对观察顺序或同一会话内的读写提供额外保证。这些保证可以组合使用。参见 [Eventually Consistent – Revisited](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)。

| 额外保证  | 用发布和编辑消息说明                           |
| ----- | ------------------------------------ |
| 因果一致性 | 若回复依赖原消息，观察到回复时也应能看到它依赖的原消息          |
| 读己之所写 | 本人提交修改后再读取，能看到自己的修改或更新版本             |
| 单调读   | 一旦读过第 3 版，后续读取不会退回第 2 版，即使第 3 版由他人写入 |
| 会话一致性 | 在同一会话内保证读己之所写，换会话后该保证未必延续            |
| 单调写 | 系统保持同一会话提交写入的先后顺序，例如先发布消息，再编辑它 |

### 副本数与读写确认数的计算

在固定副本集合的简化模型中，用三个参数描述一次读写需要联系多少个副本。

- $N$ 为同一条记录的副本总数。
- $W$ 为写入成功返回前至少需要得到的副本确认数。
- $R$ 为一次读取至少需要取得的副本响应数。

**当 $W+R>N$ 时，任意读集合与已完成写集合必然相交。** 例如 $N=3,W=2,R=2$，写在 A、B 上完成，读取 B、C 时，B 就是共同副本。若改成 $R=1$，只读 C 就可能读到旧值。

**当 $W+R\le N$ 时，仅凭数量无法保证相交。** 读写仍可能碰巧选中同一副本。若协议规定所有操作都经过同一个主节点，读写路径还会受到额外限制。

集合相交本身不足以保证线性一致性。还要考虑确认时数据是否对读取可见、如何选择版本、如何处理并发写和未完成的写入，以及故障恢复时如何保持正确的读写顺序。可对照 [Cassandra 的副本机制](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)和[读修复机制](https://cassandra.apache.org/doc/stable/cassandra/managing/operating/read_repair.html)。

**同步主备。** 若 $N=W=2,R=1$，且两份数据都应用完成并对查询可见后才确认写入，随后读任意一份都能看到这次更新或更新的版本。此时任一副本不可达都会阻止写入获得全部确认。仅等待备库日志持久化时，备库查询仍可能读到旧值。例如 [PostgreSQL 的 `remote_apply`](https://www.postgresql.org/docs/current/runtime-config-wal.html) 会进一步等待同步备库重放事务。

**HBase 与 HDFS。** HBase 默认由主 Region 提供强一致性单行读写，通过 WAL 恢复尚未刷写的更新。HDFS 在文件块层面维护副本。DataNode 故障时，若配置和剩余副本数允许，[HDFS 可以在不足目标副本数时继续写入](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.0.0-beta1/RELEASENOTES.3.0.0-beta1.html)，之后再补齐副本。因此不能用 $W=N,R=1$ 概括 HBase 的一致性机制。

#### 用集合交集推导最少读写节点数

设某条记录有固定的 $N$ 个副本，一次写入等到 $W$ 个副本确认才成功，一次读取需取得 $R$ 个副本的响应。记写、读涉及的集合分别为 $S_w,S_r$。将两个集合的大小直接相加，重合部分会计算两次，所以

$$
\lvert S_w\cap S_r\rvert
=\lvert S_w\rvert+\lvert S_r\rvert-\lvert S_w\cup S_r\rvert
\ge W+R-N.
$$

交集大小不能为负，因此至少有 $\max(0,W+R-N)$ 个共同副本。要保证读写集合相交，就需要 **$W+R>N$**。由于数量为整数，给定 $W$ 后，最小 $R=N-W+1$。

| 配置 $(N,W,R)$ | 最少重合数 | 结果                                    |
| ------------ | ----: | ------------------------------------- |
| $(2,2,1)$ | 1 | 两份都已应用更新并确认后，读任意一份都能看到该次更新或更新的版本 |
| $(2,1,1)$    |     0 | 异步主备示例，主库确认后立即读备库可能仍是旧值               |
| $(3,2,2)$    |     1 | 若写 A、B，读 B、C，至少 B 带有该次更新或后续版本         |
| $(3,1,2)$    |     0 | 写 A、读 B 和 C 可以完全错开。等号 $W+R=N$ 不足以保证相交 |

### 从 NoSQL 到 NewSQL

当应用既需要按关系模型组织数据、用 SQL 做查询、用 ACID 事务维护多个对象之间的约束，又需要增加机器来支撑大量并发交易时，可以考虑 **NewSQL**。这类系统面向高并发联机事务处理，通过分片和分布式事务等机制兼顾横向扩展与事务保证。若一笔订单需要同时更新库存、订单和支付记录，设计时应先明确哪些操作必须一起成功，再比较单机事务、分布式事务或业务协调的成本。
