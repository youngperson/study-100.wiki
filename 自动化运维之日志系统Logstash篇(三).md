

logstash收集日志基本流程: input-->codec-->filter-->codec-->output 
1. input:从哪里收集日志。 
2. filter:发出去前进行过滤 
3. output:输出至Elasticsearch或Redis消息队列 
4. codec:输出至前台，方便边实践边测试 
5. 数据量不大日志按照月来进行收集

1、部署Logstash

	1.安装Java
	# yum install java
	# java -version
	openjdk version "1.8.0_141"
	OpenJDK Runtime Environment (build 1.8.0_141-b16)
	OpenJDK 64-Bit Server VM (build 25.141-b16, mixed mode)


------------

	2.下载并安装GPG key
	# rpm --import https://packages.elastic.co/GPG-KEY-elasticsearch


------------

2.1推荐安装新版本
	https://www.elastic.co/guide/en/logstash/current/installing-logstash.html#package-repositories



------------



	3.添加logstash的yum仓库
	# vi /etc/yum.repos.d/logstash.repo
	[logstash-2.3]
	name=Logstash repository for 2.3.x packages
	baseurl=https://packages.elastic.co/logstash/2.3/centos
	gpgcheck=1
	gpgkey=https://packages.elastic.co/GPG-KEY-elasticsearch
	enabled=1


------------

	4.安装
	# yum install -y logstash

2、配置Logstash

	配置文件/etc/init.d/logstash

3、测试

	通常使用rubydebug方式前台输出展示以及测试
	# /opt/logstash/bin/logstash -e 'input { stdin {} } output { stdout{codec => rubydebug} }'
	hello word  #输入
	{
		   "message" => "hello Word",
		  "@version" => "1",
		"@timestamp" => "2017-08-24T09:51:28.725Z",
			  "host" => "localhost.localdomain"
	}
	
