# Installing OpenCV

You will need virtualenv to install all of the dependencies for this project.
Run `which virtualenv` to make sure that you have the command installed and if
you don't then run `sudo pip install virtualenv`

To install openCV for this project, all you have to do is go to the opencv
directory and run the following command.

``` bash
cd /path/to/repo/opencv
./install.sh
```

## Known issues with the Install script

There is a common bug found with the installation script related to the [cv2 module not found](https://github.com/rsyvarth/dsrc-radar-collision-avoidance/wiki/OpenCV-Module-Not-Found). If you open up a
python shell and run the following command.
