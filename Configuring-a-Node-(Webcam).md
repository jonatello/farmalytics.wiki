In addition to the sensors a webcam can be easily added to a node for streaming and capturing timelapses.

In this example we are using a USB webcam (Logitech C270) and a package called Motion. Motion streams by default on port 8081

# Configure the hardware

All we need to do here is connect the USB webcam to the micro USB port on the Pi, we can then make sure it's identified with the following command, which should list out some information about any USB devices

`lsusb`

# Configure Motion

First we will install the package via apt

`sudo apt-get install motion`

Next we will update the configuration with the following lines (you can also use motion.conf): W

* Enable the daemon

`sudo sed -i 's/daemon off/daemon on/g' /etc/motion/motion.conf`

* Set the framerate to 30

`sudo sed -i 's/framerate 2/framerate 30/g' /etc/motion/motion.conf`

* Set the stream quality to 100

`sudo sed -i 's/stream_quality 50/stream_quality 100/g' /etc/motion/motion.conf`

* Allow streaming from non-localhost

`sudo sed -i 's/stream_localhost on/stream_localhost off/g' /etc/motion/motion.conf`

* Allow control connections from non-localhost

`sudo sed -i 's/webcontrol_localhost on/webcontrol_localhost off/g' /etc/motion/motion.conf`

* Set jpeg compression quality to 100 percent

`sudo sed -i 's/quality 75/quality 100/g' /etc/motion/motion.conf`

* Set the width to 1280 and height to 720

`sudo sed -i 's/width 320/width 1280/g' /etc/motion/motion.conf`

`sudo sed -i 's/height 240/height 720/g' /etc/motion/motion.conf`

* Set the post capture to 5 frames

`sudo sed -i 's/post_capture 0/post_capture 5/g' /etc/motion/motion.conf`

* Disable saving pictures to prevent storage from filling up

`sudo sed -i 's/output_pictures off/output_pictures on/g' /etc/motion/motion.conf`

* Enable the motion daemon

`sudo sed -i 's/start_motion_daemon=no/start_motion_daemon=yes/g' /etc/default/motion`

Restart the daemon

`service motion restart`

Now that the daemon is started we can browse to the IP on port 8080 and 8081 to view the output of the webcam.