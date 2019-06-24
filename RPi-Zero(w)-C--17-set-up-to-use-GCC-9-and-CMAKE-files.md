
# CTR Mode AES Block Chain Cipher
![rptx logo](https://cldup.com/W9fXBWKrXq.png)
### C++17 set up RPi Zero(w) to use GCC 9 and CMAKE files
#### 1. Setup GCC 9
Download a binary of GCC 9
```
git clone https://bitbucket.org/sol_prog/raspberry-pi-gcc-binary.git
```
Extract the archive and move the extracted compilers to /opt
```
cd raspberry-pi-gcc-binary
tar xf gcc-9.1.0-armhf-raspbian.tar.bz2
rm gcc-9.1.0-armhf-raspbian.tar.bz2
sudo mv gcc-9.1.0 /opt
```
Add GCC 9 to system search paths and create library symbolic links
```
 echo 'export PATH=/opt/gcc-9.1.0/bin:$PATH' >> ~/.bashrc
 echo 'export LD_LIBRARY_PATH=/opt/gcc-9.1.0/lib:$LD_LIBRARY_PATH' >> ~/.bashrc
 source ~/.bashrc
 sudo ln -s /usr/include/arm-linux-gnueabihf/sys /usr/include/sys
 sudo ln -s /usr/include/arm-linux-gnueabihf/bits /usr/include/bits
 sudo ln -s /usr/include/arm-linux-gnueabihf/gnu /usr/include/gnu
 sudo ln -s /usr/include/arm-linux-gnueabihf/asm /usr/include/asm
 sudo ln -s /usr/lib/arm-linux-gnueabihf/crti.o /usr/lib/crti.o
 sudo ln -s /usr/lib/arm-linux-gnueabihf/crt1.o /usr/lib/crt1.o
 sudo ln -s /usr/lib/arm-linux-gnueabihf/crtn.o /usr/lib/crtn.o
```
Install the ARM libs
```
sudo apt-get --reinstall install libc6 libc6-dev
```
The ARM headers should be in ```/usr/include/arm-linux-gnueabihf/sys/``` but could always fall back to ```find / -name cdefs.h```

Copy ARM headers over to default location
```
sudo cp -r /usr/include/arm-linux-gnueabihf/sys/* /usr/include/sys/
```
Add GCC 9 as a system option install as a new alternative: 
```
sudo update-alternatives --install /usr/bin/cc cc /opt/gcc-9.1.0/bin/gcc-9 10
sudo update-alternatives --install /usr/bin/c++ c++ /opt/gcc-9.1.0/bin/g++-9 10
```
Configure GCC 9 for C and C++
```
sudo update-alternatives --config cc
sudo update-alternatives --config c++
```
Select CLang system wide
```
There are 2 choices for the alternative c++ (providing /usr/bin/c++).

  Selection    Path                        Priority   Status
------------------------------------------------------------
  0            /usr/bin/g++                 20        auto mode
* 1            /opt/gcc-9.1.0/bin/g++-9.1   10        manual mode
  2            /usr/bin/g++                 20        manual mode

Press <enter> to keep the current choice[*], or type selection number:
```
> Removal
```
sudo rm -rf /opt/gcc-9.1.0
```

#### 2. Setup CMAKE v3.14
Download CMAKE v 3.14 and extract it
``` 
wget https://cmake.org/files/v3.14/cmake-3.14.5.tar.gz
tar -xvzf cmake-3.14.5.tar.gz
```
Compile and install cmake

```
cd cmake-3.14.5/
sudo ./bootstrap
sudo make
sudo make install
```
Remove old CMAKE data 
```
sudo apt-get remove cmake cmake-data
```
Direct OS to new CMAKE, reload bashrc and check version
```
export CMAKE_ROOT=/usr/share/cmake-3.14
. ~/.bashrc 
cmake --version

cmake version 3.14.5

CMake suite maintained and supported by Kitware (kitware.com/cmake).
```
#### 3. Using CMAKE
Example CMakeList.txt optimize for memory footprint
```cmake
cmake_minimum_required(VERSION 3.14)
project(ctr)

set(CMAKE_CXX_STANDARD 17)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

set(CMAKE_CXX_FLAGS "-W
set(CMAKE_CXX_FLAGS_DEBUG "--debug -Wextra")
set(CMAKE_CXX_FLAGS_RELEASE "-Os") #optimize for memory footprint

add_executable(ctr
        main.cpp)
```

Using CMAKE inside project directory containing CMakeLists.txt
```
mkdir build
cd buildhttps://github.com/ifknot/ctr/wiki/RPi-Zero(w)-C--17-set-up-to-use-CMAKE-files-and-GCC-9
cmake ..
make
```

thanks to: 
+ [solarian programmer](https://solarianprogrammer.com/2017/12/08/raspberry-pi-raspbian-install-gcc-compile-cpp-17-programs/)
+ [nick cullen](https://nickcullen.net/blog/raspberry-pi-tutorials/raspberry-pi-c-using-cmake/)