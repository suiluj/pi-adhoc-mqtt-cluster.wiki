I have created a script to install vernemq on a raspberrypi
The script also installs some important packages including erlang which is used by vernemq.

Just run the following command in your raspberrypi home folder:

`time sh -c "$(curl -sSL https://raw.githubusercontent.com/suiluj/pi-adhoc-mqtt-cluster/master/install_scripts/vernemqinstall.txt)"`