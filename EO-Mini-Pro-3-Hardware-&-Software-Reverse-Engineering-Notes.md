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

Pin 1 is marked with a white dot and has a square pad.    UART is 3V3 CMOS and appears to be 115200 baud.   There is only a little information on boot, no kernel dmesg or terminal.  It seems they have locked this down, sensible enough.

Connecting the Ethernet port via a USB to Ethernet adapter shows the device making DHCP Discover requests and nothing more.  I'm guessing that they are filtering most traffic on the Ethernet port.

However, connecting to the onboard WLAN does reveal interesting things, like a web interface (see below 'Exploit').

# Hardware architecture
Board runs a Freescale i.MX6ULL at 528MHz, a Cortex-A7 processor.  It has 128MB of RAM, of which around 35MB seems to be reserved, probably for the kernel ramfs image. So the application has at most ~90MB of RAM to play with.  This is even more stripped down than a Pi Zero!

It has 256MB of flash memory (NAND device marked with firmware version), which is a raw mtd block device.  Approx 192MB is free.

Architecture is armv7l, and it has integer division support (take that, Zynq).

The board is called "Ray".  This is consistent throughout the product, and referred to the same on the EO charge/power control board as the same.  Given the references to 'eo' throughout the codebase I am reasonably certain this is an EO product and not from a third party.

# Software architecture
It's running Linux of a flavour: looks to be a custom build based on 5.4.70.  Might be a modified Freescale build.

Most of the web interface is based on PHP, and runs under nginx.

The interface software is called "ray-webapp", originally enough.

# Exploit
Whilst EO have taken basic steps to stop the web interface from being used to exploit the device, there is one oil-tanker-sized hole in their security.

There _is_ a debug SSH option in the settings but this requires our public key to be on the charger.  So it's not quite that obvious.  But it's still pretty poor.  

nginx blocks access to any files outside of the directory but from a PHP error leak we know that the webserver's files are all located in /etc/ray-webapp. So a trivial backtracking attack is not possible.  nginx will send us a forbidden message if we try to access anything other than js, css, html, php -- so we can't look for binary files this way.

However, the interface does have a way to upload ZIP files and this is handled via the Javascript client which "validates" if the file is a ZIP or not.  This means if you patch out this test then you can upload whatever you like.  Unfortunately these files are stored in tmpfs, so not much good for us.  But there is a further routine that runs to copy these files from tmpfs to /etc/ray-webapp/dl.

This is accessible from the web interface. So the exploit now consists of patching the Javascript so it ignores the file extension and then we can upload a reverse shell PHP such as (https://github.com/pentestmonkey/php-reverse-shell).

Files in the /dl directory do not persist, but copying after the reverse shell is onboard is easy enough.

This exploit requires you to know the Wi-Fi access password which is printed inside the charger case.  It could be done by a bad actor, but would require disassembly of the unit.

I have found in at least one case that the first method for an exploit did not work, and a backtracking attack worked instead.  This seemed to be because files were placed in /mnt/update instead of ./dl.  So, I've found instead this works well (no JavaScript required at all!):

```
curl -X POST -F "fileName=../../etc/ray-webapp/name_of_target_file.php" -F "afile=@name_of_target_file.php" -H 'Cookie: PHPSESSID=<cookie session id>'  https://10.10.10.1/update/upload.php --insecure -i
```

P.S. Thanks to EO for including helpful error messages in their PHP scripts, such as 

```<b>Warning</b>:  fopen(/mnt/update//etc/ray-webapp/test.php): Failed to open stream: No such file or directory in <b>/etc/ray-webapp/update/upload.php</b> on line <b>59</b>```

Using a reverse shell and `nc` I managed to dump most of the root filesystem.  I of course will not share that here as it is copyrighted, but others can follow similar steps to obtain the same results on their hardware.  It is permitted reverse engineering of hardware you own.

Mild caution that since running the update routine, the boot seems to be slower and the device appears to want to check the NAND on boot.  I might have set a flag somewhere which does something to the bootloader.  It still boots OK though.

# Format of Update ZIP
I could not find any publicly available update ZIPs, but they appear to be in this format from a look at the source code.

```
ray-firmware.zip ->
    *.deb
    custom_script/custom_script.sh
    charger-firmware.zip ->
        manifest.json
        eel-firmware
```

I believe `custom_script.sh` runs the update.  The `deb` files are installed via apt, possibly via the shell, it's unclear.  The whole process runs as root via the `scc` daemon, which is a C++ application that handles most of the charger control and management.  This is probably the easiest route to gain root access, upload an update file that installs a trivial empty `deb` file, with an `update.sh` script that gets us a reverse root shell.

I hope that I don't need to put valid files into the `charger-firmware.zip` archive, as I have no interest in updating the EVSE board firmware.

There's at least two possible encryptions key/password in the `SCC` binary: `vMbt)0/bENlDwyPM` and `EvXd/Tb5jk8AV&qi` (for ebin files).  I believe they are used to authenticate or protect some types of updates.

It's possible to get root on the device by exploiting a command parsing error and by using shell injection.  The scc software will filter out the following characters: `;:?"<>|`, which excludes most types of shell exploit, but noticeably they omit ampersand (`&`) allowing for a crafted filename like this: `update.zip&./mnt/update/exploit&`.  The `exploit` script needs to be chmod 0777 first, but this is trivial to do from our www-user.  The file is run as root, as scc runs as root.  From there, getting a root shell is an easy exercise, since you can put arbitrary code in that script.

This works because, for whatever reason, the first thing the scc software does to the update zip is move it somewhere else, but they use `mv` and a `system()` call, rather than just the C rename() syscall.  Good for us, I suppose.  The update fails of course -- but we don't care!