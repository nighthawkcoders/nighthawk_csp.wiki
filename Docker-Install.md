# Install docker on your EC2 machine or on your own machine

## Installing Docker on Linux and EC2 Machines:
This guide will assume you are using Ubuntu as your Linux distro.

If you are using a different distro, then look up the install instructions for your distro.
```
sudo apt-get update; sudo apt-get upgrade -y
# refresh/update your packages first

sudo apt-get install ca-certificates curl gnupg lsb-release
# install needed tools for docker

sudo mkdir -p /etc/apt/keyrings
# makes a directory called "/etc/apt/keyrings"

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
# adds Docker's GPG key to the directory you just created

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
# adds Dockers repository

sudo apt-get update
# refresh your repositories and packages

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
# install Docker and its related tools

sudo usermod -aG docker $USER
# adds your user to the docker group, so you wont need to prefix docker commands with "sudo"
# log out and log back in again for it to take effect

# done!
```

## Installing Docker on Mac:
Use this link here:

https://docs.docker.com/desktop/mac/install/

You can install the Docker Desktop app through there.

Also I'm pretty sure there isn't the standalone Docker Engine (the one that lets you use Docker in the CLI), same thing for Windows users. Sorry :(

## Installing Docker on Windows:
This one is a bit more complicated, because Windows is not Unix based unlike Linux and Mac. Therefore you need to install a tool called WSL

### Installing WSL 2
WSL (Windows Subsystem for Linux) is an amazing tool that allows you to run Linux commands on Windows systems!

Open PowerShell __as admin__ and enter the following command:
```
wsl --install
```
This will first install WSL, and then install Ubuntu as the default distro. 

* Note: you can install a different distro in the Microsoft Store, just search Linux distro you'd like to use.
 
You should reboot after this command completes successfully.

### Setting up Ubuntu for WSL
Once rebooted, hit the meta key (the key that usually has the Windows logo on it) and search for "ubuntu". It should show you an app called "Ubuntu"

This will bring up a window that looks similar to CMD (command prompt app).

WIP

