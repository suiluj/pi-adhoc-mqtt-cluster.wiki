

# Send data via alfred periodically

Create a systemd service which sends data to alfred periodically:

`nano /home/pi/sendtoalfred.sh`
```
#!/bin/bash

while true
do 
    # hostname at 65
    cat /etc/hostname | sudo alfred -s 65

    # vernemq node name at 66
    CONFIG_FILE=/home/pi/vernemq/_build/rpi32/rel/vernemq/etc/vernemq.conf
    TARGET_KEY=nodename

    VERNEMQNODENAME=$(cat $CONFIG_FILE | grep $TARGET_KEY | cut -d ' ' -f 3)
    echo "${VERNEMQNODENAME}" | sudo alfred -s 66

    # current milliseconds at 67
    echo $(($(date +%s%N)/1000000)) | sudo alfred -s 67
    sleep 1
done

```

<!-- Other things to send:

timestamp - so device a additional info when the last alfred message was sent
macaddress - because alfred mac address not the same as batman-vis
check if vernemq is up vernemq ping (takes too long...) better as extra script perhaps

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
RestartSec=10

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

## Use dash by plotly

### Install dash py plotly
```
pip3 install dash==0.21.1  # The core dash backend
pip3 install dash-renderer==0.13.0  # The dash front-end
pip3 install dash-html-components==0.11.0  # HTML components
pip3 install dash-core-components==0.24.0  # Supercharged components
pip3 install plotly --upgrade  # Plotly graphing library used in examples

pip3 install visdcc # network graph plugin

```

## Install redis for data sharing between dash and other python scripts

```
sudo apt-get update
sudo apt-get install redis-server
```

```
sudo nano /etc/redis/redis.conf
```

Comment the following in the config (lines 202 ff.):
```
# save 900 1
# save 300 10
# save 60 10000
```

Add the following in the config (line 538):
```
maxmemory 50mb
```

Reboot


## Install redis libs
```
pip3 install redis
pip3 install hiredis
pip3 install pandas
```


## Install tmux for easy starting and developing

```
sudo apt-get update
sudo apt-get install tmux -y
```

side by side view scripted tutorial:  
[Youtube Video](https://youtu.be/QhLSMdHEal0)  

```
touch ~/tmux-dashall.sh
chmod u+x tmux-dashall.sh
nano tmux-dashall.sh
```

Content:

```
... still writing
```




## Sources
* [Dash documentation](https://dash.plot.ly/)
* [Redis on a Raspberry Pi](https://github.com/cjus/hydra-cluster/wiki/Redis-on-a-Raspberry-Pi)
* [Redis cli](https://redis.io/topics/rediscli)