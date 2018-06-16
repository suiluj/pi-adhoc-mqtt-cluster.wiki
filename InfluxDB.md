# InfluxDB

## Install InfluxDB on a raspberry pi

I have created a script to install influxdb on a raspberrypi.

Just run the following command:

```
time sh -c "$(curl -sSL https://raw.githubusercontent.com/suiluj/pi-adhoc-mqtt-cluster/master/install_scripts/influxdbinstall.txt)"
```

This procedure takes some time. Because of the `time` at the beginning of the command you get the execution time after it has finished.

On my RaspberryPi Zero W it took XX minutes.  
The RaspberryPi 3 B+ took about 2 minutes.  
This also depends on your internet connection speed.  

## Install Chronograph on a raspberry pi

I have created a script to install influxdb on a raspberrypi.

Just run the following command:

```
time sh -c "$(curl -sSL https://raw.githubusercontent.com/suiluj/pi-adhoc-mqtt-cluster/master/install_scripts/influxdbinstall.txt)"
```

This procedure takes some time. Because of the `time` at the beginning of the command you get the execution time after it has finished.

On my RaspberryPi Zero W it took XX minutes.  
The RaspberryPi 3 B+ took about 2 minutes.  
This also depends on your internet connection speed.  

## Install python library
```
pip3 install influxdb
pip3 install --upgrade influxdb
```



## Some of the sources
**Important note:**  
Some of following sources/tutorials work on older Raspbian versions and not on the new one due to some changes with the network commands and interfaces.  
* [InfluxDB install docs](https://docs.influxdata.com/influxdb/v1.5/introduction/installation/)
* [Chronograph install docs](https://docs.influxdata.com/chronograf/v1.5/introduction/installation/)
* [Install influxdb and grafana on rpi](https://canox.net/2018/01/installation-von-grafana-influxdb-telegraf-auf-einem-raspberry-pi/)
