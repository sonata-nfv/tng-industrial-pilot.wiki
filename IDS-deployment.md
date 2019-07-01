# Deploying NS2 along with the IDS

The goal now is to add a security barrier to NS2 in order to be able to identify an attack and protect NS2 against that threat. The original NS2 was built of MDC + EAE + CC. The extended NS2 added SELK (Suricata/Filebeat + Logstash + Elasticsearch + Kibana) as shown in the picture.

![MDC w/ SELK](https://dl-web.meocloud.pt/dlweb/5xyJ5O4PDOvwfTlnn2bKbg/download/CTE/5GTANGO/smp/40.png?public=efce53bf-4425-4c14-bfdc-295c0ec55701)

The extended NS2 offers two ways of deployment:

a) a TNG package for SP onboarding and deployment

b) a K8s deployment directory for manual deployment to a k8s cluster

## Deployment and on-boarding on Tango SP

`$ cd ./tng-industrial-pilot/sdk-projects/tng-smpilot-ns2-k8s-eids`

// create the package 

`$ tng-pkg -p ./`

// onboard the package

`$ curl -X POST http://int-sp-ath.5gtango.eu:32002/api/v3/packages -F "package=@./eu.5gtango.tng-smpilot-ns2-k8s-mdc-eids.0.1.tgo" -vvv -H 'content-type:multipart/form-data'`

// confirm that the '.tgo' package is onboarded to the SP

`$ curl  http://int-sp-ath.5gtango.eu:32002/api/v3/packages`

// Now, go to the SP web application and run the package to instantiate it to the defined VIM

// You can ask for you Request by asking the API

`$ curl  http://int-sp-ath.5gtango.eu:32002/api/v3/requests`

// Finally, you will see the instantiated resources on the SP (and even on the Openstack or Kubernetes dashboard, if you have access to that)

## Manual deployment to a k8s cluster

This repository provides two ways for IDS usage:

1. [Simple IDS](https://github.com/sonata-nfv/tng-industrial-pilot/blob/master/k8s/ns2/ids.yml)

2. [Enhanced IDS with ELK stack](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/k8s/ns2/e-ids)

### Simple IDS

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

### Extended IDS with ELK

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

#### Network Interface Name workaround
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

#### Version 2 of e-IDS with ELK

`$ cd ./tng-industrial-pilot/k8s/ns2/e-ids-v2/`

// deploy to cluster

`$ kubectl apply -f ./`

// confirm the deployed resources

`$ kubectl get deploy`

// get the external IP address of Kibana visualizer

`$ kubectl get svc | grep kibana`

// finally, point your browser to the Kibana URL

`http://<KIBANA_IPADDR>:5601`