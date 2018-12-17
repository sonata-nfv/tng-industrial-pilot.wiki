This page is crated by @mpeuster and is used to document the developments of the first pilot prototype, deployed on vim-emu. This is a living document until the prototype is ready.

## Pointers to Issues / Todos

Collection of pointers to related issues among different repositories:

- vim-emu
  - [5GTANGO LLCM: Support for CNFs](https://github.com/sonata-nfv/son-emu/issues/291)
  - [5GTANGO LLCM: Support multi-VDU/CDU VNFs](https://github.com/sonata-nfv/son-emu/issues/290)
- tng-industrial-pilot
  - Project: [Emulator-based Pilot Deployment](https://github.com/sonata-nfv/tng-industrial-pilot/projects/3)
  - Project: [VNF CC Development](https://github.com/sonata-nfv/tng-industrial-pilot/projects/1)
  - Project: [VNF EAE Development](https://github.com/sonata-nfv/tng-industrial-pilot/projects/2)

## Pointers to Artifacts
- VNFs
  - ...
- Descriptor projects (network services and VNFDs)
  - [NS1: Factory edge service (emulator version)](https://github.com/sonata-nfv/tng-industrial-pilot/tree/master/sdk-projects/tng-smpilot-ns1-emulator)

## Walkthrough
Documents how to deploy and run the pilot on the emulator.

**Requirements:**

* Python2 (vim-emu), Python3 (5GTANGO SDK)
* bare-metal installation of [vim-emu](https://osm.etsi.org/wikipub/index.php/VIM_emulator)
* installation of [5GTANGO SDK tools](https://sonata-nfv.github.io/sdk-installation)
* local clone of this repository

### Deploy NS1 on emulator

#### Step 1: Start emulator

In a _first terminal_ window, start the emulator and keep it open:

```sh
# Switch to vim-emu folder
cd ~/vim-emu
# Start emulator (Attention: Emulator needs Python2 and root access)
sudo python2 examples/tango_default_cli_topology_2_pop.py
```
#### Step 2: Create service package

In a _second terminal_ window (in which the Python `virtualenv` in which you installed the 5GTANGO SDK is active), do:

```sh
# switch to the sdk-projects folder of this repository
(venv) cd ~/tng-industrial-pilot/sdk-projects/
# package the network service
(venv) tng-pkg -p tng-smpilot-ns1-emulator/
```
The service package file `eu.5gtango.tng-smpilot-ns1-emulator.0.1.tgo` is created.

#### Step 3: On-board service to emulator

Upload the service package to the running vim-emu instance:

```sh
(venv) curl -i -X POST -F package=@eu.5gtango.tng-smpilot-ns1-emulator.0.1.tgo http://127.0.0.1:5000/packages
```

#### Step 4: Instantiate service on emulator

Trigger the instantiation of the uploaded service:

```sh
(venv) curl -X POST http://fgcn-peuster.cs.upb.de:5000/instantiations -d "{}"
```

#### Step 5: Check service

```sh

```


### Deploy N22 on emulator

## Notes
...
