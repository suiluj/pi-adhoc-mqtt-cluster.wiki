# Install and configure batman-adv and batctl

I have created a script to install the newest version (at this time 2018.1) of batman-adv and batctl on a raspberrypi.
The script also installs some important packages for compiling the module.

Just run the following command:

`time sh -c "$(curl -sSL https://raw.githubusercontent.com/suiluj/pi-adhoc-mqtt-cluster/master/install_scripts/batmaninstall.txt)"`

This procedure takes some time. Because of the `time` at the beginning of the command you get the execution time after it has finished.

On my RaspberryPi Zero W it took XX minutes.
The RaspberryPi 3 B+ took XX minutes.
This also depends on your internet connection speed.

# Configure batman, the adhoc interfaces and optional network bridges at startup
Internal wlan0 will be used for the adhoc network.

## Batman meshnode without bridge (normal easy)
### Create startup script

In your default user folder `/home/pi` create a file for the script:
`sudo nano batsetup-rpi.sh`:

**Do not forget to replace the bracket terms! There are no duplicate IPs allowed and all nodes need to have the same network name and password.**
```
iw wlan0 set type ibss
ip link set wlan0 up
ip addr add 2.0.0.<X>/24 dev wlan0 # replace <X> with number (1-255)


iw wlan0 ibss join <adhocnetworkname> 2432 key d:2:<password>
# replace <adhocnetworkname> with a ssid for example: rpiadhoc
# replace <password> with a password of length 5 or 13 (WEP) for example: abcdefghijklm

modprobe batman-adv
batctl if add wlan0

ip link set up dev wlan0
ip link set up dev bat0

ip addr add 1.0.0.<X>/24 dev bat0 # replace <X> with number (1-255)

batctl gw_mode client # optional if there is a gateway in your network seems to work without too
```

The adhoc range is `2.0.0.<X>`(you later do not use it normally).
The batman range is `1.0.0.<X>` (these are the ips you use to talk to your devices in the batman network).

### Start the script after boot:
Change the `/etc/rc.local`file which will be executed at boot.  
Add the following line **before** `exit 0`:

`/home/pi/batsetup-rpi.sh &`

`sudo nano /etc/rc.local`:
```
.
. something else is here
.
/home/pi/batsetup-rpi.sh &
exit 0
```

### Deny wlan0 interface to be able to use it as adhoc interface with the script above

Add this line at the end of the file `sudo nano /etc/dhcpcd.conf`:

`sudo nano /etc/dhcpcd.conf`

```
.
. something else is here
.
denyinterfaces wlan0
```
