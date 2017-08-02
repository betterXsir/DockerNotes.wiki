## 核心概念和安装配置
### 配置Docker服务
* 为了避免每次使用docker命令都要用特权身份，可以将当前用户加入安装中自动创建的docker用户组  
$ sudo usermod -aG docker USER_NAME
* centos系统，docker默认配置文件 /etc/sysconfig/docker
下一行代码让Dokcer服务可以通过本地2375端口来接收来自外部的请求：    
DOCKER_OPTS="$DOCKER_OPTS -H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock"
* Docker服务的管理脚本 /etc/init.d/docker
* centos系统上的日志文件 /var/log/docker.log
* 可能会碰到这种错误：  
dial unix /var/run/docker.sock: permission denied. Are you trying to connect to a TLS-enabled daemon without TLS?  
解决方法：$ newgrp docker

## 使用Docker镜像
### 获取镜像
* 使用docker pull命令下载镜像    
$ docker pull NAME[:TAG]  
其中NAME是镜像仓库的名称，TAG是镜像的标签。  
获取一个Centos 6.9系统的基础镜像:
$ docker pull centos:6.9  
下载镜像到本地后，即可随时使用该镜像了，例如利用该镜像创建一个容器，在其中运行bash应用，执行ping localhost命令  
$ docker run -it ubuntu:14.04 bash
###查看镜像信息
* $ docker images
* 使用tag命令添加镜像标签  
$ docker tag ubuntu:latest myubuntu:latest
* 使用inspect命令查看详细信息  
$ docker inspect ubuntu:14.04  
指定一项内容
$ docker inspect -f {{".Architecture"}} ubuntu:14.04
* 使用history命令查看镜像历史  
$ docker history ubuntu:14.04
### 搜寻镜像
$ docker search TERM  
--automated=ture|false: 仅显示自动创建的镜像，默认为否；  
--no-trunc=true|false： 输出信息不截断显示，默认为否；  
-s，--stars=X： 制定仅显示评价为制定星级以上的镜像，默认为0  
$ docker search --automated -s 3 nginx
### 删除镜像
*$ docker rmi myubuntu:latest
*$ docker rmi 镜像ID  
会先尝试删除所有指向该镜像的标签，然后删除该镜像文件本身，当有该镜像创建的容器存在时，镜像文件默认是无法删除的  
* 删除容器
$ docker rm [CONTAINER ID]
### 创建镜像
* 基于已有镜像的容器创建  
$ docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]  
主要选项包括：  
-a, --author="": 作者信息；  
-c, --change=[]: 提交的时候执行Dockerfile指令，包括CMD|ENTRYPOINT|ENV|EXPOSE|LABEL|ONBUILD|USER|VOLUME|WORKDIR等；  
-m, --message="": 提交消息；  
-p, --pause=true: 提交时暂停容器运行。
* 基于本地模板导入
$ docker import [OPTIONS] file|URL| - [REPOSITORY[:TAG]]  
$ cat ubuntu:14.04-x86_64-minimal.tar.gz | docker import - ubuntu:14.04
### 存出和载入镜像
* 存出镜像  
$ docker save -o ubuntu:14.04.tar ubuntu:14.04
* 载入镜像
$ docker load --input ubuntu:14.04.tar 或者  
$ docler load < ubuntu:14.04.tar
### 上床镜像
$ docker push NAME[:TAG] | [REGISTRY_HOST[:REGISTRY:PORT]/[NAME[:TAG]  
$ docker tag test:latest user/test:latest  
$ docker push user/test:latest