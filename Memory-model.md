# Memory model

## 1. 程序的乱序执行
1.1 原因：
* 编译器优化 指令重排(out of order)
* 处理器 现代处理器允许指令乱序执行，以避免因指令等待资源而导致处理器处于闲置状态
* 写缓存 Store Buffer, [MESI](https://blog.csdn.net/muxiqingyang/article/details/6615199)（缓存一致性协议)
    * Modify：这行数据有效，数据被修改了，和内存中的数据不一致，数据只存在于本Cache中
    * Exclusive：这行数据有效，数据和内存中的数据一致，数据只存在于本Cache中
    * Shared：这行数据有效，数据和内存中的数据一致，数据存在于很多Cache中
    * Invalid：这行数据无效
    > 本cache要读数据，需要保证其他cache有数据更改的需要先写入内存，本cache在读（导致cache bouncing问题根源）\
    > 别的cache写了自己的数据，自己的cache要变成Invalid
* On-chip Network(片上网络)的传播延迟

1.2 解决：
* 如果读写指令所涉及的不是共享变量，乱序执行不会造成坏的影响
* 如果读写指令涉及共享变量，程序员必须告诉编译器和cpu--通过锁或者原子操作的方式
    * 当临界区包含多条指令时，用锁
    * 当临界区只包含一个整数或者指针操作是，用原子变量
* SC-DRF   SC(Sequential Consistency) for  DRF(Data-Race-Free) Rrograms
    * 如果程序没有race（竞争），那么程序运行起来就好像是顺序一致性：在没有race的情况，即便是多个核在并行执行，但是跟在一个核上执行一样
    * C++11开始默认是SC-DRF（C++11之前不保证--即便没有race时是顺序一致的）

## 2. Acquire & Release
2.1 背景
* 由于编译器、CPU、CPU-Cache、On-chip Network各个层次的因素，导致的程序乱序执行（out of order）-- _程序不会按照像看起来的顺序那样执行_
* 为了让程序以我们希望的顺序执行，就需要在某些关键节点上阻止 'out of order' 的发生。

2.2 作用
* 成对的作用在一个变量的读（Acquire）和写（Release）上
* Release保证，这个变量被写入内存（或者L2 cache，总之此变量的最新值被所有核可见）后，在这个变量的write指令之前的所有指令，不会因为 'out of order'，而跑到这个变量的write指令之后，去执行。**_before is before_**
* Acquire保证，这个变量被执行read操作时，在这个read指令之后的指令，不会因为'out of order'，而跑到这个read指令之前去执行。**_after is after_**
* 这个被使用Acquire和Release的变量，他的read和write两个操作的同步问题，需要借用锁的概念来实现，即用lock或者原子操作

2.3 实现 ---- memory barrier
_想要在这个变量的前后，保证没有'out of order'，就要在各个层次上都保证_
* 编译器：Acquire/Release由汇编编写，可以排除编译优化，并嵌入member barrier指令；编译器对member barrier特殊处理，编译优化时保证'before is before'/'after is after'
* CPU：以PowerPc为例，lwsync是其memory barrier指令。执行原理是，堵在cpu流水线的入口处，不让后续的指令进入流水线，直到前面已经进入流水线的指令已经执行完，并且store buffer清空。逻辑上看，一条lwsync指令，既保证了'before is before'，又保证了'after is after'

2.4 优化memory barrier
* lwsync太狠了，前面后面的指令，都不能被优化了
* Release仅要求前面的指令不能移动到Release的后面，并没有限制后面的不能移动到前面
* Acquire仅要求后面的指令不能被移动到Acquire前面，并没有限制前面的不能移动到后面
* Inter IA64处理器，把memory barrier指令和读写指令合并，提供了
  带Acquire语义的读指令：ld.acq(称为acquire load)
  带Release语义的写指令：st.rel（称为release store）
  刚刚好满足 acquer/release，而又能进行一定程度上的编译优化

2.5 使用
* 不要手动使用memory barrier指令--没必要还容易错
* 用锁或者源自变量来自动实现acquire和release操作--mutex+lock/std::atomic
## 3. Sequentially Consistency（SC）
* Acquire和Release不保证全局序
* SC保证写操作全局序，同时具有Acquire/Release语音
* 强迫'On-Chip Network'保证--写SC语义的变量，会独占片上网络，保证所有和cpu都收到新写的值，之后，在进行下一个写
* std::atomic默认是SC的

参考文献：
[memory barrier](wowotech.net/kernel_synchronization/memory-barrier.html)

## 4. Other Memory Model
4.1 各种一致性 
* memory_order_relaxed: 用于 load 或 store，操作是原子的，但是没有顺序的保证，能够乱序执行
* memory_order_release: 用于 store，表示 release 语义
* memory_order_acquire: 用于 load，表示 acquire 语义
* memory_order_acq_rel: 用于 load 或 store。对于 store，表示 release 语义;对于 load，表示 acquire 语义（例如 i++ 先取出，+1后写入）
* memory_order_seq_cst: 用于 load 或 store，表示 SC 语义
* memory_order_consume: 用于 load，表示 consume 语义

4.2 建议
* memory_order_consume: 不建议使用，没啥好处，将来可能去掉这个
* memory_order_relaxed
  * 想要合法使用，就需要在程序各种乱序的排列组合的情况下，保证是对的----容易漏且很难

4.3 volatile
* volatile(java) != volatile(c++)
* volatile 用于控制对 I/O 的访问，跟原子性和顺序没有关系

## 5. Performance Evaluation（性能评估）
5.1 x86芯片
* 对指令本身没有out of order
* 唯一例外：由于有store buff，导致后面的load会追上前面的store，造成乱序

5.2 量化---在 x86 cpu
* mutex 比原子变量差很多
* atomic increase relaxed 和 atomic increase strong 没有性能差别
* compare exchange weak 和 compare exchange strong 没有性能差别
* 原子操作花费时间   fetch+1 : store_strong : compare_exchange_store = 1 : 2 : 3
* thread local 和 store relaxed 性能相当，thread local 略好于 store weak 主要是因为编译器优化
* 原子操作到底比非原子操作慢多少
  * 单线程(无冲突)，atomic increase 比 relaxed store(就是单线程写指令) 慢 15 倍。按照前述分析结果，atomic store strong 比 relaxed store 慢 30 倍，atomic cmpxchg 比 relaxed store 慢 45 倍
  * 多线程(有冲突)，原子操作的执行时间随线程数线性增长，而非原子操作的执行时间不随线程数增长，所 以原子操作比非原子操作慢得越来越多。在 8 线程时，atomic increase(就是单线程写指令) 比 relaxed store 慢 198 倍