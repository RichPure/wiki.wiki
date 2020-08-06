# 论文阅读笔记

[Google文件系统(上)](http://duanple.com/?p=202)\
[Google文件系统(中)](http://duanple.com/?p=201)\
[Google文件系统(下)](http://duanple.com/?p=200)

## 2.3 架构
* 中心化--保存metadata
* thunckservers--保存数据

## 2.4 Single Master
* client根据固定的thunk size计算出offset，然后用filename和offset请求Master，获取文件所在的thunkserver handle和在副本文件中的位置。

## 2.5 Chunk Size
* 为固定的64MB
* chunk被当作普通的linux文件存储
* 只有当副本(replica)空间不够时才使用下一个chunk--Lazy space allocation
* 大(64MB)块(chunk)的好处
    * 减少通master的交互
    * 减少client由于和master交互而产生的网络负载
    * 减少metadata的个数，在master中能够存储更多metadata
    
## 2.6 Metadata
* 存储3中信息：1.file和chunk的空间、2.file到thunk的映射、3.每个chunk的副本的位置
* 存储在master的内存中
* 1和2会以log的方式存储在master本地，并将log备份到远端

### 2.6.1 In-Memory Data Structures
* 内存----快
* master可以更快速得在后台定时扫描整个系统状态
* 在扫描过程中可以做garbage collection、失败副本重建、chunk迁移、重组以达到负载均衡和最大的磁盘利用率
* master内存大小限制整个系统的容量----加内存

### 2.6.2 Chunk Locations
* master在每次启动时，从各个thunkserver请求获取副本对应信息

### 2.6.3 Operation Log
* 包含metadata的修改记录，同时也记录了并发操作的逻辑顺序
* 设置固定大小的checkpoint，数据结构为B-tree，用于快速recover

## 3. 系统交互

### 3.1 租约和顺序变更
* 所有的更改需要作用到所有的副本上
* 使用租约(leases)的方式，来保持一系列的变更在副本上的顺序更新
* master授予其中一个副本一个租约，称为主副本(primary)
* 主副本确定一系列变更的顺序，其他副本按照这个顺序执行更新
* 租约可以随着文件的不断更改不断续订，默认60s超时，续订的请求附加在heartBeat中
* client请求master获取所有副本所在的chunkserver，像所有的chunkserver提交数据，最后通知primary写入，primary确定收到的数据的写入顺序
* 任何一个副本写入失败，client都会得到通知，client会重试

### 3.2 数据流
* 链式推送

### 3.3 原子性记录append
* 如果在任何一个副本上失败，client重试操作

### 3.4 快照
* 使用copy-on-write(写时拷贝技术)
* master收到快照请求，首先收回所有租约，后续所有请求都经由master，让master有机会创建快照
* 当快照创建完成，master收到第一个写请求时，会延迟回复client，让后通知所有持有这个副本的chunkserver，让他们就地复制那个chunk，完成快照。

## 4 master操作

### 4.1 namespace管理和锁
* 通过锁保证在同一区域操作的串行化
* 用绝对路径和metadata的映射，在逻辑上表示namespace
* namespace树中的每一个节点，都有一个读写锁
* master在操作之前，需要先获取其绝对路径上的各个层级的锁
* 写操作/home/work/newfile，获取绝对路径的读锁/home/work，获取文件的写锁newfile，这种方式支持同一目录下的并发写不同文件
* 目录的读锁，能够防止目录被删除，重命名，制作快照
* 锁的获取按照，目录结构+统计目录字段顺序，防止死锁

### 4.2 备份放置
* chunk副本的放置：最大的可靠性和可用性，最小的网络带宽使用
* 副本放置---跨机柜

### 4.3 创建 重备份 重平衡
* chunk副本创建原因：创建副本、重新备份、重新平衡副本
    * 1选磁盘空间利用率低的chunkserver
    * 2创建尽量分散到不同的chunkserver上，因为创建完一般紧接着就是写操作
    * 3一个chunk的副本分散在不同的机架上
* 当副本书少于用户指定时就会 re-replication
    * 一个chunkserver挂了
    * 磁盘挂了
    * 提升备份数目
* 优先级是有不同的
    * 剩余副本数越少，越高
    * 有限备份没有被删除的文件的副本
    * 提高阻塞client的chunk的优先级
* 过程
    * master选择最高优先级的chunk，指示某一个chunkserver直接从现有副本中拷贝
* rebalance
    * 周期性的
    * 检查当前副本的分布，调整以达到更好的磁盘空间利用率和负载均衡

### 4.4 垃圾回收
#### 4.4.1 机制
* 应用删除文件，gfs不会立即删除，而是将文件重命名为一个包含时间戳的隐藏名称
* master在进行常规扫描时，删除超过3天的隐藏文件，然后再从metadata中删除
* 在跟master的heartbeat交互中，chunkserver上报自己的chunk集合，master返回那些metadata中不存在的，chunkserver就可以删除了

### 4.5 过期副本检测
* 通过chunk version number判断副本是否过期
* master授权一个chunk一个新的租约，他的版本号就增加，然后通知副本更新
* master给client返回当前chunk的主副本时，会带上版本号，client会校验这个版本号，保证访问到的数据是最新的

## 5 容错和诊断
fast recovery and replication保障HA

### 5.1 High Availibility
#### 5.1.1 Fast Recovery
* master和chunkserver都能够在几秒钟内重启

#### 5.1.2 Chunk Replication
* 默认三副本
* master 指定主副本(primary)，租约制度
* client写所有副本，主副本指定所有写的顺序，其他副本照此执行
* chunk版本号，便于master探测是否有效
* client写失败，会重试
* master和chunkserver有heartbeat，携带了chunkserver的副本信息，master返回哪些是无效的，chunkserver删除

#### 5.1.3 Master Replication
* master的状态进行了备份
* master的操作日志和checkpoints被备份在多台机器上
* 对于master的状态改变，只有同时被本地和远端备份都写入后，才认为完成
* 当master挂掉
    * 进程挂，立即重启
    * 机器/磁盘挂，外部的监视程序会在一个包含master副本的机器上，启动一个新的master进程
    * client通过一个固定的方式，通过DNS获取master
    * master挂掉后，会有一些影子master(shadows)，来提供只读服务，会比master的内容滞后几秒 

### 5.2 数据完整性
* 每一个chunkserver通过校验和(checksumming)来检测数据是否损坏
* 每一个chunk被划分成64kb大小的快，每个快有一个32bit的校验和。存储在内存中，同用户数据分离，用log进行持久化存储
* 如果校验和不一致，chunkserver返回错误，同时通知master，master用其他副本重新创建一份副本，最后删除又问题的