在目标服务器上安装Inotify-tools工具，实时触发rsync进行同步到其它机器上，inotify是一种强大的、细粒度的、异步的文件系统事件监控机制。

**查看服务器内核是否支持inotify**

	# ll /proc/sys/fs/inotify   #有三条信息输出，如果没有表示不支持。
	
1. /proc/sys/fs/inotify/max_queued_evnets表示调用inotify_init时分配给inotify instance中可排队的event的数目的最大值，超出这个值的事件被丢弃，但会触发IN_Q_OVERFLOW事件。
2. /proc/sys/fs/inotify/max_user_instances表示每一个real user ID可创建的inotify instatnces的数量上限。
3. /proc/sys/fs/inotify/max_user_watches表示每个inotify instatnces可监控的最大目录数量。如果监控的文件数目巨大，需要根据情况，适当增加此值的大小。

**安装inotify-tools**

inotify-tools是为linux下inotify文件监控工具提供的一套C的开发接口库函数，同时还提供了一系列的命令行工具，这些工具可以用来监控文件系统的事件。 inotify-tools是用c编写的，除了要求内核支持inotify外，不依赖于其他。inotify-tools提供两种工具，一是inotifywait，它是用来监控文件或目录的变化，二是inotifywatch，它是用来统计文件系统访问的次数。

	# yum install make  gcc gcc-c++  #安装编译工具
	# cd /usr/local/src/
	# wget http://pkgs.fedoraproject.org/repo/pkgs/inotify-tools/inotify-tools-3.14.tar.gz/b43d95a0fa8c45f8bab3aec9672cf30c/inotify-tools-3.14.tar.gz #安装包下载
	# tar zxvf inotify-tools-3.14.tar.gz #解压
	# cd inotify-tools-3.14
	# ./configure --prefix=/usr/local/inotify  #配置
	# make  #编译
	# make install  #安装,安装好后的命令在/usr/local/inotify/bin/目录下


