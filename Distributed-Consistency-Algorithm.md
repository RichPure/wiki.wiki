## 1. 基础理论

### 1.1 拜占庭问题
* 拜占庭问题：消息在传输中可能会重复，丢失，损坏(篡改)
* 非拜占庭问题：消息在传输中可能会重复，丢失，但是不会被损坏

### 1.2 [CAP 理论](https://baijiahao.baidu.com/s?id=1650890231453975345&wfr=spider&for=pc)
* Consistency
* Availability
* Partition Tolerance

## 2. Paxos
* [Paxos Made Live](http://duanple.com/?p=166)
* [好的总结](https://www.cnblogs.com/linbingdong/p/6253479.html)
* 分类
    * Basic Paxos
    * Multi Paxos

### 2.1 Basic Paxos
* 角色：Proposer Acceptor Learner
* 过程：Paxos算法分为两个阶段。具体如下：
    * 阶段一：
         * (a) Proposer选择一个提案编号N，然后向半数以上的Acceptor发送编号为N的Prepare请求。
         * (b) 如果一个Acceptor收到一个编号为N的Prepare请求，且N大于该Acceptor已经响应过的所有Prepare请求的编号，那么它就会将它已经接受过的编号最大的提案（如果有的话）作为响应反馈给Proposer，同时该Acceptor承诺不再接受任何编号小于N的提案。
    * 阶段二：
        * (a) 如果Proposer收到半数以上Acceptor对其发出的编号为N的Prepare请求的响应，那么它就会发送一个针对[N,V]提案的Accept请求给半数以上的Acceptor。注意：V就是收到的响应中编号最大的提案的value，如果响应中不包含任何提案，那么V就由Proposer自己决定。
        * (b) 如果Acceptor收到一个针对编号为N的提案的Accept请求，只要该Acceptor没有对编号大于N的Prepare请求做出过响应，它就接受该提案。

* 问题：难实现，效率低（2轮rpc），活锁（livness）
    * livness：如果有两个Proposer依次提出编号递增的提案，最终会陷入死循环，没有value被选定（无法保证活性）

### 2.2 Multi Paxos
* 引入Leader：唯一的Proposer，只能有一个人提出提案----解决livness问题

### 2.3 Basic vs Multi
* [讨论](https://www.zhihu.com/question/42112507)
* 即使是用leader的方案（Multi），再选leader时还会出现活锁。

## 3. Raft
* [动画演示](http://thesecretlivesofdata.com/raft/)
* [好的文章]（https://www.jianshu.com/p/8e4bbe7e276c）
* 划分成3个子问题
    * Leader Electiong：通过延时解决livness问题
    * Log Replication：两阶段提交
    * Safety
* 角色
    * Leader
    * Follower
    * Candidate
* 倒计时器
    * 150ms-300ms
    * 重设Timeout：收到选举请求、收到Leader的Heartbeat
* 选主
    * Follwer到Timeout之后变为Candidate开始选主
    * 超过一半以上的节点确认之后，Candidate变为Leader
    * 老Leader重新加入之后，由于版本号升级，自动成为Follwer
* Log Replication
    * 两阶段提交
    * Leader将数据写本地log
    * Leader将数据广播给Follower，Follower写入/本地log
    * Leader收到半数以上的Follower写log成功，将数据改为'committed'
    * Leader广播Follower，Follower将数据改为'committed'
* Network Partition情况下进行Log Replication
    * 若Leader处于少于半数节点的分区，则无法满足'半数以上'要求，给客户端返回失败
    * 多于半数的分区会重新选举Leader节点，进行后续的Log Replication
    * 分区恢复之后新的Leader成为总的Leader，自动同步新的数据


## 4. 选主流程
* Zookeeper：https://www.cnblogs.com/leesf456/p/6107600.html
* Redis：https://www.it610.com/article/1281233239473668096.htm

