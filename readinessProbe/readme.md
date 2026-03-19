misc/k8s/demo 
➜ cd readinessProbe 

k8s/demo/readinessProbe 
➜ ls
1.pod.yaml

k8s/demo/readinessProbe 
➜ kubectl create -f 1.pod.yaml 
pod/pod-1 created

k8s/demo/readinessProbe 
➜ kubectl get pod --show-labels                   
NAME    READY   STATUS    RESTARTS   AGE   LABELS
pod-1   1/1     Running   0          5s    app=myapp

k8s/demo/readinessProbe 
➜ cp -a 1.pod.yaml 2.pod.yaml

k8s/demo/readinessProbe 
➜ vim 2.pod.yaml               

k8s/demo/readinessProbe took 45s 
➜ kubectl create -f 2.pod.yaml 
error: error parsing 2.pod.yaml: error converting YAML to JSON: yaml: line 8: found a tab character that violates indentation

k8s/demo/readinessProbe 
❯ vim 2.pod.yaml              

k8s/demo/readinessProbe took 1m26s 
➜ vim 2.pod.yaml

k8s/demo/readinessProbe took 17s 
➜ kubectl create -f 2.pod.yaml
pod/pod-2 created

k8s/demo/readinessProbe 
➜ kubectl get pod --show-labels
NAME    READY   STATUS    RESTARTS   AGE     LABELS
pod-1   1/1     Running   0          3m58s   app=myapp
pod-2   1/1     Running   0          18s     app=myapp,version=v1

k8s/demo/readinessProbe 
➜ kubectl create svc -h
Create a service using a specified subcommand.

Aliases:
service, svc

Available Commands:
  clusterip      Create a ClusterIP service
  externalname   Create an ExternalName service
  loadbalancer   Create a LoadBalancer service
  nodeport       Create a NodePort service

Usage:
  kubectl create service [flags] [options]

Use "kubectl create service <command> --help" for more information about a given
command.
Use "kubectl options" for a list of global command-line options (applies to all
commands).

k8s/demo/readinessProbe 
➜ kubectl create svc clusterip myapp --tcp=80:80
service/myapp created

k8s/demo/readinessProbe 
➜ kubectl get svc
NAME         TYPE        CLUSTER-IP        EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   192.168.194.129   <none>        443/TCP   26h
myapp        ClusterIP   192.168.194.152   <none>        80/TCP    17s

k8s/demo/readinessProbe 
➜ kubectl get pod --show-labels                 
NAME    READY   STATUS    RESTARTS   AGE   LABELS
pod-1   1/1     Running   0          14m   app=myapp
pod-2   1/1     Running   0          10m   app=myapp,version=v1

k8s/demo/readinessProbe 
➜ curl 192.168.194.152
www.xinxianghf.com | hello MyAPP | version v1.0

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
pod-2

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
pod-2

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
pod-2

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
pod-1


k8s/demo/readinessProbe took 3s 
➜ cp -a 2.pod.yaml 3.pod.yaml

k8s/demo/readinessProbe 
➜ vim 3.pod.yaml 

k8s/demo/readinessProbe took 41s 
➜ kubectl create -f 3
error: the path "3" does not exist

k8s/demo/readinessProbe 
❯ kubectl create -f 3.pod.yaml 
pod/pod-3 created

k8s/demo/readinessProbe 
➜ kubectl get pod
NAME    READY   STATUS    RESTARTS   AGE
pod-1   1/1     Running   0          18m
pod-2   1/1     Running   0          14m
pod-3   1/1     Running   0          11s



------ 就绪探测 http get 
k8s/demo/readinessProbe took 36s 
➜ vim 4.pod.yaml

k8s/demo/readinessProbe took 20s 
➜ kubectl create -f 4.pod.yaml
pod/rediness-httpget-pod created

k8s/demo/readinessProbe 
➜ kubectl get pod             
NAME                   READY   STATUS    RESTARTS   AGE
pod-1                  1/1     Running   0          95m
pod-2                  1/1     Running   0          92m
pod-3                  1/1     Running   0          77m
rediness-httpget-pod   0/1     Running   0          11s

k8s/demo/readinessProbe 
➜ kubectl get pod --show-labels
NAME                   READY   STATUS    RESTARTS   AGE   LABELS
pod-1                  1/1     Running   0          96m   app=myapp
pod-2                  1/1     Running   0          92m   app=myapp,version=v1
pod-3                  1/1     Running   0          78m   app=test,version=v1
rediness-httpget-pod   0/1     Running   0          33s   app=myapp,env=test

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
pod-2

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
pod-2

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
pod-1

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
pod-2

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
pod-1

k8s/demo/readinessProbe 
➜ kubectl describe pod rediness-httpget-pod
Name:             rediness-httpget-pod
Namespace:        default
Priority:         0
Service Account:  default
Node:             orbstack/198.19.249.2
Start Time:       Fri, 01 Aug 2025 13:45:16 +0800
Labels:           app=myapp
                  env=test
Annotations:      <none>
Status:           Running
IP:               192.168.194.17
IPs:
  IP:  192.168.194.17
  IP:  fd07:b51a:cc66:a::11
Containers:
  readiness-httpget-container:
    Container ID:   docker://7ac82f0ecc1c09d9a55d9d8367a1bf8b3bdca0bf0f247e13ac954d9c6af0fa95
    Image:          wangyanglinux/myapp:v1.0
    Image ID:       docker-pullable://wangyanglinux/myapp@sha256:77d7ec4cd4c00f79304ee9e53ca3d72e0aba22fbaf7a86797528649e3fc66e41
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Fri, 01 Aug 2025 13:45:16 +0800
    Ready:          False
    Restart Count:  0
    Readiness:      http-get http://:80/index1.html delay=1s timeout=1s period=3s #success=1 #failure=3
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-czdvx (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       False 
  ContainersReady             False 
  PodScheduled                True 
Volumes:
  kube-api-access-czdvx:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason     Age                    From               Message
  ----     ------     ----                   ----               -------
  Normal   Scheduled  2m44s                  default-scheduler  Successfully assigned default/rediness-httpget-pod to orbstack
  Normal   Pulled     2m44s                  kubelet            Container image "wangyanglinux/myapp:v1.0" already present on machine
  Normal   Created    2m44s                  kubelet            Created container readiness-httpget-container
  Normal   Started    2m44s                  kubelet            Started container readiness-httpget-container
  Warning  Unhealthy  104s (x22 over 2m43s)  kubelet            Readiness probe failed: HTTP probe failed with statuscode: 404

k8s/demo/readinessProbe 
➜ kubectl exec -it rediness-httpget-pod -- /bin/bash
rediness-httpget-pod:/# cd /usr/local/nginx/html/
rediness-httpget-pod:/usr/local/nginx/html# echo "wangyang daociyiyou" >> index1.html
rediness-httpget-pod:/usr/local/nginx/html# ls
50x.html       hostname.html  index.html     index1.html
rediness-httpget-pod:/usr/local/nginx/html# exit
exit

k8s/demo/readinessProbe took 1m19s 
➜ kubectl describe pod rediness-httpget-pod         
Name:             rediness-httpget-pod
Namespace:        default
Priority:         0
Service Account:  default
Node:             orbstack/198.19.249.2
Start Time:       Fri, 01 Aug 2025 13:45:16 +0800
Labels:           app=myapp
                  env=test
Annotations:      <none>
Status:           Running
IP:               192.168.194.17
IPs:
  IP:  192.168.194.17
  IP:  fd07:b51a:cc66:a::11
Containers:
  readiness-httpget-container:
    Container ID:   docker://7ac82f0ecc1c09d9a55d9d8367a1bf8b3bdca0bf0f247e13ac954d9c6af0fa95
    Image:          wangyanglinux/myapp:v1.0
    Image ID:       docker-pullable://wangyanglinux/myapp@sha256:77d7ec4cd4c00f79304ee9e53ca3d72e0aba22fbaf7a86797528649e3fc66e41
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Fri, 01 Aug 2025 13:45:16 +0800
    Ready:          True
    Restart Count:  0
    Readiness:      http-get http://:80/index1.html delay=1s timeout=1s period=3s #success=1 #failure=3
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-czdvx (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  kube-api-access-czdvx:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason     Age                     From               Message
  ----     ------     ----                    ----               -------
  Normal   Scheduled  4m49s                   default-scheduler  Successfully assigned default/rediness-httpget-pod to orbstack
  Normal   Pulled     4m49s                   kubelet            Container image "wangyanglinux/myapp:v1.0" already present on machine
  Normal   Created    4m49s                   kubelet            Created container readiness-httpget-container
  Normal   Started    4m49s                   kubelet            Started container readiness-httpget-container
  Warning  Unhealthy  3m49s (x22 over 4m48s)  kubelet            Readiness probe failed: HTTP probe failed with statuscode: 404

k8s/demo/readinessProbe 
➜ kubectl get pod                                   
NAME                   READY   STATUS    RESTARTS   AGE
pod-1                  1/1     Running   0          100m
pod-2                  1/1     Running   0          97m
pod-3                  1/1     Running   0          82m
rediness-httpget-pod   1/1     Running   0          5m3s

k8s/demo/readinessProbe 
➜ kubectl describe pod rediness-httpget-pod
Name:             rediness-httpget-pod
Namespace:        default
Priority:         0
Service Account:  default
Node:             orbstack/198.19.249.2
Start Time:       Fri, 01 Aug 2025 13:45:16 +0800
Labels:           app=myapp
                  env=test
Annotations:      <none>
Status:           Running
IP:               192.168.194.17
IPs:
  IP:  192.168.194.17
  IP:  fd07:b51a:cc66:a::11
Containers:
  readiness-httpget-container:
    Container ID:   docker://7ac82f0ecc1c09d9a55d9d8367a1bf8b3bdca0bf0f247e13ac954d9c6af0fa95
    Image:          wangyanglinux/myapp:v1.0
    Image ID:       docker-pullable://wangyanglinux/myapp@sha256:77d7ec4cd4c00f79304ee9e53ca3d72e0aba22fbaf7a86797528649e3fc66e41
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Fri, 01 Aug 2025 13:45:16 +0800
    Ready:          True
    Restart Count:  0
    Readiness:      http-get http://:80/index1.html delay=1s timeout=1s period=3s #success=1 #failure=3
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-czdvx (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  kube-api-access-czdvx:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason     Age                     From               Message
  ----     ------     ----                    ----               -------
  Normal   Scheduled  5m13s                   default-scheduler  Successfully assigned default/rediness-httpget-pod to orbstack
  Normal   Pulled     5m13s                   kubelet            Container image "wangyanglinux/myapp:v1.0" already present on machine
  Normal   Created    5m13s                   kubelet            Created container readiness-httpget-container
  Normal   Started    5m13s                   kubelet            Started container readiness-httpget-container
  Warning  Unhealthy  4m13s (x22 over 5m12s)  kubelet            Readiness probe failed: HTTP probe failed with statuscode: 404

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html                
pod-1

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
pod-2

k8s/demo/readinessProbe 
➜ curl 192.168.194.152/hostname.html
rediness-httpget-pod




