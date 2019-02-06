# Kubernetes deployment

## Useful references

* [Minikube quickstart](https://kubernetes.io/docs/setup/minikube/)
* [Most important Kubernetes terminology](https://kubernetes.io/docs/reference/glossary/?fundamental=true)
* [Kubernetes equivalents to typical Docker commands](https://kubernetes.io/docs/reference/kubectl/docker-cli-to-kubectl/)

## Local deployment on minikube

### Example: Deploy the EAE VNF

#### Starting the VNF

```bash
# start container, which is available on DockerHub
kubectl run --image=sonatanfv/vnf-eae:k8s eae-vnf --port=3000
# expose the deployed container by creating a service
kubectl expose deployment eae-vnf --type=NodePort
# check the container is running
kubectl get pods
```

#### Accessing the VNF

In minikube, you can get the URL of the service using this command `minikube service eae-vnf --url`.
You can also check the minikube dashboard, by calling `minikube dashboard`.

Otherwise, `kubectl cluster-info` will give you the IP address of the cluster, where you'll be able to access the VNF via the port set at `kubectl run` (in this case 3000).

You can now access the Grafana dashboard, which is deployed via k8s.

#### Clean up

```bash
# remove service and deployment again
kubectl delete services eae-vnf
kubectl delete deployment eae-vnf
```