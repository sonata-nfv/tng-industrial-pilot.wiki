# Connecting the digital twin

Once [NS1 and NS2 are deployed in Kubernetes](https://github.com/sonata-nfv/tng-industrial-pilot/wiki/Deploying-the-service-on-Kubernetes), how to connect the digital twin (DT) from the outside? Similar to how you would connect a real, physical machine.

## Walkthrough

Assumption: NS1 and NS2, in particular the MDC, are already deployed in Kubernetes.

### Start minikube/microk8s with a custom port range

To export the MDC's Samba ports externally, we're using a Kubernetes [`NodePort`](https://kubernetes.io/docs/concepts/services-networking/service/#nodeport), which exposes the service on the cluster node's IP. The problem is that, by default, the original port numbers are mapped to random numbers in the range 30000-32767. But here we have to keep the original Samba port numbers (see [ref](https://unix.stackexchange.com/a/301240/203270), [ref](https://serverfault.com/a/131226/367927), and [ref](https://serverfault.com/a/60612/367927))!

The workaround is to a) set fixed `nodePorts` in the Kubernetes `NodePort` service description and b) to [start minikube/microk8s with a custom port range](https://itnext.io/running-asp-net-core-on-minikube-ad69472c4c95) that includes [the ports that we want to expose](#Important-MDC-and-DT-ports):

```
# important: make sure that these ports don't conflict with sth else running on the machine!
minikube start --extra-config=apiserver.service-node-port-range=137-445
```

### Start NS1 and NS2

Start NS1 and NS2 as described [here](https://github.com/sonata-nfv/tng-industrial-pilot/wiki/Deploying-the-service-on-Kubernetes):

```bash
$ cd k8s
$ kubectl apply -f ns1
$ kubectl apply -f ns2
```

Afterwards, the MDC's service should look like this:

```bash
$ kubectl get services ns2-mdc-service
NAME              TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)                                           AGE
ns2-mdc-service   NodePort   10.103.129.140   <none>        139:139/TCP,445:445/TCP,137:137/UDP,138:138/UDP   17m
```

### Build the DT Docker image

In the `vnfs` directory:

```bash
# to build just the DT
docker build -t sonatanfv/vnf-dt:k8s -f dt-digitaltwin-docker/containers/Dockerfile dt-digitaltwin-docker/containers/

# or to build all vnf images
./build_docker_vnfs.sh
```

### Start Docker container

First, you need to get the IP of the Kubernetes cluster node, which exposes the MDC's Samba ports:

```bash
$ kubectl cluster-info
Kubernetes master is running at https://192.168.99.101:8443
KubeDNS is running at https://192.168.99.101:8443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

Here, the IP is `192.168.99.101`. This should be passed as environmental variable `DT_EM63_SHARE_HOST` to the digital twin when starting it:

```bash
docker run --rm --privileged -p 15001:15001 -e DT_EM63_SHARE_HOST='192.168.99.101' --name vnf-dt sonatanfv/vnf-dt:k8s
```

To check that it's working, show the logs of the MDC:

```bash
$ kubectl get pods -l cnf=mdc
NAME                                 READY   STATUS    RESTARTS   AGE
ns2-mdc-deployment-5544c6589-59kml   1/1     Running   0          22m

$ kubectl logs -f ns2-mdc-deployment-5544c6589-59kml
...
Connecting to broker  ns1-cc-broker-service
Connected.
JOB file and Request file are created:
Job file:  /em63_share/00010551.JOB
REQ file:  /em63_share/SESS0001.REQ
Looking for:  /em63_share/00010551.DAT
DAT file found. Processing ...
Start transfer: publishing...
#0       :      DATE            20190319
#1       :      TIME            08:27:51
#2       :      @ActSimPara1            5
#3       :      @ActSimPara2              1.6127
#4       :      ActCntCyc               40
#5       :      ActCntPrt               39
#6       :      ActStsMach              0A000
#7       :      ActTimCyc                 1.0012
#8       :      SetCntMld               1
#9       :      SetCntPrt               10000
---------------------------------------------
...
```

### Terminate and clean up

```bash
# stop the DT
docker stop vnf-dt

# stop NS1 and NS2 inside Kubernetes
kubectl delete deployments -l pilot=sm
kubectl delete services -l pilot=sm
```

## References

### Useful links

* [Kubernetes: Using a service to expose your app](https://kubernetes.io/docs/tutorials/kubernetes-basics/expose/expose-intro/)

* [Exposing an External IP Address to Access an Application in a Cluster](https://kubernetes.io/docs/tutorials/stateless-application/expose-external-ip-address/)

### Accessing a Kubernetes service externally

Alternatives to using a `NodePort` service, which don't work in our case...

#### [LoadBalancer Service](https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/)

The typical way to expose a service to the outside would be using a `LoadBalancer` k8s service. In a cloud, e.g., AWS, this would create the default load balancer and connect it to the different pods of the service. From the outside the pods could be reached through the LB.

[But this doesn't work with Minikube or microk8s](https://stackoverflow.com/a/44112285/2745116)

#### [Ingress Controller](https://kubernetes.io/docs/concepts/services-networking/ingress/#ingress-controllers)

> An Ingress does not expose arbitrary ports or protocols. Exposing services other than HTTP and HTTPS to the internet typically uses a service of type [Service.Type=NodePort](https://kubernetes.io/docs/concepts/services-networking/service/#nodeport) or [Service.Type=LoadBalancer](https://kubernetes.io/docs/concepts/services-networking/service/#loadbalancer).

#### Important MDC and DT ports

Digital twin:

- `ENV DT_WEB_PORT 15001`: Exposed web interface of the DT

MDC:

```
# Samba 139, 445 TCP and 137, 138 UDP
EXPOSE 139
EXPOSE 445
EXPOSE 137/udp
EXPOSE 138/udp
```

