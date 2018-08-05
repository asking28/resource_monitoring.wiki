### Install Grafana 
- sudo yum install https://s3-us-west-2.amazonaws.com/grafana-releases/release/grafana-5.1.4-1.x86_64.rpm

### Start the server (init.d)
- sudo service grafana-server start

### Adding Data source.
- Graphite 
- InfluxDB
- Prometheus
### Using Prometheus in Grafana
- Grafana includes built-in support for Prometheus. <br/>

### Adding the data source to Grafana.
- Open the side menu by clicking the Grafana icon in the top header.
- In the side menu under the Dashboards link you should find a link named Data Sources.
- Click the + Add data source button in the top header.
- Select Prometheus from the Type dropdown.

![](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/grafana_1.png)

### Query Editor
Open a graph in edit mode by click the title > Edit (or by pressing e key while hovering over panel).