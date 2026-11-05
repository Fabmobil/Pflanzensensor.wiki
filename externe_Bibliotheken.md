# Externe Bibliotheken

Eine **Bibliothek** ist fertiger Programmcode, den andere geschrieben haben und den man in eigene Programme einbauen kann. Die Firmware 3 benutzt nur wenige davon – vieles, zum Beispiel die Ansteuerung des Displays und des DHT-Sensors, ist selbst geschrieben, um Speicher zu sparen.

PlatformIO lädt die Bibliotheken beim Bauen automatisch herunter. Welche Versionen genau benutzt werden, steht in der [platformio.ini](https://github.com/Fabmobil/Pflanzensensor/blob/main/firmware/platformio.ini).

* [ArduinoJson](https://arduinojson.org/) – liest und schreibt Einstellungen im JSON-Format
* [QRCode](https://github.com/ricmoo/QRCode) – berechnet den QR-Code für das Display
* [OneWire](https://github.com/PaulStoffregen/OneWire) und [DallasTemperature](https://github.com/milesburton/Arduino-Temperature-Control-Library) – für DS18B20-Temperaturfühler
* [Adafruit BMP280 Library](https://github.com/adafruit/Adafruit_BMP280_Library) – für den Luftdrucksensor BMP280
* [HX711](https://github.com/bogde/HX711) – für die Waage

Dazu kommt das Arduino-Grundgerüst für den ESP8266 bzw. ESP32. Darin steckt zum Beispiel auch [LittleFS](https://github.com/littlefs-project/littlefs), das Dateisystem, in dem der Sensor Einstellungen und Chronik speichert.

Der [[Webflasher]] benutzt [ESP Web Tools](https://esphome.github.io/esp-web-tools/), um die Firmware aus dem Browser zu flashen.
