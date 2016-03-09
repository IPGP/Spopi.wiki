Welcome to the Spopi wiki!

# Installation

## Raspbian 2016-02-26
Download last Raspbian Jessie img [here](https://www.raspberrypi.org/downloads/raspbian/)
* [Install Raspbian on Mac](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)
* [Install Raspbian on Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)
* [Install Windows on Linux](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)

## Network

Configurer le réseau dans /dev/network/interface/ .Par defaut c'est du DHCP sinon, changer l'adresse IP en static avec netmastk et gateway
address 192.168.2.12
netmask 255.255.255.0
gateway 192.168.2.1
On peut aussi mettre le DNS !!!
dns-nameservers 192.168.2.1 8.8.8.8