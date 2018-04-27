**cpu**

	mpstat -P ALL
	ps -eo pcpu,pid,user,args | sort -k 1 -r | head -10
	sar -u 2 5

**memory**

	vmstat -a
	free
	pmap -d PID

**disk**

	iostat -xtc 5 3
	df -h
	df -i (防止iNode用完了导致磁盘不能写)
	占用空间最多的文件或者目录

**network**

	sar -n DEV 1 4
	netstat -ntpl
	ss -s
	iptraf
	tcpdump

**system**

	strace -p PID
	lsof -p PID

**特定进程内运行的线程**

	# top输出某个特定进程<pid>并检查该进程内运行的线程状况
	top -H -p <PID>

**port是否被占用**

	netstat -antp | grep 80
	lsof -i:80

**工具**

	# yum install htop
	htop
	# yum install glances
	glances