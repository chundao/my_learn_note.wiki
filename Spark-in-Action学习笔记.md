### spark 基础

控制台 http://ip:4040

SparkContext
resilient distributed dataset (RDD)

#### 第3章 RDD

spark针对RDD是延迟加载的

RDD提供2种操作：transformation和action

transformation：从一个RDD通过一些操作 得到另一个RDD，是lazy加载的
action：从RDD中得到的一些结果，是立刻执行的

RDD在经过action之后默认是需要重新计算的
RDD.persist() 可以保证RDD一直在内存里，需要保证数据能放在一台单机内存里
RDD.distinct() 可以将RDD中的数据去重，但是性能损耗大

创建RDD的方法
1.通过parallelize方法直接加载
val lines = sc.parallelize(List("pandas", "i like pandas"))
2.通过外部数据源加载
val lines = sc.textFile("/path/to/README.md")

常用的函数
基本RDDS
map 对每个元素进行一一映射
flatMap 转换为扁平的元素
filter 过滤

集合操作
distinct 去重
union 并集
intersection 交集
subtract 差集
cartesian 笛卡尔积

reduce 输入2个rdd元素，输出1个
fold 带初始值的reduce


#### 第4章 键值对

k/v Pair RDDS
聚合
数据分区

scala 从内存中的数据集 创建pair RDD时，直接使用 SparkContext.parallelize() 

RDD中的元素 是 单一元素
pair RRD中的元素 是 元祖
pair RRD 还是 RDD

每个 RDD 都有固定数目的分区，分区数决定了在 RDD 上执行操作 时的并行度。

##### 聚合操作
reduceByKey
foldByKey
combineByKey( createCombiner, mergeValue, mergeCombiners, partitioner)
如果这是一个新的元素，combineByKey() 会使用一个叫作 createCombiner() 的函数来创建 那个键对应的累加器的初始值
如果这是一个在处理当前分区之前已经遇到的键，它会使用 mergeValue() 方法将该键的累 加器对应的当前值与这个新的值进行合并。
由于每个分区都是独立处理的，因此对于同一个键可以有多个累加器。如果有两个或者更 多的分区都有对应同一个键的累加器，就需要使用用户提供的 mergeCombiners() 方法将各 个分区的结果进行合并。

##### 数据分组
groupByKey 使用 RDD 中的键来对数据进行 分组，输入[K,V]的RDD 输出 [K, Iterable[V]]的 RDD
##### 连接
join
leftOuterJoin
rightOuterJoin

##### 数据分区
val sc = new SparkContext(...)
     val userData = sc.sequenceFile[UserID, UserInfo]("hdfs://...")
                    .partitionBy(new HashPartitioner(100)) // 构造100个分区 .persist()
persist方法可以将分区信息保存下来 到内存或者磁盘


#### 第5章 数据读取与保存


文件格式
* 文本文件
读取本地文件
sc.textFile("file:///home/holden/repos/spark/README.md")

SparkContext. wholeTextFiles() 方法，该方法会返回一个 pair RDD，其中键是输入文件的文件名
保存为文本文件
result.saveAsTextFile(outputFile)

* JSON文件
一个JSON对象必须在同一行里

* CSV文件
* SequenceFile
* 对象文件

文件系统
本地文件系统，需要保证集群中的所有节点在指定位置都存在该文件
Amazon S3
HDFS

Spark SQL中的结构化数据
返回Row对象组成的RDD
Apache Hive可以作为数据源
JSON格式文件

数据库
    支持JDBC方式连接的关系型数据库（MySQL、Postgre）
    Cassandra
    HBase
    Elasticsearch
    
#### 第6章 进阶

spark传递函数中定义的变量，集群中每个任务都会得到一个副本，更新副本都是本地的，并不会广播到集群
为此，spark提供了2种共享变量

* 累加器
val blankLines = sc.accumulator(0) // 创建Accumulator[Int]并初始化为0
该变量可以放到rdd的参数函数里使用

累加器的用法
（1）通 过 在 驱 动 器 中 调 用 SparkContext.accumulator(initialValue) 方 法， 创 建 出 存 有 初 始值的累加器。返回值为 org.apache.spark.Accumulator[T] 对象，其中 T 是初始值 initialValue 的类型。
（2）Spark 闭包里的执行器代码可以使用累加器的 += 方法(在 Java 中是 add)增加累加器的值。
（3）驱动器程序可以调用累加器的 value 属性(在 Java 中使用 value() 或 setValue())来访
问累加器的值。
工作节点上的任务不能访问累加器的值，累加器的值只有在驱动器程序中可以访问

* 广播变量
(1) 通过对一个类型 T 的对象调用 SparkContext.broadcast 创建出一个 Broadcast[T] 对象。 任何可序列化的类型都可以这么实现。
(2) 通过 value 属性访问该对象的值(在 Java 中为 value() 方法)。
(3) 变量只会被发到各个节点一次，应作为只读值处理(修改这个值不会影响到别的节点)。

数值RDD的操作
先调用stats()方法得到一个统计值的对象，再使用count(),mean(),sum()等方法

#### 第7章 spark集群
spark运行时架构
驱动器(Driver)节点 负责中央协调，调度各个分布式工作节点
执行器(executor)节点
Spark 应用通过一个叫作集群管理器(Cluster Manager)的外部服务在集群中的机器上启动

* 驱动器节点
把用户程序转为任务
    隐式的创建一个由操作组成的DAG（有向无环图），驱动程序运行时，将这个逻辑图转为物理执行计划
为执行器节点调度任务
    Spark 驱动器程序会根据当前的执行器节点集合，尝试把所有任务基于数据所在位置分 配给合适的执行器进程。当任务执行时，执行器进程会把缓存数据存储起来，而驱动器 进程同样会跟踪这些缓存数据的位置，并且利用这些位置信息来调度以后的任务，以尽 量减少数据的网络传输。

* 执行器节点
第一，它们负责运行组成 Spark 应用的任务，并将结果返回给驱动器进程; 
第二，它们通过自身的块管理器(Block Manager)为用户程序中要求缓存的 RDD 提供内 存式存储。

#### 第8章 spark调优

RDD.toDebugString 方法可以将RDD层级关系（谱系图）打印出来

RDD有层级关系
子RDD是通过父RDD的转化 或者 行动方法得到的

Spark 调 度器从最终被调用行动操作的 RDD(在本例中是 counts)出发，向上回溯所有必须计算 的 RDD。调度器会访问 RDD 的父节点、父节点的父节点，以此类推，递归向上生成计算 所有必要的祖先 RDD 的物理计划

调度器执行RDD时，当调度器进行流水线执行(pipelining)，或把多个 RDD 合并到一个步骤中。
当 RDD 不需要混洗数据就可以从父节点计算出来时，调度器就会自动进行流水线执行。


一个物理步骤会启动很多任务，每个任务都是在不同的数据分区上做同样的事情。任务内 部的流程是一样的，如下所述。
(1) 从数据存储(如果该 RDD 是一个输入 RDD)或已有 RDD(如果该步骤是基于已经缓 存的数据)或数据混洗的输出中获取输入数据。
(2) 执行必要的操作来计算出这些操作所代表的 RDD。例如，对输入数据执行 filter() 和 map() 函数，或者进行分组或归约操作。
(3) 把输出写到一个数据混洗文件中，写入外部存储，或者是发回驱动器程序(如果最终 RDD 调用的是类似 count() 这样的行动操作)。

job存在的问题
数据倾斜
查看任务在其生命周期的各个阶段(读取、计算、 输出)分别花费了多少时间

* 并行度
输入 RDD 一般会根据其底层的存储系统选择并行度
从数据 混洗后的 RDD 派生下来的 RDD 则会采用与其父 RDD 相同的并行度。
重新分区操作通过 repartition() 实现，该操 作会把 RDD 随机打乱并分成设定的分区数目
如果你确定要减少 RDD 分区，可以使用 coalesce() 操作
* 序列化
网络传输 或者 写入磁盘时，需要进行序列化，默认使用Java原生序列化，支持第三方Kryo


内存管理
在默认情况下，
Spark 会使用 60%的空间来存储RDD，
20% 存储数据混洗操作产生的数据，
剩下的 20% 留给用户程序


#### 第9章 spark sql
功能：
Spark SQL 可以从各种结构化数据源(例如 JSON、Hive、Parquet 等)中读取数据
Spark SQL 不仅支持在 Spark 程序内使用 SQL 语句进行数据查询，也支持通过JDBC/ODBC连接第三方数据源
Spark SQL 支持 SQL 与常规的 Python/Java/Scala 代码高度整合

若要把 Spark SQL 连接到一个部署好的 Hive 上，你必须把 hive-site.xml 复制到 Spark 的配置文件目录中($SPARK_HOME/conf)即使没有部署好 Hive，Spark SQL 也可 以运行。
果你没有部署好 Hive，Spark SQL 会在当前的工作目录中创建出自己的Hive 元数据仓库，叫作 metastore_db，
create table时，这些表会被放在你默认的文件系统中的 /user/hive/warehouse 目录中(如果你的 classpath 中有配好的 hdfs-site.xml，默认的文件系统就是 HDFS，否则就是本地文件系统)

SchemaRDD 是存放 Row 对象的 RDD，每个 Row 对象代表一行记录
SchemaRDD 还包含记录的结构信 息(即数据字段)
SchemaRDD 已经被 DataFrame 所取代

SchemaRDD 的 registerTempTable() 方法将 该SchemaRDD 注册为临时表

表缓存 hiveCtx.cacheTable("tableName") 

###### 读取和存储数据
* Apache Hive
需要将hive-site.xml 文件复制到 Spark 的 ./conf/ 目录下
val hiveCtx = new HiveContext(sc)
val rows = hiveCtx.sql("SELECT key, value FROM mytable")
     
* Parquet
* JSON
 Spark SQL 可以通过 扫描文件推测出结构信息
 hiveCtx 中的 jsonFile() 方法读取
SchemaRDD 上调用 printSchema 方法 将结构化信息打印

##### JDBC/ODBC服务器
使用了 Thrift 通信协议
服务器可以通过 Spark 目录中的 sbin/start-thriftserver.sh 启动
默认在 localhost:10000 上 进 行 监 听

#### 第10章 spark streaming
Spark Streaming 使用离散化流(discretized stream)作 为抽象表示，叫作 DStream。
DStream 是随时间推移而收到的数据的序列
DStream 可以从各种输入源创建，比如 Flume、Kafka 或者 HDFS
创建出来的 DStream 支持两种操作，一种是转化操作(transformation)，会生成一个新的 DStream，另一种是输出操作(output operation)，可以把数据写入外部系统中

StreamingContext

##### 架构与抽象
Spark Streaming 使用“微批次”的架构，把流式计算当作一系列连续的小规模批处理来对 待

驱动器程序中的 StreamingContext 会周期性地运行 Spark 作业来处理这些数据，把数据与之前时间区间中的 RDD 进行整合。

检查点机制，可以把状态阶段 性地存储到可靠文件系统中(例如 HDFS 或者 S3)

##### 转化操作
* 无状态转化操作
在无状态转化操作中，每个批次的处理不依赖于之前批次的数据
事实上每个 DStream 在内 部是由许多 RDD(批次)组成，且无状态转化操作是分别应用到每个 RDD 上的
例如， reduceByKey() 会归约每个时间区间中的数据，但不会归约不同区间之间的数据
DStream 还提供了一个叫作 transform() 的高级操作符，可以让你直接操作其内部的 RDD

* 有状态转化操作
有状态转化操作需要使用之前批次的数据或者是中间结果来计算当前批次的数据
有状态转化操作包括基于滑动窗口的转化操作和追踪状态变化的转化操作

（1）基于窗口的转化操作
基于窗口的操作会在一个比 StreamingContext 的批次间隔更长的时间范围内，通过整合多 个批次的结果，计算出整个窗口的结果
所有基于窗口的操作都需要两个参数，分别为窗口时长以及滑动步长，两者都必须是 StreamContext 的批次间隔的整数倍。
对 DStream 可以用的最简单窗口操作是 window()，它返回一个新的 DStream 来表示所请 求的窗口操作的结果数据
窗口时长：每次比较几个历史批次间隔
滑动步长：下一次计算，向后滑动几个批次间隔


##### 输出操作
saveAsTextFiles 保存为文本文件
foreachRDD对每一个RDD进行操作
##### 输入源

核心数据源

* 文件流
    Spark Streaming 也就支 持从任意 Hadoop 兼容的文件系统目录中的文件创建数据流
    ssc.textFileStream 读取目录中的文本文件流
    读取 SequenceFile 流
* Akka actor流
    actorStream 它可以把 Akka actor(http://akka.io/)作为数据流的源


附加数据源

* Apache Kafka
* Apache Flume

##### 24/7不间断运行
* 检查点机制
控制发生失败时需要重算的状态数
    检查点机制则可以控制需要在转化图中回溯多远
提供驱动器程序容错
    如果流计算应用中的驱动器程序崩溃了，你可以重启驱动器程序 并让驱动器程序从检查点恢复，这样 Spark Streaming 就可以读取之前运行的程序处理 数据的进度，并从那里继续。

ssc.checkpoint("hdfs://...") 配置检查点

* 驱动器程序容错
使用 StreamingContext.getOrCreate() 函数构建

* 工作节点容错
所 有从外部数据源中收到的数据都在多个工作节点上备份
所有从可靠文件系统中读取的数据(比如通过 StreamingContext.hadoopFiles 读取的) 都是可靠的，因为底层的文件系统是有备份的
对于像 Kafka、推式 Flume、Twitter 这样的不可靠数据源，Spark 会把输入数据复制到其 他节点上，但是如果接收器任务崩溃，Spark 还是会丢失数据








accumulator 加速器 是一个变量
worker nodes只能来写数据，不能读数据
driver program 可以读取该变量
action里的加速器只能更新一次

Broadcast Variables
driver program向worker nodes传递大数据

Working on a Per-Partition Basis
减少初始化工作

Driver
一个driver和多个executors 叫做一个 Spark application
driver运行过程：
1.将用户程序转换为任务
创建成 有向无环图DAG 的 操作，并且将DAG转换为物理执行计划physical execution plan
每一个执行节点步骤都包含 许多最小粒度的任务task
2.调用executors 执行任务

Executors
1.执行任务并将结果返回给driver
2.缓存用户程序使用的RDD在内存中





