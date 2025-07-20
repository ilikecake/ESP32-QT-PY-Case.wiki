## 1. Install light pipe

Press in the light pipe from the front of the case. It should be a snug fit. Depending on the dimensional accuracy of your printer, you may need to open up the hole to .156".

[<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/8d664f2439513f563717a52541168c19dcda37a7/Assets/light-pipe.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/8d664f2439513f563717a52541168c19dcda37a7/Assets/light-pipe.jpg)

## 2. Wire up the Hirose LF connector

These instructions put the 3.3V I2C signals on the LF connector. This allows interfacing to an external I2C device that operates at 3.3V. If you have a different type of sensor, these instructions will likely be different. Cut the 100mm STEMMA cable so that one side is approximately 2.25" long.

[<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/b4ae3a8deb598db077b92681afc4c6df8fd8b352/Assets/lf-connector-wired.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/b4ae3a8deb598db077b92681afc4c6df8fd8b352/Assets/lf-connector-wired.jpg)

Solder the cut ends of the STEMMA cable to the Hirose LF connector as shown below.

| Signal | LF Connector Pin | STEMMA Pin | Wire Color |
| --- | --- | --- | --- |
| Vcc | 6 | 2 | Red |
| Groud | 1 | 1 | Black |
| SDA | 4 | 3 | Blue |
| SCL | 3 | 4 | Yellow | 

[<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/ab5b2914ce05a0187cb9de289a0860019a5e7c11/Assets/lf-connector-pinout.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/ab5b2914ce05a0187cb9de289a0860019a5e7c11/Assets/lf-connector-pinout.jpg)

## 3. Attach the ESP32 to the BME688

Use the 50mm STEMMA cable to attach the ESP32 to the BME688

[<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/db91323d632352ddffa07afc5de93414eda45171/Assets/ESP32-wired.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/db91323d632352ddffa07afc5de93414eda45171/Assets/ESP32-wired.jpg)

## 4. Attach the LF connector to the case.

Put the wire through the hole in the case and press the LF connector into place. Put the lockwasher and nut over the wire and screw it onto the LF connector to hold it in place. The LF connector will not spin when it is installed, so you will have to turn the nut to install the connector. Try to get the nut to end up with one of the hex flat faces parallel to the top of the case as shown below.

[<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/case-LF-connector-installed.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/case-LF-connector-installed.jpg)

## 5. Attach the ESP32 and Sensor to the case.

* Plug the STEMMA plug from the LF connector into the other port on the BME688 sensor.

  [<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/ESP32-wire-complete.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/ESP32-wire-complete.jpg)
* Place the BME688 sensor into the socket in the case. Attach with screws.

  [<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/BME688-installed.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/BME688-installed.jpg)
* Place the ESP32 into the socket in the case. The USB port should fit into the slot on the side and the PCB should fit into the footprint of the socket.

  [<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/ESP32-placed.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/ESP32-placed.jpg)
* Use the bracket and two screws to hold the ESP32 in place. Note the small cutout on one side of the bracket should be aligned so that it doesnt squash the small surface mount components on the PCB.

  [<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/ESP32-installed.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/ESP32-installed.jpg) [<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/ESP32-installed2.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/ESP32-installed2.jpg)

## 6. Attach the back of the case

Use the last four screws to attach the back of the case.

[<img src="https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/back-installed.jpg" height="300">](https://github.com/ilikecake/ESP32-QT-PY-Case/blob/main/Assets/back-installed.jpg)
