## SECURITY:
Since this software is public, it would be easy to hack. Therefor the configuration pages are only accessible from inside your own network. Now we can put it open to the world with more peace of mind. But use a strong password if you do.

## SOFTWARE UPDATE:
The software on the ESP32-ECU can be renewed 'over the air' (OTA). This works as follows: Be sure you downloaded the firmwarefile on a known location on your pc/laptop. Click <span class='kleur'>'menu'</span> and <span class='kleur'>'fw update'</span>. At this page you can point to the softwareupdate.bin file and click 'update'.<br>
If the binary has been uploaded, you have to reboot the ESP. Go back to the menu page and click reboot.<br>After the reboot it happens that the blue lad is on, showing that it couldn't connect to wifi. If you reboot by pressing the reset button on the board, this is solved.
Please note that this method only replaces the software on the ESP32, not on the zigbee module.

## request data via http:
When you issue a link like ****http://ip_of_esp_ecu/get.Inverter?inv=0****, you get all data from inv0 in a json with the format: {"serial":"408000158211","freq":0.00,"temp":0.00,"avc":0.00,"dcv0":0.00,"dcc0":0.00,"pow0":0.00,"en0":0.00,"dcv1":0.00,"dcc1":0.00,"pow1":0.00,"en1":0.00,"power":0.00,"energy":0.00}<br>
The numeric values are float. For inverters with 4 channels the other two chanels are added. 