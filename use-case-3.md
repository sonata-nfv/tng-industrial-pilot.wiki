# Use Case 3

**Related artifacts:**

* Issue: https://github.com/sonata-nfv/tng-industrial-pilot/issues/29

## Scenario

![2019-09-16_uc3](images/2019-09-16_uc3.jpg)

* Hololens used for remote maintanance (via sth like Skype) at Weidmüller
* Connects via access point to Weidmüller Kubernetes server
* On the server, a VPN client is running as a CNF/Docker container on k8s
* The VPN client connects to the VPN server, which is running on a VM at UPB
* From there, the Hololens can access the Internet