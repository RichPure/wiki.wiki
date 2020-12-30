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
#### 3.3 当服务莫名奇妙卡住
  * pstack 进程id | grep 卡住处的函数
  * 一般都是死锁问题
### 4. grep
* grep a or b
  * grep '10:39:14:142205\|10:39:14:142154' request.log    会同时筛选出两个时间戳的log
* grep -E 'pattern1|pattern2' filename    -E加正则表达式，表达式之间用|分隔
* grep and
  * grep -E 'pattern1.*pattern2' filename   选出有pattern1且有pattern2的，并且patter1必须在pattern2前面
  * grep -E 'pattern1.*pattern2|pattern2.*pattern1' filename    同上，但是pattern1和pattern2的顺序可以没有要求
* grep not
  * grep -v 'pattern1' filename    匹配除了pattern1之外的所有内容，-v 选项用来实现反选匹配的（ invert match）

### 5. samba
```
1.linux 添加用户和组
   cat /etc/group  #查看用户组
   groupadd root  #添加组
   useradd root #添加用户，可能会提示用户已经存在
   usermod -G root root  # 将用户添加到组中  usermod -G groupname username # 如果失败，就vim /etc/passwd 在最后加一行，重新执行
   chown -R wangpeiyuan:wangpeiyuan /home/wangpeiyuan
2.yum install samba
3.给samba添加用户
    smbpasswd -a wangpeiyuan   #输入两次密码后完成
4.添加配置文件
    vim /etc/samba/smb.conf
###########################
[root]
path = /home/root
valid users = root
public = yes
writable = yes
printable = no
create mask = 0765
###########################
5.启动samba
/usr/sbin/smbd -s /etc/samba/smb.conf -D
/usr/sbin/nmbd -s /etc/samba/smb.conf -D
完成   
```