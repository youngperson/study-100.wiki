# 准备工作

环境是centos7

1. 192.168.0.101    master     bj-vpc-k8s-test-master-1
2. 192.168.0.102    master    bj-vpc-k8s-test-master-2
3. 192.168.0.103    master    bj-vpc-k8s-test-master-3
4. 192.168.0.104    worker    bj-vpc-k8s-test-node-1

# 修改hostname

- kubectl get nodes中的name和hostname一致
- hostnamectl set-hostname hostname
- 把hostname设置为准备工作中设定的

# 关闭防火墙、关闭swap

	# systemctl stop firewalld
	# systemctl disable firewalld
	
	# setenforce 0
	# sed -i "s/^SELINUX=enforcing/SELINUX=disabled/g" /etc/selinux/config
	
	# swapoff -a
	# sed -i 's/.*swap.*/#&/' /etc/fstab

# 安装docker

	# yum install docker -y
	# systemctl enable docker
	# systemctl start docker
	# sysemctl restart docker

ps：通过systemctl status docker -l查看docker是否正常运行着

# 安装kubelet kubeadm kubectl

```shell 
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
EOF

# yum install -y kubelet kubeadm kubectl
```

# 部署k8s的master节点

```shell
# vi  kubeadm.yaml

apiVersion: kubeadm.k8s.io/v1alpha3
kind: InitConfiguration
controllerManagerExtraArgs:
  horizontal-pod-autoscaler-use-rest-clients: "true"
  horizontal-pod-autoscaler-sync-period: "10s"
  node-monitor-grace-period: "10s"
apiServerExtraArgs:
  runtime-config: "api/all=true"
kubernetesVersion: "v1.12.3"

- horizontal-pod-autoscaler-use-rest-clients: "true”，这意味着，将来部署的 kube-controller-manager 能够使用自定义资源（Custom Metrics）进行自动水平扩展
- "v1.12.3"就是 kubeadm 帮我们部署的 Kubernetes 版本号

# kubeadm init --config kubeadm.yaml

- 如果遇到images因为翻墙的原因拉不下来，请网上找个镜像源进行拉取
- https://my.oschina.net/u/2306127/blog/2960666


- 安装的结果如下
Your Kubernetes master has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

You can now join any number of machines by running the following on each node
as root:

  kubeadm join 192.168.0.101:6443 --token 1wlyct.l97ut1kcq4js7n93 --discovery-token-ca-cert-hash sha256:4a3146bb7b5dd96d0e5b07bfeddb9a6490dd83af5913fbf13722470bb272ec4f

- 说明： kubeadm join 命令，就是用来给这个 Master 节点添加更多工作节点（Worker）的命令。我们在后面部署 Worker 节点的时候马上会用到它
```


## 配置kubectl命令

	# mkdir -p $HOME/.kube
	# sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
	# sudo chown $(id -u):$(id -g) $HOME/.kube/config
	
	# 说明：Kubectl默认会使用这个目录下的授权信息访问k8s集群。如果不这么做的话，我们每次都需要通过 export KUBECONFIG 环境变量告诉 kubectl 这个安全配置文件的位置。
	
	# kubectl命令补全：http://www.cnblogs.com/blablablabla/p/9646232.html

## 查看master节点的状态

```shell
[root@bj-vpc-k8s-test-master-1 ~]# kubectl get nodes
NAME                       STATUS     ROLES    AGE   VERSION
bj-vpc-k8s-test-master-1   NotReady   master   18m   v1.12.3

- 利用describe命令进行排查NotReady的原因(因为还没部署网络插件)

[root@bj-vpc-k8s-test-master-1 ~]#  kubectl describe node bj-vpc-k8s-test-master-1

NotReady message:docker: network plugin is not ready: cni config uninitialized

- Kube-system是k8s项目预留的系统pod工作目录,namespace是k8s划分不同工作空间的单位

[root@bj-vpc-k8s-test-master-1 ~]# kubectl get  pods -n kube-system
NAME                                               READY   STATUS              RESTARTS   AGE
coredns-576cbf47c7-s7nnl                           0/1     Pending             0          22m
coredns-576cbf47c7-t745n                           0/1     ContainerCreating   0          22m
etcd-bj-vpc-k8s-test-master-1                      1/1     Running             0          21m
kube-apiserver-bj-vpc-k8s-test-master-1            1/1     Running             0          21m
kube-controller-manager-bj-vpc-k8s-test-master-1   1/1     Running             0          21m
kube-proxy-8dlqv                                   1/1     Running             0          22m
kube-scheduler-bj-vpc-k8s-test-master-1            1/1     Running             0          21m
```

### 部署网络插件

在 Kubernetes 项目“一切皆容器”的设计理念指导下，部署网络插件非常简单，只需要执行一句 kubectl apply 指令，部署完之后再去查看node和kube-system下的状态(node变为了ready状态、kube-system下的pod都running了)
```shell
[root@bj-vpc-k8s-test-master-1 ~]#  kubectl apply -f https://git.io/weave-kube-1.6
serviceaccount/weave-net created
clusterrole.rbac.authorization.k8s.io/weave-net created
clusterrolebinding.rbac.authorization.k8s.io/weave-net created
role.rbac.authorization.k8s.io/weave-net created
rolebinding.rbac.authorization.k8s.io/weave-net created
daemonset.extensions/weave-net created
```

# 部署k8s的worker节点

Kubernetes 的 Worker 节点跟 Master 节点几乎是相同的，它们运行着的都是一个 kubelet 组件。唯一的区别在于，在 kubeadm init 的过程中，kubelet 启动后，Master 节点上还会自动运行 kube-apiserver、kube-scheduler、kube-controller-manger 这三个系统 Pod。

- 登陆bj-vpc-k8s-test-node-1机器执行下面的步骤
- 第零不，关闭防火墙、关闭swap
- 第一步，在所有 Worker 节点上执行“安装 kubeadm 和 Docker”一节的所有步骤。
- 第二步，执行部署 Master 节点时生成的 kubeadm join 指令
- 第三步，根据describe的提示去worker几点上拉取相应的镜像


添加之后去master机器上查看，其它机器上需要操作kubectl命令的话，参考配置kubectl命令,拷贝配置文件
```shell
[root@bj-vpc-k8s-test-master-1 ~]# kubectl get nodes
NAME                       STATUS     ROLES    AGE     VERSION
bj-vpc-k8s-test-master-1   Ready      master   38m     v1.12.3
bj-vpc-k8s-test-node-1     NotReady   <none>   2m52s   v1.12.3
```


# 部署dashborad可视化插件

```shell
[root@bj-vpc-k8s-test-master-1 ~]# kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/recommended/kubernetes-dashboard.yaml
secret/kubernetes-dashboard-certs unchanged
serviceaccount/kubernetes-dashboard unchanged
role.rbac.authorization.k8s.io/kubernetes-dashboard-minimal unchanged
rolebinding.rbac.authorization.k8s.io/kubernetes-dashboard-minimal unchanged
deployment.apps/kubernetes-dashboard unchanged
service/kubernetes-dashboard unchanged
```

# 部署容器存储插件

```shell
[root@bj-vpc-k8s-test-master-1 ~]# kubectl apply -f https://raw.githubusercontent.com/rook/rook/master/cluster/examples/kubernetes/ceph/operator.yaml
namespace/rook-ceph-system created
customresourcedefinition.apiextensions.k8s.io/clusters.ceph.rook.io created
customresourcedefinition.apiextensions.k8s.io/filesystems.ceph.rook.io created
customresourcedefinition.apiextensions.k8s.io/objectstores.ceph.rook.io created
customresourcedefinition.apiextensions.k8s.io/objectstoreusers.ceph.rook.io created
customresourcedefinition.apiextensions.k8s.io/pools.ceph.rook.io created
customresourcedefinition.apiextensions.k8s.io/volumes.rook.io created
clusterrole.rbac.authorization.k8s.io/rook-ceph-cluster-mgmt created
role.rbac.authorization.k8s.io/rook-ceph-system created
clusterrole.rbac.authorization.k8s.io/rook-ceph-global created
clusterrole.rbac.authorization.k8s.io/rook-ceph-mgr-cluster created
serviceaccount/rook-ceph-system created
rolebinding.rbac.authorization.k8s.io/rook-ceph-system created
clusterrolebinding.rbac.authorization.k8s.io/rook-ceph-global created
deployment.apps/rook-ceph-operator created


[root@bj-vpc-k8s-test-master-1 ~]#  kubectl apply -f https://raw.githubusercontent.com/rook/rook/master/cluster/examples/kubernetes/ceph/cluster.yaml
namespace/rook-ceph created
serviceaccount/rook-ceph-osd created
serviceaccount/rook-ceph-mgr created
role.rbac.authorization.k8s.io/rook-ceph-osd created
role.rbac.authorization.k8s.io/rook-ceph-mgr-system created
role.rbac.authorization.k8s.io/rook-ceph-mgr created
rolebinding.rbac.authorization.k8s.io/rook-ceph-cluster-mgmt created
rolebinding.rbac.authorization.k8s.io/rook-ceph-osd created
rolebinding.rbac.authorization.k8s.io/rook-ceph-mgr created
rolebinding.rbac.authorization.k8s.io/rook-ceph-mgr-system created
rolebinding.rbac.authorization.k8s.io/rook-ceph-mgr-cluster created
cluster.ceph.rook.io/rook-ceph created

```

# 问题

- 最大的问题就是镜像因为背墙，我们可以找国内存在的镜像。然后tag重命名一下。

- 调试多使用describe

- Master 节点相比worker节点上还会自动运行 kube-apiserver、kube-scheduler、kube-controller-manger 这三个系统 Pod。所以master上kube-system上除了这3个。其它的也都需要安装下

