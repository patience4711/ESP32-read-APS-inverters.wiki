## working
The cc25xx zigbee module works as our zigbee coordinator. It is controlled by the ESP32 via its serial2 port.

At power-up, the coordinator is started with a series of serial commands from the host device (e.g. ESP or Raspberry pi).
The zigbee coordinator sets up the Zigbee network and binds the slave devices (our inverters). It sends/receives wireless signals to/from our inverters.

These modules have to be flashed with the firmware developped for this purpose by @kadszol (included in the download package). For both modules you should flash CC2530ZNP-with-SBL.hex. If you own DS3 inverters you should flash the file in the directory "CC25xxfirmware ds3".

## flashing the cc25xx firmware
We can make use of a cc2530 or cc2531 zigbee module. They work with the same firmware. There are several ways to flash the firmware without the need for extra hardware. In the picture below we can see which pins are used for flashing and for the normal operations
The cc2531 has equivalents of these pins.<br>
![cc25xx_pins](https://user-images.githubusercontent.com/12282915/173184397-227b27eb-16fe-44ab-a42a-0e0a703d4a12.jpg)
 
## flashing with ccloader
This is an arduino program that we can upload to an ESP. With the help of this program we can upload the firmware to our cc25xx.
Please google how to do this.
## flashing with flash_cc2531
The utility ****flash_cc2531**** can be installed on a Raspberry pi. Google to find out how to do this.
When flash_cc2531 is installed we connect the zigbee to the rpi according the diagram below.<br>
Now we can issue some commands to erase and flash the module.
When successfully flashed we reconnect the cc25xx to our ESP.
<br>

![WIRING_FLASH](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/assets/12282915/1a349e7c-8e53-4c2c-b4d7-cdba3b53da50)

## operation
Please note that for the normal operation the cc2530 should be wired according to the picture below. 
![WIRING_25xx](https://user-images.githubusercontent.com/12282915/172827645-ee785df4-2103-46e1-90ed-cf2f6ea5b6f3.jpg)



