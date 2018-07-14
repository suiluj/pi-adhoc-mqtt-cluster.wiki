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