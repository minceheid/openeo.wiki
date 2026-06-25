This software can be installed onto a Raspberry OS Lite install. 

1. Obtain a 8GB (or larger) micro SD card
2. Flash the SD card with the Raspberry PI imager (Device: Raspberry Pi 3 for Home Hub and Raspberry Pi Zero for Mini Pro 2, Operating System: Raspberry PI OS Lite (32 bit)). Note that as of OpenEO v0.7, all development and testing is done on  Raspberry Pi OS (32 bit) Lite "Trixie", which was released in December 2025.

<p align="center">
<img src="https://github.com/user-attachments/assets/a2314a38-dcf3-4218-8e00-7666afc1b67d" style="width:25%; height:auto;" />
<img src="https://github.com/user-attachments/assets/eaa44933-dc08-4008-9130-ab680867fce5" style="width:25%; height:auto;" />
</p>

3. In the Raspberry PI imager "Storage" settings, select your SD Card:

<p align="center">
<img src="https://github.com/user-attachments/assets/785266fa-8ed6-47d4-95dc-be3d14ee0409" style="width:25%; height:auto;" />
</p>

4. In the Raspberry PI imager "Customisation" settings - set your Hostname to "openeo" and set the Localisation configuration as appropriate to your part of the world. In Username/Password you must use a username of "pi". Continue to fill in your Wireless LAN settings as appropriate.

5. In the "Remote Access" settings, ensure that SSH is enabled, and I would recommend that public-key authentication is enabled, and you should add your SSH public key as approprate.  Alternatively, you may use a secure password, but be aware anyone with that password will be able to access the Raspberry Pi device, so choose a unique one and keep it safe.

<p align="center"><img alt="Screenshot 2025-07-19 142824" src="https://github.com/user-attachments/assets/d6572124-31e7-4ece-bd16-6090ce675c3a" style="width:25%; height:auto;" />
</p>

6. You can now write the sd card

<p align="center">
<img  src="https://github.com/user-attachments/assets/4c7127ab-04e9-423a-8a71-c9a434ee85ac" style="width:25%; height:auto;"/>
</p>
  
7. *IMPORTANT* Once the new SD card has been created, remove power to your EO box by disconnecting it or by switching off the relevant breaker in your consumer unit. Please ensure that it is completely isolated from the mains electricity. *If you are unsure that the electricity is fully disconnected, then do not proceed*.
8. Open the Smart Hub or Mini Pro 2 box by loosening the four captive screws that are visible on the front of the case (you may need to remove the four rubber covers, if they are fitted), and you will see the Raspberry Pi inside (Smart Hub is a Raspberry Pi 3, and the Mini Pro 2 is a smaller Raspberry Pi Zero). You can now switch the SD cards, keeping the original safe. Whilst you are doing this, on the Mini Pro 2, take care to not accidentally dislodge the cables connecting the Raspberry Pi board with the main control board in the lid of the unit.

<table style="width:80%"><tr><td>
<p align="center">
<figure>
<img src="https://github.com/user-attachments/assets/d6a89cbe-7f8c-448c-9222-654200d533d4" style="width:50%; height:auto;" />
<br><figcaption>Smart Hub</figcaption>
</figure>
</td><td>
<figure>
<img src="https://github.com/user-attachments/assets/791a735f-6907-45ce-a0b4-738466f55b5b" style="width:50%; height:auto;" />
<br><figcaption>Mini Pro 2</figcaption>
</figure>
</p>
</td></tr></table>

8. Close the EO enclosure, and apply power to it. The Raspberry Pi should boot, and if you got the configuration correct in step #3 above, it will then join your wireless network and you can log in with SSH (you should be able to find the RPi IP address from your broadband router). Note that the first time that you power up with a fresh SD card, it will take about five minutes to fully boot before it is seen on the network.
8. Log onto your account on the RPi via SSH (e.g. using <a href="https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html">PuTTY</a>) over the WiFi network, and run the following commands. This will download the software from GitHub and run the installation process, then reboots your RPi to allow the software to finish configuring and start up.

~~~~
curl -sSL https://github.com/minceheid/openeo/raw/refs/heads/main/openeo_download.py | python3 -
~~~~
~~~~
sudo reboot
~~~~

Once the Raspberry Pi reboots, it should all be working. You should be able to point your browser at the IP address (or you can use mDNS to navigate to _hostname_.local in a web browser - where _hostname_ is whichever hostname you set in step 3 above). You should see the configuration web page, showing the charger status, and giving you control.

*Note* - at this time, only the **_Schedule_** mode and **_Manual_** mode is available. We will be adding **_Remote_** (OCPP) shortly.
