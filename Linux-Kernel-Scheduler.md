## 1. 多任务
* 非抢占式多任务
    * 除非进程自己主动停止运行，否则一直执行
* 抢占式多任务
    * 进程在被抢占之前能够运行的时间是预先设置好的，叫做进程的时间片(timeslice)
    * Linux使用抢占式多任务
## 1. Completely Fair Scheduler(CFS)
