Spopi can only work on Raspberry Pi 2 and 3

# Installation

## Raspbian 2016-02-26
Download last Raspbian Jessie img [here](https://www.raspberrypi.org/downloads/raspbian/)
* [Install Raspbian on Mac](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)
* [Install Raspbian on Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)
* [Install Windows on Linux](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)

Then you can insert the USD card in the Raspberry Pi 2

## change default keyboard configuration
sudo raspi-config
=> International option and change keyboard configuration
=> expand filesystem
## Network
By default Raspbian as DHCP on the network interface. If you want static IP address, you have to modify /dev/network/interface/.

Replace 



address 192.168.2.12
netmask 255.255.255.0
gateway 192.168.2.1
On peut aussi mettre le DNS !!!
dns-nameservers 192.168.2.1 8.8.8.8