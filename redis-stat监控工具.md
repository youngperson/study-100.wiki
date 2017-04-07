**redis-stat简介**

	Redis-stat。这个gem是一个用Ruby写成的，用于对Redis进行监控。
	此gem本身基于Redis的INFO命令封装而成。
	通常来说，不会像基于MONITOR命令的监控工具一样，对Redis本身有性能上的影响。
	我们只需要在一台机器上安装redis-stat，就可在这台机器上监控所有的redis实例当前时间的数据信息。

**功能**

	一方面可以像vmstat一样，把状态信息从终端输出。
	另一方面也可以通过基于嵌入式的web server使用dashboard页面查看状态信息。


**redis-stat安装**

1). redis-stat安装系统要求：

```shell
https://www.ruby-lang.org/en/news/2017/03/28/ruby-2-2-7-released/
#ruby -v,版本需大于1.9.2否则报错,源码方式安装ruby2.2.7版本
#which ruby
#yum install rubygems
#which gem
#gem -v
```

2). 安装

```shell
#cd /home/
#yum install git
#git clone https://github.com/junegunn/redis-stat.git
#cd /home/redis-stat/bin
#./redis-stat --help
#有个报错,no such file to load -- redis-stat (LoadError),需要安装
#gem install redis-stat
#遇到问题看https://github.com/rubygems/rubygems/issues/1668
```

**使用**

```shell
#cd /home/redis-stat/bin
#./redis-stat --help
#运行, ./redis-stat  redis实例  --server --verbose  1
#./redis-stat localhost:6380  --server=web端的端口号 --verbose  1
#当设置--server选项之后，redis-stat会在后台启动一个嵌入式的web server(默认端口号：63790)，可以让你在浏览器中监控Redis。
#这个需要设置服务器的端口和ip访问规则的权限
```

```shell
redis-stat
redis-stat 1
redis-stat 1 10
redis-stat --verbose
redis-stat localhost:6380 1 10
redis-stat localhost localhost:6380 localhost:6381 5
redis-stat localhost localhost:6380 1 10 --csv=/tmp/output.csv --verbose
```

	usage: redis-stat [HOST[:PORT] ...] [INTERVAL [COUNT]]

		-a, --auth=PASSWORD             设置密码
		-v, --verbose                   显示更多信息
			--style=STYLE               输出编码类型: unicode|ascii
			--no-color                  取消ANSI颜色编码
			--csv=OUTPUT_CSV_FILE_PATH  以CSV格式存储结果
			--es=ELASTICSEARCH_URL      把结果发送到 ElasticSearch: [http://]HOST[:PORT][/INDEX]
			--server[=PORT]             运行redis-stat的web server (默认端口号: 63790)
			--daemon                    使得redis-stat成为进程。必须使用 --server 选项      
			--version                   显示版本号
			--help                      显示帮助信息


