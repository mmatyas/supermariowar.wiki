#### Get Source

```
git clone https://github.com/mmatyas/supermariowar.git
cd supermariowar
git submodule update --init
unzip data.zip
```
#### Patch Files

in `dependencies/lz4/cmake_unofficial/CMakeLists.txt`

remove this part:
```
 IF( ${SIZEOF_VOID_P} STREQUAL  "8" )
    set (CMAKE_SYSTEM_PROCESSOR "64bit")
     MESSAGE( STATUS "64 bit architecture detected size of void * is " ${SIZEOF_VOID_P})
 ENDIF()
```
under todo in `/cmake/PlatformArm.cmake` add this line in place of what is there:
```
set(ARM_FLAGS "${ARM_FLAGS} -march=armv7-a -mfpu=vfp -mfloat-abi=hard")
```
#### Finish Building and Compiling
```
mkdir Build && cd Build
cmake .. (optional flag -DUSE_SDL2_LIBS=1)
make -j4
```
#### Run

run with:
```
cd /supermariowar/Build/Binaries/Releases
./smw ../../../data
```
#### Connect to Network

create folder
mkdir /home/pi/.smw  
and chown pi:pi .smw (if made as root)

then when you've opened the game once servers.yml will be created and you can manually edit it.
```
player_name: yourname
servers:
  - localhost
  - www.smwstuff.net
```