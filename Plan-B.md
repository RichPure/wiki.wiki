## TODO
1. 梳理serversan
* 架构图
* 去中心化，怎么知道文件具体存哪儿
* 副本写失败，怎么补偿
2. 把设计文档弄出来
3. 过树相关题目，字符串相关

5. 红黑树 B树
6. 0拷贝

7. https://github.com/JasonWpy/wiki/wiki/Prepare

设计：直播场景下，即使会议架构演进（初稿）
* 角色
    * master：集群的主节点，保存 voip-cids 映射关系
    * slave：master的从属节点，每个网络分区（机房）选举一个（加速选举master流程），实时同步master的操作log，随时竞争为master节点
    * worker：实时处理业务请求
* 模块
    * 接入层服务：ap_server（打算嵌入现有的dispather服务中）
        * 接受master广播通知，记录voip-cid映射关系，将对应cid的请求转发到对应voip服务上
        * 如果现有信息没有发现请求中的cid，向master请求cid所在的voip后，转发请求
    * 控制层服务：cluster_server
        * 包含 master(只有一个)，slave(每个网络分区一个)
        * 集群选举master，新master广播自己给ap_server，slave广播新master给本网络分区的voip_server
        * 当本网络分区的slave当选为master后，网络分区选举slave
        * master接受来自voip_server的voip-cid映射通知，1记录本地log，2广播给ap_server，3写入redis，4后台同步服务同步给slave
        * master和各个voip_server保持keepalive，发现某一个voip_server挂掉后，理解将对应voip的cid均匀分发给剩余voip_server，同时通知ap_server
    * 业务层服务：voip_server
        * 接受请求，创建会议后，将本voip-cid映射关系通知给master，并且收到master应答后才认为会议创建成功
        * 接受来自本机cid的会议请求处理
        * 将本机的会议状态实时写入redis
        * 接收到来自master的take_over命令后，请求中的cid对应的会议信息从redis中load出来，接替服务
* HA
    * Master HA
        * slave选举机制
    * voip HA
        * 同master keep alive
        * 会议信息实时写入redis，可以随时被其他voip接替服务