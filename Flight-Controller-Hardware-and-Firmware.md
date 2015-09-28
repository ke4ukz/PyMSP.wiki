#Flight Controller Hardware and Firmware

I have tested this software on a Naze32 with CleanFlight 1.8.1 and 1.9.0. Commands to get data from and send data to the flight controller work with CleanFlight 1.8.1 and 1.9.0, but in 1.9.0 I couldn't get it to arm (L1 would blink oddly, see https://github.com/cleanflight/cleanflight/issues/1009).

For testing, I have connected a USB cable from my computer to the flight controller, however the UART pins on the Naze 32 are duplicates of what goes over the serial port so connecting a transceiver to them should be fairly straightforward and successful.

Note that if the receiver mode is not set to RX_MSP then sending RC commands will (in my experience) cause weird results as the FC tries to use input both from the handheld transmitter and the computer.
