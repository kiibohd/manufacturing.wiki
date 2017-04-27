This wiki describes how to setup an [HP 14-an013nr](https://www.amazon.com/gp/product/B01F4ZG68A/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B000JCUCYI&linkCode=as2&tag=inpclu-20&linkId=KT5RUBILP7KPT5ZK) as an Arch Linux system ready for flashing Kiibohd firmware and bootloader.

Unlike the [Asus X205TA](x205ta_Arch) this is much more straight-forward and everything works out of the box with a standard install.

# Prep

You'll need to disable the UEFI authentication. To do this you'll need to go into the BIOS (press Esc during boot, then F10 to select the BIOS setup).
Then go to **System Configuration**->**Boot Options**.
Now set **Secure Boot** to Disabled.

*Save and Exit* the BIOS.

Next, this is important. Let the OS boot. There will be a message asking you whether you wanted to disable secure boot. Agree, let the OS boot. And now you're ready to install Linux using UEFI.

# Imaging

# System Setup

# Manufacturing Setup

# Upgrades

Upgrades are relatively straight-forward.

1. Make sure flashing station is connected to the internet (e.g. plug in ethernet cable)
2. Download `*.tar.xz` files onto a USB stick. Make stick is clean first (no files on it).
3. Turn on flashing station and login.
4. Plug USB stick into flashing station and mount it
   * `sudo mount /dev/sdb1 /mnt/usb`
   * `cd /mnt/usb`
5. Install updates
   * `sudo pacman -U *.tar.xz`
6. Update is finished (no errors should occur).