# Hardware

Hier erfährst du, woraus der Pflanzensensor besteht und wie er gebaut ist:

- [[Bauteile]] – welche Teile drin sind, mit Links und Preisen
- [[Schaltplan]] – wie die Teile verbunden sind
- [[PCB]] – die eigene Platine vom Fabmobil
- [[Mehr Sensoren anschließen|Erweiterungen]] – was du noch alles anschließen kannst

## Das Herz: der ESP8266

Das Gehirn des Sensors ist ein kleiner Mikrocontroller, der **ESP8266**. Er steckt auf einer Platine namens **NodeMCU**. Ein Mikrocontroller ist ein winziger Computer auf einem einzigen Chip. Der ESP8266 kann WLAN, hat aber nur ungefähr 80 KB Arbeitsspeicher – tausendmal weniger als ein Handy.

Die Firmware läuft auch auf dem größeren Bruder, dem **ESP32**. Welche Hardware du hast, stellst du im [[Webflasher]] ein.
