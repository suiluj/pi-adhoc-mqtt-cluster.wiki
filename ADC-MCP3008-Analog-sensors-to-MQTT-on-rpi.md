## ADC MCP3008 Analog sensors to MQTT on rpi

Read analog sensor values and send them with mqtt.

## Activate SPI

`sudo raspi-config`  
Interface options  
Activate SPI  
Reboot raspberry pi

### Install gpiozero

https://gpiozero.readthedocs.io/en/stable/installing.html

```
sudo apt install python3-gpiozero
```


<!-- ### Install spidev

https://www.raspberrypi-spy.co.uk/2014/08/enabling-the-spi-interface-on-the-raspberry-pi/

```
# sudo apt-get install python-dev
sudo apt-get install python3-dev
sudo apt-get install python3-spidev

git clone https://github.com/doceme/py-spidev.git
cd py-spidev
make
sudo make install -->


http://www.takaitra.com/posts/492

### lm 335 to 92


Resistor!  
https://electronics.stackexchange.com/questions/1358/what-is-the-minimum-supply-voltage-for-an-lm335

http://www.learningaboutelectronics.com/Articles/LM335-temperature-sensor-circuit.php


http://www.ti.com/lit/ds/symlink/lm135a.pdf  
http://www.ti.com/product/LM335#

## Sources
* [Old: MCP3008: Am Raspberry Pi analoge Signale auslesen](https://tutorials-raspberrypi.de/raspberry-pi-mcp3008-analoge-signale-auslesen/)
* [GPIO Zero - API - SPI Devices](http://gpiozero.readthedocs.io/en/v1.4.1/api_spi.html)
* [Using MCP3008 to measure temperature with GPIO Zero and RasPiO Pro Hat](https://raspi.tv/2016/using-mcp3008-to-measure-temperature-with-gpio-zero-and-raspio-pro-hat)
* [Raspberry Pi Website - SPI](https://www.raspberrypi.org/documentation/hardware/raspberrypi/spi/)
