Welcome to the DockerNotes wiki!
# 核心概念和安装配置
## 配置Docker服务
* 为了避免每次使用docker命令都要用特权身份，可以将当前用户加入安装中自动创建的docker用户组

$ sudo usermod -aG docker USER_NAME
* centos系统，docker默认配置文件 /etc/sysconfig/docker
下一行代码让Dokcer服务可以通过本地2375端口来接收来自外部的请求：
DOCKER_OPTS="$DOCKER_OPTS -H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock"
