**常用的命令**

	# 查看当前机器中运行的docker
	sudo docker ps
	
	# 查看当前机器中全部的docker
	sudo docker pa -a
	
	# 基于某个镜像去创建一个docker
	sudo docker run --d --name php7-elk 镜像名称
	
	# 停止某个docker
	sudo docker stop php7-elk
	
	# 启动某个docker
	sudo docker start php7-elk
	
	# 登录到某个docker中去
	sudo docker exec -it php7-elk bash
	
	# 退出登录上的docker
	exit
	
	# 查看docker的信息
	sudo docker info
	
	# 容器日志
	docker logs  容器id
	
	# 获取docker容器的IP
	sudo docker inspect php7-elk | grep IPAddress
	
	# 删除某个docker
	sudo docker -f 容器名字
	
	# 外网机器对docker进行端口映射(只能在创建的时候就做好对应)
	# 本机IP121.40.175.176 是基于镜像centos-7-php7去创建一个叫php7-elk的容器,端口映射规则是8697->8080、8698->8081、8699->8082
	sudo docker run --name php7-elk -d -p 121.40.175.176:8697:8080  -p 121.40.175.176:8698:8081 -p 121.40.175.176:8699:8082  centos-7-php7
	

**反向代理**

	登录容器php7-elk,因为我们做了端口的映射
	访问外网IP:端口->容器中的端口
	vi /etc/nginx/conf.d/elk_proxy.conf
	
	server
	{
		listen 8080;
		location / {
			proxy_redirect off;
			proxy_set_header Host $host;
			proxy_set_header X-Real-IP $remote_addr;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			proxy_pass http://10.111.11.120:9200;
		}
		access_log /var/log/nginx/debug.log;
	}
	server
	{
		listen 8081;
		location / {
			proxy_redirect off;
			proxy_set_header Host $host;
			proxy_set_header X-Real-IP $remote_addr;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			proxy_pass http://10.111.11.120:5601;
		}
		access_log /var/log/nginx/debug2.log;
	}

