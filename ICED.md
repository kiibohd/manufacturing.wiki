# Infinity ErgoDox Flashing Instructions

This wiki details how to flash the production bootloader and firmware onto a blank mk20dx256vlh7 Freescale MCU.

The Infinity ErgoDox has **two** different halves, each with their own firmware. Remember to flash each side with the correct firmware. The Bootloader is the same, so it's easy to correct (even without the flasher) if you flash one of the halves incorrectly.

## Quick Instructions

### Setup

Start up, flashing station. Wait till you see the login screen, press Enter.

Username: flash

Password: flash

1. Plug USB of flasher into flashing station computer
   * Make sure Tag-Connect cable is attached to flasher
2. Plug Micro B cable into flashing station computer

### Flashing

1. Plug Tag-Connect cable into ICED PCB, it only goes one way.

Enter the following command, then press Enter.

***ICED-R***
```bash
ICED-R.flash
```

***ICED-L***
```bash
ICED-L.flash
```

Wait for flashing to complete.
If flashing is successful, you will see the following things:
* Orange/Yellow debug led flash, then stay lit
* The screen will show that the file flashed successfully.
```bash
/usr/local/kiibohd/<Firmware>/<Firmware>_firmware.<git rev>.dfu.bin - <git rev> - mk20dx256vlh7 was successfully flashed to 1c11:b04d
```

If you do not see this message, try running the command one more time. Make sure both the debug led is on and the message says 'successfully flashed'. If not, there is something wrong with either the PCB or the flashing setup.


## Detailed Instructions

![](https://farm1.staticflickr.com/573/20196095404_4398f163ab_k.jpg)

***

![](https://farm1.staticflickr.com/590/20818693855_b7ba0c6a5d_k.jpg)
![](https://farm1.staticflickr.com/762/20809225022_43777cf87a_k.jpg)
Plug power cable in.

***

![](https://farm6.staticflickr.com/5826/20630671510_6a19e24608_k.jpg)
![](https://farm6.staticflickr.com/5653/20631948129_7e117702ef_k.jpg)
Turn on, make sure light turns on.

***

TODO
Wait for login screen, press Enter.

***

TODO
Username: flash
Password: flash

***

