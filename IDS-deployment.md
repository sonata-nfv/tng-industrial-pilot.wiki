# Deploying the SM service along with the IDS

This repository provides two ways for IDS usage:

1. [Simple IDS](https://github.com/sonata-nfv/tng-industrial-pilot/blob/master/k8s/ns2/ids.yml)

2. [Enhanced IDS with ELK stack](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/k8s/ns2/e-ids)

## Usage of NS2 with the IDS

```bash
cd tng-industrial-pilot/k8s/ns2
kubectl apply -f ./ 
```

To check the Basic IDS deployment, use the `kubectl` command line tool to verify that IDS is running:

```bash
kubectl get pod 
```

Also, go into the IDS container and check the Suricata logs:

```bash
kubectl exec -it 'POD_NAME' -- bash
$ tail -f /var/log/suricata/eve.log'
```

## Usage of NS2 with the IDS and ELK:

```bash
cd tng-industrial-pilot/k8s/ns2/e-ids
kubectl apply -f ./ 
```
To check the Enhanced IDS deployment, use the `kubectl` command line tool to verify that IDS and ELK are running:

```bash
$ kubectl get pod 
```

<pre></ode>
NAME                                               READY   STATUS    RESTARTS   AGE
elasticsearch-6dfcbc994d-n7cpw                     1/1     Running   0          5h48m
kibana-5b896c4866-qv2h2                            1/1     Running   0          5h48m
logstash-5846579bfb-4cnsn                          1/1     Running   0          5h48m
ns2-mdc-deployment-c4d5db55c-lc2z6                 1/1     Running   0          5h48m
ns2ids-5d69f8dfc6-52ps9                            1/1     Running   0          5h48m
</pre></code>

The Kibana web application should now be up and running: http://'KIBANA_IP_ADDR':5601

### Network Interface Name workaround
Actually the name of the Ethernet interface is hard-coded in the `ids.yml` and `e-ids/sf.yml` definition files. This means that you must manually change 'enp3s0' to your interface name (ex, 'eth0'). Otherwise this will produce a 'CrashLookBackOff' message like:

```bash
$ kubectl apply -f ids.yml && kubectl get po
```

<pre><code>
NAME                                  READY   STATUS             RESTARTS   AGE
ns2-ids-deployment                    0/1     CrashLoopBackOff   5          4m3s
</pre></code>

```bash
$ kubectl logs ns2-ids-deployment
```

<pre><code>
26/4/2019 -- 14:10:40 - <Error> - [ERRCODE: SC_ERR_AFP_CREATE(190)] - Unable to find type for iface "enp3s0": No such device
</pre></code>