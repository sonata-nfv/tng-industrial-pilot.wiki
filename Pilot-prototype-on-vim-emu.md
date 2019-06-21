This page is crated by @mpeuster and is used to document the developments of the smart manufacturing pilot prototype, deployed on [vim-emu](https://osm.etsi.org/wikipub/index.php/VIM_emulator). This is a living document until the prototype is ready. A more complex version of this prototype was shown at [IEEE NetSoft 2019](https://github.com/sonata-nfv/tng-industrial-pilot/wiki/Demo-NetSoft2019-vim-emu).

## Pointers to Artifacts
- VNFs
  - [VNF: cc-cloudconnector-emulator (part of NS1)](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/vnfs/cc-cloudconnector-emulator)
  - [VNF: eae-edgeanalyticsengine-emulator (part of NS1)](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/vnfs/eae-edgeanalyticsengine-emulator)
  - [VNF: rtr-nat-ubuntu-emulator (part of NS2)](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/vnfs/rtr-nat-ubuntu-emulator)
  - [VNF: mdc-machinedatacollector-emulator (part of NS2)](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/vnfs/mdc-machinedatacollector-emulator)
  - [VNF: dt-digitaltwin-emulator (part of NS2)](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/vnfs/dt-digitaltwin-emulator)

- Descriptor projects (network services and VNFDs)
  - [NS1: Factory edge service (emulator version)](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/sdk-projects/tng-smpilot-ns1-emulator)
  - [NS2: Machine interconnection service (emulator version)](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/sdk-projects/tng-smpilot-ns2-emulator)

## Overview
The following figure captures technical details (mostly networking) of the current prototype:

![Tech.Overview](https://github.com/sonata-nfv/tng-industrial-pilot/raw/master/doc/industry-pilot-services-emulator-prototype-details.png)

[Full Figure](https://github.com/sonata-nfv/tng-industrial-pilot/raw/master/doc/industry-pilot-services-emulator-prototype-details.png)

## Data Flow
The following figure shows the data flow of the current prototype:
![Data Flow](https://github.com/sonata-nfv/tng-industrial-pilot/raw/master/doc/industry-pilot-services-emulator-prototype-data-flow.png)

[Full Figure](https://github.com/sonata-nfv/tng-industrial-pilot/raw/master/doc/industry-pilot-services-emulator-prototype-data-flow.png)

## Installation

This section describes how to prepare an empty Ubuntu machine to become an execution environment for the pilot prototype.

### Requirements

* about 4 CPU cores, 8 GB mem, 100GB disk (less might work, but won't be fun)
* Ubuntu 18.04 LTS (fresh!)
* Python2 system wide
    * vim-emu
* Python3 SDK venv:
    * 5GTANGO SDK (project, validate, package)
    * tng-cli

#### Install vim-emu (bare metal)

* First run `sudo apt-get install python-backports.ssl-match-hostname` and `sudo apt remove ufw`
* Then follow [this guide](https://osm.etsi.org/wikipub/index.php/VIM_emulator). Manual installation with option 1 "bare metal".
* Finally `cd ~/vim-emu` and `sudo python setup.py develop`

#### Install 5GTANGO SDK tools and 5GTANGO CLI

Following [this guide](https://sonata-nfv.github.io/sdk-installation), do:

```sh
cd ~/
# install virutalenv
sudo apt install virtualenv
# find out the path to your python3
which python3
# create a fresh virtualenv
virtualenv -p <path_to_python3> venv_tango_sdk
# activate the virtualenv
source venv_tango_sdk/bin/activate

# install tng-sdk-project
pip3 install git+https://github.com/sonata-nfv/tng-sdk-project.git

# install tng-sdk-validator
pip3 install git+https://github.com/sonata-nfv/tng-sdk-validation.git

# install tng-sdk-package
pip3 install git+https://github.com/sonata-nfv/tng-sdk-package

# install tng-cli
pip3 install git+https://github.com/sonata-nfv/tng-cli
```

#### Clone this repo and build VNFs

Clone this repo to get all the demo materials:

```sh
git clone https://github.com/sonata-nfv/tng-industrial-pilot.git
```

Build the VNF containers (that might take time, be patient)

```sh
cd ~/tng-industrial-pilot/vnfs/
sudo ./build_docker_vnfs.sh
```

Done. Your machine is now prepared to execute the walkthrough.

## Walkthrough
Documents how to deploy and run the pilot on the emulator.

### Deploy NS1 and NS2 on emulator

#### Step 0: Prepare VNF containers

In a _first terminal_ window, on the machine on which the emulator is installed, do:

```sh
git clone https://github.com/sonata-nfv/tng-industrial-pilot.git
cd tng-industrial-pilot/vnfs
./build_docker_vnfs.sh
````

This will build all necessary VNFs (Docker containers) that will be used during this demo.

#### Step 1: Start emulator

In a _first terminal_ window, start the emulator and keep it open:

```sh
# Switch to vim-emu folder
$ cd ~/vim-emu
# Start emulator (Attention: Emulator needs Python2 and root access)
$ sudo python2 examples/tango_default_cli_topology_2_pop.py
```
#### Step 2: Create service package

In a _second terminal_ window (in which the Python `virtualenv` in which you installed the 5GTANGO SDK is active), do:

```sh
# switch to the sdk-projects folder of this repository
(venv)$ cd ~/tng-industrial-pilot/sdk-projects/
# package the network services
(venv)$ tng-pkg -p tng-smpilot-ns1-emulator/
(venv)$ tng-pkg -p tng-smpilot-ns2-emulator/
```
The service package file `eu.5gtango.tng-smpilot-ns1-emulator.0.1.tgo` and `eu.5gtango.tng-smpilot-ns2-emulator.0.1.tgo` are created.

#### Step 3: On-board services to emulator

Upload the service packages to the running vim-emu instance:

```sh
(venv)$ ./on-board-ns1.sh
(venv)$ ./on-board-ns2.sh
```

#### Step 4: Instantiate services on emulator

Trigger the instantiation of the uploaded services:

```sh
(venv)$ ./instantiate-ns1.sh
(venv)$ ./instantiate-ns2.sh
```
Wait some seconds until the services are up and running.

**Note:** Step 3 and 4 can be simplified with the helper script (attention: the script also performs Step 6) `./deploy_pilot_on_local_emulator.sh`

#### Step 5: Check service deployment

Check the service status using the vim-emu client (in a _third terminal window_):
```sh
$ vim-emu compute list
# output:
+--------------+---------------+--------------------------------------+------------------+-------------------------+
| Datacenter   | Container     | Image                                | Interface list   | Datacenter interfaces   |
+==============+===============+======================================+==================+=========================+
| dc2          | vnf_eae.cdu01 | sonatanfv/vnf-eae:vimemu             | data             | dc2.s1-eth2             |
+--------------+---------------+--------------------------------------+------------------+-------------------------+
| dc2          | vnf_dt.cdu01  | sonatanfv/vnf-dt:vimemu              | data             | dc2.s1-eth5             |
+--------------+---------------+--------------------------------------+------------------+-------------------------+
| dc2          | vnf_rtr.cdu01 | sonatanfv/vnf-rtr-nat:vimemu         | data,uplink      | dc2.s1-eth3,dc2.s1-eth4 |
+--------------+---------------+--------------------------------------+------------------+-------------------------+
| dc1          | vnf_cc.cdu03  | sonatanfv/vnf-cc-mqttexporter:vimemu | data             | dc1.s1-eth4             |
+--------------+---------------+--------------------------------------+------------------+-------------------------+
| dc1          | vnf_cc.cdu02  | sonatanfv/vnf-cc-processor:vimemu    | data             | dc1.s1-eth3             |
+--------------+---------------+--------------------------------------+------------------+-------------------------+
| dc1          | vnf_cc.cdu01  | sonatanfv/vnf-cc-broker:vimemu       | data             | dc1.s1-eth2             |
+--------------+---------------+--------------------------------------+------------------+-------------------------+
| dc1          | vnf_mdc.cdu01 | sonatanfv/vnf-mdc:vimemu             | data             | dc1.s1-eth6             |
+--------------+---------------+--------------------------------------+------------------+-------------------------+
| dc1          | vnf_cc.cdu04  | sonatanfv/vnf-cc-database:vimemu     | data             | dc1.s1-eth5             |
+--------------+---------------+--------------------------------------+------------------+-------------------------+
```

#### Step 6: Test the deployment:

```sh
# follow logs of cc processor
docker exec -it mn.vnf_cc.cdu02.0 tail -f /var/cc.log
# follow logs of cc mqtt exporter
docker exec -it mn.vnf_cc.cdu03.0 tail -f /var/mqe.log

# alternative: directly subscribe to broker
docker exec -it mn.vnf_cc.cdu02.0 mosquitto_sub -h 30.0.0.1 -p 1883 -v -t WIMMS/+/+
```
#### Step 7: Access edge analytics

Use your browser and go to the Prometheus Dashboard to view the recorded metrics:

* http://127.0.0.1:9090
* http://{your-host}:9090

Select metric `wimms_em63_actsimpara2` and press execute.

#### Step 8: Terminate the services:
**ATTANTION:** It is important to terminate the services before the emulator is stopped, to ensure that the DT correctly unmounts the shared folder. Otherwise vim-emu and the DT container will hang!

```
# helper script (in sdk-projects/)
./terminate_pilot_on_local_emulator.sh
```

## Notes

### Manually interconnect the two services
Do the following to interconnect the two network services:

```sh
# do a containernet> dump or containernet> links to the to wich switch port the router's 'uplink' interface connects
containernet> dc2.s1 ovs-vsctl set port dc2.s1-eth6 tag=2
```
Explanation: The networks of the services are separated with VLANs in vim-emu. With this command we connect the 'uplink' interface of the router to the VLAN of NS1 (tag=2).

This is automatically done by `./instantiate-ns2.sh`.

### LOGs of server processes running in the Dockers:

```sh
# DT: IMMS APP
/var/imms.log
# MDC: Samba
/var/smb.log
# MDC: MDC APP
/var/mdc.log
# CC: Broker
/var/mosquitto.log
# CC: Processor
/var/cc.log

```

### Checks
```sh
# check if the RTR (NS2) can ping CC (NS1)
docker exec -it mn.vnf_rtr.cdu01.0 ping 30.0.0.1
# check if the MDC (NS2) can ping CC (NS1)
docker exec -it mn.vnf_mdc.cdu01.0 ping 30.0.0.1
# check if the MDC (NS2) publishes random data to the CC (NS1) broker
docker exec -it mn.vnf_cc.cdu02.0 mosquitto_sub -h 30.0.0.1 -p 1883 -v -t machines/+/sensors/+
# or (with real MDC)
docker exec -it mn.vnf_cc.cdu02.0 mosquitto_sub -h 30.0.0.1 -p 1883 -v -t WIMMS/+/+
# or (with real CC)
docker exec -it mn.vnf_cc.cdu02.0 tail -f /var/cc.log
```

...
