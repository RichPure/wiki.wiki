[# Foundations](https://github.com/JasonWpy/wiki/wiki/Docker#Foundations)\
1.docker 基础命令\
  docker search java\
  docker pull java\
  docker images\
  docker ps 所有正在运行的容器\
  docker ps -a 所有运行过的容器\
  docker run -it java java -version (it交互模式) docker run 里面的命令结束了,container就结束了\
\
  docker run [OPTIONS] IMAGE[:TAG] [COMMAND] [ARG...]\
    docker run后面追加-d=true或者-d,那么容器将会运行在后台模式,相当于nohub\
    后台执行后，通过 docker exec来进入到到该容器中,或者attach重新连接容器的会话\
    进行交互式操作(例如Shell脚本),那我们必须使用-i -t参数同容器进行数据交互\
    docker run时没有指定--name,那么deamon会自动生成一个随机字符串UUID\
    docker时有自动化的需求,你可以将containerID输出到指定的文件中(PIDfile): --cidfile=""\
    docker的容器是没有特权的,例如不能在容器中再启动一个容器。这是因为默认情况下容器是不能访问任何其它设备的。但是通 \
     过"privileged",容器就拥有了访问任何其它设备的权限。\
\
  docker create/start/stop/pause/unpause/rm \
    docker create -it --name=myjava java java -version 仅创建，但是不运行\
    docker start myjava 运行创建的镜像\
    docker exec -it myjava /bin/bash 进入正在运行的镜像中\
\
2.制作镜像\
    docker commit <container> [repo:tag]\
          docker bb523946d1d5 myjava\
    dockfile：一个用于编写docker镜像生成过程的文件\
    通过执行命令：'docker build --tag name:tag .'就可以构建一个镜像。name是镜像的名称，tag是镜像的版本或者是标签号，不写就是lastest，注意最后有一个空格和点。\
    dockfile有语法，其中run命令，可以将多个命令在一个run命令中完成。https://www.cnblogs.com/lighten/p/6900556.html\