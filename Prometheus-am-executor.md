## Prometheus-am-Executor
The prometheus-am-executor is a HTTP server that receives alerts from the Prometheus Alertmanager and executes a given command with alert details set as environment variables. (Based on Go language).

### Building
- It is Go based Project. Pre-requisite- Go should be installed Properly.  Steps followed to build this Project are-
- Step1- cd $GOPATH
- Step2- cd src/github.com
- Step3- mkdir imgix/prometheus-am-executor
- Step4- cd imgix/prometheus-am-executor
- Step4- git clone https://github.com/imgix/prometheus-am-executor.git
- Step5- go build

### Running prometheus-am-executor
Make changes to examples/reboot file in the same folder. It is ".sh" file which will be executed when alert is fired.

### Source- 
https://github.com/imgix/prometheus-am-executor