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

Assume an example NS with vendor, name, version `5gtango.example.v1` that contains two VNFs and in total three CDUs. All this information is known to the SP thanks to the NSD and VNFDs. The SP also decides a NS UUID and a VNF UUID.

It now needs to create Kubernetes descriptors which are then used to start the service on Kubernetes. It creates a separate deployment with one pod per CDU, which specifies metadata, the container image, and open ports (all available in the VNFDs). See example [here](https://github.com/sonata-nfv/tng-industrial-pilot/blob/master/k8s/ns1/cc-broker.yaml#L22):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ns1-cc-broker-deployment
  labels:
    pilot: sm
    ns: ns1
    cnf: cc
    cdu: cc-broker
spec:
  selector:
    # must match the labels of the template
    matchLabels:
      pilot: sm
      ns: ns1
      cnf: cc
      cdu: cc-broker
  # the pod(s) to deploy = 1 CDU
  template:
    metadata:
      labels:
        pilot: sm
        ns: ns1
        cnf: cc
        cdu: cc-broker
    spec:
      containers:
      - name: vnf-cc-broker
        image: sonatanfv/vnf-cc-broker:k8s
        imagePullPolicy: Always
        ports:
        - containerPort: 1883
```

*Note:* The names and metadata are still handwritten here and will be automatically assigned by the SP based on vendor, name, version, and UUIDs.

To connect the CDUs, each CDU has its own k8s service that exposes its ports to the other CDUs. See example [here](https://github.com/sonata-nfv/tng-industrial-pilot/blob/master/k8s/ns1/cc-broker.yaml#L1):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ns1-cc-broker-service
  # for easy reference later on
  labels:
    pilot: sm
    ns: ns1
    cnf: cc
    cdu: cc-broker
spec:
  # to which deployment does this service belong?
  selector:
    pilot: sm
    ns: ns1
    cnf: cc
    cdu: cc-broker
  ports:
    - name: mqtt
      port: 1883
```

Other CDUs can easily connect to this one using Kubernetes DNS and connecting to `ns1-cc-broker-service:1883`.

To ensure the other CDUs know this k8s service name, the SP has to pass this information via environmental variables (e.g., in the generated deployment descriptor). See example [here](https://github.com/sonata-nfv/tng-industrial-pilot/blob/master/k8s/ns1/cc-processor.yaml#L49):

```yaml
env:
# this needs to be set by the SP dynamically!
# we will change the var name to vendor.name.version.cdu_id
- name: MQTT_BROKER_HOST
  value: ns1-cc-broker-service
- name: MQTT_BROKER_PORT
  value: "1883"
```

This figure tries to capture the bigger picture:

![k8s-sp-integration](https://raw.githubusercontent.com/sonata-nfv/tng-industrial-pilot/master/doc/k8s-sp-integration.png)