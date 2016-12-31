**cacti是什么**

Cacti 是一个使用 RRDtool 引擎的基于网页的 PHP/MySql 图形解决方案。

Classically, 它可以使用 SNMP 来绘制网络带宽。但事实上，也可以通过 snmp，shell 或者 perl 脚本来绘制很多不同的图形。在 屏幕截图 部分，你可以浏览使用 Cacti 可以绘制的图形的种类。 
Cacti 的优势在于它可以非常容易地被安装和使用。你不需要称为一个专家或是花费大量的时间来配置它。 甚至一个初学者都可以很快的使用它。 在非常活跃的 Cacti 论坛，你可以和其他用户共享 "Cacti 模板"， 它可以节约你的很多时间。你可以非常简单的添加插件到 Cacti 并结合其它一些免费的工具例如 ntop或者 php weathermap。我们的意见是，这是最好的 RRDtool 前端。
要了解更多关于使用 Cacti 的信息，参考非常好的 Cacti 手册。 

RRDtool 是一个由瑞士人 Tobi Oeticker 开发的程序，他也是著名的 MRTG 的创建者。 
RRDtool 是使用 "C" 程序语言开发的，它保存收到的数据到 ".rrd" 文件。 
".rrd" 文件里的记录的数量将永远不会增加，这就意味着旧的记录将被经常移除。这意味着人们可以获得最近日志数据的精确图形，也可以获得基于旧数据的模糊图形。默认的，你可以有每天，每周，每月和每年的图形。 
一些通过 MRTG 的 RRDtool 的优点是：

- 它很快速。 
- 它可以使用负值。 
- 它可以在一个图形里使用多个数据源。 
- 生成的图形具有很高的可定制性。 
- 它可以被很多不同的前端，例如 Cacti，所使用。 
- RRDtool 记录被保存在 .rrd 文件里并保持同样的大小而不会增加。 

**lnmp下安装cacti**

更换镜像源

	mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup
	wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-6.repo
	yum clean all && yum makecache

安装依赖包

	#安装snmp和rrdtool（cacti绘图需要rrdtool）
	yum groupinstall "SNMP Support"  
	yum install net-snmp-devel  
	yum install rrdtool* 

配置net-snmp

	vi /etc/snmp/snmpd.conf
	#把view    systemview    included   .1.3.6.1.2.1.1修改为
	view    systemview    included   .1.3.6.1.2.1

测试net-snmp

	service snmpd start
	snmpwalk -v 1 -c public localhost .1.3.6.1.2.1.1.1.0
	#SNMPv2-MIB::sysDescr.0 = STRING: Linux vagrant-centos65.vagrantup.com 2.6.32-431.3.1.el6.x86_64 #1 SMP Fri Jan 3 21:39:27 UTC 2014 x86_64

下载cacti

	cd /usr/local/src
	wget http://www.cacti.net/downloads/cacti-0.8.8b.tar.gz
	tar xzf cacti-0.8.8b.tar.gz
	mv cacti-0.8.8b /vagrant/cacti
	cd /vagrant/cacti

导入数据

	mysql -uroot -p
	create database cacti
	use cacti
	source /vagrant/cacti/cacti.sql

配置include/config.php

	$database_type = "mysql";
	$database_default = "cacti";
	$database_hostname = "localhost";
	$database_username = "cactiuser";
	$database_password = "cactipassword";

	/* load up old style plugins here */
	$plugins = array();
	//$plugins[] = 'thold';

	/*
	   Edit this to point to the default URL of your Cacti install
	   ex: if your cacti install as at http://serverip/cacti/ this
	   would be set to /cacti/
	*/
	$url_path = "/cacti/";

	/* Default session name - Session name must contain alpha characters */
	#$cacti_session_name = "Cacti";

设置目录权限

	useradd cactiuser
	chown -R cactiuser rra/ log/


配置计划任务

	echo "*/5 * * * * cactiuser php /vagrant/cacti/poller.php > /dev/null 2>&1">>/etc/crontab
	安装crontab:
	yum install vixie-cron
	yum install crontabs
	service crond restart

完成cacti的安装

	0) 配置项目
	1) 在浏览器中输入：http://www.yourdomain.com/cacti/
	默认用户名：admin 密码：admin
	2) 更改密码
	3）设置cacti用到的命令路径



参考文章

- https://www.centos.bz/2012/01/cacti-install-tutorials/