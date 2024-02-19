### Configuring MQTT & Home Assistant

Enable the MQTT toggle button, enter your server address, client username and password of your local MQTT and press save. The page should refresh in a few seconds.


<table><tr>
<td>
<img width="300" src="https://github.com/thewestlabs/VE-SyNC-Doc/assets/111796612/876bac6a-8691-41ea-9aec-d392f55c9944">
</td>
<td>
<img width="500" src="https://github.com/thewestlabs/VE-SyNC-Doc/assets/111796612/e7f9c927-0f87-443c-9b58-1258b7e2a252">
</td>
</tr></table>


If you have turned on auto discovery, wait for a minute and you should be able to see the device in home assistant (Go to Settings > Devices > MQTT and look for Victron)

_**Notes:**_ 
- Its recommended to use IP address instead of host name (ie, do not use `homeassistant.local`) as I've seen Pico W struggling to resolve host name.
- If you are using multiple VE SyNC units, remember to give different MQTT topic names to the each unit (ex: vesync01, vesync02 etc).
- If you think any entities are missing, try running MQTT discovery again from the app.

### Manually configuring

If you want to manually configure MQTT in Home Assistant, follow these steps [Manually configuring MQTT](https://github.com/thewestlabs/VE-SyNC-Doc/wiki/Manual-configuration#manually-configuring-mqtt)


### Next

* [Configure PVOutput](https://github.com/thewestlabs/VE-SyNC-Doc/wiki/Configuring-PVOutput)
* [Configure Custom Logging](https://github.com/thewestlabs/VE-SyNC-Doc/wiki/Configuring-custom-logging)