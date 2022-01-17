## 1.docker 基础命令
   * docker search java
   * docker pull java
   * docker images
   * docker ps 所有正在运行的容器
   * docker ps -a 所有运行过的容器
   * docker run -it java java -version (it交互模式) docker run 里面的命令结束了,container就结束了

   * docker run [OPTIONS] IMAGE[:TAG] [COMMAND] [ARG...]
      * docker run后面追加-d=true或者-d,那么容器将会运行在后台模式,相当于nohub
## 2.制作镜像
    docker commit <container> [repo:tag]
          docker bb523946d1d5 myjava
## 3.Docker网络
* 修改docker0地址：
   * ifconfg docker0 192.168.200.1 netmask 255.255.255.0
* 添加虚拟网桥
   * brctl addbr br0
   * ifconfig br0 192.168.100.1 netmask 255.255.255.0
   * echo "DOCKER_OPS=br0" >> /etc/default/docker
* 容器之间互联
   * --link
      * eg：docker run -it --name test1 --link=test2:teast2_name dormancypress/cct