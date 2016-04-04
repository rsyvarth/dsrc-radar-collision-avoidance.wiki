# Installing Kvaser LeafLight v2 Drivers

Drivers for the Kvaser LeafLight v2 USB device can be found
[here](https://www.kvaser.com/products/kvaser-leaf-light-hs-v2/#/!).


For this project we will be using the linux version of CAN lib and the Python
Library Extensions. The Linux Drivers can be found by going to the link provided
above, clicking on Downloads, and clicking on "Kvaser LINUX Driver and SDK".
Version 5.13 of the Kvaser Linux drivers and SDK has already be installed and
cloned into this repository.

Once the drivers have been downloaded on on a linux distribution, run the
following commands in order to install the derivers on your machine.

``` bash
cd /path/to/repo/linuxcan
sudo make install
```

After you have executed these commands, the Kvaser LeafLight v2 drivers should
be properly installed on your machine.
