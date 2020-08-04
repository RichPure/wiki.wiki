## Redis源码
### 1. 主循环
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