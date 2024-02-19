## Manualy deploying firmware to Pico W

  1. Connect Pico to your laptop while pressing BOOTSEL button and copy the firmware [uf2](https://micropython.org/download/rp2-pico-w/rp2-pico-w-latest.uf2) file to Pico.
  2. Download and install thonny editor ([thonny.org](https://thonny.org/)), enable View -> File
  3. Download and unzip the VE-SyNC source code provided.
  4. Upload the entire code to your Pico W using Thonny editor (Do not press BOOTSEL now, [read more](https://www.electromaker.io/blog/article/electromaker-educator-getting-started-with-the-pico-w)).
<img width="700px" src="https://user-images.githubusercontent.com/111796612/202618561-c0973ac7-efcb-4c31-af6c-e20cfc7628ea.png" />

  5. Configure using Bluetooth app. 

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