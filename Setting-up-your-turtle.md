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

# Updating the auto start section
## Using cron
crontab -e
@reboot python <path to your RunRobot.py>
## Naming your turtle (changing the host name)

# Installing Low Level Drivers
## Cloning the repository
At the command line prompt type: 

    git clone https://github.com/RobotTurtles/low-level-drivers.git

## Installing the driver
Go into the user directory:

    cd low-level-drivers/ServoBlaster/user

Run the install program:

    sudo make install

# Installing Mid Level Routines
## Cloning the repository

    git clone https://github.com/RobotTurtles/mid-level-routines.git

## Running your first command
Go to the mid-level-routines directory

    cd into mid-level-routines

launch python:

    python

Type the following:

    from Movement import Movement
    m = Movement()

Now you can do one of the following two things:

To tell your turtle to drive forward:

    m.moveCM(#) where # is the number of seconds (negative for backward)

To tell your turtle to turn:

    m.turnDegrees(#) where # is the number of seconds to turn (positive for right, negative for left)
