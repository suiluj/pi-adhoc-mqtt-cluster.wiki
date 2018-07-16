# Batman-Adv ALFRED and vis install

I have created a script to install the newest version (at this time 2018.1) of alfred on a raspberrypi.

Just run the following command:

```
time sh -c "$(curl -sSL https://raw.githubusercontent.com/suiluj/pi-adhoc-mqtt-cluster/master/install_scripts/batmanalfredinstall.txt)"
```

This procedure takes some time. Because of the `time` at the beginning of the command you get the execution time after it has finished.

On my RaspberryPi Zero W it took about 7 minutes.  
The RaspberryPi 3 B+ took XX minutes.  
This also depends on your internet connection speed.  



## Autostart alfred and batman-vis

Add the following at the end of your batsetup script:  

`nano /home/pi/batsetup-rpi.sh`
```
sleep 10
alfred -i bat0 -m -p 1 &
sleep 10
batadv-vis -i bat0 -s &

```

## Send data periodically

Create a systemd service which sends data to alfred periodically:

`nano /home/pi/sendtoalfred.sh`
```
#!/bin/bash

# hostname at 65
cat /etc/hostname | sudo alfred -s 65

# vernemq node name at 66
CONFIG_FILE=/home/pi/vernemq/_build/rpi32/rel/vernemq/etc/vernemq.conf
TARGET_KEY=nodename

VERNEMQNODENAME=$(cat $CONFIG_FILE | grep $TARGET_KEY | cut -d ' ' -f 3)
echo "${VERNEMQNODENAME}" | sudo alfred -s 66


```

<!-- Other things to send:

timestamp - so device a additional info when the last alfred message was sent
macaddress - because alfred mac address not the same as batman-vis
other... -->




Make the script executable:  
`chmod u+x /home/pi/sendtoalfred.sh`


Create a systemd service which starts the script at startup:

`sudo nano /etc/systemd/system/sendtoalfred.service`
```
[Unit]
Description=Send data to batman alfred
After=network.target

[Service]
WorkingDirectory=/home/pi/
ExecStart=/home/pi/sendtoalfred.sh
User=pi
Type=simple
Restart=always
RestartSec=60

[Install]
WantedBy=multi-user.target
```

Afterwards run the following commands:
```
sudo systemctl daemon-reload
sudo systemctl enable sendtoalfred.service
sudo systemctl start sendtoalfred.service
```

Now the script periodically send data to batman.

## Get information

Read alfred "topic" number 65:  
```
sudo alfred -r 65
```

Get batman-vis dot, json or jsondoc information
```
sudo batadv-vis

sudo batadv-vis -f json

sudo batadv-vis -f jsondoc
```

## Use networkx python library

### Install networkx with all plugins:
```
pip3 install networkx[all]
pip3 install networkx
pip3 install pygraphviz
```

## Use angular with d3.js

```
sudo npm update -g
npm install -g @angular/cli
```

eigentlich besser nicht als sudo:


danach update von 5 weil 6 aktuell:

ng update @angular/cli --migrate-only --from=5.0.1