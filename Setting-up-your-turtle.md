# Setting up Raspbian
## Burning an image
## Connecting to your Raspberry Pi
Your Raspberry Pi is all ready to go! Whats next? Well, you will need to do the following:
### Configure your Pi to use wireless
1. Connect your Pi to a monitor and USB keyboard, and power it up while connected to your network
1. Login, default login/password is pi/raspberry
1. Type "lsusb", make sure your wireless card is shown
1. Install "wicd-curses", 'sudo apt-get install wicd-curses'
1. Run "wicd-curses" by typing "sudo wicd-curses"
1. Find your wireless network, and "configure" it by using the right arrow key (note: you have to specify passphrase vs. hex passwords if you are using WPA). Also, you'll want to configure it to "automatically connect to network"
1.  Connect! At this point it will try to connect to the wireless network. Once successfully connected, quit wicd-curses
1. Type "ifconfig", you should now have the IP address of your turtle!


## Naming your turtle (changing the host name)

# Installing Low Level Drivers
## Cloning the repository
## Installing the driver

# Installing Mid Level Routines
## Cloning the repository
## Running your first command