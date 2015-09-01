The Segger JLink is a rather expensive (but fast) chip flasher/debugger.
In most cases using a cheaper flasher (such as a Bus Pirate) will work just fine, but sometimes (especially when dealing with new MCUs) you need something with an actual company behind it.

If you're using it for education/opensource then you can get the significantly cheaper EDU version ([Ada Fruit](https://www.adafruit.com/products/1369)).
Otherwise you'll need to get one of the other JLink flashers ([Segger](https://www.segger.com/jlink-debug-probes.html)).

# Parts Needed

* [Segger JLink](https://www.segger.com/jlink-debug-probes.html)
* [JLink Needle Adapter](https://www.segger.com/jlink-needle-adapter.html)

# Software

You'll need to download the appropriate software package for your specific JLink adapter ([here](https://www.segger.com/downloads.html)). Will work with Windows/Linux/Mac.

## Notes

The Segger JLink flashers support both SWD and JTAG. Most official Kiibohd keyboards also support both protocols when using the [10 pin Tag Connect cable](http://www.tag-connect.com/TC2050-IDC).
SWD is generally the default.