This guide has been tested on Ubuntu 13.04, but should work on later versions of ubuntu as well as debian

# building on linux

* apt-get install build-essential perl python python-dev git libbz2-dev cmake-curses-gui cmake libzmq-dev socat

To use the Python libraries, you will also need to install:
* Debian/Ubuntu:
    * apt-get install python-numpy 
* RHEL7/Centos/etc:
    * yum install python-devel numpy

* Install Boost 1.52 (1.53 does not work with snark due to a bug in qmake, will be fixed)
    * Download, extract, ./bootstrap.sh
    * ./b2
    * sudo ./b2 install

* Install Comma
    * cd ~/src/
    * git clone https://github.com/acfr/comma.git
    * ccmake ~/src/comma
    * cmake . && make -j 4 && sudo make install

# building on other platforms
## red pitaya
### getting compiler
install arm compiler with gnueabihf

    sudo apt-get install gcc-arm-linux-gnueabihf
    sudo apt-get install g++-arm-linux-gnueabihf

### building boost
### building comma
### installing on the board
