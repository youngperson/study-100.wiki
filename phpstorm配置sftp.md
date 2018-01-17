**phpstorm配置**

	需要把本机的公钥给到代码服务器，不然同步不过去的。
	打开phpstorm Tools->Deployment->configruation



![](https://github.com/youngperson/study-100/blob/master/experiment/sftp/1.jpeg)


![](https://github.com/youngperson/study-100/blob/master/experiment/sftp/2.jpeg)



	Tools->Deployment->option
	设置每次保存的时候触发提交代码

![](https://github.com/youngperson/study-100/blob/master/experiment/sftp/3.jpeg)



**问题**

	本机的编辑器不能连通sftp  但是本机的命令能连接上sftp

	原因：编辑器可能需要去缓存中拿秘钥  没拿到所以连接不上
	# 把专用密钥添加到 ssh-agent 的高速缓存中就可以解决问题
	ssh-add ~/.ssh/id_rsa
	# 查看ssh-agent中的密钥
	ssh-add -l
