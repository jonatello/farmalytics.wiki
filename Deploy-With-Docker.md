# Docker

The goal of the Docker folder is to make the setup and configuration of the Raspberry Pi nodes and the ELK stack as simple as possible.

## Raspberry Pi Node
1. Follow the steps under [Configuring the Operating System](https://github.com/jonatello/farmalytics/wiki/Configuring-a-Node-(Software)#configure-the-operating-system) to do the initial setup of the Raspberry Pi
2. Download the Farmalytics repo
    1. Install Git `sudo apt-get install git -y`
    2. Pull the repo `git pull https://github.com/jonatello/farmalytics.git`
    3. Enter the repo `cd farmalytics/Docker/RPi-Node`
3. Compile filebeat
    1. Install Golang `sudo apt-get install golang -y`
    2. Make the build script executable `chmod +x build_filebeat.sh`
    3. Execute the build script `./build_filebeat.sh` (this step can take a while and gives little progress information)
4. Update the filebeat config
    1. Using your favorite text editor, update "hosts" IP in `filebeat.yml` to point to your ELK stack
5. Update the environment variables file (contains sensor, OpenWeather API, and timezone vars)
    1. Using your favorite text editor, update the information in `farmalytics.env`
6. Update the motion config file
    1. Using your favorite text editor, update the config information in `motion/motion.conf`
7. Install Docker
    1. Install python and pip `sudo apt install -y python python-pip libffi-dev python-backports.ssl-match-hostname`
    2. Download Docker install script `curl -sSL https://get.docker.com | sh`
    3. Add current user to be able to run Docker commands without sudo `sudo usermod -aG docker $(whoami)`
    4. Install docker-compose `sudo pip install docker-compose`
8. Build comtainers `docker-compose build`
9. Run the containers in attached mode to make sure there are no errors `docker-compose up`
10. Bring down the containers with ctrl+c
11. Run the containers in daemon mode `docker-compose up -d`

## Elastic Stack Node
1. Download the Farmalytics repo
    1. Install Git `sudo apt-get install git -y`
    2. Pull the repo `git pull https://github.com/jonatello/farmalytics.git`
    3. Enter the repo `cd farmalytics/Docker/ELK`
2. Install Docker (steps here will depend on your operating system)
3. Install docker-compose (steps here will depend on your operating system)
4. Build comtainer `docker-compose build`
5. Run the container in attached mode to make sure there are no errors `docker-compose up`
6. Bring down the container with ctrl+c
7. Run the container in daemon mode `docker-compose up -d`
8. Go to http://docker_host:5601 to view and configure Kibana (it may take a few minutes for it to finish initializing)