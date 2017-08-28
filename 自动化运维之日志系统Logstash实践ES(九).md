1、Logstach日志整合

	1.将所有需要收集的日志写入一个配置文件,直接把收集的数据写入ES(适合日志数量不大，没有Redis)。
	# cd /etc/logstash/conf.d
	vi input_file_output_es.conf

	input {
	#system
		syslog {
			type => "system_rsyslog"
			host => "192.168.44.12"
			port => 514
			}
	#java
		file {
			type => "elasticsearch"
			path => "/var/log/elasticsearch/elk-cluter.log"
			codec => multiline {
			pattern => "^\["
			negate => true
			what => "previous"
				}
			}
	#nginx
		file {
			type => "access_nginx"
			path => "/var/log/nginx/access_json.log"
			}
	#tcp
		tcp {
			type => "tcp"
			host => "192.168.44.12"
			port => 6666
			mode => "server"
		}
	}
	output {
	#多行文件判断
		if [type] == "system_rsyslog" {
			 elasticsearch {
				hosts => ["192.168.44.10:9200","192.168.44.11:9200", "192.168.44.12:9200"]
				index => "system_rsyslog_%{+YYYY.MM.dd}"
				}
			}

		if [type] == "elasticsearch" {
			 elasticsearch {
				hosts => ["192.168.44.10:9200","192.168.44.11:9200", "192.168.44.12:9200"]
				index => "access_es_%{+YYYY.MM.dd}"
				}
			}

		if [type] == "access_nginx" {
			 elasticsearch {
				hosts => ["192.168.44.10:9200","192.168.44.11:9200", "192.168.44.12:9200"]
				index => "access_nginx_%{+YYYY.MM.dd}"
				}
			}

		if [type] == "tcp" {
			 elasticsearch {
				hosts => ["192.168.44.10:9200","192.168.44.11:9200", "192.168.44.12:9200"]
				index => "tcp_log_%{+YYYY.MM.dd}"
				}
			}
	}

------------


	2.运行
	# /opt/logstash/bin/logstash -f /etc/logstash/conf.d/input_file_output_es.conf &

------------


	3.测试
	制造点数据,查看node1上的监控工具和kibana，并创建索引
	创建的kibana索引和配置文件中的index保持一致才行
	logstash中的index => "tcp_log_%{+YYYY.MM.dd}" 对应着kinaba的[tcp_log_]YYYY.MM.DD