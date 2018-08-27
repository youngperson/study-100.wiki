# 00-集群规划

###  高可用集群所需节点的配置

- 部署节点------x1 : 运行这份 ansible 脚本的节点
- etcd节点------x3 : 注意etcd集群必须是1,3,5,7...奇数个节点
- master节点----x2 : 根据实际集群规模可以增加节点数，需要额外规划一个master VIP(虚地址)
- lb节点--------x2 : 负载均衡节点两个，安装 haproxy+keepalived
- node节点------x3 : 真正应用负载的节点，根据需要提升机器配置和增加节点数

生产环境使用建议一个节点只是一个角色，这里演示环境将节点绑定多个角色。项目预定义了3个例子，请修改后完成适合你的集群规划。

自己测试的时候(Mac机器为部署节点、etcd1个、master1个、lb1个、node1个)

### 节点信息(测试)

|  节点名称 | Ip  |
| ------------ | ------------ |
|  deploy |  本机Mac作部署节点 |
|  etcd |  192.168.66.10  |
|  master | 192.168.66.20   |
|  lb |   192.168.66.30    |
|  node |    192.168.66.40 |


### 1.基础系统配置(建议)

- 可以选择最小化安装Ubuntu 16.04 server或者CentOS 7 Minimal
- 配置好基础的网络、更新源、SSH登陆
- 推荐内存2G/硬盘30G以上

### 2.在每个节点安装依赖的工具

```shell
# 文档中脚本默认均以root用户执行
# 安装 epel 源并更新
yum install epel-release -y
yum update
# 安装python
yum install python -y
```

### 3.在部署节(deploy)点上安装好ansible等相关的工具

- 我这边测试的时候是用Mac做部署节点

```shell
# CentOS 7
yum install git python-pip -y
# pip安装ansible(国内如果安装太慢可以直接用pip阿里云加速)
#pip install pip --upgrade
#pip install ansible
pip install pip --upgrade -i http://mirrors.aliyun.com/pypi/simple/ --trusted-host mirrors.aliyun.com
pip install --no-cache-dir ansible -i http://mirrors.aliyun.com/pypi/simple/ --trusted-host mirrors.aliyun.com
```

#### 3-1.在部署(deploy)节点配置免密码登陆其它节点

- ssh-keygen -t rsa -b 2048 回车 回车 回车
- ssh-copy-id $IPs #$IPs为所有节点地址包括自身，按照提示输入yes 和root密码

