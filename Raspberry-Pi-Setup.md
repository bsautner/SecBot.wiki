SecBot uses a Raspberry Pi for higher level functions and serial communication with lower level functions being controlled by an Arduino

* Download OS: https://downloads.raspberrypi.org/raspios_lite_armhf/images/raspios_lite_armhf-2021-01-12/2021-01-11-raspios-buster-armhf-lite.zip.torrent

* Burn to micro-sd card:

```
diskutil list 
diskutil unmountDisk /dev/diskN
sudo dd if=2021-01-11-raspios-buster-armhf-lite.img of=/dev/disk3 bs=32m
diskutil eject /dev/disk3
```

Boot the pi and change your password: `passwd`

Install git and ssh so we can disconnect the monitor and work over ssh and run the rest of the setup script https://github.com/bsautner/SecBot/tree/main/scripts



