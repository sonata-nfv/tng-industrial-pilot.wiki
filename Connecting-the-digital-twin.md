# Connecting the digital twin

Once [NS1 and NS2 are deployed in Kubernetes](https://github.com/sonata-nfv/tng-industrial-pilot/wiki/Deploying-the-service-on-Kubernetes), how to connect the digital twin (DT) from the outside?

## Deploying the DT

### Build Docker image

In the `vnfs` directory:

```bash
# to build all vnf images
./build_docker_vnfs.sh

# to build just the DT
docker build -t sonatanfv/vnf-dt:k8s -f dt-digitaltwin-docker/containers/Dockerfile dt-digitaltwin-docker/containers/
```

### Start Docker container

```bash
docker run --rm --privileged -p 15001:15001 sonatanfv/vnf-dt:k8s
```

