# Use Case 3

**Related artifacts:**

* Issue: https://github.com/sonata-nfv/tng-industrial-pilot/issues/29

# New approach: Tunneling of all traffic

* Create tunnel interfaces at computer/access point of Hololens and at container
* Tunnel *all* traffic, including Skype traffic
* Need root permissions in container for creating tunnel interfaces

## Option 1: SSH Tunneling

*  [SSH tunneling](https://wiki.archlinux.org/index.php/VPN_over_SSH#OpenSSH's_built_in_tunneling) 

TODO

## Option 2: Tunneling with Socat

* http://www.dest-unreach.org/socat/doc/socat-tun.html
* Simple, but probably slow

Build Docker image

```
cd vnfs
./build_usecase3.sh
```

Run container with Socat TUN server:

```
docker run -d --rm -p 11443:11443 --privileged --name vnf-socat sonatanfv/vnf-socat:latest
```

Connect to running container with Socat TUN client (on same machine):

```
 sudo socat TCP:127.0.0.1:11443 TUN:192.168.255.2/24,up
```

Test the connection (on same machine, new terminal):

```
# on the machine, ping the Docker container
ping 192.168.255.1
```

TODO: Configure routes to send all relevant traffic through the tunnel interface

# Old VPN approach

## Scenario

![industry-pilot-ns3](images/industry-pilot-ns3.png)

* Hololens/Skype used for remote maintenance at Weidmüller
* Connects via an access point to Weidmüller Kubernetes server
* On the server, a proxy and VPN client is running as a CNF/Docker container on k8s
* The VPN client connects to the VPN server, which is running on a VM at UPB
* The Hololense/Skype connects via the proxy and the VPN connection to the internet such that the traffic is isolated and secure

**Problem:** Skype traffic uses many TCP and UPD ports and sends traffic not through the proxy...

## VPN Server

* Using `fgcn-tango-vpn.cs.upb.de` as VPN server and CA machine
* OpenVPN default port is 1194, which is open from the outside (not just within University network)

### Server setup

TODO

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

Start the proxy and VPN client in a container. Needs privileged mode to enable tunneling ([does not work on Windows!](https://github.com/moby/moby/issues/31059#issuecomment-285535864)).

```
docker run -d --rm -p 3128:3128 -p 1194:1194/udp --privileged --name vnf-proxyvpn sonatanfv/vnf-proxyvpn:latest
```

### 3. Check the connection with curl

First check the local IP address without the proxy and VPN connection:

```
curl ifconfig.me
```

This should return your local IP address. Then do a `curl` using the container as proxy (port 3128):

```
curl --proxy 127.0.0.1:3128 ifconfig.me
```

This should show the IP address of the VPN server, which is `131.234.28.141`, not your local IP address.

### 4. Test with Skype

https://support.skype.com/en/faq/FA1017/can-i-connect-to-skype-through-a-proxy-server

Before starting Skype, set the env var `HTTPS_PROXY` as follows:

```
export HTTPS_PROXY=172.17.0.1:3128
```

