In addition to the sensors a webcam can be easily added to a node for streaming and capturing timelapses.

In this example we are using a USB webcam (Logitech C270) and a package called Motion.

# Configure the hardware

All we need to do here is connect the USB webcam to the micro USB port on the Pi, we can then make sure it's identified with the following command, which should list out some information about any USB devices

`lsusb`

# Configure Motion

First we will install the package via apt

`sudo apt-get install motion`

Next, edit the configuration (you can also use motion.conf)

`vi /etc/motion/motion.conf`