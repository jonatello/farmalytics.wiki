In addition to the sensors a webcam can be easily added to a node for streaming and capturing timelapses.

In this example we are using a USB webcam (Logitech C270) and a package called Motion.

# Configure the hardware

All we need to do here is connect the USB webcam to the micro USB port on the Pi, we can then make sure it's identified with the following command, which should list out some information about any USB devices

`lsusb`

# Configure Motion

First we will install the package via apt

`sudo apt-get install motion`

Next we will update the configuration with the following lines (you can also use motion.conf): W

* Enable the daemon

`sed -i 's/daemon off/daemon on/g' /etc/motion/motion.conf`

* Set the framerate to 1500

`sed -i 's/daemon off/daemon on/g' /etc/motion/motion.conf`

e are going to enable the daemon, set the framerate to 1500, set the stream port to 8081, set the stream quality to 100, disable streaming to localhost, disable the web control from localhost, set the quality to 100, set the width and height to 720 x 480, and set post capture to 5.



Update