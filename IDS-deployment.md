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
[root@ns2-mdc-sf /] cd var/log/suricata/
[root@ns2-mdc-sf suricata] ls
eve.json  fast.log  stats.log  suricata.log
[root@ns2-mdc-sf suricata] tail eve.json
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

NS2 needs to be instantiated using instantiation parameters that set the connection to NS1 and that configure the IDS rules. This is currently only possible with `tng-cli`, not with the portal.

* Locally open `sdk-projects/inst_params_ns2.yml` and set all parameters to the desired values. In particular, you can specify the allowed `user` and `hostname` of the machine that is allowed to connect to the MDC without raising an alarm.
  
* **Important**: Specify the user and hostname in CAPITAL LETTERS, otherwise it will currently not work. Background: Samba converts user and hostname to capitals before comparing them against the filter.
  
* Get the service UUID of the on-boarded NS2 from the portal by clicking on the service name. The UUID is displayed in the top left corner.

* Instantiate NS2 with the instantiation parameters:

  ```bash
  # run from within the sdk-projects directory
  tng-cli service -i <ns2_service_uuid> --params_file inst_params_ns2.yml
  ```

The NS2 service should be running after a few moments.

### Accessing the Kibana Dashboard

* Get the external IP address of Kibana with the SP (Open the instance and extend the k-vnf4 riter -> External_IP)
* Kibana is set to its default port 5601, so you can access Kibana with your browser <external-ip:5601>.

* Initially the logs should be empty since no alarm was detected yet

### Trigger an alarm

* Get the floating IP of the NS2 MDC through the portal by clicking the NS2 instance and there on the "msf-vnf1" CDU
* Use `smbclient -L <external-IP> ` to connect to the MDC. 
  * If the `user` and `hostname` do not match the allowed one specified during instantiation, this should trigger an alarm that is logged and visible in Kibana.
  * If both `user` and `hostname` match, no alarm/log should be visible
  * With the `-U` flag, you can define a different user for smb

# Reconfiguration based on an intrusion alarm

## Concept

After successful deployment, an alarm triggered by the IDS should lead to a reconfiguration of the MDC container to connect to the quarantine instance of NS1. This requires a series of 5GTANGO components playing together.

![ids_reconfig](images/ids_reconfig.png)

Alternatively, the reconfiguration may also be triggered manually from the FMP/SMPortal:

![reconfig_fmp](https://files.gitter.im/sonata-nfv/industrial-pilot/my8c/image.png)



## Closing the loop

1. **Tested & confirmed:** IDS triggers an alarm iff an intrusion (wrong host or user) is detected. The alarm leads to a corresponding log created in elasticsearch (visible in Kibana).

2. **Tested & confirmed**: The HTTP server (H) exposes this alarm via an REST interface to the monitory. This leads to a monitoring metric being set.

   When an alarm is triggered, the metric `ip0` changes from 0 to some positive number for around 20s.

3. **Tested**: The policy manager picks up the change in the specified custom metric and triggers a reconfiguration request for the SLM. This request also contains the service ID since the policy is bound to the corresponding service instance.

   *Seems to work, but a couple more tests to confirm the whole policy workflow would help (see steps below).*

4. **WIP**: The SLM contacts the SSM, which sends back the reconfiguration payload, which is send via the FLM to the FSM of the MDC container.

   *Need to implement SSM. See details here https://github.com/sonata-nfv/tng-industrial-pilot/wiki/FSM-SSM-Development*

5. **WIP**: The FSM requests the MANO to restart the MDC container with a new environmental variable, which reconfigures the connection of the MDC from the old NS1 to the quarantine NS1 instance.
   *Need to test FSM*

## Useful info

### Creating, activating, and using a policy

All policy apis are available at the [swagger API](https://sonata-nfv.github.io/tng-doc/?urls.primaryName=5GTANGO%20POLICY%20MANAGER%20REST%20API  ) 

In order to create a new policy and check it for the industrial NS you should follow the next steps:  

1. create the policy
   Policy creation should be done within the portal. But it is not ready from the UI part.
   you can create a new policy by posting the policy available [here](https://github.com/sonata-nfv/tng-industrial-pilot/blob/master/sdk-projects/tng-smpilot-ns2-k8s-eids/policies/industrial-pilot-Security-Policy.json) at the REST API: [http://pre-int-sp-ath.5gtango.eu:8081/api/v1](http://pre-int-sp-ath.5gtango.eu:8081/api/v1)
2. define policy as default
   ![Screenshot_20191014_171301](https://user-images.githubusercontent.com/1914256/66757989-09ecb380-eea6-11e9-9300-e9ee62c14a1a.png)
3. activate the policy (this means that you will see the prometheus rule activated)
   Policy is activated automatically upon the NS deployment. 
   Alternatively steps 1 to 3 can be executed via the execution of the following [robot test](https://github.com/sonata-nfv/tng-industrial-pilot/blob/master/sdk-projects/tng-smpilot-ns2-k8s-eids/policies/test_industrial_pilot_reconfiguration.robot)
4. then we should somehow trigger the ip0 metric to more than 0  
   This can be done by getting connected at msf-vnf1 external ip : `smbclient -L <external-IP> ` 
5. the prometheus rule will be fired and monitoring manager will send the alert to pub/sub  
   ![Screenshot_20191014_170231](https://user-images.githubusercontent.com/1914256/66757297-88485600-eea4-11e9-85ba-6325967c9b6f.png)
6. policy reads the alert and creates the following alert action   
   you should be able to see the policy alert action at the [portal](https://pre-int-sp-ath.5gtango.eu/service-platform/policies/generated-actions) 
   ![image_2019_10_14T11_38_23_741Z](https://user-images.githubusercontent.com/1914256/66756866-8a5de500-eea3-11e9-8e2b-24bd81ff2ab5.png)  
7. you can also check the payload in the pub/sub logs to confirm that triggering worked

```
2019-10-14 11:32:41:519: Message published

Node:         rabbit@1beebaffb872
Connection:   172.18.0.39:49626 -> 172.18.0.7:5672
Virtual host: /
User:         guest
Channel:      6
Exchange:     son-kernel
Routing keys: [<<"service.instance.reconfigure">>]
Routed queues: [<<"service.instance.reconfigure">>]
Properties:   [{<<"app_id">>,longstr,<<"tng-policy-mngr">>},
               {<<"reply_to">>,longstr,<<"service.instance.reconfigure">>},
               {<<"correlation_id">>,longstr,<<"5da45cd976e1730001b7e2b9">>},
               {<<"priority">>,signedint,0},
               {<<"delivery_mode">>,signedint,2},
               {<<"headers">>,table,[]},
               {<<"content_encoding">>,longstr,<<"UTF-8">>},
               {<<"content_type">>,longstr,<<"text/plain">>}]
Payload: 
service_instance_uuid: f3a9af69-e42e-4b13-9b02-b6e900d7beb4
reconfiguration_payload: {vnf_name: lhc-vnf2, vnfd_uuid: 602c67d2-4080-436b-95e7-5828a57f0f85,
  log_message: intrusion, value: '1'}
```

You can check the graylogs of the tng-policy-mngr at  http://logs.sonata-nfv.eu putting as search options: 
``` source:pre-int-sp-ath AND container_name:tng-policy-mngr``` 

### Other

* Prometheus with monitoring metric `ip0` : http://pre-int-sp-ath.5gtango.eu:9090/graph?g0.range_input=1h&g0.expr=ip0&g0.tab=0

  ![ids_ip0_prometheus](images/ids_ip0_prometheus.png)

  When an alarm is triggered, the metric `ip0` changes from 0 to some positive number, here 183762988, for around 20s.

* List all container names in kubernetes to identify the correct container to look out for in Prometheus:

  ```
  kubectl get pods --all-namespaces -o=custom-columns=NameSpace:.metadata.namespace,NAME:.metadata.name,CONTAINERS:.spec.containers[*].name
  ```
