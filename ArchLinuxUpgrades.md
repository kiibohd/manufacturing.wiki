# Arch Linux Upgrades

This wiki describes how to update the manufacturing bundle on an Arch Linux flashing station.

## Prerequisites

* USB stick formatted as [FAT32](https://en.wikipedia.org/wiki/File_Allocation_Table#FAT32) or [exFAT](https://en.wikipedia.org/wiki/ExFAT)
* `kiibohd-manufacturing-*.pkg.tar.xz` package copied to the USB stick
* Flashing station

## Steps

1. Turn on flashing station
   * Internet access is required, ensure ethernet cable is plugged in
2. Insert USB stick
3. Login to flashing station (e.g. `flash/flash` for username/password)
4. Make sure package cache is up-to-date, run the following command
```bash
sudo pacman -Syu --noconfirm
```
5. Mount USB stick and go to that path
```bash
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb
cd /mnt/usb
```
6. Update flashing station using update package
   * It should look something like `kiibohd-manufacturing-r44.ede3e89-1-x86_64.pkg.tar.xz`
```bash
sudo pacman -U <name of your update package>
```
7. If successful, the flashing station is updated! You can now unmount the USB stick.
```bash
sudo umount /mnt/usb
```
8. Now you can remove the USB stick