# Update

Die Software auf deinem Sensor heißt **Firmware**. Ab und zu gibt es eine neue Version mit Verbesserungen. Welche Version dein Sensor hat, steht unten rechts im Erdhaufen der Webseite, zum Beispiel `V 3.0.0`. Die neueste Version findest du auf der [Releases-Seite](https://github.com/Fabmobil/Pflanzensensor/releases/latest).

Es gibt zwei Wege für ein Update:

| | [Über die Webseite](#update-über-die-webseite) | [Mit dem Webflasher](#update-mit-dem-webflasher) |
|---|---|---|
| Du brauchst | Handy oder Computer im selben WLAN | Computer mit Chrome oder Edge und ein USB-Kabel |
| Gut für | normale Updates | den ersten Start, Notfälle, Umstieg von Firmware 2 |

Bei beiden Wegen **bleiben deine Einstellungen und die Chronik erhalten**.

## Update über die Webseite

<img alt="Update-Seite" src="bilder/update.png" width="300" />

1. Lade die neue Firmware von der [Releases-Seite](https://github.com/Fabmobil/Pflanzensensor/releases/latest) herunter. Für den Pflanzensensor vom Fabmobil ist das die Datei **`pflanzensensor-esp8266.bin`**. (Hast du einen Sensor mit ESP32, nimm `pflanzensensor-esp32.bin`.)
2. Öffne die Webseite deines Sensors und geh zu `ADMIN` → **Update**.
3. Tippe bei **Firmware-Datei** auf **Datei auswählen** und wähle die heruntergeladene Datei aus.
4. Tippe auf **Hochladen und installieren**.
5. Der Balken zeigt, wie weit das Hochladen ist. Danach startet der Sensor neu. Die Seite wartet, bis er wieder da ist.

:tada: Fertig! Unten rechts im Erdhaufen steht jetzt die neue Version.

> [!IMPORTANT]
> Zieh während des Updates **nicht den Stecker**! Wenn trotzdem etwas schiefgeht – zum Beispiel das WLAN abbricht –, macht das nichts: Dann läuft einfach die alte Firmware weiter, und du versuchst es noch mal.

> [!NOTE]
> **Prüfsumme (MD5)** kannst du leer lassen. Für Fortgeschrittene: Auf der Releases-Seite liegt zu jeder Firmware eine Datei mit der Endung `.md5`. Trägst du die Zahl daraus ein, prüft der Sensor, ob die Datei beim Herunterladen kaputtgegangen ist.

## Update mit dem Webflasher

Mit dem [[Webflasher]] spielst du die Firmware direkt aus dem Browser per USB-Kabel auf. Das klappt auch dann, wenn der Sensor gar nicht mehr startet oder nicht ins WLAN kommt. Wie das geht, steht auf der Seite [[Webflasher]].

## Umstieg von Firmware 2 auf Firmware 3

Die Firmware 3 ist ganz neu geschrieben. Steht unten rechts im Erdhaufen eine Version, die mit `2.` anfängt, mach Folgendes:

1. **Vorher sichern:** Lade in der alten Webseite unter `ADMIN` die Konfiguration herunter. Du bekommst eine Datei `config.json`.
2. **Neue Firmware aufspielen:** am besten mit dem [[Webflasher]].
3. Beim ersten Start räumt die neue Firmware auf und löscht alle alten Dateien, die sie nicht mehr braucht. Deine alten Einstellungen sind danach weg.
4. **Einstellungen zurückholen:** Lade die `config.json` unter `ADMIN` → **Einstellungen** → **Konfiguration hochladen** wieder hoch. Siehe [[Geräteeinstellungen|Geräteeinstellungen#systemaktionen]]. Stehen in der alten Datei WLAN-Passwörter, übernimmt der Sensor sie gleich mit.

> [!TIP]
> Weißt du nach dem Update nicht mehr, wie du auf deinen Sensor kommst? Wenn er dein WLAN nicht mehr kennt, macht er sein eigenes WLAN auf. Wie du dich damit verbindest, steht unter [[Loslegen]].

## Für Fortgeschrittene: selbst bauen mit PlatformIO

Du willst den Quellcode selbst verändern? Dann brauchst du eine Programmierumgebung.

1. Installiere [Visual Studio Code](https://code.visualstudio.com/) und darin die Erweiterung [PlatformIO IDE](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide).
2. Lade den Quellcode herunter: entweder mit `git clone https://github.com/Fabmobil/Pflanzensensor.git` oder auf [GitHub](https://github.com/Fabmobil/Pflanzensensor) über **Code** → **Download ZIP**.
3. Öffne in VSCode den Ordner **`firmware`** (nicht den ganzen Ordner `Pflanzensensor`). PlatformIO lädt dann alles herunter, was es braucht. Beim ersten Mal dauert das ein paar Minuten.
4. Schließ den Sensor per USB an. Nimm dafür die **Micro-USB-Buchse am ESP8266**. Die USB-C-Buchse auf der Platine liefert nur Strom und kann keine Daten übertragen.
5. Such links im PlatformIO-Reiter den Eintrag **`esp8266_pcb`** und klick dort auf **Upload**.

Deine Einstellungen bleiben dabei erhalten. Die Webseite des Sensors steckt mit in der Firmware, ein extra „Dateisystem hochladen“ wie früher gibt es nicht mehr.

Wenn du lieber im Terminal arbeitest:

```sh
cd firmware
pio run -e esp8266_pcb -t upload
```

Mehr Infos für Entwicklerinnen und Entwickler, zum Beispiel zu den Tests, stehen in der [firmware/README.md](https://github.com/Fabmobil/Pflanzensensor/blob/main/firmware/README.md).

> [!NOTE]
> Name, WLAN und Passwort stellst du nicht mehr im Quellcode ein, sondern auf der Webseite des Sensors oder im [[Webflasher]].
