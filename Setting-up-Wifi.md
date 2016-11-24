The turtles take advantage of the fact that you can make a wifi adapter a "host" to ensure you can always connect to the network.

What we basically do is "attempt" to connect to a configured wifi network, and if it doesn't find it, automatically create a "turtle" network. These instructions were adapted from this answer on Stack Overflow: http://raspberrypi.stackexchange.com/questions/44184/switch-between-ap-and-client-mode/44189#44189

# To set this up from scratch do the following:

## Install needed packages

1. install hostapd
`sudo apt-get install hostapd`
1. install dnsmasq
`sudo apt-get install isc-dhcp-server`

## Disable and stop the hostapd, dhcp, and wpa_supplicant 

    systemctl disable hostapd.service
    systemctl disable isc-dhcp-server.service
    systemctl disable wpa_supplicant.service

    systemctl stop hostapd.service
    systemctl stop isc-dhcp-server.service
    systemctl stop wpa_supplicant.service