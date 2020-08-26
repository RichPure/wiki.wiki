## CPP Relevant 
学习bthread的相关积累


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
