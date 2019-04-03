## Setting up the Build Environment

### On Lubuntu:
```shell
sudo apt-get update
sudo apt-get install genromfs gcc-arm-none-eabi
wget https://download.qemu.org/qemu-2.12.1.tar.xz
tar xvJf qemu-2.12.1.tar.xz
cd qemu-2.12.1
sudo ./configure
sudo make
```

You might have trouble running `sudo ./confugre` or `make` because some libraries aren't installed. In my experience, the apt-get commands had a lot of trouble installing all the dependencies, and they had to be installed manually. I.e., I had to apt-get each dependency manually, it failed to do it automatically.
