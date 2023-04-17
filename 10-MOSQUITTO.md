10 MOSQUITTO
 
patience4711 edited this page 7 minutes ago · [3 revisions](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO/_history)
 Pages 12
Find a page…
[Home](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki)
[01 GENERAL](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/01-GENERAL)
[02 HARDWARE](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/02-HARDWARE)
[03 GET STARTED](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/03-GET-STARTED)
[04 INVERTERS](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/04-INVERTERS)
[05 POLLING](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/05-POLLING)
[06 ZIGBEE MODULE](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/06-ZIGBEE-MODULE)
[08 MISCELLANEOUS](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/08-MISCELLANEOUS)
[09 TESTING AND DEBUGGING](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/09-TESTING-AND-DEBUGGING)
[10 MOSQUITTO](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO)
[PURPOSE](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO#purpose)
[settings](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO#settings)
[WORKING](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO#working)
[retain flag](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO#retain-flag)
[values](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO#values)
[send topic](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO#send-topic)
[recipients](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO#recipients)
[Domoticz](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO#domoticz)
[Home Assistant](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/10-MOSQUITTO#home-assistant)
[11 TROUBLESHOOTING](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/11-TROUBLESHOOTING)
[12 BEFORE YOU OPEN AN ISSUE](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/12-BEFORE-YOU-OPEN-AN-ISSUE)
[ Add a custom sidebar](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/_new?wiki%5Bname%5D=_Sidebar)
Clone this wiki locally
https://github.com/patience4711/read-APSystems-YC600-QS1-DS3.wiki.git
PURPOSE
With the help of mosquitto you can share the inverterdata with Thingspeak, Home assistant, Domoticz, or other home automation systems. If you are not familiair with mosquitto, please google to find information about concepts such as broker, topic, etc.

settings
You should enable mosquitto in the the mosquitto page. You do this by choosing one of the available mqtt formats. In the infopage you can check the state of mosquitto (should be connected).

WORKING
The results of the pollings are sent in the chosen format. This is always a json format. For example if your chosen format is 1, the mosquitto message will have the form {"inv_serial" : "xxxxxxxxxxxx","idx" : xxx, "nvalue" : 0,"svalue" : "90;2975.00"} so it contains also the idx of the inverter. This idx is used by Domoticz to identify the device. Other formats are:

format 2:{"inv_serial":"123456789012","temp":"12,3","p0":"123","p1":"123","p2":"123","p3":"123","energy":"345"}
format 3: {"inv_serial":"408000158211","acv":226.2,"freq":50.0,"temp":18.0,"dcv":[36.8,37.0],"dcc":[4.3,3.0],"pwr":[123.4,123.5],"en":[174.35,178.44]}
format 4: {"inv_serial":"408000158211","acv":226.2,"freq":50.0,"temp":18.0,"ch0":[dc-volt,dc-current,power,enenergy],"ch1":[37.0,3.0,123.5,178.44], totals[power, energy]}
For inverters with 4 channels the other two chanels are added.

retain flag
The formats 3 and 4 have the retain flag set.

values
temp = temperature in degrees celcius
acv = ac voltage
freq - the ac frequency
p0 = power of chanel 0 in Watt
dcv = dc voltage
dcc = dc current
send topic
If you define the send topic with a slash ("/") at the end, the idx of the inverter is added. So the topic becomes tralala/123. This way you can have a separate topic for each inverter.

recipients
The data is received by subscribers on the defined topic, this can be a home automation software like Domoticz or Homeassistant.

Domoticz
In domoticz you can define a sensor for a pv unit. This sensor has an identity (idx). This idx can be filled up in the relative field in the inverter settings. This value is sent along with the data so that domoticz can see for which sensor the data is intended.

Home Assistant
Also a sensor must be defined. More info is available in the issues [here](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/issues/43) and [here](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/issues/57).