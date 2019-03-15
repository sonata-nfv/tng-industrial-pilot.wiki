# Connecting the digital twin

Once [NS1 and NS2 are deployed in Kubernetes](https://github.com/sonata-nfv/tng-industrial-pilot/wiki/Deploying-the-service-on-Kubernetes), how to connect the digital twin (DT) from the outside?

**Important ports**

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

How to expose these Samba port to outside the cluster? DT expects these ports (not sure if possible to reconfigure).

## Deploying the DT

### Build Docker image

In the `vnfs` directory:

```bash
# to build just the DT
docker build -t sonatanfv/vnf-dt:k8s -f dt-digitaltwin-docker/containers/Dockerfile dt-digitaltwin-docker/containers/

# to build all vnf images
./build_docker_vnfs.sh
```

### Start Docker container

```bash
docker run --rm --privileged -p 15001:15001 sonatanfv/vnf-dt:k8s
```

### Expose the MDC's Samba ports externally

The DT is running outside the k8s cluster and the MDC is running inside.

To ensure that the DT can connect to the MDC's Samba share, we should map expose its ports to the outside.

#### [NodePort Service](https://kubernetes.io/docs/concepts/services-networking/service/#nodeport)

Using a `NodePort` service would expose the ports on the cluster node's IP (here: `localhost`). The problem is that by default, the original port numbers are mapped to random numbers in the range 30000-32767, but we want to keep the original Samba port numbers!

It is possible to set custom, fixed ports, but only within that pre-defined port range. Apparently, the range can be changed too: https://github.com/kubernetes/kubernetes/issues/11690#issuecomment-123747053

[When starting Minikube](https://itnext.io/running-asp-net-core-on-minikube-ad69472c4c95):

```
# important: make sure that these ports don't conflict with sth else running on the machine!
minikube start --extra-config=apiserver.service-node-port-range=137-445
```

After starting the service with the specified `nodePort`s, it should look like this:

```bash
$ kubectl get services
NAME              TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)                                           AGE
kubernetes        ClusterIP   10.96.0.1     <none>        443/TCP                                           44d
ns2-mdc-service   NodePort    10.97.205.7   <none>        139:139/TCP,445:445/TCP,137:137/UDP,138:138/UDP   24m
```

**Problem:** When starting first the MDC like this and then the DT outside like above, it still seems like they cannot connect:

```bash
$ kubectl logs -f ns2-mdc-deployment-5544c6589-l8zcm
...
Error no EM63 response file was found! Retry!
```

Not sure how to debug this...

#### [LoadBalancer Service](https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/)

The typical way to expose a service to the outside would be using a `LoadBalancer` k8s service. In a cloud, e.g., AWS, this would create the default load balancer and connect it to the different pods of the service. From the outside the pods could be reached through the LB.

Not sure if/how that works in Minikube/microk8s.

Not sure if this approach exposes the predefined ports externally.

## References

### Useful links

* [Kubernetes: Using a service to expose your app](https://kubernetes.io/docs/tutorials/kubernetes-basics/expose/expose-intro/)

* [Exposing an External IP Address to Access an Application in a Cluster](https://kubernetes.io/docs/tutorials/stateless-application/expose-external-ip-address/)