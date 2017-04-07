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
https://www.ruby-lang.org/zh_cn/downloads/
#ruby -v,版本需大于1.9.2否则报错,源码方式安装ruby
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
```

**使用**



