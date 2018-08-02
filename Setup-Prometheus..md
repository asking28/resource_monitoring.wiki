# Downloading Prometheus
- ### Step1- curl -LO https://github.com/prometheus/prometheus/releases/download/v2.3.2/prometheus-2.3.2.darwin-amd64.tar.gz

- ### Step2- tar -xvzf prometheus-2.3.2.darwin-amd64.tar.gz

## Configuring Prometheus

- ### Step1- sudo nano prometheus.yml

- ### Step2- Sample yml file is below and different components are explained as well.

![](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/as.png)

- **global:**  Global configurations.
- **alerting:** Alertmanager configuration
- **rule_files:** Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
- **scrape_configs:** To give metrics scrape paths.

### Running Prometheus
-  ./prometheus --storage.tsdb.retention=24h &

### Prometheus Config file path
- /usr/local/share/mnt/prometheus-2.3.1.linux-amd64