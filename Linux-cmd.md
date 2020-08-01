### 1. port
* netstat  -tpna|grep 9400

### 2. 进程
* ps 找到PID
* cd /proc/'PID'/ 可以看到详细信息（fd、服务部署目录等）
* ps -T -p pid 查看进程下所有线程的情况

### 3. gdb
[这个很好](https://www.jianshu.com/p/16ddc09a9721)
#### 3.1 gdb voip core.voip
  * bt 或 where 看堆栈信息
  * f 行号，进入堆栈具体某一行
  * p 参数名称，打印堆栈中参数的当时的值
#### 3.2 服务运行时
  * gdb voip -P PID 开启运行时调试
  * bt 查看运行时某一进程或者线程信息
  * info thread 查看进程所有线程
  * set scheduler-locking on 只有当前被调试线程运行
