Diese Seite ist nur relevant, wenn du den Pflanzensensor selbst nachbauen möchtest. Du kannst dir die Module des Sensors so zusammen kombinieren, wie du es brauchst. Links, Preise und Erklärungen findest du hier.

Hast du einen fertigen Sensor vom Fabmobil bekommen sind schon alle Bauteile die du benötigst auf der Platine. Unter [[Erweiterungen]] kannst du nachlesen, welche Erweiterungen du deinem Sensor noch anbauen kannst.

Alle Preise wurden am 15.10.2023 recherchiert.

## Basisausstattung

Dies ist die Basisausstattung des Pflanzensensors, diese benötigst du auf jeden Fall!

* [NodeMCU / ESP8266](https://www.amazon.de/AZDelivery-NodeMCU-ESP8266-ESP-12E-Development/dp/B0754LZ73Z/ref=sr_1_3?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=2R1E6LL9WLQA0&keywords=nodemcu&qid=1697395604&sprefix=nodemc%2Caps%2C161&sr=8-3) (4,40€): Dieser Mikrocontroller ist das Herz des Pflanzensensors. Er ist günstig und spricht WLAN, genau was wir benötigen.
* [Bodenfeuchtesensor](https://www.amazon.de/KeeYees-Bodenfeuchtesensor-Kapazitive-Hygrometer-Feuchtigkeitssensor/dp/B07R174TM1/ref=sr_1_5?crid=SBQ62PDCTU01&keywords=soil+moisture+sensor&qid=1697395580&sprefix=soil+mo%2Caps%2C177&sr=8-5) (2,66€): ein kapazitiver Bodenfeuchtesensor welcher in die Erde gesteckt wird und vom Mikrocontroller als Analogsensor ausgelesen wird

## Erweiterungen

### LED Ampel

* [LED Ampel](https://www.amazon.de/AZDelivery-Creative-Mini-Ampel-kompatibel-Arduino/dp/B086V33MST/ref=sr_1_5?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=18271JP3Z0QGQ&keywords=led%2Bampel&qid=1697396050&sprefix=led%2Bampel%2Caps%2C138&sr=8-5&th=1) (1,30€): eine fertige LED Ampel auf ihrem eigenen kleinen Board. Sie wird benutzt um dir auf einen Blick anzuzeigen, ob die Bodenfeuchte deiner Pflanze in Ordnung ist oder nicht. Du kannst natürlich auch drei einzelne LEDs jeweils mit einem 200-1000 Ohm Widerstand verlöten wenn dir das lieber ist.

### Helligkeitssensor

* [Helligkeitssensor](https://www.amazon.de/AZDelivery-KY-018-Widerstand-Resistor-Arduino/dp/B07ZYXHF3C/ref=sr_1_7?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=lichtsensor&qid=1697395989&sr=8-7&th=1) (1,50€): dies ist ein Fotowiderstand und er misst die Helligkeit
* [Analogmultiplexer](https://www.amazon.de/DEWIN-Electronic-Components-CD4051BE-Multiplexer/dp/B09LHTSPX9/ref=sr_1_6?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=3OFK7TJC628KS&keywords=4051+multiplexer&qid=1697395708&sprefix=4051+multiplexer%2Caps%2C126&sr=8-6) (0,69€): der Mikrocontroller hat nur einen analogen Eingang. Wenn du den Bodenfeuchte- und den Helligkeitssensor verwenden möchtest (oder noch mehr Bodenfeuchtesensoren anschließen willst) brauchst du diesen kleinen Multiplexerchip. Er ermöglicht es, bis zu 8 Analogsensoren an dem einen Analogeingang des Pflanzensensors zu verwenden.


### DHT Luchtfeuchte- und Lufttemperatursensor

* [DHT11](https://www.amazon.de/AZDelivery-KY-015-DHT-Temperatursensor-Modul/dp/B089W7CJL4/ref=sr_1_4?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1GPKR532WG8V6&keywords=dht11&qid=1697396131&sprefix=dht1%252Caps%252C144&sr=8-4) (2,40€): der DHT11 Luftfeuchte- und -temperatursensor ist günstig, reagiert aber nicht so schnell auf Änderungen und misst nicht so genau wie sein großer Bruder der DHT22
* [DHT22](https://www.amazon.de/AZDelivery-Temperatursensor-Luftfeuchtigkeitssensor-Platine-Arduino/dp/B078SVZB1X/ref=sr_1_3?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1S01332PVGW32&keywords=dht22&qid=1700151846&sprefix=dht22%2Caps%2C154&sr=8-3&th=1) (9,49€): der DHT22-Sensor kann auch Luftfeuchte und -temperatur messen. Er kostet mehr als der DHT11, misst aber schneller und genauer.

### Display

* [1 Zoll OLED Display](https://www.amazon.de/APKLVSR-Bildschirm-Anzeigemodul-IIC-Bildschirm-kompatibel/dp/B0CFFK32S8/ref=sr_1_4?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=2ZN5Q7U84U4GL&keywords=oled%2Barduino&qid=1697396260&sprefix=oled%2Barduino%2Caps%2C176&sr=8-4&th=1) (4,33€): ein kleines Display um die Messwerte deines Sensors anzuzeigen

### Mehr Analogsensoren

* an das Pflanzensensor PCB können noch bis zu 6 weitere Analogsensoren angeschlossen werden (siehe [[Erweiterungen]]). Du kannst also bei sieben Pflanzen parallel die Bodenfeuchte messen. Oder bei 4 Pflanzen die Bodenfeuchte und die Lichtstärke.