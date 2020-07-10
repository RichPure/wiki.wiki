# Memory model
## 1. 程序的乱序执行
1.1 原因：
* 编译器优化 指令重排(out of order)
* 处理器 现代处理器允许指令乱序执行，以避免因指令等待资源而导致处理器处于闲置状态
* 存储系统 Store Buffer, MESI（缓存一致性协议）
* On-chip Network(片上网络)

1.2 解决：
* 如果读写指令所涉及的不是共享变量，乱序执行不会禅城坏的影响
* 如果读写指令涉及共享变量，程序员必须告诉编译器和cpu--通过锁或者原子操作的方式
    * 当临界区包含多条指令时，用锁
    * 当临界区只包含一个证书或者指针操作是，用原子变量
* SC-DRF   SC(Sequential Consistency) for  DRF(Data-Race-Free) Rrograms
    * 如果程序没有race（竞争），那么程序运行起来就好像是顺序一致性：在没有race的情况，即便是多个核在并行执行，但是跟在一个核上执行一样
    * C++11开始默认是SC-DRF（C++11之前不保证--即便没有race时是顺序一致的）
## 2. Acquire & Release
2.1 背景
* 由于编译器、CPU、CPU-Cache、On-chip Network各个层次的因素，导致的程序乱序执行（out of order）-- _程序不会按照像看起来的顺序那样执行_
* 为了让程序以我们希望的顺序执行，就需要在某些关键节点上阻止 'out of order' 的发生。
2.2 作用
* 成对的作用在一个变量的读（Acquire）和写（Release）上
* Release保证，这个变量被写入内存（或者L2 cache及此变量的最新值被所有核可见）后，在这个变量的write指令之前的所有指令不会因为 'out of order'，而跑到这个变量的write之后，去执行。 **_before is before_**