Table of Contents
=================

  * [building on linux](#building-on-linux)
  * [building on other platforms](#building-on-other-platforms)
    * [red pitaya](#red-pitaya)
      * [getting compiler](#getting-compiler)
      * [building boost](#building-boost)
      * [building comma](#building-comma)
      * [installing on the board](#installing-on-the-board)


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
On Ubuntu, install arm compiler with gnueabihf:

    sudo apt-get install gcc-arm-linux-gnueabihf
    sudo apt-get install g++-arm-linux-gnueabihf

For Debian, see installation instructions here: [https://wiki.debian.org/CrossToolchains#In_jessie_.28Debian_8.29](https://wiki.debian.org/CrossToolchains#In_jessie_.28Debian_8.29)

### building boost
Download and extract boost library from boost.org e.g to ~/Downloads/boost_1_57_0; and run build it as below (if any module doesn't build you can use --without-<module> to turn it off)

Setup build config to use the arm compiler

    echo 'using gcc : arm : arm-linux-gnueabihf-g++ ;' >~/user-config.jam

Install b2 for building boost. bootstrap sets environment variable and is needed for next steps.

    cd ~/Downloads/boost_1_57_0/tools/build/
    ./bootstrap.sh
    sudo ./b2 install --prefix=/usr/local/

Setup build and stage directories. stage directory should match the one in arm.toolchain.cmake

    mkdir -p ~/build/arm/boost
    sudo mkdir -p /stage/arm/lib
    sudo chown $USER:$USER /stage/arm/lib

build boost, this step can take some time

    cd ~/Downloads/boost_1_57_0/
    b2 stage --build-dir=$HOME/build/arm toolset=gcc-arm --stagedir=/stage/arm/ --without-python --without-thread --without-coroutine --without-context --without-iostreams

### building comma
Cross compiling comma is similar to normal build but with enabling option USER_ARM_TOOLCHAIN from command line the first time you run ccmake (after that you can run ccmake .)

    mkdir ~/build/arm/comma
    cd ~/build/arm/comma
    rm * -r
    ccmake -DUSE_ARM_TOOLCHAIN=ON ~/src/comma
    # for simplicity's sake, in ccmake, set INSTALL_BASH_COMPLETION to OFF
    make -j6

Stage comma (if required for building comma-dependent applications)

    mkdir ~/build/arm/stage
    cd ~/build/arm/comma
    make install

### installing on the board

TODO: to elaborate, once better installation scripts or cmake files implemented.

For testing you can copy a comma application to /tmp directory on board

    scp bin/csv-from-bin root@192.168.1.100:/tmp
    
You can login and run the app or run it remotely

    ssh root@192.168.1.100 'echo a | /tmp/csv-from-bin ub '

To copy it to disk you need to enable writing

    ssh root@192.168.1.100
    rw
    sudo cp /tmp/csv-from-bin /opt/redpitaya/bin
    ro

#### installing comma and boost
Enable writing on the disk

    ssh root@192.168.1.100 rw

Copy boost library to opt lib

    scp /stage/arm/lib/libboost*so* root@192.168.1.100:/usr/local/lib

Copy comma files to bin/lib

    scp $HOME/build/arm/comma/bin/* root@192.168.1.100:/usr/local/bin
    scp $HOME/build/arm/comma/lib/* root@192.168.1.100:/usr/local/lib

After changing libraries location or adding new files we need to run this:

    sudo ldconfig -v

Change back to readonly

    ssh root@redpitaya "killall nginx; ro"

