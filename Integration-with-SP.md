# Kubernetes integration with the service platform

Related artifacts and wiki pages:

* [Manually created Kubernetes descriptors](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/k8s)
* [Wiki page on manual Kubernetes deployment](https://github.com/sonata-nfv/tng-industrial-pilot/wiki/Deploying-the-service-on-Kubernetes)

## General networking concept using SP and k8s

The SP will automate the deployment of NS and VNFs on Kubernetes by doing the following:

- Each CDU is deployed as a separate container, but all CDUs of one CNF are deployed in one pod, which is described in a k8s deployment
- Each CNF has its own k8s service, which allows accessing the pod from another pod using the service name (and Kubernetes DNS)
- When starting a CNF (or shortly after via a rolling update), the SP will provide the service names of all other CNFs in the NS as environmental variables (key, value pairs)
- The key is `vendor.name.version` of the CNF, which is specified in the descriptors and known by the CNFs (may also be configurable as when starting the CNF)
- The values are the k8s service names of each CNF, which are created and can be decided by the SP (but should be unique), e.g., `vendor.name.version.some_uuid`
- In doing so, each CNF can simply connect to another CNF within the same NS by checking the value with the k8s service name using the CNF's vendor, name, version as key.

## Example

![k8s-sp-integration](https://raw.githubusercontent.com/sonata-nfv/tng-industrial-pilot/master/doc/k8s-sp-integration.png)

* The EAE knows it wants to talk to the CC's Prometheus DB (CDU 4)
* It also knows that the CC's `vendor.name.version` is `eu.5gtango.smpilot-cc.0.1` and that the DB's port is 9090. This info is hardcoded or passed as environmental variable by the developer.
* The service platform dynamically decides the unique Kubernetes service name using some UUID and provides this service name to all involved CNFs.
* By checking the value for env var `eu.5gtango.smpilot-cc.0.1`, the EAE knows that the CC's k8s service name is `eu.5gtango.smpilot-cc.0.1.uuid1234`. 
* It can now easily reach the CC's DB at `eu.5gtango.smpilot-cc.0.1.uuid1234:9090`.