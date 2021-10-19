## 又一个细节

### 如果一个Pod使用HostNetwork时，它的DNS配置是怎样的呢？

答：使用HostNetwork的Pod的DNS配置与主机相同。下面进行一个小实验，证明一下。
1. 首先，确定环境信息。我们看下当前集群的DNS服务器地址以及Pod部署节点的DNS配置。
```
# kubectl -n kube-system get service/kube-dns
NAME       TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)                  AGE
kube-dns   ClusterIP   10.96.0.10   <none>        53/UDP,53/TCP,9153/TCP   23d

# cat /etc/resolv.conf
nameserver 127.0.0.53
search openstacklocal
options timeout:1 single-request-reopen
```
2. 部署一个简单的Pod：nginx-hostnetwork。
```
apiVersion: v1
kind: Pod
metadata:
  name: nginx-hostnetwork
spec:
  hostNetwork: true
  containers:
    - name: nginx-host-network
      image: nginx
      ports:
        - containerPort: 80
          hostPort: 80
```
3. 查看该Pod的DNS配置。
```
# kubectl exec nginx-hostnetwork -- cat /etc/resolv.conf
nameserver 100.125.3.250
nameserver 100.125.1.250
search openstacklocal
```
4. 可以看到，此时Pod内的DNS配置确实不是集群的CoreDNS的服务地址，这也就意味着这个Pod是无法使用域名访问集群中的其他服务的。
此时，如果开发者需要这个Pod可以访问集群中的其他服务时，要怎么办呢？很简单，只需要为这个Pod添加一个DNS的配置字段即可。
```

apiVersion: v1
kind: Pod
metadata:
  name: nginx-hostnetwork
spec:
  hostNetwork: true
  # 添加如下dnsPolicy策略即可
  dnsPolicy: ClusterFirstWithHostNet
  containers:
    - name: nginx-host-network
      image: nginx
      ports:
        - containerPort: 80
          hostPort: 80
```
再看这个Pod的DNS配置，可以发现，已经是集群的CoreDNS服务地址了。
```
kubectl exec nginx-hostnetwork -- cat /etc/resolv.conf
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local openstacklocal
options ndots:5
```
相关参考资料：https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#PodSpec