This system has a lot of debug capabilities. There is an infopage with a variables dump that can indicate where values are wrong.
Furtermore there is a log that shows when erroneous events occurred. And we have the serial console.<br>

## Zigbee Signal Quality
When the signal quality is bad, the communication may have errors. So we have to position the esp-ecu as such that the range is short and there are as few obstacles as possible. You can find the best position with the help of the signal quality value that is displayed in data page of the inverter.
## console
To use the serial console you have to open a serial monitor to the USB port of your device. Or use the "serial communicator" included in the zipfile.
Via the serial console we can do various tests and watch the debug info on the screen. The console commands are always preceded with '10;'.<br>
When we open the console, the output of a poll shows up in the screen. Some commands:
* 10;LIST or 10;HELP // lists all the commands
* 10;DIAG // show output in the console
* 10;POLL=0 // poll inverter 0
* 10;POLL=9 // poll all inverters
* 10;ZBT=xxxx // send a zigbee command, e.g. 10;zbt=2101 sends a ping<br>

## healthcheck
When 10;health is typed in the console, the Zigbee coordinator is tested and, when not running, restarted. Also the mqtt connection is tested and the time retrieval.

## zigbee commands
The zigbee commands have the following format:
* byte 1        FE
* byte 2        length of the data
* byte 3 and 4  the command
* byte 5 --->   the data
* last byte(s)  checksum 

When we issue a command via serial console this only contains the command and the data e.g. 10;zbt=2710AABBCC.
The 'FE', length and checksum are added by the software. Examen 'sendCmd' in the output.

## 10;DIAG
if you issue this command, the serial console shows extended debug output. The answer = 'set diagnose to 1'.

## test serial port
If you want to be sure that the serial port on your ESP board is working, you can connect Rx and Tx with a dupont wire. Now open the console, type 10;diag, diagNose should be set to 1. Now type a message like **10;zbt=12AB24**. Your message (converted to a zigbee message) will be echo-ed back.

## Zigbee loopback
To test if the zigbee module is correctly wired, we can issue a zigbee command like '10;zbt=2710AABBCC'. The console shows:
* going to send a teststring, len=17
* sendCmd = FE032710AABBCCE9
* answer FE036710AABBCCA9

In this case the data sent (AABBCC) was returned, so the serial communication is correct.<br>
When there is no text after 'answer', there is no answer.
## polling
We can poll manually to see the issued command and the extracted inverter data.
If we want to poll inverter 0 we issue '10;poll=0'
## tricks
We can open multiple pages on the ESP_ECU webinterface. For instance if we open the console in one page and start the pairing process in another page, we can see what is happening in the console.


