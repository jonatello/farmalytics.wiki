In this example I'm using a Raspberry Pi Zero W with an Adafruit RFM95W bonnet in order for it to communicate over Meshtastic:

* Raspberry Pi Zero W (https://www.raspberrypi.org/products/raspberry-pi-zero-w/)
* Adafruit Lora Radio bonnet with OLED - RFM95W (https://www.adafruit.com/product/4074)

# Configure the Operating System

https://github.com/jonatello/farmalytics/wiki/Configuring-a-Node-(Software)

Ensure it is running Raspbian 12 (bookworm)

# Install Meshtastic

This guide is a great starting place and includes supported hardware - https://meshtastic.org/docs/hardware/devices/linux-native-hardware/

The following steps should all be done within the terminal:

Add the meshtastic repository and install meshtasticd

`echo 'deb http://download.opensuse.org/repositories/network:/Meshtastic:/beta/Raspbian_12/ /' | sudo tee /etc/apt/sources.list.d/network:Meshtastic:beta.list`

`curl -fsSL https://download.opensuse.org/repositories/network:Meshtastic:beta/Raspbian_12/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/network_Meshtastic_beta.gpg > /dev/null`

`sudo apt update`

`sudo apt install meshtasticd`

Enable SPI and I²C support

`echo 'dtparam=spi=on' | sudo tee -a /boot/firmware/config.txt`

`echo 'dtparam=i2c_arm=on' | sudo tee -a /boot/firmware/config.txt`

# Configure Meshtastic

Enable I²C detection

`sudo sed -i 's/#  I2CDevice/  I2CDevice/g' /etc/meshtasticd/config.yaml`

Enable the Webserver for device management

`sudo sed -i 's/#  Port/  Port/g' /etc/meshtasticd/config.yaml`

`sudo sed -i 's/#  RootPath/  RootPath/g' /etc/meshtasticd/config.yaml`

`sudo sed -i 's/#  SSLKey/  SSLKey/g' /etc/meshtasticd/config.yaml`

`sudo sed -i 's/#  SSLCert/  SSLCert/g' /etc/meshtasticd/config.yaml`

Enable the MAC Address Source for wlan0 (assuming it's using wireless)

`sudo sed -i 's/#  MACAddressSource: eth0/  MACAddressSource: wlan0/g' /etc/meshtasticd/config.yaml`

Add device configuration specific for the RFM95W

`wget https://raw.githubusercontent.com/jonatello/farmalytics/refs/heads/master/lora-Adafruit-RFM9x.yaml`

`sudo mv ./lora-Adafruit-RFM9x.yaml /etc/meshtastic/config.d/`

Enable the meshtasticd service to start on boot and restart it due to new configuration changes

`sudo systemctl enable meshtasticd`

`sudo systemctl restart meshtasticd`