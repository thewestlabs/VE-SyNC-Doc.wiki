## Manualy deploying firmware to Pico W

  1. Connect Pico to your laptop while pressing BOOTSEL button and copy the firmware [uf2](https://micropython.org/download/rp2-pico-w/rp2-pico-w-latest.uf2) file to Pico. (Pico will now restart and will disappear from file system)
  2. Download and install thonny editor ([thonny.org](https://thonny.org/)), enable View -> File
  3. Download and unzip the VE-SyNC source code provided with your order.
  4. Connect Pico to laptop (do not press BOOTSEL now), select Pico device on Thonny bottom menu and press 'Stop' button.
  5. Upload the entire code to your Pico W using Thonny editor .

<table>
<tr><td>
<img width="360" src="https://github.com/thewestlabs/RNG-SyNC-doc/assets/111796612/f5d6d0eb-7908-4a65-be00-3880dcc578db">
</td>
<td><img width="400" src="https://github.com/thewestlabs/RNG-SyNC-doc/assets/111796612/1fe46954-1631-4d4e-a119-23d387fede1b" /></td></tr>
</table>
  6. Configure using Bluetooth app. 

## Manually configuring MQTT

If you do not use discovery in Home Assistant, create entities manually in your `configuration.yaml`. 

```yaml
mqtt:
  sensor:
    - name: "Battery voltage"
      unique_id: "ve_v"
      state_topic: "vesync/0/state"
      unit_of_measurement: "mV"
      device_class: "voltage"
      value_template: "{{ value_json.V }}"
    - name: "Solar power"
      unique_id: "ve_ppv"
      state_topic: "vesync/0/state"
      unit_of_measurement: "W"
      device_class: "power"
      value_template: "{{ value_json.PPV }}"
    - name: "Power generation today"
      unique_id: "ve_h20"
      state_topic: "vesync/0/state"
      unit_of_measurement: "kWh"
      device_class: "energy"
      value_template: "{{ value_json.H20 }}"
    - name: "Load state"
      unique_id: "ve_load"
      state_topic: "vesync/0/state"
      value_template: "{{ value_json.LOAD }}"
```

Above example is for device connected to port-1. Topic for port-2 will be `vesync/1/state`. Use [MQTT Explorer](http://mqtt-explorer.com/) to inspect the topic `vesync` to figure out all the fields. Please refer [VE.Direct-Protocol-3.33.pdf](https://www.victronenergy.com/upload/documents/VE.Direct-Protocol-3.33.pdf) for description and unit of measurement.