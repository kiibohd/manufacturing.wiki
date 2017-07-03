# WhiteFox Flashing Instructions

This wiki details how to flash the production bootloader and firmware onto a blank mk20dx256vlh7 Freescale MCU.

## Needed Equipment

* Computer ([Flashing station](HP_14-an013nr))
  - Manufacturing tools installed
  - Minimum 3 USB ports (or USB hub)
* Flasher (e.g. [Bus Pirate](BusPirate))
* USB 2.0 A to Type C cable
* Label Printer (e.g. [QL-700](QL-700))

## Quick Instructions

### Setup

Start up, flashing station. Wait till you see the login screen, press Enter.

```
Username: flash
Password: flash
```

1. Plug USB of flasher into flashing station computer
   * Make sure Tag-Connect cable is attached to flasher
2. Plug ethernet cable from network switch into the flashing station computer
   * DHCP (ipv4) is required
   * Wireless is possible/working but not recommended
      - `sudo wifi-menu`
3. Plug USB cable of label printer into flashing station computer
   * Label printer requires external power connection
      - Make sure you have the correct voltage, 110V or 220V (printers are sensitive to this).
   * Turn printer on (press power button)
   * Turn off Editor-Lite mode (if light Editor-Lite led is on) by pressing the small button 


### Flashing

1. Plug one of the usb Type C cables into the WhiteFox PCB and into the flashing station computer
2. Plug Tag-Connect cable into WhiteFox PCB, it only goes one way.

Enter the following command, then press Enter.

```bash
WF.flash
```

If a label prints out, then the flashing was successful.

If the flashing was not successful and error message will be shown. Sometimes the label printer will shut off automatically, the flashing process will pause until the printer is turned on (it will then proceed with the flashing process).


## Detailed Instructions
### Setup
#### Login
![](https://c1.staticflickr.com/5/4186/33590095603_3af9a1193b_k.jpg)
![](https://c1.staticflickr.com/3/2886/34015499280_4e92714996_k.jpg)
![](https://c1.staticflickr.com/5/4158/33590097373_a1d464ec8b_k.jpg)
![](https://c1.staticflickr.com/3/2891/34358384696_d3b7f6b75e_k.jpg)
![](https://c1.staticflickr.com/3/2872/34269457971_21bbe2fea4_k.jpg)
![](https://c1.staticflickr.com/5/4170/34269458761_cb0fc7371e_k.jpg)

#### Bus Pirate
![](https://farm5.staticflickr.com/4238/35528609592_d952edb9a7_o.jpg)
![](https://farm5.staticflickr.com/4099/35310508400_43ac7ba7a8_o.jpg)

#### Laptop
![](https://c1.staticflickr.com/3/2882/33590099913_4315ab5a8f_k.jpg)
![](https://c1.staticflickr.com/5/4180/34015502320_84dd28303d_k.jpg)
![](https://c1.staticflickr.com/5/4167/33590102383_994f5a2ecf_k.jpg)
![](https://c1.staticflickr.com/5/4182/34015505230_a44d2485da_k.jpg)
![](https://c1.staticflickr.com/3/2816/34213175661_24f47a06a4_k.jpg)
![](https://c1.staticflickr.com/3/2870/34185794022_073ca7d51a_k.jpg)

#### Label Printer
![](https://c1.staticflickr.com/3/2863/34302852196_3864a7fd02_k.jpg)
![](https://c1.staticflickr.com/3/2839/34343818405_cdb915836a_k.jpg)
![](https://c1.staticflickr.com/3/2832/34343821145_2b1821d443_k.jpg)
![](https://c1.staticflickr.com/5/4158/33502299834_a1c72dfa63_k.jpg)
![](https://c1.staticflickr.com/5/4178/33502300874_6f3de9b575_k.jpg)
![](https://c1.staticflickr.com/3/2835/33502308924_36609fd915_k.jpg)
![](https://c1.staticflickr.com/3/2865/33502304494_9c4e66d91f_k.jpg)
![](https://c1.staticflickr.com/3/2887/34185779642_33a7b1f2fa_k.jpg)
![](https://c1.staticflickr.com/3/2941/34185782202_455c265f93_k.jpg)

### Flashing
#### Setup
![](https://farm5.staticflickr.com/4187/34888116393_1b3619e5c0_o.jpg)
![](https://farm5.staticflickr.com/4241/34888122073_9e8dfd3c3d_o.jpg)
![](https://farm5.staticflickr.com/4052/34888140143_a1822c783e_o.jpg)
![](https://farm5.staticflickr.com/4064/35697481825_d4cb57b3f4_o.jpg)

#### Flashing
![](https://farm5.staticflickr.com/4128/34856795594_25b7dde649_o.jpg)
![](https://farm5.staticflickr.com/4140/35658381866_7234a8b730_o.jpg)
![](https://farm5.staticflickr.com/4042/35658384806_f2ec1d03f9_o.jpg)
![](https://farm5.staticflickr.com/4137/35658388216_7ba127abc9_o.jpg)
![](https://farm5.staticflickr.com/4167/34856832704_db6873018b_o.jpg)

#### Label
![](https://farm5.staticflickr.com/4269/35658300876_76b44efa7f_o.jpg)
![](https://farm5.staticflickr.com/4289/35566959171_a7b51bb6cf_o.jpg)
![](https://farm5.staticflickr.com/4055/35528638542_ccbf09fcf6_o.jpg)