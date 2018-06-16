# Grafana Install and Configuration

## Old text still Installation

Get to your homefolder if not already (`cd ~`)).  

Get the newest release for armv7 from [this github release page (Link)](https://github.com/prometheus/prometheus/releases)  
At the moment of writing this is [prometheus-2.2.1.linux-armv7.tar.gz](https://github.com/prometheus/prometheus/releases/download/v2.2.1/prometheus-2.2.1.linux-armv7.tar.gz)

For downloading just do:
```
wget https://github.com/prometheus/prometheus/releases/download/v2.2.1/prometheus-2.2.1.linux-armv7.tar.gz
```

Extract and remove archive:
```
tar xvfz prometheus-*.tar.gz
rm prometheus-*.tar.gz
```

Change the configuration for adding VerneMQ metrics:
```
cd prometheus-*
nano prometheus.yml
```



## Some of the sources
**Important note:**  
Some of following sources/tutorials work on older Raspbian versions and not on the new one due to some changes with the network commands and interfaces.  
* [Install Grafana and influxdb on rpi](https://canox.net/2018/01/installation-von-grafana-influxdb-telegraf-auf-einem-raspberry-pi/)
