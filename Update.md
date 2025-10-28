# Update

> [!tip]
> Es gibt zwei Wege die Firmware des Pflanzensensors zu aktualisieren: über den [Webbrowser und WLAN](https://github.com/Fabmobil/Pflanzensensor/wiki/Update#update-%C3%BCber-webinterface) und über [USB Kabel mit Hilfe von platform.io und VSCode](https://github.com/Fabmobil/Pflanzensensor/wiki/Update#update-%C3%BCber-usb-kabel-und-vscode). Beide Wege sind hier beschrieben.

## Update über Webinterface

<img width="690" height="1117" alt="image" src="https://github.com/user-attachments/assets/8006b0c0-0007-441f-bc4f-93c9d7fd1c9d" />

Auf dieser Seite kannst du die Software deines Pflanzensensors upgraden. Hier ist beschrieben, wie das funktioniert.

> [!important]
> Während des Updates werden alle deine Einstellungen überschrieben: Sensorname, WLAN Zugangsdaten, Adminpasswort, Einstellungen für Sensoren usw. 
> Lies dir diese Anleitung bis zum Ende durch damit du verstehst, wie du vermeiden kannst, alles neu einstellen zu müssen!

### Einstellungen sichern

* Sichere deine Einstellungen indem du erst auf den `Einstellungen herunterladen` und dann auf den `Sensordaten herunterladen` Button klickst. * Dein Browser sollte dann zwei Dateien von deinem Sensor bekommen: `config.json` und `sensors.json`.

> [!important]
> Der Pflanzensensor wird nach dem Update kurz nicht mehr in deinem WLAN sein sondern ein eigenes WLAN mit dem Namen `Fabmobil Pflanzensensor` aufmachen. Zu dem musst du dich dann verbinden, um die Einstellungen wieder herzustellen. Du solltest den Download der Einstellungen also auf einem Gerät mit WLAN machen, sonst kannst du dich nach dem Update nicht mit deinem Pflanzensensor verbinden um deine Einstellungen wiederherzustellen.

### Neue Version herunterladen

> [!tip]
> Die Updateseite deines Pflanzensensors zeigt dir die Version der Firmware an, die installiert ist. Vergleiche die Version deines Sensors mit der aktuellsten Version auf der [Releases](https://github.com/Fabmobil/Pflanzensensor/releases/latest) Seite hier auf Github.

* Wenn du schon die aktuellste Version hast, brauchst du auch nichts zu aktualisieren.
* Ansonsten lade dir von dort die neueste Pflanzensensor Firmware (`firmware.bin`) und das dazugehörige Dateisystem (`littlefs.bin`) herunter: 
<img width="960" height="470" alt="image" src="https://github.com/user-attachments/assets/40287252-1b18-466d-aa63-a10fa24ba6a7" />

### Firmware updaten

* Jetzt kannst du auf der Update Seite des Pflanzensensors auf den `Durchsuchen ...` Button klicken. Wähle dann `firmware.bin` aus. Das Update dauert etwa 1-2 Minuten.
* Wenn dein Pflanzensensor neu gestartet hat musst du noch einmal auf die Updateseite deines Pflanzensensors gehen. Klicke noch einmal auf `Durchsuchen ...` und wähle diesmal `littlefs.bin` aus. Auch hier dauert das Update etwa 1-2 Minuten

### Einstellungen wiederherstellen

* Durch das Update wurden deine Einstellungen überschrieben und dein Pflanzensensor hat u.a. seine WLAN Einstellungen und seinen Namen vergessen.
* Er wird ein eigenes WLAN aufmachen mit dem Namen `Fabmobil Pflanzensensor`. Verbinde dich zu diesem. Falls du eine Warnung bekommst, dass das WLAN keine Verbindung zum Internet hast kannst du diese ignorieren.
* Gehe auf die [[Geräteeinstellungen]] Seite deines Pflanzensensors. Sie sollte unter [http://192.168.4.1/admin](http://192.168.4.1/admin) erreichbar sein. 

> [!tip]
> Falls du dein Adminpasswort geändert hattest, hat der Pflanzensensor das auch vergessen. Falls du nach einem Login gefragt wirst ist der Benutzername `admin` und das Passwort `Fabmobil`. 

* Auf der Geräteeinstellungsseite kannst du jetzt die heruntergeladenen Konfigurationsdateien `config.json` und `sensors.json` wieder hochladen und so deine Einstellungen wiederherstellen: <img alt="Systemaktionen" src="https://github.com/user-attachments/assets/326a7036-3981-4ef9-ba4f-01ba005e2e68" />
* Danach starte den Sensor neu und er sollte sich wieder unter altem Namen und mit alten Einstellungen mit deinem WLAN verbinden.

:tada: Du hast die Software deines Pflanzensensors erfolgreich aktualisiert! :tada:

## Update über USB Kabel und VSCode

> [!tip]
> Falls beim Update über das Webinterface etwas schief ging oder du technisch tiefer einsteigen möchtest kannst du deine Pflanzensensorsoftware auch per USB Kabel und VSCode überspielen. Das ist hier beschrieben.

### Einstellungen sichern

* Sichere deine Einstellungen über den Update Bereich des Webinterfaces deines Pflanzensensors:
* klicke auf den `Einstellungen herunterladen` und dann auf den `Sensordaten herunterladen` Button. 
* Dein Browser sollte dann zwei Dateien von deinem Sensor bekommen: `config.json` und `sensors.json`.

> [!important]
> Falls du nicht wie unter Einstellungen anpassen beschrieben die Einstellungen in der Konfigurationsdatei vor dem Kompilieren änderst wird der Pflanzensensor nach dem Update nicht mehr in deinem WLAN sein sondern ein eigenes WLAN mit dem Namen `Fabmobil Pflanzensensor` aufmachen. Zu dem musst du dich dann verbinden, um die Einstellungen wieder herzustellen. Du solltest den Download der Einstellungen ggfs. auf einem Gerät mit WLAN machen, sonst kannst du dich nach dem Update nicht mit deinem Pflanzensensor verbinden um deine Einstellungen wiederherzustellen.

### VSCode und platformio installieren

* lade dir [Visual Studio Code](https://code.visualstudio.com/) herunter und installiere es
* finde in VSCode den Erweiterungsmarktplatz, suche dort nach der [PlatformIO IDE](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide) und installiere sie

### Pflanzensensor Quellcode herunterladen

* Lade dir den aktuellen Quellcode der Pflanzensensorfirmware von der [Github Releases](https://github.com/Fabmobil/Pflanzensensor/releases) Seite herunter und entpacke ihn
* öffne den entpackten Ordner in VSCode

> [!tip]
> Wenn du die PlatformIO IDE Erweiterung installiert hast sollte diese die [platformio.ini](https://github.com/Fabmobil/Pflanzensensor/blob/main/platformio.ini) automatisch erkennen und die [[benötigten Bibliotheken|externe_Bibliotheken]] und alles weitere für dich herunterladen. Beim ersten Mal kann das, je nach Geschwindigkeit deiner Internetverbindung, einige Minuten dauern.

### Einstellungen anpassen

* Finde die [config_example.h](https://github.com/Fabmobil/Pflanzensensor/blob/main/Pflanzensensor/src/configs/config_example.h) Datei im `Pflanzensensor/src/configs` Unterverzeichnis
* Nenne sie in `config_pflanzensensor.h` um
* Öffne sie in VSCode. Du kannst hier allerlei Einstellungen anpassen und zB. den Namen, das Adminpasswort oder die gespeicherten WLAN Zugangsdaten anpassen. Die wichtigsten Einstellungen sind:
  * `DEVICE_NAME` ist der Name deines Sensors (und auch des WLANs welches er anbietet, falls keine anderen WLANs eingespeichert sind oder diese nicht erreichbar sind)
  * `ADMIN_PASSWORD` ist das Adminpasswort des Webinterfaces
  * `WIFI_SSID_[1,2,3]` und `WIFI_PASSWORD_[1,2,3]` sind die drei unterschiedlichen WLANs zu denen sich der Pflanzensensor versucht zu verbinden
  * `MEASUREMENT_INTERVAL` ist das Messintervall in Sekunden

### Firmware kompilieren und überspielen

* Schließe den Pflanzensensor per USB an deinen Computer an. Achtung: du musst zum Daten überspielen den MicroUSB Stecker am ESP8266 verwenden. Der USB-C Stecker an der Leiterplatte dient nur der Stromversorgung und kann keine Daten überspielen.
* Finde den PlatformIO Reiter in VSCode und dort den `default` Ordner (mit kleinem D): 
<img alt="PlatformIO in VSCode" src="https://github.com/user-attachments/assets/bfc349d9-0e03-47cb-9aba-d269f563731b" />

* Führe nacheinander folgende zwei Schritte aus:
  1. `Upload`: kompiliert den Code und überspielt ihn auf den Sensor. Das kann, wenn du es das erste Mal machst, ein paar Minuten dauern
  2. `Upload Filesystem Image`: überspielt das Dateisystem. Dabei gehen alle deine Einstellungen verloren.
* Starte deinen Pflanzensensor neu und überprüfe, ob alles noch funktioniert
* Gegegebenenfalls kannst du die vorher heruntergeladene `config.json` und `sensors.json` auch wieder hochladen um deine (Sensor)Einstellungen wiederherzustellen. Wie das geht steht [hier](https://github.com/Fabmobil/Pflanzensensor/wiki/Update#einstellungen-wiederherstellen)

:tada: Du hast die Software deines Pflanzensensors erfolgreich aktualisiert! :tada: