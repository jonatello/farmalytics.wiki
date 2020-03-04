Metric will be used to poll for metrics on the nodes and send them to the Elastic Stack

# Install Metricbeat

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

## Install and configure Metricbeat

Set the root path for Go to use

`export GOPATH=~/go`

Get the Beats sources and go to the beats folder

`go get github.com/elastic/beats`

`cd ~/go/src/github.com/elastic/beats`

Checkout the version of Metricbeat that matches your Elastic Stack backend (6.4 here)

`git checkout 6.4`

Change to the metricbeat directory

`cd metricbeat/`

Compiling with Go will likely fail due to a memory allocation failure. Let's prevent that by increasing swap memory from 100MB to 1256MB by editing the dphys-swapfile and then enabling swap

`sudo sed -i 's/100/1256/' /etc/dphys-swapfile`

`sudo dphys-swapfile setup`

`sudo dphys-swapfile swapon`

Compile the package with Go

`sudo GOPATH=~/go make`

Confirm Metricbeat functions by executing the compiled package with the -v (verbose) and -e (print errors to console) flags. If you see no errors, go ahead and stop the process for now.

`./metricbeat -v -e`

Let's create a better folder structure that we can use for the package and logging. We'll start by creating some directories

`sudo mkdir /usr/share/metricbeat /usr/share/metricbeat/bin /etc/metricbeat /var/log/metricbeat /var/lib/metricbeat`

Move all of our metricbeat files and directories into these new directories

`sudo mv metricbeat /usr/share/metricbeat/bin/metricbeat`

`sudo mv module /usr/share/metricbeat/`

`sudo mv modules.d/ /etc/metricbeat/`

`sudo cp metricbeat.yml /etc/metricbeat/metricbeat.yml`

Modify the permissions to 750 and ownership to root:root

`sudo chmod 750 /var/log/metricbeat`

`sudo chmod 750 -R /etc/metricbeat/`

`sudo chown -R root:root /usr/share/metricbeat`

`sudo chown -R root:root /etc/metricbeat`

Create the metricbeat.service using 'metricbeat.service' from code at the following location

`sudo vi /lib/systemd/system/metricbeat.service`

Enable and start the Metricbeat service

`sudo systemctl enable metricbeat`

`sudo systemctl start metricbeat`

Verify it's running and not failed

`sudo systemctl status metricbeat`

# Configure Metricbeat

Configure Metricbeat via metricbeat.yml

`vi /etc/metricbeat/metriceat.yml`

We'll want to comment out the "output" and "hosts" directives under Elasticsearch output, then uncomment the same under Logstash output. We then need to specify the Logstash host from the default "localhost" (replace "logstash.farmalytics.com" appropriately).

`sudo sed -i 's/output.elasticsearch/#output.elasticsearch/' /etc/metricbeat/metricbeat.yml`

`sudo sed -i 's/hosts: \["localhost:9200"\]/#hosts:\["localhost:9200"\]/' /etc/metricbeat/metricbeat.yml`

`sudo sed -i 's/#output.logstash/output.logstash/' /etc/metricbeat/metricbeat.yml`

In this case Logstash is configured to filter on Metricbeat traffic on port 5045, so we'll configure that instead of the default 5044

`sudo sed -i 's/#hosts: \["localhost:5044"\]/hosts: \["logstash.farmalytics.com:5045"\]/' /etc/metricbeat/metricbeat.yml`

Restart metricbeat to use the updated configuration

`sudo systemctl restart metricbeat`

# Load the Kibana Dashboards

In order for the data to be useful, it needs to be presented in a useful way...hence Kibana dashboards. I had quite the struggle with this part given the specific version of my stack (6.4.2) and the oddness of getting specific versions of Beats on the systems I'm using (Raspberry Pi's and FreeBSD). What I eventually did on the FreeBSD jail with Kibana installed is the following

Install the latest version of Beats

`pkg install beats`

Download and extract the 6.4.2 version of Beats directly from Elastic(Linux version in this case)

`curl -L -O https://artifacts.elastic.co/downloads/beats/metricbeat/metricbeat-6.4.2-linux-x86_64.tar.gz`

`tar xzvf metricbeat-6.4.2-linux-x86_64.tar.gz`

`cd metricbeat-6.4.2-linux-x86_64`

Run Metricbeat using the default jail path to metricbeat.yml, it will detect the "kibana/6" directory in the current directory and upload them appropriately

`metricbeat setup --dashboards -c /usr/local/etc/metricbeat.yml`

## Load the Elasticsearch Template

Use metricbeat.template.json in this repo for 6.4.2 specifically as well as the shard settings, this also uses the "metricbeat-*" index. Assuming you are on the server running Elastic, run the following

`curl -XPUT 'http://localhost:9200/_template/metricbeat' -H 'Content-Type: application/json' -d@"metricbeat.template.json"`