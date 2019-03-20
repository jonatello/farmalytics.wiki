I would love to play with and create guides for a wide range of hardware, but you have to start somewhere...The following hardware is being used in this guide (in progress):

* Raspberry Pi Zero W (https://www.raspberrypi.org/products/raspberry-pi-zero-w/). In this case specifically it was convenient to buy a "CanaKit" starter kit which also includes a 16GB MicroSD card, Micro USB power supply, USB OTG cable, USB to Micro USB adapter, and Mini HDMI adapter
* DHT22/AM2302 Digital Temperature and Humidity Sensor Module (https://www.adafruit.com/product/393)
* SunFounder Photoresistor Light Sensor Module (https://www.sunfounder.com/photoresistor-sensor-module.html)
* Kuman Soil Moisture Sensor Kit (http://www.kumantech.com/kuman-5pcs-soil-moisture-sensor-kit-with-jumer-and-dupont-cables-for-raspberry-pi-arduino-uno-r3-mega-2560-automatic-watering-system-ky70_p0389.html)

# Configure the Hardware

Set it all up...will add specific wiring steps later

# Configure the Operating System

I will start by referencing this excellent guide - https://learn.sparkfun.com/tutorials/getting-started-with-the-raspberry-pi-zero-wireless/all

I like this guide because it gives a great overview of more than just booting a Raspberry Pi. Essentially, after everything is wired, powered on, and connected to a monitor for the first time, we'll need to use either NOOBS or a .img file for initializing the OS. I'm using NOOBS, because it came on the device, and I feel there will be more interesting challenges to write about...

## Initial Configuration with NOOBS

Upon the initial boot when NOOBS appears (v2.7 at this time) it's a good idea to go ahead and configure wireless so we can get this headless as soon as possible. Click "Wifi networks" or hit the "w" key to bring up the wireless network configuration menu. Select the appropriate wireless network and enter the proper credentials > OK.

It's also a good time to set your language. Hit the "l" key to bring up the language dropdown, select what is appropriate for you, then hit Enter to set it.

Back on the NOOBS menu, select Raspbian to be installed (I assume Raspbian Lite would be a better choice, but for this first run I'll keep a GUI just in case it becomes helpful) > click "Install" or hit the "i" key. Confirm (yes) that existing data on the drive can be overwritten. Be patient as the operating system is installed. This is a good time to grab a beer (or coffee).

Click OK to the (hopefully) installation successful message.

If you used NOOBS and installed Raspbian with a desktop, you'll eventually be met with a desktop and "Welcome to Raspberry Pi" wizard. Click "Next" to get started. 

* Set your Country, Language, and Timezone appropriately > Next
* Change the password for 'pi' to something strong > Next
* Select a WiFi Network to connect to > Next
* Update software by clicking Next, then OK upon completion
* Click Reboot

## Continued Initial Setup

Open a Terminal for the next set of steps.

Update the Raspberry Pi firmware

`sudo rpi-update`

Run the initial Raspberry Pi Configuration Tool

`sudo raspi-config`

* Choose option 8 to Update the tool
* Choose option 7, then A1 to expand the filesystem to the entire SD card (if Raspbian was installed using NOOBS this was already done)
* Choose option 2, then N1 to set the hostname
* Select Finish, then Yes to reboot now

Update the list of available packages and their versions, then install all newer versions of available packages (this was already done if you used the "Welcome to Raspberry Pi" wizard)

`sudo apt-get update`

`sudo apt-get upgrade`

Set the root password to something strong (this was already done if you used the "Welcome to Raspberry Pi" wizard)

`passwd pi`

## Enable SSH and add the Farmalytics user

Enable and start the SSH daemon

`sudo systemctl enable ssh`

`sudo systemctl start ssh`

Add a "farmalytics" user for us to use, specify the password then press Enter to use the default for the remaining information prompts

`sudo adduser farmalytics`

Add the new farmalytics user to sudoers via visudo. We will want to look for the line "root    ALL=(ALL:ALL) ALL", and create a copy of it right underneath (but replacing "root" with "farmalytics")

`sudo visudo`

Now is a good time to verify the IP address and reboot

`ifconfig`

`sudo shutdown -r now`

You should now be able to SSH into the device! Test and confirm before unplugging from your monitor to save yourself any frustration. The rest of these steps assume you are using the farmalytics account, not root.

# Configure the Sensors

## Configure the AM2302 Temperature/Humidity Sensor

Here's a great guide - https://www.modmypi.com/blog/am2302-temphumidity-sensor

Clone the Adafruit software that interfaces with the sensor from Github

`cd ~`

`git clone https://github.com/adafruit/Adafruit_Python_DHT.git`

`cd Adafruit_Python_DHT`

Install the dependencies

`sudo apt-get install build-essential python-dev`

Install the library for the Adafruit_DHT python module

`sudo python setup.py install`

Test the sensor with a provided example program. In this case we are providing the parameters "2302" because that is the sensor we are using and "4" because that is the GPIO pin we are connecting the sensor to with the yellow wire

`cd examples`

`sudo ./AdafruitDHT.py 2302 4`

You should get a response with a "Temp" and "Humidity" value

## Configure the Sunfounder Photoresistor

This is a great guide - https://www.sunfounder.com/learn/lesson-20-photoresistor-module-sensor-kit-v2-0-for-b.html

Clone the Sunfounder software that interfaces with the sensor from Github 

`cd ~`

`git clone https://github.com/jonatello/farmalytics.git`

Install I2C-tools and SMBus

`sudo apt-get install i2c-tools`

`sudo apt-get install python-smbus`

It might be necessary to enable I2C via raspi-config (select Interface options > I2C > Enable, the restart)

`sudo raspi-config`

Test the sensor

`sudo python ~/farmalytics/photoresistor.py`

## Configure the Kuman Soil Moisture Sensor

This is a great guide - https://www.modmypi.com/blog/raspberry-pi-plant-pot-moisture-sensor-with-email-notification-tutorial

Clone the modified ModMyPi Python script (you can skip this step if you configured the photoresistor as it's in the same repo)

`git clone https://github.com/jonatello/farmalytics.git`

Test the sensor by running the following, while it is still running, carefully dip the sensor into water (not all the way up to the wiring, but you should see the second LED come on and off while in/out of moisture)

`sudo python ~/farmalytics/moisture.py`

# Configure logging with cronjobs

Create a folder for logging

`sudo mkdir /var/log/farmalytics`

Copy the logrotate configuration to rotate logs every 7 days

`sudo cp /home/farmalytics/logrotate /etc/logrotate.d/farmalytics`

Edit root's cronjobs and add a line for each sensor, for now the assumption is that each sensor will poll once a minute and write to its own log file

`sudo crontab -e`

`* * * * * sudo /home/farmalytics/Adafruit_Python_DHT/examples/AdafruitDHT.py 2302 4 >> /var/log/farmalytics/dht.log`

`* * * * * sudo python /home/farmalytics/farmalytics/photoresistor.py >> /var/log/farmalytics/photoresistor.log`

`* * * * * sudo python /home/farmalytics/farmalytics/moisture.py >> /var/log/farmalytics/moisture.log`

# Configure Filebeat

## Install python-pip, git, and virtualenv dependencies (they might already be installed)

`sudo apt-get install python-pip git`

`sudo pip install virtualenv`

## Install Go version > 1.7

Raspbian has a package for Go 1.7 but this will cause issues with Beats, which is written using Go. Grab the latest ARMv6 package from https://golang.org/dl/ (as of right now, 11.2) 

`wget https://dl.google.com/go/go1.11.2.linux-armv6l.tar.gz`

Untar the package

`sudo tar -C /usr/local -xzf go1.11.2.linux-armv6l.tar.gz`

Set the system variable for the Go binary path

`export PATH=$PATH:/usr/local/go/bin`

Set this path in the user profiles and root for persistence

`echo 'PATH=$PATH:/usr/local/go/bin' >> ~/.profile`

`echo 'PATH=$PATH:/usr/local/go/bin' | sudo tee -a /home/pi/.profile`

`sudo ln -s /usr/local/go/bin/go /usr/bin/go`

## Install and configure Filebeat

Set the root path for Go to use

`export GOPATH=~/go`

Get the Beats sources and go to the filebeat folder

`go get github.com/elastic/beats`

`cd ~/go/src/github.com/elastic/`

Checkout the version of Filebeat that matches your Elastic Stack backend (6.2 here)

`git checkout 6.2`

Change to the filebeat directory

`cd beats/filebeat/`

Compiling with Go will likely fail due to a memory allocation failure. Let's prevent that by increasing swap memory from 100MB to 1024MB by editing the dphys-swapfile and then enabling swap

`sudo sed -i 's/100/1024/' /etc/dphys-swapfile`

`sudo dphys-swapfile setup`

`sudo dphys-swapfile swapon`

Compile the package with Go

`sudo GOPATH=~/go make`

Confirm Filebeat functions by executing the compiled package with the -v (verbose) and -e (print errors to console) flags. If you see no errors, go ahead and stop the process for now.

`./filebeat -v -e`

Let's create a better folder structure that we can use for the package and logging. We'll start by creating some directories

`sudo mkdir /usr/share/filebeat /usr/share/filebeat/bin /etc/filebeat /var/log/filebeat /var/lib/filebeat`

Move all of our filebeat files and directories into these new directories

`sudo mv filebeat /usr/share/filebeat/bin`

`sudo mv module /usr/share/filebeat/`

`sudo mv modules.d/ /etc/filebeat/`

`sudo cp filebeat.yml /etc/filebeat/filebeat.yml`

Modify the permissions to 750 and ownership to root:root

`sudo chmod 750 /var/log/filebeat`

`sudo chmod 750 /etc/filebeat/`

`sudo chown -R root:root /usr/share/filebeat/*`

Enable and start the Filebeat service

`systemctl enable filebeat`

`systemctl start filebeat`

Verify it's running and not failed

`systemctl status filebeat`

## Configure Filebeat

Configure Filebeat via filebeat.yml

`vi /etc/filebeat.yml`

We'll want to comment out the "output" and "hosts" directives under Elasticsearch output, then uncomment the same under Logstash output. We then need to specify the Logstash host from the default "localhost" (replace "logstash.farmalytics.com" appropriately).

`sudo sed -i 's/output.elasticsearch/#output.elasticsearch/' /etc/filebeat/filebeat.yml`

`sudo sed -i 's/hosts: \["localhost:9200"\]/#hosts:\["localhost:9200"\]/' /etc/filebeat/filebeat.yml`

`sudo sed -i 's/#output.logstash/output.logstash/' /etc/filebeat/filebeat.yml`

`sudo sed -i 's/#hosts: \["localhost:5044"\]/hosts: \["logstash.farmalytics.com:5044"\]/' /etc/filebeat/filebeat.yml`

Restart filebeat to use the updated configuration

`systemctl restart filebeat`