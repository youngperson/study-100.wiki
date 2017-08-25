1、Logstach收集nginx日志

	1.安装Nginx
	# yum install nginx

------------


	2.Nginx改成json格式输出
	# vi /etc/nginx/nginx.conf
	# http段加如下信息(日志位置根据业务自行调整)
		log_format json '{ "@timestamp": "$time_local", '
			 '"@fields": { '
			 '"remote_addr": "$remote_addr", '
			 '"remote_user": "$remote_user", '
			 '"body_bytes_sent": "$body_bytes_sent", '
			 '"request_time": "$request_time", '
			 '"status": "$status", '
			 '"request": "$request", '
			 '"request_method": "$request_method", '
			 '"http_referrer": "$http_referer", '
			 '"body_bytes_sent":"$body_bytes_sent", '
			 '"http_x_forwarded_for": "$http_x_forwarded_for", '
			 '"http_user_agent": "$http_user_agent" } }';
		access_log  /var/log/nginx/access_json.log  json;


------------

	3.运行Nginx
	# systemctl start nginx


2、编写收集Nginx的访问日志

	1. 编写收集Nginx日志的配置，写入node4的Redis中
	# 把logstash的收集配置文件都统一放该目录下
	# 在需要收集日志的机器上安装logstash
	# cd /etc/logstash/conf.d/
	# vi  nginx.conf
	input {
		file {
			type => "access_nginx"
			path => "/var/log/nginx/access_json.log"
        }
	}
	
	output {
		redis {
			host => "192.168.44.13"
			port=> 6379
			data_type => "list"
			key => "access_nginx_log"
		   }
	}

2、运行

	# /opt/logstash/bin/logstash -f /etc/logstash/conf.d/nginx.conf &

3、测试

	浏览器访问后看数据