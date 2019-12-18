# Use Case 3

**Related artifacts:**

* Issue: https://github.com/sonata-nfv/tng-industrial-pilot/issues/29

## Scenario

![industry-pilot-ns3](images/industry-pilot-ns3.png)

* Hololens/Skype used for remote maintenance at Weidmüller
* Connects via an access point to Weidmüller Kubernetes server
* On the server, a proxy and VPN client is running as a CNF/Docker container on k8s
* The VPN client connects to the VPN server, which is running on a VM at UPB
* The Hololense/Skype connects via the proxy and the VPN connection to the internet such that the traffic is isolated and secure

## VPN Server

* Using `fgcn-tango-vpn.cs.upb.de` as VPN server and CA machine
* OpenVPN default port is 1194, which is open from the outside (not just within University network)

### Server setup

>  The server is already set up

*Stefan: How did you set it up? We need to document everything to reproduce this use case later.*

> * Client in Kubernetes can be set up with script copied from here
> * Because there is a need for a firewall to be in place access can only be granted with SSH.

*Stefan: What do you mean by that?*

## Use Case Steps

### 1. Build or pull the Docker image

Option 1 (recommended): Pull the image from Docker hub

```
docker pull sonatanfv/vnf-proxyvpn:latest
```

Option 2: Build the image manually using the Dockerfile

```
cd vnfs
./build_usecase3.sh
```

### 2. Start the Docker container

Start the proxy and VPN client in a container. Needs privileged mode to enable tunneling.

```
docker run -d --rm -p 3128:3128 -p 1194:1194/udp --privileged --name vnf-proxyvpn sonatanfv/vnf-proxyvpn:latest
```

### 3. Check the connection with curl

First check the local IP address without the proxy and VPN connection:

```
curl ifconfig.me
```

This should return your local IP address.

Then check the connection using `curl` with the Proxy. The proxy has port 3128. The IP of the Docker container is 172.17.0.1 by default network address of the docker network. To get the IP address, check the interface docker0 with ifconfig or do `docker-machine ip` when using Docker machine.

Then do a `curl` using the container as proxy:

```
curl --proxy 172.17.0.1:3128 ifconfig.me
```

This should show the IP address of the VPN server, which is `131.234.28.141`, not your local IP address.

### 4. Test with Skype

TODO