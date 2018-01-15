**logstash->kafka**

	让我们回想一下之前的架构，数据量较少的时候我们是直接logstash把日志数据给到es、或者是logstash把日志数据给Redis，Redis在给到es，最终再由kinbana展示出来。前者es一旦挂掉，可能就会丢失数据了。后者redis的性能没有kafka的好。
	于是，我们考虑利用 Kafka 作为缓冲区，第一步就是让 Logstash 把日志发送到 Kafka，这里 Logstash 相当于 producer。
	在日志服务器上把kafka启动好，创建好topic。
	
	进入需要收集日志的服务器，cd /etc/logstash/conf.d/
	vi log_to_kafka.conf
	
		input {
			file {
					type => "error_log"
					# 确定需要检测的文件
					path => [ "/var/log/*.log", "/var/log/messages", "/var/log/syslog", "/var/log/apt", "/var/log/fsck", "/var/log/faillog"]
				}
		}

		output {
			if [type] == "error_log" {
				# 输出到 Kafka，topic 名称为 logs，地址为默认的端口号
				kafka {
					topic_id => "logs"
					bootstrap_servers => "IP:9092"
				}
			}
		}
	}


**kafka->es**

	vi input_kafka_output_es.conf
	
		input {
		  kafka {
			type => "error_log"
			bootstrap_servers => "IP:9092"
			topics => ["logs"]
		  }
		}
		
		output {
			if [type] == "error_log" {
				 elasticsearch {
					hosts => ["10.111.11.120:9200"]
					index => "error_log_%{+YYYY.MM.dd}"
				}
			}
		}

**测试**

	先把数据打入kafka，然后用kafka自带的消费命令去查看有无数据进入
	查看kinbana看kafka的数据有没有进入到es