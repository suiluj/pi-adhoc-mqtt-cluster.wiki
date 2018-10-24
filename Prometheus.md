# Prometheus Install and Configuration

## Installation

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

Add the following so last lines of the file look like this:
```
.
. something else before
.
# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
      - targets: ['localhost:9090']

  # The new job for VerneMQ metrics
  - job_name: 'vernemq'
    scrape_interval: 5s
    scrape_timeout: 5s
    static_configs:
      - targets: ['localhost:8888']
```

**Hint:** I changed `targets: ['localhost:8888']` to port 8899 because chronograf uses port 8888. (You have to change the http listener in vernemq too!)


## Simple Autostart with crontab

`crontab -e`

Add this line (perhaps you have to change the path because of the newer version):
```
@reboot /home/pi/prometheus-2.2.1.linux-armv7/prometheus --storage.tsdb.retention=1d --web.enable-lifecycle --config.file=/home/pi/prometheus-2.2.1.linux-armv7/prometheus.yml >/dev/null 2>&1
```


## Autostart with systemctl

`sudo nano /etc/systemd/system/prometheus.service`
```
[Unit]
Description=Runner for Prometheus
After=network.target

[Service]
WorkingDirectory=/home/pi/vernemq/_build/rpi32/rel/vernemq/bin/
ExecStart=/home/pi/prometheus-2.2.1.linux-armv7/prometheus --storage.tsdb.retention=1d --web.enable-lifecycle --config.file=/home/pi/prometheus-2.2.1.linux-armv7/prometheus.yml
User=pi
Type=forking
Restart=always
TimeoutSec=240
RestartSec=30
LimitNOFILE=300000

[Install]
WantedBy=multi-user.target
```

Afterwards run the following commands:
```
sudo systemctl daemon-reload
sudo systemctl enable prometheus.service
sudo systemctl start prometheus.service
```

## Reload config without complete restart

```
curl -X POST http://localhost:9090/-/reload
```
Note that as of Prometheus 2.0, the --web.enable-lifecycle command line flag must be passed for HTTP reloading to work.


## Further configuration tutorial in the making ;)

## Sources
* [Prometheus - GETTING STARTED](https://prometheus.io/docs/prometheus/latest/getting_started/)
* [VerneMQ Cluster Scrape Config](https://vernemq.com/docs/monitoring/prometheus.html)
* [Reloading Prometheus’ Configuration](https://www.robustperception.io/reloading-prometheus-configuration/)
