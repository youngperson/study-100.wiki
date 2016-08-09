**webbench**

webbench是一枚强大得可以的压力测试工具，它最多可以模拟3万个并发连接去测试网站的负载能力，个人感觉要比Apache自带的ab压力测试工具好，安装使用也特别方便。

安装：

    # yum install ctags*  #依赖安装
    # wget http://blog.zyan.cc/soft/linux/webbench/webbench-1.5.tar.gz
    # tar -zxvf webbench-1.5.tar.gz
    # cd webbench-1.5
    # make && sudo make install

用法：

	# webbench -c 并发数 -t 运行测试时间 URL
	# webbench -c 5000 -t 120 http://www.9douyu.com/
	# webbench --help


------------

**ab**

ab是Apache自带的压力测试工具，非常小巧，可惜的是在mac下面表现不佳，跳动太大，而且还会出现 apr_socket_recv: Connection reset by peer (54) 的错误。ab想说爱你不容易呀，不过Linux下还是比较稳定的，所以还是来说说用法吧。

安装：

	yum install httpd-tools

用法：

	ab -c 并发数 -n 请求数 URL
	ab -c 1000 -n 10000  http://www.9douyu.com/
	ab --help

------------

**siege**

siege是我解决ab该死的 apr_socket_recv: Connection reset by peer (54) 错误时发现的一个好工具，不得不说这工具真心好，用法和webbench一样，但是信息全面很多。

安装：

	# wget http://download.joedog.org/siege/siege-4.0.2.tar.gz
	# tar zxvf siege-4.0.2.tar.gz
	# cd siege-4.0.2
	# ./configure --prefix=/usr/local/siege --mandir=/usr/local/man
	# make && make install 

用法：
	
	# /usr/local/siege/bin/siege -c 并发数 -t 运行测试时间 URL
	# /usr/local/siege/bin/siege -c 1000 -t 5s http://www.9douyu.com/

这里要注意的是-t后面的时间要带单位，s表示秒，如果不带，就是分钟，分钟的单位，还是挺长的，所以要注意一下。