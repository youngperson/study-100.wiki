	# /etc/init.d/mysql stop    #停止mysql数据库
	# mysqld_safe --user=mysql --skip-grant-tables --skip-networking & #跳过权限检查启动MySQL
	# mysql -u root     #使用root登录mysql数据库，前面已经跳过检查权限了，不需要输入密码
	# use mysql;         #系统数据库mysql
	# update user set password=PASSWORD('qq543842005') where user='root';  #更新root用户密码
	# flush privileges;  #刷新权限
	# quit    #退出mysql
	# /etc/init.d/mysql restart   #重启mysql
	# mysql -u root -p    #输入新密码进行登录

mysql5.7以上，以上方法不适用。