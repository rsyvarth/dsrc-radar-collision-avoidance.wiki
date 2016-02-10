Welcome to the dsrc-radar-collision-avoidance wiki!

This documentation wiki will answer (hopefully) all of your questions about our combined DSRC/radar system.

# Setup

Explains how to setup the hardware and software required to use our combined DSRC/radar system.

## Hardware Installation

### Cohda MK5 OBU DSRC/GPS Module

Contains all of the setup information for the Cohda DSRC/GPS module. It will also explain how to connect the Kvaser LeafLightv2 CAN/USB adapter into our system.

### Delphi ESR Radar Module

Contains all of the setup information for the Delphi ESR Radar Module.

## Software Installation 

The software written for this project has been developed and compiled on systems running Ubuntu 14.04 LTS with GCC 4.8.X. Follow these instructions in order to install the required software.

Clone the repository onto your local machine.

`cd ~`

`git clone https://github.com/rsyvarth/dsrc-radar-collision-avoidance`

### Kvaser CANlib Drivers

After the repository has been cloned onto your machine, run the following commands in order to install the Kvaserv2 CANlib drivers onto your machine.

`cd ~/linuxcan`

`make`

`sudo make install`

After these commands have been run, the Kvaser CANlib drivers should be successfully installed on your machine!

# Software Documentation

This section explains each component of our software directory by directory.

# FAQ 





