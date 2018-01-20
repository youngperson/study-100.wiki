
- Kibana 是为 Elasticsearch 设计的开源分析和可视化平台。你可以使用 Kibana 来搜索，查看存储在 Elasticsearch 索引中的数据并与之交互。你可以很容易实现高级的数据分析和可视化，以图表的形式展现出来。

1、部署Kibana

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

	2.1推荐安装新版本的
	https://www.elastic.co/guide/en/kibana/current/rpm.html


------------



	3.添加kibana的yum仓库
	# vim /etc/yum.repos.d/kibana.repo
	[kibana-4.5]
	name=Kibana repository for 4.5.x packages
	baseurl=http://packages.elastic.co/kibana/4.5/centos
	gpgcheck=1
	gpgkey=http://packages.elastic.co/GPG-KEY-elasticsearch
	enabled=1


------------

	4.安装kibana
	# yum install -y kibana

2.1、配置Kibana

	# vi  /opt/kibana/config/kibana.yml
	server.port: 5601   #访问端口
	server.host: "192.168.44.10"  #允许访问主机(建议内网)
	elasticsearch.url: "http://192.168.44.10:9200" #es地址
	kibana.index: ".kibana"

2.2、运行Kibana 

	# systemctl start kibana

2.2.1、访问kibana_url：http://es-mon-1:5601/

3、创建kibana索引（创建之前得先装logstash，把数据给ES才行）
