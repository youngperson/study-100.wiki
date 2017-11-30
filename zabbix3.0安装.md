**1、安装lnmp环境**

    # yum install -y gcc glibc gcc-c++ prce-devel openssl-devel pcre-devel
    
    # yum install zlib-devel libxml2-devel libjpeg-devel libjpeg-turbo-devel libiconv-devel -y
    
    # yum install freetype-devel libpng-devel gd-devel libcurl-devel libxslt-devel libxslt-devel -y
    
    # rpm -qa zlib-devel libxml2-devel libjpeg-devel libjpeg-turbo-devel libiconv-devel freetype-devel libpng-devel gd-devel libcurl-devel libxslt-devel
    
    # yum install -y nginx php php-fpm
    把php-fpm的用户和组改为和nginx的一样
    # vi /etc/php-fpm.d/www.conf
    # systemctl restart php-fpm
	# systemctl restart nginx

	安装MySQL
	# yum install mysql  mysql-devel
	# wget http://dev.mysql.com/get/mysql-community-release-el7-5.noarch.rpm
	# rpm -ivh mysql-community-release-el7-5.noarch.rpm
	# yum install mysql-community-server
	# systemctl start mysqld

**2、安装Zabbix服务**

	# rpm -ivh http://repo.zabbix.com/zabbix/3.0/rhel/7/x86_64/zabbix-release-3.0-1.el7.noarch.rpm
	# rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-ZABBIX
	# yum install zabbix-server-mysql zabbix-web-mysql zabbix-get zabbix-agent

**2-1、修改文件属主和属组**

	zabbix的rpm包里默认编译apache为文件拥有者，把httpd服务替换为nginx服务，相应文件的拥有者需要进行对应的更改。
	# ll /etc/zabbix/
	# chown nginx:nginx /etc/zabbix/web/
	# ll -d /var/log/php-fpm
	# chown nginx /var/log/php-fpm
	# ll -d /var/lib/php/session
	# chown root:nginx /var/lib/php/session/
	
	把zabix运行的文件拷贝一份
	# cp -r /usr/share/zabbix /var/www
	# chown nginx:nginx -R /var/www/zabbix

**3、修改php配置**

	# sed -i 's/^user = .*/user = nginx/' /etc/php-fpm.d/www.conf
	# sed -i 's/^group = .*/group = nginx/' /etc/php-fpm.d/www.conf
	
	# sed -i 's/^;date.timezone =/date.timezone = Asia\/Shanghai/' /etc/php.ini
	# sed -i 's/^post_max_size =.*/post_max_size = 16M/' /etc/php.ini
	# sed -i 's/^max_execution_time =.*/max_execution_time = 300/' /etc/php.ini
	# sed -i 's/^max_input_time =.*/max_input_time = 300/' /etc/php.ini

**4、创建数据库**

	# systemctl restart php-fpm nginx mysqld
	# mysql -uroot -p
	CREATE DATABASE zabbix DEFAULT CHARACTER SET utf8 COLLATE utf8_bin;
	GRANT ALL ON zabbix.* TO 'zabbix'@'%' IDENTIFIED BY 'zabbix';
	quit


**4-1、导入zabbix数据**

	# cd /usr/share/doc/zabbix-server-mysql-3.0.13/
	# zcat create.sql.gz | mysql -uroot -p zabbix
	可以登录MySQL查看下

**5、配置nginx虚拟主机**

	# vi /etc/nginx/conf.d/zabbix.conf
	
	server {
		root /var/www/zabbix;
		server_name zabbix_test.com;
		index index.php index.html;
		access_log   /var/log/nginx/access_zabbix.log;
		error_log   /var/log/nginx/error_zabbix.log;

		location ~ \.php$ {
			fastcgi_pass 127.0.0.1:9000;
			fastcgi_index index.php;
			fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
			include fastcgi_params;
			fastcgi_buffer_size 128k;
			fastcgi_buffers 4 256k;
			fastcgi_busy_buffers_size 256k;
		}
	}

	yum安装的nginx服务，主配置文件里有server项配置，需要进行注销。
	# cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
	# sed -i '38,57s/^/#/' /etc/nginx/nginx.conf

**6、启动全部服务**

	# systemctl restart mysqld php-fpm nginx zabbix-server
	# rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-7


**安装zabbix-web界面**

	# 通过 http://zabbix_test.com/ 访问，默认用户名/密码：Admin/zabbix

------------



**Zabbix Agent安装,监控机器**

	# rpm -ivh http://repo.zabbix.com/zabbix/3.0/rhel/7/x86_64/zabbix-release-3.0-1.el7.noarch.rpm
	# rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-7
	# yum install zabbix-agent

**Zabbix Agent配置修改**

	# vi /etc/zabbix/zabbix_agentd.conf
	Server=192.168.44.10

	ServerActive=192.168.44.10

	Hostname=api-client01

**启用Zabbix Agent**

	# systemctl start zabbix-agent


------------

**Zabbix-Get的使用**

	Zabbix-Get是Zabbix中的一个应用程序，用于Zabbix-Server到Zabbix-Agent的数据获取，通常可以用来测试Agent的配置是否正确。
	测试 Agent 配置
	# zabbix_get -s 192.168.44.10 -k system.uname


------------

**zabbix用户忘记密码**

	# select userid, alias, name, passwd from users;
	# update users set passwd=md5('zabbix') where userid='1';



------------

**zabbix中文界面**

	把zh_CN所在行的false改为true
	# vi +55 /var/www/zabbix/include/locales.inc.php
	在网页版的个人中心选择语言为中文


------------

**zabbix启动失败**

	查看zabbix的配置文件，看了下错误日志说是连接不上MySQL
	# tail -f /var/log/zabbix/zabbix_server.log /var/log/zabbix/zabbix_agentd.log
	# vi /etc/zabbix/zabbix_server.conf
	LogFile=/var/log/zabbix/zabbix_server.log

	修改zabbix_server.conf中的DBUser=root
	或者给MySQL添加个用户zabbix
