This system has a lot of debug capabilities. There is an infopage with a variables dump that can indicate where values are wrong.
And there is a log that shows when erroneous events occurred. Furtermore we have the serial console and a web console.<br>

## Zigbee Signal Quality
When the signal quality is bad, the communication may have errors. So we have to position the esp-ecu as such that the range is short and there are as few obstacles as possible. You can find the best position with the help of the signal quality value that is displayed in data page of the inverter.

## serial console
To use the serial console you have to open a serial monitor to the USB port of your device. Or use the "serial communicator" included in the zipfile.
Via the serial console we can do various tests and watch the debug info on the screen. The console commands are always preceded with '10;'.<br>
If you type 10;HELP you get a list of the commands:

## web console
If you click console in the menu, you enter the web console. In principle all debug info is now displayed in this page. Please see [trics](https://github.com/patience4711/ESP32-read-APS-inverters/wiki/09-TESTING-AND-DEBUGGING#tricks). You can also issue certain actions, the help button shows what commands you can use.
## serial monitor
If you click help in monitor, you get a list of what commands you can use.
## healthcheck
When 10;health is typed in the console, the Zigbee coordinator is tested and, when not running, restarted. Also the mqtt connection is tested and the time retrieval.

## zigbee commands
The zigbee commands have the following format:
* byte 1        FE
* byte 2        length of the data
* byte 3 and 4  the command
* byte 5 --->   the data
* last byte(s)  checksum 

We can issue a zigbee message via http, following the protocol preceeding FE and length and<br>
ended with the checksum. Like http://ip_of_ecu/SENDZIGBEE?debug?mes=1024AABBCC 

When we issue a zigbee message, this only contains the command and the data e.g. mes=2710AABBCC.
The 'FE', length and checksum are added by the software. View the output by clicking the link you get wen the api was sent.

## 10;DIAG
We can set a variable 'diagnose' to determine if and where debugging output is displayed. This value is set via the console and is saved in EEPROM. When the value of diagNose = 1, all debug output is sent to the console and when it is 2, the output goes to serial console. If you set diagNose to 2 and reboot, you can follow the complete boot-up process via serial. <br>
If you issue **10;diag** in the console, the answer = 'set diagnose to 1 or 2 or 0'. <br>
Important: Set the value to 0 when not needed to save resources.  

## hardware test serial port
If you want to be sure that the serial port on your ESP board is working, you can connect Rx and Tx with a dupont wire. Now open the console, type 10;diag, diagNose should be set to 1. Now type a message like **10;zbt=12AB24**. Your message (converted to a zigbee message) will be echo-ed back.

## Zigbee loopback
To test if the zigbee module is correctly wired, we can issue a zigbee command like '10;zbt=2710AABBCC'. The debug file shows:
* going to send a teststring, len=17
* sendCmd = FE032710AABBCCE9
* answer FE036710AABBCCA9

In this case the data sent (AABBCC) was returned, so the serial communication is correct.<br>
When there is no text after 'answer', there is no answer.
## polling
We can poll manually to see the issued command and the extracted inverter data.
If we want trigger a poll of inverter 0 we issue '**http://ip_of_ecu/INVERTERPOLL?inv=0**'
## tricks
We can open multiple pages on the ESP_ECU webinterface. For instance if we open the console in one page and start the pairing process in another page, or save a form, we can see what is happening in the console.
## api with debug option
The are api's we can send with a debug argument. When we do that, the debug info is saved in a file we can view. 
- http://ip_of_esp_ecu/SENDZIGBEE?debug&mes=2710AABBCC.  
- http://ip_of_esp_ecu/THROTTLE?debug&inv=0&val=300 
- http://ip_of_esp_ecu/INVERTERPOLL?debug&inv=0
- http://ip_of_esp_ecu/SHOWFILES (show the content of all files in SPIFFS)

**Warning**: do not use the debug argument in a production environment, this will likely cause crashes.
