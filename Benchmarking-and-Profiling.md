# Benchmarking and Profiling of the Industrial Pilot

This wikipage describes benchmarking and profiling expoeriments that we plan do perform to show the tight coupling between WP4 (benchmarking and profiling) and  WP7 (pilot).

Main heads involved:

* Manuel
* Stefan
* Tasos
* Eleni

Goal to publish to [this call](http://www.ieee-ies.org/images/files/tii/ss/2019/AI-Driven-Developments-in-5G-Envisioned-Industrial-Automation-Big-Data-Perspective-2019-1-19.pdf).

## Benchmarking Experiments

### Overview

Idea is to focus on the CNFs that are relevant for the performance and skip CNFs that are not interesting for benchmarking, e.g., the EAE is more or less a user interface and not relevant for benchmarking experiments. Also the DT is considered to live outside the service in a real setup. Still the DT might server as stimuli probe.

| Name | Involved CDUs | Effort | Stimuli Probe | Measurem. Probe | 
| --- | --- | --- | --- | --- |
| cnf_cc_01 | broker | low | MQTT | MQTT  
| cnf_cc_02 | broker, processor | medium | MQTT | MQTT 
| cnf_cc_03 | broker, prom. exporter, prometheus | medium | MQTT | (?) 
| cnf_cc_04 | broker, processor, prom. exporter, prometheus | medium | MQTT | MQTT / (?)
| cnf_mdc_01 | mdc | high | SMB | MQTT
| e2e_pilot_01 | modc, rtr, broker, processor, prom. exporter, prometheus | high | SMB | MQTT / (?)

### Experiment: cnf_cc_01
Description: Test the MQTT broker as central component of the pilot in isolation. Measure how much messages we can pump through it (per second).

### Experiment: cnf_cc_02
Description: Test the CC processor (together with the broker from which the processor gets its data). Measure how much messages it can translate and forward (per second).

### Experiment: cnf_cc_03
Description: Test the CC's local storage backend (implemented through Prometheus) that uses the broker as data source. Not fully clear what to measure here, since Prometheus fetches the data in fixed intervals. Maybe we can play with those intervals as one of the config parameters?

### Experiment: cnf_cc_04
Description: Test the full CC. Combines cnf_cc_02 and cnf_cc_03. Multiple measurements needed.

### Experiment: cnf_mdc_01
Description: Test how fast the MDC can collect Euromap63 data. Building the right traffic generator for this is a bit challenging (the DT might be reused).

### Experiment: e2e_pilot_01
End-to-end pilot with all perf. relevant VNFs


## Profiling Analysis

TBD

## Integration

Prometheus really the right thing? If I stop a DB, things are lost. I can not share the data of the DB etc. .... Maybe simple CSVs are more suitable? 