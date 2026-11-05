# Mehr Sensoren anschließen

Dein Pflanzensensor kann viel mehr messen als Licht, Bodenfeuchte und Luft. Du kannst weitere Sensoren anlöten oder anstecken. Damit die Firmware weiß, was wo angeschlossen ist, stellst du das im [[Webflasher]] ein.

> [!NOTE]
> Diese Seite ist für Fortgeschrittene. Du brauchst dafür etwas Erfahrung mit Elektronik und meistens einen Lötkolben.

## Mehr Bodenfeuchtesensoren

Auf dem PCB sitzt ein **Multiplexer**. Das ist ein Umschalter-Chip: Der ESP8266 hat nur einen einzigen analogen Eingang, und der Multiplexer schaltet bis zu **8 Analogsensoren** nacheinander darauf. Auf dem PCB sind die Anschlüsse mit `X0` bis `X7` beschriftet.

Ab Werk sind zwei davon belegt: die Lichtstärke und die Bodenfeuchte. Du kannst also noch bis zu sechs weitere Bodenfeuchtesensoren anschließen und zum Beispiel sieben Pflanzen gleichzeitig überwachen.

So geht's:

1. Steck die zusätzlichen Sensoren an `X2`, `X3` usw.
2. Öffne den [[Webflasher]] und wähl bei **2. Gerät** das **Pflanzensensor-PCB**.
3. Klapp **Sensoren und Pins anpassen** auf und stell bei **Analoge Sensoren** die Zahl der **Kanäle** ein, zum Beispiel `4` für Licht und drei Bodenfeuchtesensoren.
4. Unter **3. Einstellungen** → **Namen der Messkanäle** kannst du ihnen gleich Namen geben, zum Beispiel „Tomate“, „Basilikum“, „Minze“.
5. Flashen – fertig.

Danach erscheinen die neuen Messwerte auf der Startseite und unter [[Sensoreinstellungen]]. Vergiss nicht, sie zu [[kalibrieren|Sensoreinstellungen#so-kalibrierst-du-die-bodenfeuchte]].

## Andere Sensoren

<img alt="Sensoren und Pins im Webflasher" src="bilder/webflasher-sensoren.png" width="500" />

Im Webflasher kannst du diese Sensoren einschalten:

| Sensor | Misst | Messwerte |
|---|---|---|
| **Analoge Sensoren** | Licht, Bodenfeuchte | bis zu 8 |
| **DHT11 / DHT22** | Lufttemperatur und Luftfeuchte | 2 |
| **DS18B20** | Temperatur, auch wasserdicht für Erde oder Wasser | bis zu 8 an einem Kabel |
| **BMP280** | Luftdruck und Temperatur | 2 |
| **SDS011** | Feinstaub (PM10 und PM2.5) | 2 |
| **MH-Z19** | CO₂ in der Luft | 1 |
| **HX711** | Gewicht (mit einer Wägezelle) – so siehst du, wie viel Wasser der Topf verliert | 1 |
| **Serieller Empfänger** | Werte von einem anderen Mikrocontroller, zum Beispiel einem Durchflussmesser | 7 |

Dazu kommen das **Display** (SSD1306) und die **LED-Ampel**.

Für jeden Sensor wählst du aus, an welchen **Pins** er hängt. Pins sind die Anschlüsse am ESP8266, zum Beispiel `D5`. Der Webflasher prüft, ob alles zusammenpasst – zum Beispiel, ob ein Pin aus Versehen doppelt belegt ist. Steht unten **✓ Passt.**, ist alles gut.

> [!IMPORTANT]
> Der ESP8266 hat nur wenig Speicher. Er schafft höchstens **16 Messwerte** gleichzeitig. Ein ESP32 schafft 31.

> [!TIP]
> Bei der Waage (HX711) gibt es unter [[Sensoreinstellungen]] einen Knopf **Tarieren**. Damit stellst du die leere Waage auf null.

> [!NOTE]
> Was du im Webflasher bei den Sensoren einstellst, bleibt auf dem Sensor gespeichert – auch über spätere [[Update]]s über die Webseite hinweg. Ändern kannst du es nur, indem du noch mal mit dem Webflasher flashst.

## Freie Anschlüsse auf dem PCB

Außer den Analog-Anschlüssen sind auf dem PCB noch drei digitale Anschlüsse nach außen geführt. Sie sind mit `SD1`, `SD2` und `SD3` beschriftet. Welche Teile eingebaut werden können, steht unter [[Bauteile]].
