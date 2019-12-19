## CPP Relevant 
学习bthread的相关积累
1. 内核线程 用户线程\
1.1 M:N线程库\
用户态线程和内核态线程；主要的区分就是“谁来管理”线程，用户态是用户管理，内核态是内核管理。kernel_thread\
        轻量级线程(LWP)是用户线程。每个LWP都与一个特定的内核线程关联.每一个进程有一个或多个LWP，每个LWP由一个内核线程支持，即1:1线程模型\
        当下linux的pthread实现(NPTL:Native_POSIX_Thread_Library)是1:1的，1:1是指一个pthread对应一个内核级线程，phread本质上是LWP的一种实现方式\
bthread是M:N的线程库，目的是在提高程序的并发度的同时，降低编码难度，并在核数日益增多的CPU上提供更好的scalability, cache locality。M:N是指M个bthread会映射至N个pthread，一般M远大于N。


[相关wiki](https://blog.csdn.net/lanneret1234/article/details/5597810)
    