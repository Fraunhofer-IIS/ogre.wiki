# From Release v0.5.0 and for PC version (Ubuntu 14.04 LTS)

https://github.com/Fraunhofer-IIS/ogre/releases/tag/v0.5.0

1. Checkout RTKLIB

 ```
cd
git clone https://github.com/Fraunhofer-IIS/RTKLIB.git
cd RTKLIB
git checkout fhg
 ```
1. Build RTKLIB

 ```
mkdir build
cd build
cmake ..
make
 ```

# Until Release v0.4.0

https://github.com/Fraunhofer-IIS/ogre/releases/tag/v0.4.0

The problem on SBC is the old libjson-c library which has not all functions available. You can use libjson-c from github.

1. Uninstall libjson-c development package

 ```
apt-get purge libjson0-dev
 ```
1. Build and install json-c from github

 ```
cd
git clone https://github.com/json-c/json-c.git
cd json-c
sh autogen.sh
./configure
make
make install
 ```
1. Checkout RTKLIB

 ```
cd
git clone https://github.com/Fraunhofer-IIS/RTKLIB.git
cd RTKLIB
git checkout fhg
 ```
1. In the following files change "-ljson" to "-ljson-c"

 ```
app/convbin/gcc/makefile
app/rtkrcv/gcc/makefile
app/str2str/gcc/makefile
 ```
1. In the following file change "json/json.h" to "json-c/json.h"

 ```
src/rcv/ogrp.c
 ```
1. In the following file remove "inline" in line 333:

 ```
/usr/local/include/json-c/linkhash.h
 ```

1. Build RTKLIB

 ```
mkdir build
cd build
cmake ..
make
 ```
1. Add the following line to /root/.bashrc

 ```
export LD_LIBRARY_PATH=/usr/local/lib/:$LD_LIBRARY_PATH
 ```