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

Upon the initial boot when NOOBS appears (v2.7 at this time) it's a good idea to go ahead and configure wireless so we can get this headless as soon as possible. Click "Wifi networks" or hit the "w" key to bring up the wireless network configuration menu. Select the appropriate wireless network and enter the proper credentials > OK.

Back on the NOOBS menu, select Raspbian to be installed (I assume Raspbian Lite would be a better choice, but for this first run I'll keep a GUI just in case it becomes helpful) > click "Install" or hit the "i" key. Confirm (yes) that existing data on the drive can be overwritten.