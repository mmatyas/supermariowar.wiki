### Using QEMU rootfs

For example, here is how to set up a simple build environment for the Raspbery Pi on Ubuntu 14.04:

```sh
sudo apt-get install qemu-user-static debootstrap

# Set up a Raspbian rootfs in the 'raspberry' directory
sudo qemu-debootstrap --arch armhf wheezy raspberry http://archive.raspbian.org/raspbian

# Mount some file systems in the rootfs
sudo mount -o bind /dev  raspberry/dev
sudo mount -o bind /proc raspberry/proc
sudo mount -o bind /sys  raspberry/sys
sudo cp /etc/resolv.conf raspberry/etc/resolv.conf

# Enter
sudo chroot raspberry /bin/bash
```

Then:

```sh
echo "deb http://archive.raspbian.org/raspbian jessie main" >> /etc/apt/sources.list
wget http://archive.raspbian.org/raspbian.public.key -O - | apt-key add -
apt-get update
apt-get install build-essential g++ git \
    cmake libsdl1.2-dev libsdl-image1.2-dev libsdl-mixer1.2-dev
```

Now you can continue with cloning the repository (eg. in `/root`) and following the Linux instructions. If your build target needs different build parameters than the default, you can call CMake as `cmake .. -DDISABLE_DEFAULT_CFLAGS=1`, and define `CFLAGS` and `CXXFLAGS` manually.