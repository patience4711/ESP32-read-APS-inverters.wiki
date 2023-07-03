## Automatic polling
When in the settings 'autopolling is checked, the inverters are polled automatically with an interval of 5 minutes. The coordinator sends a command to the paired inverter and gets an answer. This answer contains an amount of general values, like temperature, AC frequency and voltage. Furthermore the values per channel like dc voltage/current and generated energy.<br>

### values
We know the generated energy (Wh) in a period 5 minutes by subtracting the old polled energy value from the new one. From this 'energy increase' the power(W) is calculated. The energy increases are stacked in a totalEnergy variable. All these values are displayed in the webinterface.
example: 
- 10:00hr poll 1: energy1 10000Wh  time1: 300000<br>
- 10:05hr poll 2: energy2 10025Wh   time2: 300300
- 10:05hr Energy increase = poll 2 -/- poll 1 = 25wh ---> stacked in totalEnergy variable
- 10:05hr 25Wh = 25/(time2-/-time1) = 25/300 = 0,08333(Wsec). Power Wh = energy increase(Wsec) * 3600 = 300(Wh) <br>

The **inverter** reports the generated energy value per panel. This value increases at every poll but when the inverter reboots (when the light is insufficient), this value resets to zero.<br>
The Esp keeps the sum of the increases (energy poll x+1 -/- energy poll x) and keeps doing that even after a reset of the inverter. So the total energy value is not touched by an inverter reset. 
The energy from the inverter should be equal to the totalEnergy variable. The esp always evaluate: Is the energy reported by the inverter higher than the sum of the increases? Than the energy from the inverter is correct (the esp has rebooted). 
If not, the sum of the increases is correct (the inverter has rebooted).<br>
If both have rebooted, the energy generated bofore that moment is lost.
The ESP only reports values after a successful poll. So no null values are reported, only at midnight.

## polling on demand
When the autopolling is unchecked, there is no automatic polling. You now can poll manually. If you send http://ip_of_esp32-ecu?POLL=0, inverter0 gets polled. Also can a poll be triggered via a mosquitto message to the intopic '{"poll":0}' to poll inverter 0 or '{"poll":99}' to poll all inverters.<br>

## polling rate
When you would like to poll in a higher frequency than once in 5 minutes, you could do this manually. This is however not recommended. High polling rates will give you no exra valuable information. It only causes stability problems in the zigbee module.

## values
The inverter reports a total energy value. This value increases at every poll but when the inverter reboots (when the light is insufficient), this value resets to zero.<br>
The Esp keeps the sum of the increases (energy poll x+1 -/- energy poll x) and keeps doing that even after a reset of the inverter. So the totasl energy value is not touched by an inverter reset. 
So the energy of the inverter should be equal to the value of the sum of the increases. The esp always evaluate: Is the energy reported by the inverter higher than the sum of the increases? Than the energy from the inverter is correct (the esp has rebooted or something loke that). 
If not, the sum of the increases is correct (the inverter has rebooted).<br>
If both have rebooted, the energy generated bofore that moment is lost.
The ESP only reports values after a successful poll. So no null values are reported.