# docker的应用场景

- web应用的自动化打包和发布

- 自动化测试和持续集成、发布

- 在服务型环境中部署和调整数据库或其他的后台应用

- 从头编译或者扩展现有的OpenShift或Cloud Foundry平台来搭建自己的PaaS环境

# 概念

- docker 镜像(images)
	- docker镜像是用于创建docker容器的模板

- docker 容器(container)
	- 容器是独立运行的一个或一组应用

- docker 客户端(client)
	- Docker 客户端通过命令行或者其他工具使用 Docker API(https://docs.docker.com/reference/api/docker_remote_api) 与 Docker 的守护进程通信

- docker 主机(Host)
	- 一个物理或者虚拟的机器用于执行 Docker 守护进程和容器

- docker 仓库(registry)
	- Docker 仓库用来保存镜像，可以理解为代码控制中的代码仓库。Docker Hub(https://hub.docker.com) 提供了庞大的镜像集合供使用


- docker machine
	- Docker Machine是一个简化Docker安装的命令行工具，通过一个简单的命令行即可在相应的平台上安装Docker，比如VirtualBox、 Digital Ocean、Microsoft Azure

# 安装

- centos下安装  http://www.runoob.com/docker/centos-docker-install.html

- macos下安装  http://www.runoob.com/docker/macos-docker-install.html

# docker run --help

- docker run ubuntu:15.10
	- docker首先从本地主机上找镜像 ubuntu:15.10 是否存在，如果不存在，Docker 就会从镜像仓库 Docker Hub 下载公共镜像。
	
	 - docker images         列出本机全部的镜像
	 - docker rmi -f 镜像名/镜像ID   强制删除本机的镜像
	 - docker search 镜像名 可以自己搜索镜像然后进行下载
	 - docker pull  镜像名     下载
	 - docker stop 容器ID      停止容器
	 - docker rm 容器ID         删除容器
	 - docker start 容器ID      启动容器
	 - docker port  容器ID      查看容器的端口映射
	 - docker logs -f 容器ID    像使用 tail -f 一样来输出容器内部的标准输出
	 - docker top 容器ID        查看容器内部运行的进程
	 - docker inspect 容器ID   得到一个 JSON 文件记录着 Docker 容器的配置和状态信息
	
	- 运行一个临时容器，在容器里面跑ubuntu:15.10 。 加上-d参数可以后台模式启动容器
	- -p 容器内部端口绑定到指定的主机端口
	- -P 容器内部端口随机映射到主机的高端口



# docker ps --help

- docker ps
	- 查看当前运行的容器

- docker ps -a
	- 查看所有的容器(包括运行的和退出的)
	 - docker stop 容器ID      停止容器
	 - docker rm 容器ID         删除容器(容器必须是停止状态，否则会报错)
	 - docker start 容器ID      启动容器

- docker ps -l
	- 查询最后一次创建的容器

# docker stats --help

- 显示容器资源使用情况统计信息的实时流
- docker info
	- 显示系统范围的信息

# docker images --help

- 列出本地主机上的镜像
- REPOSITORY：表示镜像的仓库源
- TAG：镜像的标签
- IMAGE ID：镜像ID
- CREATED：镜像创建时间
- SIZE：镜像大小
- 说明：同一仓库源可以有多个 TAG，代表这个仓库源的不同个版本，如ubuntu仓库源里，有15.10、14.04等多个不同的版本，我们使用 REPOSITORY:TAG 来定义不同的镜像。比如docker run -t -i ubuntu:15.10 /bin/bash
- 如果不知道仓库源的版本，默认是latest版本(最新的) 

------
- docker pull NAME[:TAG|@DIGEST]
	- 获取镜像,不指定版本就是获取最新的
	
- docker search NAME
	- 从 Docker Hub 网站来搜索镜像，Docker Hub 网址为：https://hub.docker.com/ 搜索到合适的镜像后再去下载
	- NAME:镜像仓库源的名称
	- DESCRIPTION:镜像的描述
	- OFFICIAL:是否docker官方发布

# 创建镜像

- 当我们从docker镜像仓库中下载的镜像不能满足我们的需求时，我们可以通过以下两种方式对镜像进行更改
	- 从已经创建的容器中更新镜像，并且提交这个镜像
	- 使用 Dockerfile 指令来创建一个新的镜像

## 更新镜像

➜  ~ docker run -t -i ubuntu:15.10 /bin/bash
root@6f42765a2a30:/#

在运行的容器内使用 apt-get update 命令进行更新
在完成操作之后，输入 exit命令来退出这个容器
此时ID为6f42765a2a30的容器，是按我们的需求更改的容器。我们可以通过命令 docker commit来提交容器副本

docker commit Create a new image from a container's changes

➜  ~ docker commit -m="update sys" -a="runoob" 6f42765a2a30 runoob/ubuntu:v11
sha256:ff3edbeb6a97f2ecc56bd8f4fabc10e12085ccba7d8d2f38fc7f7e4b508acffa

	 -m:提交的描述信息
	 -a:指定镜像作者
	 6f42765a2a30：容器ID
	 runoob/ubuntu:v11: 指定要创建的目标镜像名

我们可以使用 docker images 命令来查看我们的新镜像

## 构建镜像

	Dockerfile文件
	
	FROM    centos:6.7
	MAINTAINER      Fisher "fisher@sudops.com"

	RUN     /bin/echo 'root:123456' |chpasswd
	RUN     useradd runoob
	RUN     /bin/echo 'runoob:123456' |chpasswd
	RUN     /bin/echo -e "LANG=\"en_US.UTF-8\"" >/etc/default/local
	EXPOSE  22
	EXPOSE  80
	CMD     /usr/sbin/sshd -D

- 创建一个Dockerfile，用一组指令告诉docker如何构建我们的镜像
- 每一个指令都会在镜像上创建一个新的层，每一个指令的前缀都必须是大写的
- FROM，指定使用哪个镜像源
- RUN 指令告诉docker 在镜像内执行命令，安装了什么
- 在build中每一层的临时容器ID，都可以通过docker ps看得到
- docker build -f dockerfile -t 目标镜像名 .
	 - -t：指定要创建的目标镜像名
	 - -f：Dockerfile的名称（默认为'PATH / Dockerfile'）
	 - . ：Dockerfile 文件所在目录，可以指定Dockerfile 的绝对路径
- docker tag 镜像id  REPOSITORY:TAG
	- 为镜像添加一个新的标签，会多出来一个镜像

# 网络端口映射

- docker run --help
	- -P :是容器内部端口随机映射到主机的高端口
	- -p : 是容器内部端口绑定到指定的主机端口(主机ip:端口:容器内端口)
		- docker run -d -p 192.168.1.30:5001:5000 training/webapp python app.py
		- 指定容器内绑定的端口协议(默认是tcp，还有udp)(主机ip:端口:容器内端口/协议)
	- --name：给容器命名，不指定docker会自动对它进行命名
	- -v：给容器挂载数据卷 (主机文件或目录:容器内文件或目录)，挂了之后可以相互的同步数据
		 - docker run -d -P --name rongqiming training/webapp python app.py
- docker port 容器id
	- 查看容器的端口绑定情况

# docker安装第三方应用

- docker search 镜像名
	- 查找需要的镜像
	- search查找出来的镜像，没有显示版本号。需要知道的话去https://hub.docker.com/ 搜索镜像的tag
- docker pull 找到的镜像名
	- 下载镜像到本地


# 部分命令说明

## 容器生命周期管理
- run
	- 创建一个新的容器并运行一个命令
	- http://www.runoob.com/docker/docker-run-command.html
	
- start/stop/restart
	- 启动/停止/重启容器
	
- kill
	- 杀掉一个运行中的容器
	
- rm
	- 删除一个或多少容器
	
- pause/unpause
	- 暂停/恢复容器中所有进程
	
- create
	- 创建一个新的容器但不启动它
	
- exec
	- 在运行的容器中执行命令

## 容器操作

- ps
	- 列出容器
	
- inspect 
	- 获取容器/镜像的元数据
	
- top
	- 查看容器中运行的进程信息，支持 ps 命令参数
	
- attach
	- 连接到正在运行中的容器,容器必须正在运行(与screen命令的attach类似)
	
- events
	- 从服务器获取实时事件
	
- logs
	- 获取容器的日志
	
- wait
	- 阻塞运行直到容器停止，然后打印出它的退出代码
	
- export 
	- 将指定容器保存成 tar 归档文件
	
- port
	- 列出指定的容器的端口映射，或者查找将PRIVATE_PORT NAT到面向公众的端口

## 容器rootfs命令

- cp
	- 用于容器与主机之间的数据拷贝
	
- commit
	- 从容器创建一个新的镜像
	
- diff
	- 检查容器里文件结构的更改

## 镜像仓库

- login/logout
	-  登陆到一个Docker镜像仓库，如果未指定镜像仓库地址，默认为官方仓库 Docker Hub
	
- pull
	- 从镜像仓库中拉取或者更新指定镜像,pull本地存在的镜像:tag进行更新操作
	
- push
	- 将本地的镜像上传到镜像仓库,要先登陆到镜像仓库
	
- search
	- 从Docker Hub查找镜像,没有显示版本号。需要知道的话去https://hub.docker.com/ 搜索镜像的tag

## 本地镜像管理

- images
	- 列出本地镜像
	- -a :列出本地所有的镜像（含中间映像层，默认情况下，过滤掉中间映像层）
	
- rmi
	- 删除本地一个或多少镜像
	
- tag
	- 标记本地镜像，将其归入某一仓库
	
- build
	- 命令用于使用 Dockerfile 创建镜像
	- http://www.runoob.com/docker/docker-build-command.html
	
- history
	- 查看指定镜像的创建历史
	
- save
	- 将指定镜像保存成 tar 归档文件
	- import从归档文件中创建镜像
	
- import 
	- 从归档文件中创建镜像

## info|version

- info
	- 显示 Docker 系统信息，包括镜像和容器数
	
- version
	- 显示 Docker 版本信息

# 参考
- http://www.runoob.com/docker/docker-command-manual.html
- http://www.cxyteam.com/2017/06/01/docker%E5%85%A5%E9%97%A8/
