# Connectors

## POWER connector
1. +12V power (~11.9V on my unit) from the main charger board
2. RS485 +/- CH ‘A’
3. RS485 +/- CH ‘A’’
4. GND
5. NC (RS485 +/ CH ‘B’?)
6. NC (RS485 +/ CH ‘B’?)
7. GND

## RFID connector
1. ?
2. +3V3 power (from RAY), looks to be protected with a polyfuse
3. Data?
4. Data?
5. Data?
6. Data?
7. GND

Note: it’s possible to transpose the POWER and RFID connectors as they have the same pin pitch and pin count.  Doing so might damage the board, although it seems that EO have been careful to put the 12V power on a ‘NC’ pin on the other connector.  Still seems like silly design to me.

Ray board has a green LED which is illuminated when power is active.

The Ray board will operate from about 4.5V upwards and appears to draw around 1.2-1.8 watts in normal operation, and around 3 watts when the GSM modem operates.

## 3 pin debug/bootloader UART connector pinout
1. TX
2. RX
3. GND

Pin 1 is marked with a white dot and has a square pad.    UART is 3V3 CMOS and appears to be 115200 baud.   There is only a little information on boot, no kernel dmesg or termina..

# Hardware architecture
Board runs a Freescale i.MX6ULL at 528MHz, a Cortex-A7 processor.  It has 128MB of RAM, of which around 35MB seems to be reserved, probably for the kernel ramfs image. So the application has at most ~90MB of RAM to play with.  This is even more stripped down than a Pi Zero!

I think it has around 128MB of flash memory, which is a raw mtd block device.

Architecture is armv7l, and it has integer division support (take that, Zynq).

# Software architecture
It's running Linux of a flavour: looks to be a custom build based on 5.4.70.

Most of the web interface is based on PHP, and runs under nginx.

