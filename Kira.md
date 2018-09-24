# Kira Flashing Instructions

This wiki details how to flash the production bootloader and firmware onto a blank mk20dx256vlh7 Freescale MCU.

## Needed Equipment

* Computer ([Flashing station](HP_14-an013nr))
  - Manufacturing tools installed
  - 2 USB ports (or USB hub)
* Flasher (e.g. [Bus Pirate](BusPirate))
* USB 2.0 A to Type C cable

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


### Flashing

1. Plug one of the usb Type C cables into the Kira Daughterboard PCB and into the flashing station computer
2. Plug the Kira Daughterboard PCB into the Kira PCB using the Pico Spox connectors
2. Plug Tag-Connect cable into Kira PCB, it only goes one way.

Enter the following command, then press Enter.

```bash
KIRA.flash
```

If leds flash all white (then solid), then the flashing was successful.

If the flashing was not successful and error message will be shown.


## Detailed Instructions
### Setup
#### Login
![](https://c1.staticflickr.com/5/4186/33590095603_3af9a1193b_k.jpg)
![](https://c1.staticflickr.com/3/2886/34015499280_4e92714996_k.jpg)
![](https://c1.staticflickr.com/5/4158/33590097373_a1d464ec8b_k.jpg)
![](https://c1.staticflickr.com/3/2891/34358384696_d3b7f6b75e_k.jpg)
![](https://c1.staticflickr.com/3/2872/34269457971_21bbe2fea4_k.jpg)
![](https://c1.staticflickr.com/5/4170/34269458761_cb0fc7371e_k.jpg)


#### Laptop
![](https://c1.staticflickr.com/5/4167/33590102383_994f5a2ecf_k.jpg)
![](https://c1.staticflickr.com/5/4182/34015505230_a44d2485da_k.jpg)
![](https://c1.staticflickr.com/3/2816/34213175661_24f47a06a4_k.jpg)
![](https://c1.staticflickr.com/3/2870/34185794022_073ca7d51a_k.jpg)


### Flashing
#### Setup
TODO

#### Flashing
TODO

#### Check LEDs
TODO