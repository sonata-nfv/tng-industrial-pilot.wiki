# Kubernetes deployment

## Useful references

* [Minikube quickstart](https://kubernetes.io/docs/setup/minikube/)
* [Most important Kubernetes terminology](https://kubernetes.io/docs/reference/glossary/?fundamental=true)
* [Kubernetes equivalents to typical Docker commands](https://kubernetes.io/docs/reference/kubectl/docker-cli-to-kubectl/)

## Local deployment on minikube

### Example: Deploy the EAE VNF

```bash
# start container, which is available on DockerHub
kubectl run --image=sonatanfv/vnf-eae:k8s eae-vnf --port=3000
# expose the deployed container by creating a service
kubectl expose deployment eae-vnf --type=NodePort
# check the container is running
kubectl get pods
# get url of running container
minikube service eae-vnf --url
```

You can now access the Grafana dashboard, which is deployed via k8s, using the extracted URL.

You can also check the minikube dashboard, by calling `minikube dashboard`.

```bash
# remove service and deployment again
kubectl delete services eae-vnf
kubectl delete deployment eae-vnf
```