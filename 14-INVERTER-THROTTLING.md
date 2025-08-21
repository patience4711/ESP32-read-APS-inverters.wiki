### PRINCIPLE
As from version ESP32-ECU-v1_3 we have the opportunity to set a maximum output for an inverter. This means when we set max power to 20 (which is the minimum value), each channel produces max 20W. This means total inverter 40W.

This is an interesting feature in countries where you have to pay for power deliveries to the grid. To avoid this, we now can setup a zero-production environment and let our domotica guard it.

### SETTING A THROTLLE VALUE
In the front page there is button for each inverter, when you click it you enter the details page. In this page is a field 'throttle' where you can enter a value, say 200. The save button will appear and you can click it. Now the throttlevalue is programmed into the inverter. You can check that by going to the console and enter 10;query=x . The debug info shows what throttlevalue is set in the inverter and if it complies with the desired value.

### CALIBRATION
The true throttling effect can may vary for individual inverter. This is why we can set a calibration value that adds a percentage to the throttlevalue in the inverter. You should set this calibration value in the inverters page. Than you can throttle the inverter and check if the result complies with the desired value. 

### API's
We can send an API like http://<ip_of_esp32-ecu/THROTTLE?inv=0&val=250 (throttle inverter 0 to 250)<br>
We can also send a mosquitto message in json format like {"throttle":1,"val":300} (throttle inverter 1 to 300)

You will not see the effect immediately because the inverter is polled once in 5 minutes and the power it produces is calculated as an average over these invervalls. After max 2 polls you can see in the power chart that the output stabelizes on your value.

### REMEMBER
Once this value is set, it is retained in the inverter so it could be convenient to reset it to a high value, say 500 at the end of each day. However you should do this before the inverter goes down, well before dark.<br><br>

![graph4](https://github.com/user-attachments/assets/7dba74c3-a5ac-44e6-8a23-0c8606c24e64)

