## SECURITY
Since this software is public, it might be easy to hack. This is why we have the option to configure a security value. This means that the access to configuration pages is prevented from outside our home network. Therefor the IP of the client is compared with that of the router. When there is a match (e.g. both have "192.168." (8 characters), the client is from inside.

The securitylevel variable ( configurable via the wifi config portal) is used to configure the length of the first part that should match.
example 1: With a router IP starting with "172.30.1" and a client with "172.30.0.25" we can set the security level 7. Only "172.30." (the first 7 characters) match.
Example 2: With a router IP starting with "192.168.0" and a client with "192.168.0.234 you can set the security level to 9.

This way you can figure out what number you should use, the higher the better. Now we can put it open to the world with more peace of mind. But use a strong password if you do.
Please note the default value is 6.

## SOFTWARE UPDATE:
The software on the ESP32-ECU can be renewed 'over the air' (OTA). This works as follows: Be sure you downloaded the firmwarefile on a known location on your pc/laptop. Click <span class='kleur'>'menu'</span> and <span class='kleur'>'fw update'</span>. At this page you can point to the softwareupdate.bin file and click 'update'.<br>
If the binary has been uploaded, you have to reboot the ESP. Go back to the menu page and click reboot.<br>After the reboot it sometimes happens that the blue led is on, showing that it couldn't connect to wifi. If you reboot by pressing the reset button on the board, this is solved.
Please note that this method only replaces the software on the ESP32, not on the zigbee module.
Please note also the after the software upgrade you should check all your settings. Sometimes when a new variable is introduced that is stored in SPIFFS, other values can get corrupted becasuse they can be overwritten by the new variable.

## command and requests via http:
When you issue a link like ****http://ip_of_esp_ecu/get.Data?Inverter=0****, you get all data from inverter0 in a json with the format: {"serial":"408000158211","freq":0.00,"temp":0.00,"avc":0.00,"dcv0":0.00,"dcc0":0.00,"pow0":0.00,"en0":0.00,"dcv1":0.00,"dcc1":0.00,"pow1":0.00,"en1":0.00,"power":0.00,"energy":0.00}<br>
The numeric values are float. For inverters with 4 channels the other two channels are added.
Another link like ****http://ip_of_esp_ecu/get.Power?inv=0**** will provide the production of a certain inverter.

You can send a zigbee message with http://ip_of_esp_ecu/SENDZIGBEE?debug&mes=2710AABBCC. The addition debug& means that the debug info is stacked in a file and when done, you can click a link to view it.
The same goes for http://ip_of_esp_ecu/THROTTLE?debug&inv=0&val=300 and http://ip_of_esp_ecu/INVERTERPOLL?debug&inv=0<br>
**Pay attention:** Never use the debug option in production environment, this will most certainly cause crashes. When done with debugging it is always wise te reboot.