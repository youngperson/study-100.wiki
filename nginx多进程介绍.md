**进程模型**

- nginx是多进程模型，一个master进程和多个worker进程
- master进程主要是管理worker进程
	- 接收来自外界的信号
	- 向各个worker进程发信号
	- 监控worker进程的运行状态
	- 当worker进程退出后可以(异常情况)，会自动重启worker进程
- worker进程主要处理网络事件，各个worker进程之间是相互独立的
- 一个请求只能在一个worker进程中处理
- worker进程个数一般为机器CPU核数

**进程控制**

- nginx的进程控制主要是通过master来做的
	- 手动发信号，比如kill -HUP pid
	- 自动发送信号，比如./nginx -s reload用以启动一个新的Nginx进程

**网络事件**

- nginx采用异步非阻塞方式来处理网络事件，类似libevent
- master进程先创建好创建好需要listen的socket后，在fork出多个worker进程，这样每个work进程都可以去accept这个socket。
- 当一个client连接到来的时候，所有accept的work进程都会接受到通知，但只有一个进程可以accept成功，其它的会accept失败。
- nginx提供了一把共享锁accept_mutex来保证同一个时刻只有一个work进程在accept连接，从而解决惊群问题。
- 当一个worker进程accept这个连接后，就开始读取请求，解析请求，处理请求，产生数据后，在返回给客户端，最后断开连接，这个一个完整的请求就结束了


------------


- 参考资料
	- https://blog.csdn.net/yusiguyuan/article/details/40924415
	- https://blog.csdn.net/qiangqiang_blog/article/details/45648835