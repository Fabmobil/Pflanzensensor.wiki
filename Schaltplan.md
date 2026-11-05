# Schaltplan

So sind die Teile des Pflanzensensors miteinander verbunden:

![Schaltplan](https://github.com/Fabmobil/Pflanzensensor/assets/19587872/9064eda6-8dfe-45b1-958e-a4a44679a465)

- Den Schaltplan als [Fritzing](https://fritzing.org/)-Datei findest du im Ordner [`Dokumentation/Pflanzensensor Breadboard`](https://github.com/Fabmobil/Pflanzensensor/tree/main/Dokumentation/Pflanzensensor%20Breadboard).
- Den Schaltplan der Platine als PDF gibt es unter [`Dokumentation/Pflanzensensor PCB`](https://github.com/Fabmobil/Pflanzensensor/blob/main/Dokumentation/Pflanzensensor%20PCB/Pflanzensensor_Schematic.pdf).

## Welcher Pin macht was?

So ist das Pflanzensensor-PCB ab Werk belegt:

| Anschluss am ESP8266 | Bauteil |
|---|---|
| `A0` | Analog-Eingang (über den Multiplexer: Lichtstärke, Bodenfeuchte, …) |
| `D8`, `D4`, `D0` | Multiplexer: Auswahl des Analog-Kanals (A, B, C) |
| `D3` | DHT11 (Luftfeuchte und -temperatur) |
| `D2`, `D1` | Display (I²C: SDA, SCL) |
| `D5`, `D6`, `D7` | LED-Ampel (grün, gelb, rot) |

Wenn du etwas anders anschließt, kannst du die Pins im [[Webflasher]] umstellen, siehe [[Erweiterungen]].
