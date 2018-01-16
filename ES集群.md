	之前我们在A机器上已经搭建了ELK,为了保证服务的高可用,我们需要在B机器上也搭建下ELK,组成集群。两台机器能互相ping通,在同一个网段中。
	A: 10.111.11.120     B: 10.111.11.122
	我们采用单播的方式来进行集群中机器的查找，因为 elasticsearch 已经尽量帮我们做好了集群相关的工作，只要保证 cluster.name 一致，就可以自动发现。另外，我们调大了超时的间隔和互相 ping 发送的频率以及重试次数，防止某台机器在 Full GC 的时候因未能及时响应而造成的连锁反应

**搭建ELK**

	参考：https://github.com/youngperson/blog/labels/%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%90%E7%BB%B4%E4%B9%8B%E6%97%A5%E5%BF%97%E7%B3%BB%E7%BB%9F

**ES配置**

	# vi /etc/elasticsearch/elasticsearch.yml
	机器A
	 cluster.name: QscLog
	 node.name: logNode1
	 bootstrap.memory_lock: true
	 network.host: 10.111.11.120
	 # 这里 discovery.zen.ping.unicast.hosts 中只需要填写原有集群中任意一台(除自身)机器的地址即可
	 discovery.zen.ping.unicast.hosts: ["10.111.11.122"]
	 discovery.zen.fd.ping_timeout: 120s
	 discovery.zen.fd.ping_retries: 6
	 discovery.zen.fd.ping_interval: 30s

	机器B
	 cluster.name: QscLog
	 node.name: logNode2
	 bootstrap.memory_lock: true
	 network.host: 10.111.11.122
	 # 这里 discovery.zen.ping.unicast.hosts 中只需要填写原有集群中任意一台(除自身)机器的地址即可
	 discovery.zen.ping.unicast.hosts: ["10.111.11.120"]
	 discovery.zen.fd.ping_timeout: 120s
	 discovery.zen.fd.ping_retries: 6
	 discovery.zen.fd.ping_interval: 30s

	启动B机器的ES服务
	systemctl start elasticsearch
	
	重启A机器的ES服务
	systemctl restart elasticsearch

**ES测试**

	在集群中的机器上使用 curl http://10.111.11.122:9200/_cluster/health 来查看集群状态

**output->es集群**

	之前的output不需要改动,ES的集群之间会去同步数据
	可以在访问的B机器上kinaba看到和A机器一样的数据

**Nginx集群**

	把A和B机器的kinaba做个集群
	# vi /etc/nginx/conf.d/kibana_upstream.conf
	
	upstream kinaba_server {
			#ip_hash;
			server 10.111.11.122:5601 weight=1;
			server 10.111.11.120:5601 weight=1;
	}

	server
	{
		listen 9698;
		location / {
			proxy_redirect off;
			proxy_set_header Host $host;
			proxy_set_header X-Real-IP $remote_addr;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			proxy_pass http://kinaba_server;
		}
		access_log /var/log/nginx/kibana_upstream.log;
	}

