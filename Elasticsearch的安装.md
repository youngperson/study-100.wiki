**介绍**

Elasticsearch是一个实时分布式搜索和分析引擎。它让你以前所未有的速度处理大数据成为可能。
它用于全文搜索、结构化搜索、分析以及将这三者混合使用。

Elasticsearch是一个基于Apache Lucene(TM)的开源搜索引擎。无论在开源还是专有领域，Lucene可以被认为是迄今为止最先进、性能最好的、功能最全的搜索引擎库。
但是，Lucene只是一个库。想要使用它，你必须使用Java来作为开发语言并将其直接集成到你的应用中，更糟糕的是，Lucene非常复杂，你需要深入了解检索的相关知识来理解它是如何工作的。
Elasticsearch也使用Java开发并使用Lucene作为其核心来实现所有索引和搜索的功能，但是它的目的是通过简单的RESTful API来隐藏Lucene的复杂性，从而让全文搜索变得简单。

**安装**

1.安装官方最新版本的Java [www.java.com](http://www.java.com "www.java.com")，在centos下可以使用	
	
	yum -y install java-1.8.0-openjdk*
	java -version	#查看Java的版本

2.安装elasticsearch，你可以从 [elasticsearch.org/download](https://www.elastic.co/downloads/elasticsearch "elasticsearch.org/download") 下载最新版本的Elasticsearch。

	curl -L -O https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/zip/elasticsearch/2.4.0/elasticsearch-2.4.0.zip
	unzip elasticsearch-2.4.0.zip
	cd  elasticsearch-2.4.0.zip

3.安装Marvel
Marvel是Elasticsearch的管理和监控工具，在开发环境下免费使用。它包含了一个叫做Sense的交互式控制台，使用户方便的通过浏览器直接与Elasticsearch进行交互。
Marvel是一个插件，可在Elasticsearch目录中运行以下命令来下载和安装。

	sudo /usr/local/src/elasticsearch-2.4.0/bin/plugin install license --verbose   #安装
	sudo /usr/local/src/elasticsearch-2.4.0/bin/plugin install marvel-agent  --verbose   #安装
	echo 'marvel.agent.enabled: false' >> ./config/elasticsearch.yml  #禁用Marvel监控

**测试**

	#添加用户组elsearch=========
	groupadd elsearch
	#添加用户elsearch=========
	useradd elsearch -g elsearch -p elasticsearch
	#更改/usr/local/src/elasticsearch-2.4.0的所属组和用户
	chown -R elsearch:elsearch /usr/local/src/elasticsearch-2.4.0
	#切换用户=========
	su elsearch && cd /usr/local/src/elasticsearch-2.4.0/
	#在前台运行Elasticsearch,不能以root用户运行会报错。如果想在后台以守护进程模式运行,添加-d参数。
	/usr/local/src/elasticsearch-2.4.0/bin/elasticsearch 

	#打开另一个终端进行测试,可以看到json串。
        #如果elasticsearch启动了多个得kill掉保证只有1个,不然会影响实验。
        #说明你的ELasticsearch集群已经启动并且正常运行，接下来我们可以开始各种实验了
	curl 'http://localhost:9200/?pretty'