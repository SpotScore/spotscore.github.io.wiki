1. SpotScore application that provides the API is intended to run behind Nginx reverse proxy container.
2. SpotScore application itself runs in container that has installed Node.js v4.
3. Data is handled by PostgreSQL with PostGIS and Hstore extensions.

![](https://dl.dropboxusercontent.com/u/2060778/spotscore-docker-1.svg)


## Environment Setup for Linux (the easy way)
# Prerequisites:
Docker Engine: https://docs.docker.com/installation/ubuntulinux/
Docker Compose: https://docs.docker.com/compose/install/

#Run containers:
1. Git clone code from https://github.com/SpotScore/spotscore or go to your existing project folder.
2. Start terminal and change working directory to be the project's folder.
3. Run: sudo docker-compose up
4. Images are downloaded, containers are run. Go to http://localhost:3000 with your browser and you should get a response.

## Environment Setup for Windows and OS X
Prerequisites:
* Virtualbox: https://www.virtualbox.org/wiki/Downloads
* Vagrant: https://www.vagrantup.com/downloads.html
* Vagrant's plugin vagrant-docker-compose: https://github.com/leighmcculloch/vagrant-docker-compose

Optional:
Vagrant plugin vagrant-vbguest: https://github.com/dotless-de/vagrant-vbguest (installs latest Vbox Guest Additions)

Run containers: 1. Git clone code from https://github.com/SpotScore/spotscore or go to your existing project 2. Start terminal and change working directory to be the project's folder. 3. Run: vagrant up. 4. Go drink a coffee. 5. Vagrant box and docker images are downloaded, containers are run. Go to http://localhost:3000 with your browser and you should get a response.