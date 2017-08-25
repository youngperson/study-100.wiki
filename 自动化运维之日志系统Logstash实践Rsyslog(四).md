1、Logstach收集rsyslog日志

	1.修改rsyslog.conf配置文件(本机ip)
	# vi /etc/rsyslog.conf
	*.* @@192.168.44.12:514
	# systemctl restart rsyslog

	2. 编写收集rsyslog日志的配置，写入node4的Redis中
	# 把logstash的收集配置文件都统一放该目录下
	# cd /etc/logstash/conf.d/
	# vi syslog.conf
	input {
		syslog {
			type => "system_rsyslog"
			host => "192.168.44.12"
			port => 514
			}
	}
	
	output {
		redis {
			host => "192.168.44.13"
			port=> 6379
			data_type => "list"
			key => "system_rsyslog"
		   }
	}

2、运行

	如果需要前台查看测试结果，在syslog.conf配置文件中output加入如下
	stdout {
		codec => "rubydebug"
	}

	# /opt/logstash/bin/logstash -f /etc/logstash/conf.d/syslog.conf &

3、测试

	 kill一些进程或者reboot会产生一些系统日志，然后去消息队列中看数据有增长