The [Bus Pirate](http://dangerousprototypes.com/docs/Bus_Pirate) is a rather inexpensive debugging tool that can be used to flash bootloaders. In general, this is what is used in actual manufacturing.
Unfortunately, while the device is inexpensive, additional parts are required that are somewhat pricey (if you want to use the [10 pin Tag Connect](http://www.tag-connect.com/TC2050-IDC) header).

There are two main versions of the Bus Pirate. Make, in general this wiki deals with the [Spark Fun variant](https://www.sparkfun.com/products/9544).
(The other variants will still work, but some connectors may need to be reversed)

# Parts

* 1x [Bus Pirate](https://www.sparkfun.com/products/9544)
* 1x [USB 2.0 Mini-B Cable](http://www.monoprice.com/Product?c_id=103&cp_id=10303&cs_id=1030302&p_id=107&seq=1&format=2)
* 1x [TC2050-IDC Cable](http://www.tag-connect.com/TC2050-IDC)
* Custom Adapter
  * 1x [Kiibohd Tag-Connect SWD Adapter](https://oshpark.com/shared_projects/6S94wPoT)
  * 1x [Male keyed ribbon connector](http://www.digikey.com/product-detail/en/0/S9194-ND)
  * 1x [Female right-angle keyed ribbon connector](http://www.digikey.com/product-detail/en/0/S9177-ND)

## Assembly

### Old v3 Bus Pirate (SparkFun)
![](https://farm1.staticflickr.com/305/19543739091_c6c4e80f7e_k.jpg)
![](https://farm1.staticflickr.com/565/20630715220_c39024982f_k.jpg)

### v3.6 Bus Pirate
**Note**: The key'd connector is flipped in comparison to the v3
![](https://c1.staticflickr.com/3/2840/34343692495_3b350263fa_k.jpg)
![](https://c1.staticflickr.com/3/2827/34343703045_14f3d3682e_k.jpg)

## Features

* SWD Only
* Can be configured as a UART (Output only) bridge to read debug messages
* Tested working on Windows/Linux/Mac

### Notes

* Arch Linux [usage details](https://wiki.archlinux.org/index.php/Bus_pirate)