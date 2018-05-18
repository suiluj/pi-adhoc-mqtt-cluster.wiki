I have created a script to install vernemq on a raspberrypi
The script also installs some important packages including erlang which is used by vernemq.

Just run the following command in your raspberrypi home folder:

`time sh -c "$(curl -sSL https://raw.githubusercontent.com/suiluj/pi-adhoc-mqtt-cluster/master/install_scripts/vernemqinstall.txt)"`

This procedure takes a lot of time. Because of the `time` at the beginning of the command you get the execution time after it has finished.

On my RaspberryPi Zero W it took XX minutes.
The RaspberryPi 3 B+ took XX minutes.
This also depends on your internet connection speed. But most of the time takes the compiling of erlang.

