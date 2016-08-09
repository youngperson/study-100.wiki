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