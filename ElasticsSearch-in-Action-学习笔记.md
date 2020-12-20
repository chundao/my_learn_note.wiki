
# ES
https://weread.qq.com/web/reader/01a32c5071d7c79a01a0831kc81322c012c81e728d9d180
https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html

代码
https://github.com/dakrone/elasticsearch-in-action/tree/master


## 基本功能

ES是基于文档的，文档的格式是JSON格式，是无schema的

水平扩展：增加分片的刷量
垂直扩展：提升单机的硬件性能（磁盘、内存等）

索引数据：请求达到一个节点后，为该文档分配一个id，并决定一个主分片，然后copy到对应的副本分片上
搜索数据：使用round-robin轮询机制扫描所有可用的分片（主或者副本），将请求转发出去，最后汇总结果

round-robin
https://blog.csdn.net/claram/article/details/90265243

请求基于REST的json格式进行交互
映射可以不提前准备好，而是在新建doc的时候，ES会自动创建index和type，并且根据提交doc的值猜测每个字段的类型

## 索引、更新、删除数据
- 映射
映射是一个类型里的字段类型的元数据
通过GET可以查看当前映射，通过PUT可以设置新的增量映射，但是无法修改一个字段的类型

- 核心数据类型
字符串：
可以设置index属性，not_analyzed(精确匹配),analyzed(单次根据空格转数组，并全部转小写),no（不支持索引），默认是analyzed
数值类型：支持byte、short、int、long、float、double
日期类型：
后台会将日期转换long进行存储，支持format格式配置
布尔类型：

数组：实际类型是index=analyzed的string
多字段：为同一个字段设置不同的类型

- 预定义字段
_all：所有字段的索引，使用 include_in_all可以控制一个字段是否进入_all索引中

## 搜索语法
- 搜索请求基本模块
query 包括查询和过滤
size 返回的数量
from 分页使用
sort 默认根据得分排序

_source属性限定了返回的字段范围

- 查询和过滤
filter因为不会对文档进行打分，所以比query的性能要高
match_all：全部使用过滤器
query_string查询：
term/terms查询、过滤：精确匹配，terms可以用于数组维度的匹配

- 组合查询、过滤
must：必须匹配，类似 AND 连接
should：类似 OR, 没有must的场景下，使用minimum_should_match可以控制should最小满足的数量
must_not：类似 NOT ... AND

range查询、过滤：使用gt、gte、lt、lte 对日期、数值类型限定范围
prefix查询、过滤：可以通过前缀进行字符串匹配
wilcard查询：支持使用通配符* ? 检索
exsits过滤器：查找有指定字段的文档
missing过滤器：查找缺失指定字段，或者指定字段为null的 文档


## 分析器
分析经过字符过滤、分词、分词过滤器 3个过程
可以全局、针对字段级别指定分析器

使用分析api 可以 传入一段文本，指定分析器 来查看分析之后的 分词结果

N元语法：当不知道何种语言，并且该语言不是使用空格作为分隔的时候，N元语法过滤器可以起到作用，是针对字符级别的处理
滑动窗口分词过滤器：针对词级别 shingle

提取词干：将单词缩减至基本型 或者 词根的形式
算法提取词干：内置的过滤器有 snowball porter_stem kstem
使用词典提取词干：hunspell

## 相关性搜索
ES可以对一次查询的文档进行相关性打分

Lucene默认使用 TF-IDF算法计算一篇文档的分数
TF：词频，是一个单词在该文档中出现的次数
IDF：逆文档频率，只一个单词出现在了多少文档里
可以参考 org.apache.lucene.search.similarities.TFIDFSimilarity的Javadoc描述

- boosting
可以在索引、查询期间 增加权重

索引时：设置mapping时，可以指定字段的boosting数值
查询时：使用match查询时（bool and or not），查询期间制定的boosting才有意义

- explain
使用解释的方式可以
（1）查看一次搜索结果里的 每篇文档的 分数计算明细
（2）分词为什么一篇文档没有被命中

- function_score
用户可以提供多个函数，将ES直接返回的分数进行重新计算

weight函数：将满足某条件的doc的得分乘以一个常数
field_value_factor：针对数值的字段，提供一种加权计算的方式
合并得分：score_mode指定多个加权计算之间的计算方式，boost_mode指定原始得分和加权得分之间的计算方式
脚本：通过groovy脚本的方式进行加权计算
随机：为文档指定随机分数
衰减函数：可以指定一个字段作为衰减因素，提供 线性、高斯、指数计算方式

可以使用脚本的形式指定影响排序规则

## 聚集
聚集分为 metrics（度量型） 和 bucket（桶型）

度量型聚集返回一个文档的统计分析。
桶聚集将匹配的文档分为一个或多个桶。

使用 _search 的aggregations，terms进行聚集查询，会根据聚集的名称返回key 和 doc_count，没有指定query的默认是match_all

普通过滤器：普通购率器是在查询之前，同时影响查询 和 聚集的结果。
后过滤器：后过滤器是在查询器之后的过滤，它不会影响聚集的结果。


### 度量聚集
使用stats进行常规数量统计，使用extended_stats进行高级数学统计
stats包含最小值、最大值、求和、平均值
extended_stats包含平方值、方差、标准差

percentilies聚集：百分位，x% 都低于该数值
percentilie_ranke聚集：给定该数值，返回百分数
cardinality：基数聚集，某个字段唯一值的数量。实现上使用了 HyperLogLog++的算法

### 多桶型聚集

- terms聚集：针对词条进行的统计
size：本次查询要返回的数量
shared_size：每个分片 在执行中统计的数量，集群会将所有分片的top shared_size进行二次聚合，计算得出总的排序，再将前size个进行返回

返回的头部信息有2个数值
doc_count_error_upper_bound: 遗漏词的词频的加和
sum_other_doc_count: 

min_doc_count：可以设置至少出现的次数

significant_terms 的结果桶根据某个分数来进行排序

- range聚集
在range关键字下 ranges数组中 指定每个分区的 from 和 to
日期型的分段使用 date_range

- histogram聚集（直方图聚集）
range聚集需要的手动指定每个分组 的from，to
histogram聚集指定一个步长interval，引擎会计算出最小值，然后依次增加 interval 建立新的分组，直到到达了最大值

### 嵌套聚集
使用top_hits可以将结果进行分组
单桶型聚集：global、filter、missing


## 文档间关系

### 对象类型 object type
使用json的方式将 一个字段 作为对象 或者 对象数组 类型来处理
索引的时候其实是将 每个json数组 根据field key打横转成了数组，多以多个对象之间的属性关系已经消失了
比较适合于 对象类型不是数组的场景，一对一的关系

子对象之间的边界被打破了
更新对象，需要重新构建索引


### 嵌套类型 nested type
ES真实的为 每一个子对象数组里的每一个子对象都建立的关联索引，当子对象很多的时候，索引的构建会有性能问题

创建映射的时候必须制定 type为nested
嵌套对象和主对象在存储上放在衣蛾block上，提升查询、操作的性能

嵌套索引可以
使用include_in_root将子对象的数据 使用 object type的方式素以到主对象上
使用include_in_parent可以实现多个层级（>2）的嵌套
nested查询使用path参数指定嵌套的路径

使用inner_hits可以检查结果中包含 内部文档的结果

将父子节点连接起来，可以进行任何查询、聚合
查询性能低于 object type
更新子对象需要重建整个文档的索引


### 父子关系
使用不同的类型来来定义文档，并且指定文档之间的 父子关系，适合于单向 一对一、一对多的关系

子文档的 _parent字段 表示 父文档的 _id, 子文档的_parent字段作为路由值，确保和 主文档 文娱同一个分片上
_parent 和 _id 唯一确认一个子文档，不同 _parent的子文档的 _id 可以是相同的

has_child：用于根据子文档的条件 来检索 父文档
使用inner_hits可以同时将子文档进行返回

has_parent: 用于根据父文档的条件 来检索 子文档
子辈聚集？


### 反规划化
针对多对多的连接，子对象通过冗余的方式（简历多个相同的doc）和主文档建立  主子关系

目的是将多对多关系的 主子文档放在一个分片上，提高性能
子文档 _id 允许相同的应用场景在反规划化上，一个相同_id 的子文档 可以被多个 不同_parent的 父文档包含
缺点是每次子文档更新需要进行批量操作
对于子文档的检索、聚集存在冗余问题

### 应用端的连接
针对多对多的连接，主文档上只维护子对象的id，子对象单独建立一份文档，通过应用层程序进行二者的查询关联。

## 扩展

可以通过广播，指定ip单播的方式来组件集群，集群中有一个主节点，为了防止 split brain，重新选举条件的机器数量的最小数量一般是集群机器数量/2+1

使用 _cat API更加精准的查看指定集群状态数据

### 扩展策略
过度分片 over-sharding: 
故意增加分片的数量，为以后的扩容提前做准备。因为分片的数量必须>=节点数量，否则多余的及节点将不会分配数据。

将数据切分为索引和分片：
使用别名的方式，是对日期型类型切分数据的有利划分

### 别名

索引的指针 叫做 别名。使用别名 可以灵活的替换 其指向的具体索引（尤其是在索引替换的时候）
一个别名可以指向多个 索引
顾虑器也可以指定别名

### 路由
路由 rounting 决定一个文档 所对应的分片
使用ES自动生成路由值，可以保证所有数据均衡的分布在所有的分片上，自己指定路由可以 将指定的文档放在同一片分片上，加速检索效率
检索数据时可以手动指定routing的值，那么ES就只会在这些 路由值上进行 检索

## 提升性能
合并请求：
支持将读、写操作批量执行并返回批量结果。可以节约网路开销。

### 对Lucene分段的优化
刷新(refresh)和冲刷(flush)：
ES是准实时的搜索引擎，原因是ES搜索的数据是某一时刻的快照，刷新指的是 从磁盘重新获取最新索引快照的过程，默认时间间隔是1s
ES写入的数据首先会写入内存，然后同步写入事务日志，
冲刷是 将内存数据落磁盘，生成分段的过程

冲刷的条件3选1
（1）内存缓冲区满
（2）距离上次冲刷超过了一定时间
（3）事务日志达到了阀值


合并：
分段一旦创建是不可变的，所以物理层面没有update操作，update是将新建了一个分段，将之前的分段标记为删除状态。

配置存储：
可以配置为MMapDirectory（内存映射文件） 或者 NIOFSDirectory（直接读取文件）

### 缓存
过滤器缓存:
过滤器操作可以指定每次结果是否缓存，缓存是在每个节点上的，可以调整大小，可以设置TTL

组合过滤器：
ES使用位集合的方式记录 文档是否 和某个过滤器进行了匹配，对于支持位集合的过滤器（term,terms,exsits,missing,prefix） 优先使用bool过滤器(should,must,must_not)，性能较高；其他不支持位集合的可以采用 and or not过滤器

分片缓存：
过滤器缓存是分段级别的，在分段之上 可以设置是否开启分片缓存。由于当flush的时候所有缓存会失效，因此只有查询较为固定，且更新不频繁的情况下分片缓存才有意义

预热器：
在每次刷新之后，自动运行预热器，进行缓存加载

### 其他
网络开销问题：
query_and_fetch: 将分片上的topN文档返回到响应节点，进行排序返回
query_then_fetch: 将分片上的topN文档中的用于排序的信息和id返回到响应节点，进行排序
dfs_query_then_fetch: 先收集集群的文档频率数据，再发送给每个节点片，进行query_then_fetch

因为默认搜索下DF指的是“当前分片”的文档频率，dfs操作将DF收集计算为所有文档的文档频率

深度搜索：
对于limit m,n   m较大的情况，提供scan方式
search_type=scan
第一次返回scroll id，以后每次需要传入
使用scan会忽略排序条件
如果希望同时深度搜索和排序条件，可以在普通搜索里增肌scroll条件，但是性能比scan低


## 管理集群

### 修改默认配置
索引模板：
为类似索引名称的 索引 使用相同的mapping，例如使用logstash生成的日志文件以日期作为索引

默认映射：
ES的默认映射会自动创建新字段的映射。可以关闭该行为。 index.mapper.dynamic=false

### 分配感知
allocation awareness 用户可以自己分配分片的配置。

防止主分片、副分片在同一个机架、机房、区域等

### 监控
健康检查可以查看最基本的集群状态。正在启动、正在迁移、未备份的分片数量等。

### 备份
备份是增量的，可以使用本地存储、插件方式（AWS、HDFS）进行备份存储





