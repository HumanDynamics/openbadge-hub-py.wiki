# Background
Once you finish programming all of your badges, you can use the badge hub to initialize the badges and periodically pull data. For this version of the badges, we use a Python-based hub to perform these operations. The code was tested mainly on Ubuntu (14.04) and Raspbian.

Every time a badge is turned on, it will wait for a hub to connect and send the current time so it can initialize the badge's internal clock.

# installation
## Prerequisites
The main prerequisite (other than using a computer with bluetooth 4.0), is BlueZ 5.23 or higher, preferably 5.29 or higher. The latest Raspbian (Jessie) comes with BlueZ 5.23 wish is not great, but seems to be working. Other version and distributions might not come with BlueZ 5.23+. To check the version on your machine, run:
```
bluetoothd -v
```

## Installing BlueZ 5.XX - Ubuntu 14.04 and Raspbian Wheezy
If you decided to install a new version of BlueZ, you are likely to need to install it from the source. Here's the procedure we have been using. It's been tested on Raspbian Wheezy and Ubuntu 14.04 and seems to be working well. 

If you are using Raspbian Jessie, skip to the next section

Install dependencies:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get -y install libdbus-1-dev libdbus-glib-1-dev libglib2.0-dev libical-dev libreadline-dev libudev-dev libusb-dev make
```

Download and install [BlueZ](http://www.bluez.org/download/) version 5.29 or higher:
```
wget http://www.kernel.org/pub/linux/bluetooth/bluez-5.37.tar.xz
tar xf bluez-5.37.tar.xz
cd bluez-5.37
mkdir release
./configure --disable-systemd
make -j4
sudo make install
```

## Installing BlueZ 5.XX - Raspbian Jessie
Upgrading BlueZ when an existing 5.XX package already exists is not simple. We have been working on an Ansible script that does that, but it is not ready yet. In the meantime, I recommend reading the following sites for more information:
* https://learn.adafruit.com/install-bluez-on-the-raspberry-pi/installation - tutorial by Adafruit described the installation process of a new version of BlueZ. I believe they miss some steps there
* https://www.element14.com/community/community/stem-academy/microbit/blog/2016/09/16/1-microbit-1-raspberry-pi-3-1-bluez-upgrade-1-huge-headache - a comprehensive description of the upgrade process. It it almost complete, but requires some manual execution of a command each time you reboot

## Installing the hub code
Optional - create a new Python Virtualenv:
```
cd Place/Where/You/Store/Envs/
virtualenv env
source env/bin/activate
```

clone the project and install the requirements
```
git clone https://github.com/HumanDynamics/openbadge-hub-py.git
cd openbadge-hub-py
sudo pip install -r requirements.txt
```

# Usage
1. Go to the Badge hub library: openbadge-hub-py
2. Create a file called "device_macs.txt", and enter the MAC addresses of your badges. The format for this file is <MAC ADDRESS> <nickname>. Please use the following format for the MAC address: AA:BB:CC:DD:EE:FF
3. Start the hub: sudo ./badge_hub.py pull

The pull command continuously scans for badge within range, sends date for uninitialized badges, and pulls data when available.

# Data and file format
Note - the file format below is obsolete. This section will be updated soon.

The badge hub stores the data received from each badge in a separate file (each file name is based on the MAC address). Data is stored in CSV format with the following structure:

datetime,voltage,sample length,array of samples

* datetime is in YYYY-MM-DD HH24:MI:SS.fff format. For example: 2016-03-04 12:53:30.250, where 250 is the number of milliseconds
* voltage is the voltage of the battery at the time the sample was taken. When the voltage drops below 2.2V data might be noisy
* Sample length is the time, in milliseconds, that each sample represents (or time between samples). This is typically set to 50ms
* Samples array is an array of bytes, each represents one sample. The spacing between samples always equals sample length

Depending on the version of the firmware you are using, there may be duplicates in the data - data are sent in "chunks", with each chunk holding up to 114 bytes. We allow partial chunks to be sent, and therefore the same chunk maybe be sent several times - sometimes as a partial chunk, and later as a full chunk.