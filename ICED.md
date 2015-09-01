# Infinity ErgoDox Flashing Instructions

This wiki details how to flash the production bootloader and firmware onto a blank mk20dx256vlh7 Freescale MCU.

The Infinity ErgoDox has **two** different halves, each with their own firmware. Remember to flash each side with the correct firmware. The Bootloader is the same, so it's easy to correct (even without the flasher) if you flash one of the halves incorrectly.

## Needed Equipment

* Computer (Flashing station)
  * Manufacturing tools installed
  * Minimum 2 USB ports
* Flasher (e.g. [Bus Pirate](../BusPirate))
* USB 2.0 (or 3.0) Micro B to A cable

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
* Orange debug led flash, then stay lit
* LCD is on with logo, backlight is White
* The screen will show that the file flashed successfully.
```bash
/usr/local/kiibohd/<Firmware>/<Firmware>_firmware.<git rev>.dfu.bin - <git rev> - mk20dx256vlh7 was successfully flashed to 1c11:b04d
```

If you do not see this message, try running the command one more time. Make sure both the debug led is on and the message says 'successfully flashed'. If not, there is something wrong with either the PCB or the flashing setup.


## Detailed Instructions

### Setup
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

![](https://farm6.staticflickr.com/5824/20861931819_08d3e3409d_k.jpg)
![](https://farm1.staticflickr.com/675/20427680393_f53a0b8e44_k.jpg)
Wait for login screen, press Enter.

***

![](https://farm6.staticflickr.com/5650/21048740065_744dff8874_k.jpg)
Username: flash

Password: flash

***

![](https://farm6.staticflickr.com/5661/20630705960_d1d9954f68_k.jpg)
![](https://farm6.staticflickr.com/5636/20630707690_b9176ebb45_k.jpg)
Plug-in USB 3.0 Micro-B Cable

***

![](https://farm1.staticflickr.com/565/20630715220_c39024982f_k.jpg)
![](https://farm1.staticflickr.com/667/20825827851_1bdca4e7fd_k.jpg)
![](https://farm6.staticflickr.com/5630/20632016139_b64ba9e10b_k.jpg)
Plug flasher into USB

### Flashing

![](https://farm6.staticflickr.com/5639/20630712580_32ab42467b_k.jpg)
![](https://farm6.staticflickr.com/5726/20196160034_c673e27304_k.jpg)
![](https://farm6.staticflickr.com/5775/20630787828_7f0ffd7dce_k.jpg)
![](https://farm1.staticflickr.com/668/20630791798_a413770e59_k.jpg)
Plug Tag-Connect cable into ICED PCB

***

![](https://farm1.staticflickr.com/673/20196147244_942f829489_k.jpg)
Plug USB 3.0 Micro B connector into the ICED PCB

***

***ICED-R***
![](https://farm6.staticflickr.com/5814/20427716313_f9ccc8e8cf_k.jpg)
Type `ICED-R.flash` then press Enter.

***ICED-L***
![](https://farm6.staticflickr.com/5670/21048747915_bb80ade188_k.jpg)
Type `ICED-L.flash` then press Enter.

***

![](https://farm6.staticflickr.com/5723/20809348822_86d653acd8_k.jpg)
![](https://farm1.staticflickr.com/599/20196235234_3f027b3bd0_k.jpg)
![](https://farm1.staticflickr.com/775/20630781160_b99b5cc1ab_k.jpg)
Success, if orange debug led is on, LCD logo with white backlight, and prompt says 'was successfully flashed'.