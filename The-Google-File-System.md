# 论文阅读笔记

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
* 所有的更改需要左右到所有的副本上
* 使用租约(leases)的方式，来保持一系列的变更在副本上的顺序更新
* master授予其中一个副本一个租约，称为主副本(primary)
* 主副本确定一系列变更的顺序，其他副本按照这个顺序执行更新
* 租约可以随着文件的不断更改不断续订，默认60s超市，续订的请求附加在heartBeat中
* client请求master获取所有副本所在的chunckserver，像所有的chunckserver提交数据，最后通知primary写入，primary确定收到的数据的写入顺序
* 任何一个副本写入失败，client都会得到通知，client会重试

### 3.2 数据流
* 链式推送

### 3.3 原子性记录append
* 如果在任何一个副本上失败，client重试操作

### 3.4 快照
* 使用copy-on-write(写时拷贝技术)
* master收到快照请求，首先收回所有租约，后续所有请求都经由master，让master有机会创建快照
* 当快照创建完成，master收到第一个写请求时，会延迟回复client，让后通知所有持有这个副本的chunckserver，让他们就地复制那个chunck，完成快照。
