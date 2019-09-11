# Deploying NS2 along with the IDS

**NS2 + IDS artifacts:**

* [K8s descriptors](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/k8s/ns2-e-ids-v2)
* [5GTANGO descriptors and project](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/sdk-projects/tng-smpilot-ns2-k8s-eids)
* [CNF Docker image implementations](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/vnfs/ids-selk)

The goal now is to add a security barrier to NS2 in order to be able to identify an attack and protect NS2 against that threat. The original NS2 was built of MDC + EAE + CC. The extended NS2 added SELK (Suricata/Filebeat + Logstash + Elasticsearch + Kibana) as shown in the picture.

![NS2 MDC with eIDS](https://dl-web.meocloud.pt/dlweb/5xyJ5O4PDOvwfTlnn2bKbg/download/CTE/5GTANGO/smp/40_.v3.png?public=08b0c9d8-f60d-4eb0-98d8-751b68858789)

The extended NS2 offers two ways of deployment:

* a K8s deployment directory for manual deployment to a k8s cluster
* a TNG package for SP onboarding and deployment

## Manual deployment to a k8s cluster

### Instantiation

Start NS with the extended IDS with ELK:

```bash
cd tng-industrial-pilot/k8s
kubectl apply -f ns2-e-ids-v2
```
To check the Enhanced IDS deployment, use the `kubectl` command line tool to verify that IDS and ELK are running:

```bash
# check for correct pod name
$ kubectl get po
NAME                             READY   STATUS    RESTARTS   AGE
elasticsearch-6d8497ff6c-qjpxj   1/1     Running   0          47m
kibana-7c9bf5bcc4-5zpv7          1/1     Running   0          47m
logstash-74977795cd-m2ksr        2/2     Running   0          47m
ns2-mdc-sf-7b4c6965f9-hzjwk      3/3     Running   2          47m

# display logs
$ kubectl logs ns2-mdc-sf-7b4c6965f9-hzjwk suricata
25/7/2019 -- 13:14:00 - <Notice> - This is Suricata version 4.1.2 RELEASE
25/7/2019 -- 13:14:00 - <Warning> - [ERRCODE: SC_ERR_NO_RULES(42)] - No rule files match the pattern /var/lib/suricata/rules/suricata.rules
25/7/2019 -- 13:14:00 - <Warning> - [ERRCODE: SC_ERR_NO_RULES_LOADED(43)] - 1 rule files specified, but no rule was loaded at all!
25/7/2019 -- 13:14:00 - <Warning> - [ERRCODE: SC_ERR_SYSCALL(50)] - Failure when trying to set feature via ioctl for 'eth0': Operation not permitted (1)
25/7/2019 -- 13:14:00 - <Warning> - [ERRCODE: SC_ERR_SYSCALL(50)] - Failure when trying to set feature via ioctl for 'eth0': Operation not permitted (1)
25/7/2019 -- 13:14:00 - <Warning> - [ERRCODE: SC_ERR_SYSCALL(50)] - Failure when trying to set feature via ioctl for 'eth0': Operation not permitted (1)
25/7/2019 -- 13:14:00 - <Warning> - [ERRCODE: SC_ERR_SYSCALL(50)] - Failure when trying to set feature via ioctl for 'eth0': Operation not permitted (1)
25/7/2019 -- 13:14:00 - <Notice> - all 16 packet processing threads, 4 management threads initialized, engine started.
```

Just ignore these warnings. Instead, log into the IDS container and check the Suricata logs there :

```bash
# log into suricata
$ kubectl exec ns2-mdc-sf-7b4c6965f9-hzjwk -c suricata -it bash
# display logs
[root@ns2-mdc-sf /]# cd var/log/suricata/
[root@ns2-mdc-sf suricata]# ls
eve.json  fast.log  stats.log  suricata.log
[root@ns2-mdc-sf suricata]# tail eve.json
{"timestamp":"2019-07-25T14:04:12.995573+0000","flow_id":182152630907125,"in_iface":"eth0","event_type":"dns","src_ip":"10.1.1.131","src_port":37641,"dest_ip":"10.152.183.10","dest_port":53,"proto":"UDP","dns":{"type":"query","id":63893,"rrname":"ns1-cc-service.cluster.local","rrtype":"A","tx_id":0}}
{"timestamp":"2019-07-25T14:04:12.995613+0000","flow_id":182152630907125,"in_iface":"eth0","event_type":"dns","src_ip":"10.1.1.131","src_port":37641,"dest_ip":"10.152.183.10","dest_port":53,"proto":"UDP","dns":{"type":"query","id":2526,"rrname":"ns1-cc-service.cluster.local","rrtype":"AAAA","tx_id":1}}
...
```

`eve.json` contains all logs and info collected by Suricata. Most of the data is irrelevant for Tango, but it shows that Suricata is working.


### Display Kibana log dashboard

```bash
# get the external IP address of Kibana visualizer
$ kubectl get svc | grep kibana
kibana          LoadBalancer   10.152.183.206   10.1.1.2      5601:31526/TCP                              53m
```

Finally, point your browser to the Kibana URL: `http://<KIBANA_IPADDR>:5601`.
Alternative: `<IP of your host>:<external port (here 31526)>`.

In the Kibana dashboard, click on "Logs" to see all relevant logs. The logs section should show only detected intrusions and should initially be empty.

### Triggering an alarm

Concept:

* Alarms are triggered based on the `user` and `hostname` of the machine that connects to the shared Samba folder. (Check username with `echo $USER` and hostname with `hostname`.)
* Inside `lh.yaml` it is specified via an environmental variable, which user and hostname is allowed
```yaml
env:
    - name: SMB_CLIENT_NAME
      value: "K8PRDCTRL1"		# this should be set to the desired hostname
    - name: SMB_USER_NAME
      value: "stefan"                   # and this to the desired user name
```
* If a Samba client from another user or hostname tries to connect, an intrusion is detected and logged

Trigger alarm:

* Get external IP of MDC
* On machine with allowed `user` and `hostname` do `smbclient -L <external-IP-of-mdc>`. This should be fine and not trigger an alarm. `smbclient` will ask for a password, which you can leave blank.
* Try the same thing on a machine with a different `user` or `hostname`. Now an alarm should be triggered and an entry should be visible in the Kibana logs

## Deployment and on-boarding on Tango SP

### Packaging

Package NS2 with the IDS (requires [`tng-sdk-package`](https://github.com/sonata-nfv/tng-sdk-package) to be installed):

```bash
cd tng-industrial-pilot/sdk-projects
tng-pkg -p tng-smpilot-ns2-k8s-eids
```

If it fails, it's probably due to errors in the validation. You can check these again separately: 

```bash
tng-validate --project tng-smpilot-ns2-k8s-eids
```
If needed validation can be skipped with:

```bash
tng-pkg --skip-validation -p tng-smpilot-ns2-k8s-eids
```

### On-boarding

```bash
$ tng-cli package -u eu.5gtango.tng-smp-ns2-k8s-mdc-eids.0.4.tgo
```

Onboard the package alternative

```bash
$ curl -X POST http://int-sp-ath.5gtango.eu:32002/api/v3/packages -F "package=@./eu.5gtango.tng-smp-ns2-k8s-mdc-eids.0.4.tgo" -vvv -H 'content-type:multipart/form-data'
```

You can confirm that the '.tgo' package is onboarded to the SP with:

```bash
$ curl  http://int-sp-ath.5gtango.eu:32002/api/v3/packages
```

### Instantiation

Now, go to the SP web application and run the package to instantiate it to the defined VIM
Do so as described above

You can ask for your Request by asking the API

```bash
$ curl  http://int-sp-ath.5gtango.eu:32002/api/v3/requests
```

Finally, you will see the instantiated resources on the SP (and even on the Openstack or Kubernetes dashboard, if you have access to that)

### Accessing the Kibana Dashboard

* Get the external IP address of Kibana with the SP (Open the instance and extend the k-vnf4 riter -> External_IP)
* Kibana is set to its default port 5601.
* So you can access Kibana with your browser <external-ip:5601>.

**FIXME (Kai):** Currently not creating logs

### Trigger an alarm

* Currently the external IP of the MDC is not accessable with the SP. It however can be found with accessing the Server running the SP directly.
* Using 'smbclient -L <external-IP> ' should create logs in Kibana but currently does not. Suspecting the lack of correct setup within lh.yml