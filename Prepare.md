## CPP Relevant 
学习bthread的相关积累
1. 内核线程 用户线程\
1.1 M:N线程库\
用户态线程和内核态线程\
主要的区分就是“谁来管理”线程，用户态是用户管理，内核态是内核管理。kernel_thread\
轻量级线程(LWP)是用户线程。每个LWP都与一个特定的内核线程关联.每一个进程有一个或多个LWP，每个LWP由一个内核线程支持，即1:1线程模型\
当下linux的pthread实现(NPTL:Native_POSIX_Thread_Library)是1:1的，1:1是指一个pthread对应一个内核级线程，phread本质上是LWP的一种实现方式\
bthread是M:N的线程库，目的是在提高程序的并发度的同时，降低编码难度，并在核数日益增多的CPU上提供更好的scalability, cachelocality。M:N是指M个bthread会映射至N个pthread，一般M远大于N\
判断使用同步或异步：计算qps * latency(in seconds)，如果和cpu核数是同一数量级，就用同步，否则用异步

高级词汇：
race condition, cachelocality, cache bouncing, RAII, cache miss

2. 常见线程模型\
2.1 单线程reactor\
2.2 N:1线程库\
一般是把N个用户线程映射入一个系统线程(LWP)，同时只能运行一个用户线程，调用阻塞函数时才会放弃时间片\
2.3 多线程reactor\
以boost::asio为典型。一般由一个或多个线程分别运行event dispatcher，待事件发生后把event handler交给一个worker thread执行\
这种可以利用多核的结构更加合适，多线程交换信息的方式也比多进程更多更简单，所以往往能让多核的负载更加均匀\
不过由于cache一致性的限制，多线程reactor模型并不能获得线性于核数的扩展性\
eactor有proactor变种，即用异步IO代替event dispatcher\

3. Memory barrier\
3.1 内存乱序访问发生的两个阶段：\
a.编译时，编译器优化导致内存乱序访问（指令重排）\
b.运行时，多 CPU 间交互引起内存乱序访问\

作用:Memory barrier能够让CPU或编译器在内存访问上有序\
    一个Memory barrier之前的内存访问操作必定先于其之后的完成\
3.2 Memory barrier分类\
a.编译器barrier
b.CPU Memory barrier

4. C++11多线程内存模型\
[memory_order_release](https://www.jianshu.com/p/7d237771dc94)\
memory_order_relaxed	没有fencing作用\
memory_order_consume	后面依赖此原子变量的访存指令勿重排至此条指令之前\
memory_order_acquire	后面访存指令勿重排至此条指令之前\
memory_order_release	前面访存指令勿重排至此条指令之后。当此条指令的结果对其他线程可见后，之前的所有指令都可见\
memory_order_acq_rel	acquire + release语意\
memory_order_seq_cst	acq_rel语意外加所有使用seq_cst的指令有严格地全序关系\

memory_order_acquire:就是假如这一行代码后面，有访问内存的代码，不允许编译器将那些代码重排到这一行之前。\
memory_order_release:就是假如这一行代码前面，有访问内存的代码，不允许编译器将那些代码冲排带这一行之后。\
[Shawn](https://shawnxi.cn/blog/post/shawn/C-%E5%86%85%E5%AD%98%E6%A8%A1%E5%9E%8B-5)\
[内存屏障](https://www.cnblogs.com/nju-lfk/p/8807860.html)\n

5. 无锁数据结构\
[CAS/ABA](https://blog.csdn.net/m0_37621078/article/details/89980205)\
[非常好的一个系列](https://www.cnblogs.com/catch/tag/lock%20free/)\
[无锁队列](https://www.cnblogs.com/catch/p/3164829.html)\
[无锁队列论文](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.53.8674&rep=rep1&type=pdf)
## Network
1. epoll\
[使用精髓](https://www.cnblogs.com/fnlingnzb-learner/p/5835573.html)
2. 端口复用\
[SO_REUSEADDR](https://blog.csdn.net/songchuwang1868/article/details/83304578)
端口复用最常用的用途应该是防止服务器重启时之前绑定的端口还未释放或者程序突然退出而系统没有释放端口\
3. 优雅关闭\
[SO_LINGER](https://blog.csdn.net/factor2000/article/details/3929816)
4. 读写所写优先\
不加这个标志，当有读锁没有释放是，写锁会饿死\
[PTHREAD_RWLOCK_PREFER_WRITER_NONRECURSIVE_NP](http://blog.sina.com.cn/s/blog_a5783c7801014xd5.html)
