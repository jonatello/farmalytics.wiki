Filebeat will be used to read in the /var/log/farmalytics logs and send them to the Elastic Stack

# Configure Filebeat

## Install python-pip, git, and virtualenv dependencies

These might already be installed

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

`cd ~/go/src/github.com/elastic/beats`

Checkout the version of Filebeat that matches your Elastic Stack backend (6.4 here)

`git checkout 6.4`

Change to the filebeat directory

`cd filebeat/`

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

`sudo mv filebeat /usr/share/filebeat/bin/filebeat`

`sudo mv module /usr/share/filebeat/`

`sudo mv modules.d/ /etc/filebeat/`

`sudo cp filebeat.yml /etc/filebeat/filebeat.yml`

Modify the permissions to 750 and ownership to root:root

`sudo chmod 750 /var/log/filebeat`

`sudo chmod 750 -R /etc/filebeat/`

`sudo chown -R root:root /usr/share/filebeat`

`sudo chown -R root:root /etc/filebeat`

Create the filebeat.service using 'filebeat.service' from code at the following location

`sudo vi /lib/systemd/system/filebeat.service`

Enable and start the Filebeat service

`sudo systemctl enable filebeat`

`sudo systemctl start filebeat`

Verify it's running and not failed

`sudo systemctl status filebeat`

## Configure Filebeat

Configure Filebeat via filebeat.yml

`vi /etc/filebeat/filebeat.yml`

We'll want to comment out the "output" and "hosts" directives under Elasticsearch output, then uncomment the same under Logstash output. We then need to specify the Logstash host from the default "localhost" (replace "logstash.farmalytics.com" appropriately).

`sudo sed -i 's/output.elasticsearch/#output.elasticsearch/' /etc/filebeat/filebeat.yml`

`sudo sed -i 's/hosts: \["localhost:9200"\]/#hosts:\["localhost:9200"\]/' /etc/filebeat/filebeat.yml`

`sudo sed -i 's/#output.logstash/output.logstash/' /etc/filebeat/filebeat.yml`

`sudo sed -i 's/#hosts: \["localhost:5044"\]/hosts: \["logstash.farmalytics.com:5044"\]/' /etc/filebeat/filebeat.yml`

Within the same config, set the log type to be enabled and add our custom log path

`sudo sed -i 's/enabled: false/enabled: true/' /etc/filebeat/filebeat.yml`

`sudo sed -i 's/#- c:\\programdata\\elasticsearch\\logs\\\*/- \/var\/log\/farmalytics\/*.log/' /etc/filebeat/filebeat.yml`

Restart filebeat to use the updated configuration

`sudo systemctl restart filebeat`