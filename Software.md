There are several options for software to read sensor values:

## Circuit Python
For testing purposes, I have had good luck with [Circuit Python](https://learn.adafruit.com/welcome-to-circuitpython/installing-circuitpython).

## ESP Home
While circuit python is great for testing and is well supported by Adafruit, I have found it to be less than stable for long term use. My application of these sensors is to integrate them into [home assistant](https://www.home-assistant.io/). For this purpose, [ESPHome](https://esphome.io/) is an ideal option. Below is an example YAML for this device.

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

This YAML is not complete, as there are some general ESP Home stuff that you need that is not specific to this device. There is an [example YAML file](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Software/esphome_basic.yaml) that should contain the basic stuff needed to get this device working.