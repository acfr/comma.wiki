This guide has been tested on Ubuntu 13.04.

* apt-get install build-essential perl python python-dev git libz2-dev cmake-curses-gui cmake libzmq-dev

* Install Boost 1.52 (1.53 does not work with snark due to a bug in qmake, will be fixed)
** Download, extract, ./bootstrap.sh
** ./b2
** sudo ./b2 install

* Install Comma
** cd ~/src/
** git clone https://github.com/acfr/comma.git
** ccmake ~/src/comma
** cmake . && make -j 4 && sudo make install
