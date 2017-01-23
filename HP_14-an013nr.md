This wiki describes how to setup an HP 14-an013nr as an Arch Linux system ready for flashing Kiibohd firmware and bootloader.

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