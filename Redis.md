## 1. Redis数据结构
### 1.1. SDS
* 用len记录保存的字符串长度，获取长度操作为O(1)
* 当空间不够字符串时，会自动增加空间，不会草成缓冲区溢出
* 减少内存重新分配：预分配空间，惰性释放空间
* 二进制安全，保存文本和二进制数据

### 1.2 链表
* 双端 无环
* 有链表的头指针、尾指针
* 有len，获取链表长度O(1)
* 用void *保存value

### 1.3 map 字典
* 哈希表实现
* 哈希表数组+数组的size
* sizemask=size-1掩码用于计算索引值
* 哈希表内有指向下一个哈希表的指针用于解决键冲突问题（拉链法）
* Redis字典中有两个哈希表数组，另一个用于rehash
    * rehash：平衡负载因子，从ht[0]->rehash->ht[1]，然后释放ht[0]，然后将ht[1]变为ht[0]
    * 渐进式rehash：对字典的操作不但作用到ht[0]上，同时作用到ht[1]上，最后慢慢rehash完成，但新增的操作只会作用到ht[1]上，保证ht[0]只减不增

### 1.4 跳跃表
* 查找平均O(logN)，最坏O(N)
* list有头尾指针，node个数，最大节点的层数，以及成员对象obj
* node有后退指针，score，node按照score从小到大排列
* node有level结构，包含前进指针和下一个指针的步数


## 2. 过期键删除策略
* 定时删除：定时器到时候删除
* 惰性删除：每次访问key的时候检查是否过期，过期则删除
* 定期删除：定期轮询

## 3. RDB持久化
* 生成RDB文件
* SAVE命令会阻塞Redis服务器进程，不能处理任何client请求，知道RDB文件创建完成
* BGSAVE会创建一个子进程

## 4. AOF持久化
* 通过保存Redis服务器所执行的写命令来记录数据库状态
* AOF文件里面都是redis命令
* 命令追加、文件写入、文件同步

## 5. 主从复制
* SLAVEOF让一个redis去复制另一个redis

## 6. 哨兵机制 Sentinel
* Redis的HA方案：监视主Redis，主Redis下线后将其某个从Redis升级为主
* Sentinel是一个特殊的Redis服务器，但是启动不会载入RDB/AOF
* Sentinel通过配置监视Master，并合Master保持keepalive，Mater向Sentinel同步他的Slave
* Sentinel向所有Master/Slave发送keepalive，超时认为这个Redis下线
* 所有监视到Master下线的所有Sentinel，选出一个领头的Sentinel，对下线的Master执行故障转移
    * 每一轮选举都有一个版本号version
    * 发现Master下线的try_Sentinel都要求其他Sentinel将自己设置为领头
    * Sentinel记录第一个要求自己的try_Sentinel，并拒绝后续的try_Sentinel
    * Sentinel向try_Sentinel返回自己认为的领头Sentinel和version
    * try_Sentinel查看所有收到的回复，如果半数以上的其他Sentinel认为自己是领头Sentinel，则选举成功
    * 如果没有选出任何一个，那么就循环这个过程

## 7. 集群
* 通过cluster meet命令可以将几个redis连接成一个集群
* 槽指派
    * 整个集群的数据库被分为16384个槽(slot)
    * 集群中的每个节点可以处理若干个槽(0个活16384个)
    * 每个节点都保存了clusterNode *slots[16384]，知道每一个槽被哪个节点处理
    * 节点收到client的命令，计算处理的数据在哪个槽，是自己就处理，不是自己就返回client一个MOVED错误，告诉client访问哪个节点
    

## 3. Redis源码
### 2.1. 主循环
* 网络IO和时间timer的事件注册进去epoll
    * 如果没有timer事件，则将epoll wait的阻塞时间设置的足够长，等待网络事件
    * 如果有最近的timer事件，则将起超时时间设置为epoll wait
* epoll wait返回时
    * 如果是网络事件触发唤醒，则执行网络事件，然后查看是否有到期的timer事件一并执行
    * 如果是timer事件触发唤醒，则处理timer事件
* serverCron的定期执行
    * 对于timer事件的回掉，会返回一个下一次本事件被调用的时间值
    * 一般一个timer事件被处理后，返回0，就从队列中被删除了
    * 当是serverCron被调用时会返回设置的周期执行时间

* [源码分析](https://cloud.tencent.com/developer/article/1408753)