# Benchmarking and Profiling of the Industrial Pilot

This wikipage describes benchmarking and profiling expoeriments that we plan do perform to show the tight coupling between WP4 (benchmarking and profiling) and  WP7 (pilot).

Main heads involved:

* Manuel
* Stefan
* Tasos
* Eleni

## Benchmarking Experiments

### Overview

Idea is to focus on the CNFs that are relevant for the performance and skip CNFs that are not interesting for benchmarking, e.g., the EAE is more or less a user interface and not relevant for benchmarking experiments. Also the DT is considered to live outside the service in a real setup. Still the DT might server as stimuli probe.

| Name | Involved CDUs | Effort | Stimuli Probe | Measurem. Probe | 
| --- | --- | --- | --- | --- |
| cnf_cc_01 | broker | low | MQTT | MQTT  
| cnf_cc_02 | broker, processor | medium | MQTT | MQTT 
| cnf_cc_03 | broker, prom. exporter, prometheus | medium | MQTT | (?) 
| cnf_cc_04 | broker, processor, Prom. exporter, prometheus | medium | MQTT | MQTT / (?)
| cnf_mdc_01 | mdc | high | SMB | MQTT
| e2e_pilot_01 | broker | high | SMB | MQTT / (?)

### Experiment: cnf_cc_01
TBD

### Experiment: cnf_cc_02
TBD

### Experiment: cnf_cc_03
TBD

### Experiment: cnf_cc_04
TBD

### Experiment: cnf_mdc_01
TBD

### Experiment: e2e_pilot_01
End-to-end pilot with all perf. relevant VNFs


## Profiling Analysis

TBD