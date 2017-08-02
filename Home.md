Welcome to the DockerNotes wiki!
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
![My Unicorn](https://github.com/unicorn.png)