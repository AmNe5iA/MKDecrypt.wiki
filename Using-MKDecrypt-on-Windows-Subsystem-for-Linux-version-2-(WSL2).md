## Using MKDecrypt on Windows Subsystem for Linux version 2 (WSL2)
...Beta...

You will need to be running Windows 10 Insider build 18917 or later.

You will need to enable WSL (Windows Subsystem for Linux).  Instructions [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

You will need to install the [Debian GNU/Linux](https://www.microsoft.com/store/apps/9MSVKQC78PK6) from the Microsoft store.

You will need to then enable WSL2.  Instructions [here](https://docs.microsoft.com/en-us/windows/wsl/wsl2-install)

Now run the Debian Gnu/Linux app from the start menu.

Use the following commands:

`sudo nano /etc/apt/sources.list`

Replace the file contents with the following:
```
deb http://deb.debian.org/debian stretch main contrib non-free
deb-src http://deb.debian.org/debian stretch main contrib non-free
deb http://deb.debian.org/debian stretch-updates main contrib non-free
deb-src http://deb.debian.org/debian stretch-updates main contrib non-free
deb http://security.debian.org/debian-security/ stretch/updates main contrib non-free
deb-src http://security.debian.org/debian-security/ stretch/updates main contrib non-free
```
Use Control-X to exit and follow the on screen prompts to save the changes.

```
sudo apt update
sudo apt install dkms git build-essential unzip libncurses5-dev
sudo apt build-dep linux
wget https://thirdpartysource.microsoft.com/download/Windows%20Subsystem%20for%20Linux%20v2/May%202019/WSLv2-Linux-Kernel-master.zip
sudo unzip WSLv2-Linux-Kernel-master.zip -d /usr/src
cd /usr/src/WSLv2-Linux-Kernel-master
sudo make menuconfig
```

