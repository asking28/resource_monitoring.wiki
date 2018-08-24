## Prometheus Mongo_DB Exporter
MongoDB exporter for prometheus.io, written in go. <br/>
### Grafana MongoDB Exporter.

![mongo_exporter1](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/mongo_exporter1.PNG)

### Installing
 Download binary release from - <br/>
https://github.com/dcu/mongodb_exporter/releases

### Building
Requires glide and GO installed for dependency management <br/>
https://github.com/Masterminds/glide <br/>

- git clone git@github.com:dcu/mongodb_exporter.git $GOPATH/src/github.com/dcu/mongodb_exporter <br/>
- cd $GOPATH/src/github.com/dcu/mongodb_exporter <br/>
- make build <br/>

### To run Mongodb_exporter use the command below rather than simply running ./mongodb_exporter. This is to handle replset errors. <br/>
 ./mongodb_exporter --mongodb.collect.replset=false --mongodb.collect.oplog=false &

### Source

https://github.com/dcu/mongodb_exporter