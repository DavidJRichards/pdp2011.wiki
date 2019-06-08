Welcome to the pdp2011 wiki!

Changes from original code include:

* Rebuild to run on [A_ESTF](A_ESTF) fpga development board with ALtera Cyclone IVEP4CE22F17C8N
* Alternative configuration for [OMDAZZ](OMDAZZ) fpga development board with  EP4CE10E22C8N
* reconfigured to use onboard 256Mb / 64Mb sdram
* Multiplexed 4 digit seven segment LED display.
* Amber screen VGA output.
* Switch to select system console on Serial or VGA port
* Additional initialised ram at 160000 to 164776 for monitor rom code
* Switch to disable all disk drives to force boot into monitor
* Second serial port with RTS/CTS handshake with 300 bps option.
* Multiplexed 8 digit on board seven segment display
* 8 digit LED display with MAX7219 spi driver.
* Enable / stop switch added with debounce.
* Continue button added with debounce and pulse.
* Switch to select RL or RK disk boot
* Switch to select boot from RP disk,  for BSD unix
* Custom pin mapping for ENC124J600
* Custom pin mapping for PiDP11 console (wip)


