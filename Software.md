There are several options for software to read sensor values:

## Circuit Python
For testing purposes, I have had good luck with [Circuit Python](https://learn.adafruit.com/welcome-to-circuitpython/installing-circuitpython).

## ESP Home
While circuit python is great for testing and is well supported by Adafruit, I have found it to be less than stable for long term use. My application of these sensors is to integrate them into [home assistant](https://www.home-assistant.io/). For this purpose, [ESPHome](https://esphome.io/) is an ideal option. 

If you have never used ESPHome before, I suggest installing the `ESPHome Device Builder` add-in for Home Assistant. To do that follow the steps [here](https://esphome.io/guides/getting_started_hassio.html). Once that is set up, you can make a device using the device builder add-in, and copy in the YAML code below to get basic functionality of the device.

```yaml
i2c:
  sda: SDA1
  scl: SCL1
  scan: true

bme68x_bsec2_i2c:
  address: 0x77
  model: bme688
  operating_age: 28d
  sample_rate: LP
  supply_voltage: 3.3V

sensor:
  - platform: bme68x_bsec2
    temperature:
      name: "BME688 Temperature"
    pressure:
      name: "BME688 Pressure"
    humidity:
      name: "BME688 Humidity"
    iaq:
      name: "BME688 IAQ"
      id: iaq
    co2_equivalent:
      name: "BME688 CO2 Equivalent"
    breath_voc_equivalent:
      name: "BME688 Breath VOC Equivalent"

light:
  - platform: neopixelbus
    type: GRB
    variant: WS2812X
    pin: PIN_NEOPIXEL
    num_leds: 1
    name: "NeoPixel Light"
```

This YAML is not complete, as there are some general ESP Home stuff that you need that is not specific to this device. The device builder add-in takes care of this stuff for you, but if you are not using it, there is an [example YAML file](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Software/esphome_basic.yaml) that should contain the basic stuff needed to get this device working.

With the device set up right, it will appear in home assistant.

[<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/Home-assistant-interface.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/Home-assistant-interface.jpg)