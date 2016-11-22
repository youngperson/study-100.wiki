**Scrapy介绍**

Scrapy 使用了 Twisted 异步网络库来处理网络通讯，包含了以下组件：

- 引擎，用来处理整个系统的数据流处理，触发事务。
- 调度器，用来接受引擎发过来的请求，压入队列中，并在引擎再次请求的时候返回。
- 下载器，用于下载网页内容，并将网页内容返回给蜘蛛。
- 蜘蛛，蜘蛛是主要干活的，用它来制订特定域名或网页的解析规则。
- 项目管道，负责处理有蜘蛛从网页中抽取的项目，他的主要任务是清晰、验证和存储数据。当页面被蜘蛛解析后，将被发送到项目管道，并经过几个特定的次序处理数据。
- 下载器中间件，位于Scrapy引擎和下载器之间的钩子框架，主要是处理Scrapy引擎与下载器之间的请求及响应。
- 蜘蛛中间件，介于Scrapy引擎和蜘蛛之间的钩子框架，主要工作是处理蜘蛛的响应输入和请求输出。
- 调度中间件，介于Scrapy引擎和调度之间的中间件，从Scrapy引擎发送到调度的请求和响应。

使用Scrapy可以很方便的完成网上数据的采集工作，它为我们完成了大量的工作，而不需要自己费大力气去开发。

**安装Python和各种依赖**

Scrapy 目前最新版本为1.2，该版本需要 python 2.7，故需要先安装 python 2.7。这里我使用 centos 服务器来做测试，因为系统自带了 python ，需要先检查 python 版本。

	python -V   #2.6.6

升级版本到2.7：

	wget http://python.org/ftp/python/2.7.6/Python-2.7.6.tar.xz
	tar xf Python-2.7.6.tar.xz
	cd Python-2.7.6
	./configure --prefix=/usr/local --enable-unicode=ucs4 --enable-shared LDFLAGS="-Wl,-rpath /usr/local/lib"
	make && make altinstall
	#建立软连接，使系统默认的 python指向 python2.7
	mv /usr/bin/python /usr/bin/python2.6.6 
	ln -s /usr/local/bin/python2.7 /usr/bin/python 
	
	#再次查询Python的版本
	python -V  #2.7.6

**安装依赖**

使用 wget 的方式来安装 setuptools :

	wget https://bootstrap.pypa.io/ez_setup.py -O - | python

**安装 zope.interface**

	easy_install zope.interface

**安装 twisted**

Scrapy 使用了 Twisted 异步网络库来处理网络通讯，故需要安装 twisted。
安装 twisted 前，需要先安装 gcc：

	yum install gcc -y
	yum install python-devel -y
	easy_install twisted
	#如果出现异常：error: Not a recognized archive type: /tmp/easy_install-tVwC5O/Twisted-14.0.0.tar.bz2
	
	#换种安装twisted的方式
	wget https://pypi.python.org/packages/source/T/Twisted/Twisted-14.0.0.tar.bz2#md5=9625c094e0a18da77faa4627b98c9815
	tar -vxjf Twisted-14.0.0.tar.bz2
	cd Twisted-14.0.0
	python setup.py install
 

**解决CentOS中python升级之后yum无法使用的问题**

- yum调用了python，他的启动程序/usr/bin/yum就是一个python脚本 
- yum是不兼容 Python 2.7的，所以yum不能正常工作，我们需要指定 yum 的Python版本 
- 将文件/usr/bin/yum头部的 #!/usr/bin/python 
- 改成#!/usr/bin/python2.6.6

**安装 pyOpenSSL**

	yum install libffi libffi-devel openssl-devel -y
	easy_install pyOpenSSL

**安装 Scrapy**

	yum install libxml2 libxslt libxslt-devel -y
	#安装可能特别慢,尝试换个镜像源
	easy_install scrapy

**easy_install镜像源慢的问题**

使用easy_install和pip可以让python的模块的安装和管理变得非常方便。我一般在新的Linux系统上，先easy_install pip然后就用pip安装其他的模块了。 不过，在国内用官方的[pypi源](https://pypi.python.org/simple "pypi源")一般比较慢，甚至偶尔会直接连接timeout，所以很有必要使用pypi的国内镜像。

1. 命令行安装时临时使用pypi镜像，即：添加 -i https://pypi.tuna.tsinghua.edu.cn/simple 参数即可


	[easy_install 命令行]
	
	easy_install -i https://pypi.tuna.tsinghua.edu.cn/simple pip
	
	[pip install 命令行]
	
	pip install -i https://pypi.tuna.tsinghua.edu.cn/simple lxml


2. 设置easy_install和pip的配置文件，永久设置pypi镜像源，命令行就不用-i参数了
easy_install的配置文件 ~/.pydistutils.cfg 在其中添加如下配置：


	[easy_install]
	
	index_url = https://pypi.tuna.tsinghua.edu.cn/simple


pip的配置文件 ~/.pip/pip.conf （可能需要创建.pip目录及pip.conf文件），在其中添加如下配置：

	[global]
	index-url = https://pypi.tuna.tsinghua.edu.cn/simple
