# Cohda DSRC Installation Guide

This section documents how to get the Cohda DSRC module up and running on your machine. Ideally, connecting to the DSRC module should be as simple as running the following commands.

``` bash
cd /path/to/repo
./dsrc-connect.sh
```

That being said, there are some complications that arise when you are trying to receive packets if you are running Linux in a Virtual Machine. In order to get packets sent to the virtual machine instead of your native operating system, you must setup [port forwarding](https://en.wikipedia.org/wiki/Port_forwarding) for your virtual machine. Instructions for how to setup port forwarding on your virtual machine are provide below. It is important to note that VMWare Fusion 8.1 currently does not support port forwarding, so you should try and set up your linux virtual machine using another virtualization software.

[Parallels Port Forwarding](http://download.parallels.com/desktop/v6/docs/en/Parallels_Desktop_Users_Guide/31974.htm)

[VMWare Workstation Port Forwarding](http://www.virten.net/2013/03/how-to-setup-port-forwarding-in-vmware-workstation-9/)

[VirtualBox Port Forwarding](http://www.howtogeek.com/122641/how-to-forward-ports-to-a-virtual-machine-and-use-it-as-a-server/)