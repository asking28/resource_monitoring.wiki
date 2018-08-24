## Node exporter
Prometheus exporter for hardware and OS metrics exposed by *NIX kernels, written in Go with pluggable metric collectors.

### Collectors
There is varying support for collectors on each operating system. The tables below list all existing collectors and the supported systems. <br/>

Collectors are enabled by providing a --collector.<name> flag. Collectors that are enabled by default can be disabled by providing a --no-collector.<name> flag.

### Building and Running
- Prerequisites:

- Go compiler
- RHEL/CentOS: glibc-static package.
- Building:

- go get github.com/prometheus/node_exporter
- cd ${GOPATH-$HOME/go}/src/github.com/prometheus/node_exporter
- make
- ./node_exporter <flags>
- To see all available configuration flags:

- ./node_exporter -h

### Grafana System Ram.
![](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/grafana_system_ram.PNG)

### Grafana system Storage.

![](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/grafana_storage.PNG)

### Node Exporter Binary Installation

https://github.com/prometheus/node_exporter/releases

### Source-
https://github.com/prometheus/node_exporter