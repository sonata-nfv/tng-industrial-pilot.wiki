# Deploying the SM service with the IDS

Artifacts:

* [Simple IDS Kubernetes descriptor in NS2](https://github.com/sonata-nfv/tng-industrial-pilot/blob/master/k8s/ns2/ids.yml)
* [Enhaneced IDS VNF (for later? not used now?)](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/vnfs/ids-selk)

## Usage

Starting NS2 with the IDS:

```bash
cd tng-industrial-pilot/k8s/ns2
kubectl apply -f ./ 
```

Testing if it works:

???

## Debugging

When starting:

```
Error from server (NotFound): error when creating "ns2/ids.yml": namespaces "sm" not found
```

When removing the namespace:

```
kubectl get po
NAME                                  READY   STATUS             RESTARTS   AGE
ns1-cc-deployment-7c6766bd94-ctdp9    4/4     Running            0          5m18s
ns1-eae-deployment-fbdcfb5c-gc947     1/1     Running            0          5m18s
ns2-ids-deployment                    0/1     CrashLoopBackOff   5          4m3s
ns2-mdc-deployment-865b486974-lp6vw   1/1     Running            0          5m13s

stefan@schneider-dev:~/tng-industrial-pilot/k8s$ kubectl logs ns2-ids-deployment
26/4/2019 -- 14:10:40 - <Notice> - This is Suricata version 4.1.2 RELEASE
26/4/2019 -- 14:10:40 - <Warning> - [ERRCODE: SC_ERR_NO_RULES(42)] - No rule files match the pattern /var/lib/suricata/rules/suricata.rules
26/4/2019 -- 14:10:40 - <Warning> - [ERRCODE: SC_ERR_NO_RULES_LOADED(43)] - 1 rule files specified, but no rule was loaded at all!
26/4/2019 -- 14:10:40 - <Error> - [ERRCODE: SC_ERR_AFP_CREATE(190)] - Unable to find type for iface "enp3s0": No such device
26/4/2019 -- 14:10:41 - <Notice> - all 16 packet processing threads, 4 management threads initialized, engine started.
26/4/2019 -- 14:10:41 - <Error> - [ERRCODE: SC_ERR_AFP_CREATE(190)] - Unable to find iface enp3s0: No such device
26/4/2019 -- 14:10:41 - <Error> - [ERRCODE: SC_ERR_AFP_CREATE(190)] - Couldn't init AF_PACKET socket, fatal error
26/4/2019 -- 14:10:41 - <Error> - [ERRCODE: SC_ERR_FATAL(171)] - thread W#01-enp3s0 failed
```

