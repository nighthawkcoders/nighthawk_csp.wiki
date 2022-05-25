# What is Docker?
Docker is software to allow you to run services as containers. These containers are completely isolated from the host machine, but still tightly integrated with the host (as in you can interact with the container), they are extremely lightweight compared to virtual machines, and they are portable.

# What is a container?
A [container](https://www.docker.com/resources/what-container/) is pretty much a stripped down version of a [virtual machine](https://www.redhat.com/en/topics/virtualization/what-is-a-virtual-machine) (aka vm). If you are using an EC2 instance in AWS, those EC2 machines are actually virtual machines. 

The main difference between a virtual machine and a container is that containers are more lightweight than vm's. 

They are able to accomplish this because they lack an [init system](https://wiki.archlinux.org/title/init), [daemons](https://itsfoss.com/linux-daemons/), they have absolutely no packages installed by default, and lack any other users (by default) besides root. 

In addition to this, most containers have only **one** focus rather than multiple others, unlike their virtual machine counterparts. 

# Docker basics
WIP :)