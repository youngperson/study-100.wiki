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

