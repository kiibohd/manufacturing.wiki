# WhiteFox Flashing Instructions

This wiki details how to flash the production bootloader and firmware onto a blank mk20dx256vlh7 Freescale MCU.

## Needed Equipment

* Computer (Flashing station)
  * Manufacturing tools installed
  * Minimum 2 USB ports
* Flasher (e.g. [Bus Pirate](../BusPirate))
* USB 2.0 Micro B to A cable

## Quick Instructions

### Setup

Start up, flashing station. Wait till you see the login screen, press Enter.

Username: flash

Password: flash

1. Plug USB of flasher into flashing station computer
   * Make sure Tag-Connect cable is attached to flasher
2. Plug Micro B cable into flashing station computer

### Flashing

1. Plug Tag-Connect cable into WhiteFox PCB, it only goes one way.

Enter the following command, then press Enter.

```bash
WF.flash
```

Wait for flashing to complete.
If flashing is successful, you will see the following things:
* Orange debug led flash, then stay lit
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

![](https://farm1.staticflickr.com/725/20630919538_cd33a4a5a2_k.jpg)

Plug-in USB 2.0 Micro-B Cable

***

![](https://farm1.staticflickr.com/565/20630715220_c39024982f_k.jpg)
![](https://farm1.staticflickr.com/667/20825827851_1bdca4e7fd_k.jpg)
![](https://farm6.staticflickr.com/5630/20632016139_b64ba9e10b_k.jpg)
Plug flasher into USB

### Flashing

![](https://farm1.staticflickr.com/658/23487324505_49c236fcf5_k.jpg)

Plug Tag-Connect cable into WF PCB

***

![](https://farm6.staticflickr.com/5796/23119324809_7399b50af3_k.jpg)

Plug USB 2.0 Micro B connector into the WF PCB

***

![](https://farm6.staticflickr.com/5730/23404834671_4b5c9b66c9_k.jpg)

Type `WF.flash` then press Enter.

***

![](https://farm6.staticflickr.com/5753/23487349195_586ebebadc_k.jpg)
![](https://farm1.staticflickr.com/667/22859039424_af8bcb3f4e_k.jpg)
Success, if orange debug led is on, and prompt says 'was successfully flashed'.