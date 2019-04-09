Welcome to the pdp2011 wiki!

Changes from original code include:

* Rebuild to run on omdaxzz fpga development board with ALtera Cyclone IV EP4CE10E22C8N
* reconfigured to use onboard 64Mb sdram
* Multiplexed 4 digit seven segment LED display.
* Single bit rgb VGA output.
* Second serial port with RTS/CTS handshake with 300 bps option.
* 8 digit LED display with MAX7219 spi driver.
* Enable / stop switch added with debounce.
* Continue button added with debounce and pulse.

All of the above cannot fit in the fpga at the same time.
leaving out the VGA enables most of the above to work with the simplest cpu option.


![omdazz board](https://github.com/DavidJRichards/pdp2011/blob/master/IMG_20190331_205945.png)

![Board features](https://github.com/DavidJRichards/pdp2011/blob/master/HTB1fDdBdASWBuNjSszdq6zeSpXag.jpg)

![Board pin map](https://github.com/DavidJRichards/pdp2011/blob/master/HTB1VOPxX32DK1JjSZFOq6ybwFXar.jpg)

