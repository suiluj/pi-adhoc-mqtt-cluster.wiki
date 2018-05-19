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

Either choose "Batman meshnode **without** bridge" **or** "Batman meshnode **with** bridge":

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

## Batman meshnode with bridge (for internet sharing, not perfect yet)
The following configuration is very similar to the one above but bridges the lan cable connection of a raspberrypi 3 with the batman interface. So the mesh nodes get access to the local network of the eth0 interface which lets them gain access to the internet too. (But at the moment not ssl/https which is unfortunate; I am working on a better solution.)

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

batctl gw_mode server #optional works without too

ip link add name mesh-bridge type bridge
ip link set dev eth0 master mesh-bridge
ip link set dev bat0 master mesh-bridge
ip link set up dev eth0
ip link set up dev bat0
ip link set up dev mesh-bridge

ip addr add 1.0.0.<X>/24 dev mesh-bridge # replace <X> with number (1-255)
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

### Deny wlan0 and eth0 interface to be able to use it as adhoc interface and bridge with the script above
interfaces: wlan0 **and eth0**
Add **these lines** at the end of the file `sudo nano /etc/dhcpcd.conf`:

`sudo nano /etc/dhcpcd.conf`

```
.
. something else is here
.
denyinterfaces wlan0
denyinterfaces eth0
```

## All done -> reboot
Just reboot your device and hope that everything works as expected. ;)  
Now you cannot you your wifi in your normal local router home network. So you have to ssh connect different to your device or use a monitor.

The raspberrypi 3 can be connect via lan cable eth0 to your home network.  
The raspberrypi zero can even connect to your computer via usb. Then you can ssh via usb to your raspberrypi zero and even share the internet of your computer.

Here is an easy video tutorial for the usb ssh raspberrypi zero configuration:  
[YouTube Tutorial SSH over usb0](https://youtu.be/xj3MPmJhAPU)

For internet access just share your internet connection:  
[Windows Internet Sharing](https://pixel.red/guide/sharing-internet-raspberry-pi-via-usb/)  
[macOS Internet Sharing](https://youtu.be/T0QqNkbACrA) 


## Things to improve (Your ideas are welcome! ;) )
* internet sharing over bridge ssl/https does not work
    * something with nat iptables should work but i was not able to configure it  
(Please help 👍)
* adhoc network uses only wep security which is bad and outdated.
    * I read that `wpa_supplicant` is able to create adhoc networks with wpa security but i was not able to successfully configure it. (wpa_supplicant was not able to change the interface in `ibss (adhoc)` mode
* dynamic ip adresses without central dhcp server. some solutions:
    * `sudo avahi-autoipd bat0`
    * Kubernetes

## Some of the sources
**Important note:**  
Some of following sources/tutorials work on older Raspbian versions and not on the new one due to some changes with the network commands and interfaces.  
* [Really good configuration with dhcp gateway: github/nicholasvmoore/raspberrypi-mesh](https://github.com/nicholasvmoore/raspberrypi-mesh)
* [B.A.T.M.A.N. Advanced quick start guide](https://www.open-mesh.org/projects/batman-adv/wiki/Quick-start-guide)
* [github/amroczeK/tribes-mesh-network](https://github.com/amroczeK/tribes-mesh-network/blob/master/b.a.t.m.a.n-adv.md)
* [Reddit: How To Configure batman-adv on the Raspberry Pi 3](https://www.reddit.com/r/darknetplan/comments/68s6jp/how_to_configure_batmanadv_on_the_raspberry_pi_3/)