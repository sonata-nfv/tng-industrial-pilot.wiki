# Use Case 3

**Related artifacts:**

* Issue: https://github.com/sonata-nfv/tng-industrial-pilot/issues/29

# Proxy + VPN approach

## Scenario

![industry-pilot-ns3](images/industry-pilot-ns3.png)

* Hololens used for remote maintenance at Weidmüller
* Connects via an access point to Weidmüller Kubernetes server
* On the server, a proxy and VPN client is running as a CNF/Docker container on k8s
* The VPN client connects to the VPN server, which is running on a VM at UPB
* The Hololense connects via the proxy and the VPN connection to the internet such that the traffic is isolated and secure

**Problem:** Skype traffic uses many TCP and UPD ports and not just HTTP and sends traffic not through the proxy... But sufficient for Skype control traffic and any other video streams, eg, YT, or websites.

## VPN Server

* Using `fgcn-tango-vpn.cs.upb.de` as VPN server and CA machine
* OpenVPN default port is 1194, which is open from the outside (not just within University network)

### Server setup

The server setup is explained [here](https://github.com/sonata-nfv/tng-industrial-pilot/wiki/Use-Case-3:-VPN-Server-Setup).


## Docker Deployment Steps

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

# alternative to --privileged for docker 1.2+
docker run -d --rm -p 3128:3128 -p 1194:1194/udp --cap-add=NET_ADMIN --device /dev/net/tun --name vnf-proxyvpn sonatanfv/vnf-proxyvpn:latest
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

### 4. Test with YouTube

With Firefox, configure the proxy settings via the browser's preferences (network settings). Chrome uses the system-wide configured proxy (Ubuntu GUI: Settings, Netework Proxy).

Proxy settings: Manual. Proxy `127.0.0.1` for HTTP, HTTPS, etc. with port `3128`.

If no GUI is available via the command line:

```
export HTTPS_PROXY=172.17.0.1:3128	 # or HTTP_PROXY
```

Then Internet access should only be possible if the container is running. Try to access any website or streaming a video.

## Kubernetes deployment

### Starting point

Check that `microk8s` is running and DNS is enabled. You may need to use `sudo` or add your user to the group.

```
microk8s.status
```

### Start service

```
cd k8s
kubectl apply -f ns3
# check if successful
kubectl get deploy
kubectl get pods
```

If the deployment is there but the pod is not created, check the service: `kubectl get svc`. Likely, the external IP of the service is pending which is an indication that the Metallb is not configured correctly.

### Test service



# Alternative: Tunneling of all traffic (discarded)

* Create tunnel interfaces at computer/access point of Hololens and at container
* Tunnel *all* traffic, including Skype traffic
* Need root permissions in container for creating tunnel interfaces

## Option 1: SSH Tunneling

*  [SSH tunneling](https://wiki.archlinux.org/index.php/VPN_over_SSH#OpenSSH's_built_in_tunneling) 
*  [Fou over UDP](https://lwn.net/Articles/614348/)

## Option 2: Tunneling with Socat

* http://www.dest-unreach.org/socat/doc/socat-tun.html
* Simple, but probably slow

### Preparation

Build Docker image

```
cd vnfs
./build_usecase3.sh
```

### Run container and connect

Run container with Socat TUN server:

```
docker run -d --rm -p 11443:11443 --privileged --name vnf-socat sonatanfv/vnf-socat:latest
```

Connect to running container with Socat TUN client (on same machine). This will block. can be terminated with ctrl+c, which will also stop the docker container.

```
sudo socat TCP:127.0.0.1:11443 TUN:192.168.255.2/24,up
# alternatively from another machine, replace 127.0.0.1 with the IP/DNS of the first machine, eg:
sudo socat TCP:schneider-dev.cs.upb.de:11443 TUN:192.168.255.2/24,up
```

Test the connection (on same machine, new terminal):

```
# on the machine, ping the Docker container
ping 192.168.255.1
```

### Configure routes to send all relevant traffic through the tunnel

https://how-to.fandom.com/wiki/How_to_set_up_a_NAT_router_on_a_Linux-based_computer

https://www.revsys.com/writings/quicktips/nat.html

#### At the client (the computer/access point of the Hololens)

Use the server's tunnel interface (IP `192.168.255.1`) as default gateway for all Internet traffic:

``` 
# check existing routes
route -n

# add new default gw
sudo route add default gw 192.168.255.1

# check again that the new route is there
route -n
```

#### At the server (inside the Docker container)

Ensure that [IP forwarding](https://linuxconfig.org/how-to-turn-on-off-ip-forwarding-in-linux) is enabled:

```
sysctl net.ipv4.ip_forward	# should be 1, not 0

# else
echo 1 > /proc/sys/net/ipv4/ip_forward
```

Share the Internet access from `eth0` through the tunnel interface `tun0` (NAT):

```
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
iptables -A FORWARD -i eth0 -o tun0 -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -A FORWARD -i tun0 -o eth0 -j ACCEPT
```

#### FIXME!

In theory this should now allow pinging any public IP address (eg `216.58.207.46` of Google) from the client via the tunnel through the server's internet access. Unfortunately, it doesn't work (for me).

* I don't have Internet access anymore on the client. Pinging doesn't work.
* During `ping`, the TX packet counter at the client increases, so the client configuration seems to work and send all traffic to the tunnel interface
* But the RX packet count at the server does not increase. So the packets apparently don't even arrive at the server. Neither for public IPs nor for the IP of the server's tunnel interface.
* Is it possible that the `sudo route add default gw 192.168.255.1` destroys the Internet connection over which the tunnel works such that the tunnel doesn't work anymore?

#### Debugging

* Try pinging each other and outside IP addresses. 
* Use `watch ifconfig` to see if the packet counter is increasing and for which interface. 
* The `tun0` interface only shows up in `ifconfig` after `socat` is started on both client and server.

