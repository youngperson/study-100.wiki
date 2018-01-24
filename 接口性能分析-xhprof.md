**安装**

	GitHub https://github.com/longxinH/xhprof
	
	# cd /usr/local/src
	# git clone https://github.com/longxinH/xhprof.git
	# cd xhprof/extension/
	# phpize
	# ./configure
	# make && make install

**修改配置文件**

	# vi /etc/php.ini
	extension=/usr/lib64/php/modules/xhprof.so

**使用**

	重启PHP
	