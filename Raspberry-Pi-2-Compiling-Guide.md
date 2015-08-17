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

#### Finish Building and Compiling
```
mkdir Build && cd Build
cmake .. (optional flag -DUSE_SDL2_LIBS=1 or debug build: cmake .. -DCMAKE_BUILD_TYPE=Debug)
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
```
mkdir /home/pi/.smw  
chown pi:pi .smw (if made as root)
```
then when you've opened the game once `servers.yml` will be created and you can manually edit it.
```
player_name: yourname
servers:
  - localhost
  - www.smwstuff.net
```

### Advanced Compiling (with SDL2 i.e. -DUSE_SDL2_LIBS=1 cmake flag):

If you wish to use the ``cmake .. -DUSE_SDL2_LIBS=1` then you need to install some dependencies first:

taken from here: https://solarianprogrammer.com/2015/01/22/raspberry-pi-raspbian-getting-started-sdl-2/:
```
Potential Dependencies?:

(also you can try installing from the retropie setup script with 
cd RetroPie
sudo ./retropie_packages sdl2
)
I run from the setup script ignore the section between the hashes and continue to smpeg2
######################################################
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential libfreeimage-dev libopenal-dev libpango1.0-dev libsndfile-dev libudev-dev libasound2-dev libjpeg8-dev libtiff5-dev libwebp-dev automake

# Install SDL 2.0:

cd ~
sudo wget https://www.libsdl.org/release/SDL2-2.0.3.tar.gz
tar zxvf SDL2-2.0.3.tar.gz
cd SDL2-2.0.3 && mkdir build && cd build
../configure --disable-pulseaudio --disable-esd --disable-video-mir --disable-video-wayland --disable-video-x11 --disable-video-opengl --host=armv7l-raspberry-linux-gnueabihf 
make -j 4
sudo make install
###########################################################

# Install smpeg2:

cd ~
sudo wget http://www.libsdl.org/projects/smpeg/release/smpeg2-2.0.0.tar.gz
tar zxvf smpeg2-2.0.0.tar.gz
cd smpeg2-2.0.0 && mkdir build && cd build
../configure
make -j 4
sudo make install

# Install SDL 2.0 Mixer:

cd ~
sudo wget http://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-2.0.0.tar.gz
tar zxvf SDL2_mixer-2.0.0.tar.gz
cd SDL2_mixer-2.0.0 && mkdir build && cd build
../configure
make -j 4
sudo make install

# Install SDL 2.0 Image:

cd ~
sudo wget http://www.libsdl.org/projects/SDL_image/release/SDL2_image-2.0.0.tar.gz
tar zxvf SDL2_image-2.0.0.tar.gz
cd SDL2_image-2.0.0 && mkdir build && cd build
../configure
make -j 4
sudo make install


make -j 4 smw && make -j 4 smw-server

Starting the game:
in `/home/pi/.bashrc`
add at the end:
export LD_LIBRARY_PATH=/usr/local/lib

sudo reboot

then

cd /supermariowar/Build/Binaries/Releases
./smw ../../../data
```

# Install Script:

cd ~

save as smw.sh
```
#!/usr/bin/env bash
    git clone https://github.com/mmatyas/supermariowar.git
    cd supermariowar
    git submodule update --init
    unzip data.zip
    sed -i '/IF( ${SIZEOF_VOID_P} STREQUAL  "8" )/{N;N;N;d;}' /home/pi/supermariowar/dependencies/lz4/cmake_unofficial/CMakeLists.txt
    mkdir Build && cd Build
    cmake ..
    make -j 4
```
sudo chmod +x smw.sh

./smw.sh

# SDL2 Script

cd ~

save as smwsdl2.sh

```
#!/usr/bin/env bash

sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential libfreeimage-dev libopenal-dev libpango1.0-dev libsndfile-dev libudev-dev libasound2-dev libjpeg8-dev libtiff5-dev libwebp-dev automake

# Install SDL 2.0:

cd ~
sudo wget https://www.libsdl.org/release/SDL2-2.0.3.tar.gz
tar zxvf SDL2-2.0.3.tar.gz
cd SDL2-2.0.3 && mkdir build && cd build
../configure --disable-pulseaudio --disable-esd --disable-video-mir --disable-video-wayland --disable-video-x11 --disable-video-opengl --host=armv7l-raspberry-linux-gnueabihf 
make -j 4
sudo make install


# Install smpeg2:

cd ~
sudo wget http://www.libsdl.org/projects/smpeg/release/smpeg2-2.0.0.tar.gz
tar zxvf smpeg2-2.0.0.tar.gz
cd smpeg2-2.0.0 && mkdir build && cd build
../configure
make -j 4
sudo make install

# Install SDL 2.0 Mixer:

cd ~
sudo wget http://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-2.0.0.tar.gz
tar zxvf SDL2_mixer-2.0.0.tar.gz
cd SDL2_mixer-2.0.0 && mkdir build && cd build
../configure
make -j 4
sudo make install

# Install SDL 2.0 Image:

cd ~
sudo wget http://www.libsdl.org/projects/SDL_image/release/SDL2_image-2.0.0.tar.gz
tar zxvf SDL2_image-2.0.0.tar.gz
cd SDL2_image-2.0.0 && mkdir build && cd build
../configure
make -j 4
sudo make install

# Install Super Mario War SDL2

cd ~
git clone https://github.com/mmatyas/supermariowar.git
cd supermariowar
git submodule update --init
unzip data.zip
sed -i '/IF( ${SIZEOF_VOID_P} STREQUAL  "8" )/{N;N;N;d;}' /home/pi/supermariowar/dependencies/lz4/cmake_unofficial/CMakeLists.txt
mkdir Build && cd Build
cmake .. -DUSE_SDL2_LIBS=1
make -j 4 smw && make -j 4 smw-server
```

sudo chmod +x smwsdl2.sh

./smwsdl2.sh