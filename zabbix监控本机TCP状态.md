**1、配置Agent**

	# vi /etc/zabbix/zabbix_agentd.conf
	Include=/etc/zabbix/zabbix_agentd.d/*.conf
	UnsafeUserParameters=1			#启用自定义key

	# mkdir /etc/zabbix/scripts #存放监控的Shell脚本

**2、编写shell脚本**

	# cd /etc/zabbix/scripts
	# vi tcp_status.sh

------------


	#!/bin/bash
	################################
	# $Name:         tcp_status.sh
	# $Version:      v1.0
	# $Function:     TCP Status
	# $Description:  Monitor TCP Service Status
	#################################
	[ $# -ne 1 ] && echo "Usage:CLOSE-WAIT|CLOSED|CLOSING|ESTAB|FIN-WAIT-1|FIN-WAIT-2|LAST-ACK|LISTEN|SYN-RECV SYN-SENT|TIME-WAIT" && exit 1
	tcp_status_fun(){
		TCP_STAT=$1
		ss -ant | awk 'NR>1 {++s[$1]} END {for(k in s) print k,s[k]}' > /tmp/ss.txt
		TCP_STAT_VALUE=$(grep "$TCP_STAT" /tmp/ss.txt | cut -d ' ' -f2)
		if [ -z "$TCP_STAT_VALUE" ];then
			TCP_STAT_VALUE=0
		fi
		echo $TCP_STAT_VALUE
	}
	tcp_status_fun $1;


------------


	添加执行的权限
	# chmod +x tcp_status.sh

**3、添加到zabbix中去执行**

	# cat /etc/zabbix/zabbix_agentd.d/tcp.conf
	UserParameter=tcp_status[*],/bin/bash /etc/zabbix/scripts/tcp_status.sh "$1"

**3-1、重启zabbix-agent**

	# systemctl restart  zabbix-agent


**3-2、测试Agent是否能获取到值**

	# zabbix_get -s 192.168.44.10 -k tcp_status[ESTAB]

**4、在web界面中添加**

	1、创建tcp连接模板
	配置--->模板--->创建模板
	# 创建一个叫做：TCP Connection Status的模板
	
	2、创建应用集
	配置--->主机--->应用集--->创建应用集
	# 创建一个叫做：TCP的应用集
	
	3、创建监控项
	配置--->主机(启用目标机器)---->监控项--->创建监控项(右上角)
	# 监控项创建起来还是很快的，因为你创建完一个之后，就可以采取点进去克隆的方式，然后就是复制$1要传递的TCP状态去覆盖然后一点添加就可以了



![](https://github.com/youngperson/study-100/blob/master/image/tcp_status.png)

	4、创建图形
	配置--->主机--->图形--->创建图形
	# 然后我是做了下微调，我把ESTABLISHED、LISTEN、TIME-WAIT这种会比较关注而且基本经常数值是变动的状态值放到了图形的最下面，然后用比较深的颜色标注了出来，把基本没啥数的状态丢到了上面的一坨

![](https://github.com/youngperson/study-100/blob/master/image/create_image.png)

	5、主机关联模板
	配置--->主机群组--->主机名称--->选择模板
	所有主机批量关联模板和单个主机单独添加关联模板，把这个TCP链接的模板关联上就可以了。

	6、查看效果
	监测中--->图形--->选择我们的模板
	
