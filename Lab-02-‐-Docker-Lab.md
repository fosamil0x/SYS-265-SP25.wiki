# Lab 02 | Docker Lab
### Work Summary
This lab involved getting an ubuntu server up and running with Docker, followed by running Wordpress in a docker container. This meant that I had to configure networking and netplan, add a sudo user, and use commands with Docker.  

### Networking and Netplan
Netplan was easy enough to use after finding proper documentation. I thought of it as a more manual process of configuring network information for a machine. The way that I did it was I edited the /etc/netplan/00-installer-config.yaml config file to have the configurations that I needed for this lab. The text below shows the general idea of what I used:

`#network:
  version: 2
  renderer: networkd
  ethernets:
    ens192:
      dhcp4: false
      addresses: [10.0.5.12/24]
      routes:
      - to: default
        via: 10.0.5.2
      nameservers:
       search: [luc.local]
       addresses: [10.0.5.5]`

### Adding a sudo user

* Adding a sudo user is different on ubuntu than on some other linux distros because the sudo group is called sudo, not wheel. The way that I added a user is as follows (using the root account):
     1. `adduser luc`
     2. provide a password when prompted, if not run `passwd luc`
     3. `usermod -aG sudo luc`

### Common Docker Commands

* There were a few commands that I found myself using pretty often throughout this lab. The main ones are as follows:
1. docker run - This is to actual start anything using docker. I imagine that I am only just getting started with this, so I will likely be using docker run a lot. 
2. systemctl status docker - This is to check the status of docker. This isn't necessarily a docker command, but it is used to check docker's status. I also imagine I will be using this a lot, as it may provide insight on later problems. 
3. docker run hello world - This specifically test's if docker is able to pull the image for hello world. This is useful if docker does not seem to be pulling other images. 
4. docker images - This shows you what images are currently downloaded through docker. This will be helpful for seeing what is actually downloaded in docker, rather than just guessing or trying to remember. 