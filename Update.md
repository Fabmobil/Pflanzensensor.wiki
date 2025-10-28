# Update

> [!tip]
> Es gibt zwei Wege die Firmware des Pflanzensensors zu aktualisieren: über den Webbrowser und WLAN und über USB Kabel und platform.io. Beide Wege sind hier beschrieben.

## Update über Webinterface

> [!important]
> Beim Überspielen des Dateisystems (`littlefs.bin`) werden alle deine Einstellungen überschrieben: Sensorname, WLAN Zugangsdaten, Einstellungen für Sensoren usw. 
> Lies dir diese Anleitung bis zum Ende durch damit du verstehst, wie du das vermeiden kannst!

<img width="690" height="1117" alt="image" src="https://github.com/user-attachments/assets/8006b0c0-0007-441f-bc4f-93c9d7fd1c9d" />

* auf dieser Seite kannst du die Software deines Pflanzensensors upgraden
* da während des Updates alle Einstellungen überschrieben werden ist es sinnvoll, diese vorher zu sichern, damit du später nicht alles neu einstellen musst. Das kannst du tun, indem du erst auf den `Einstellungen herunterladen` und dann auf den `Sensordaten herunterladen` Button klickst. Dein Browser sollte dann zwei Dateien von deinem Sensor bekommen: `config.json` und `sensors.json`.

> [!important]
> Der Pflanzensensor wird nach dem Update kurz nicht mehr in deinem WLAN sein sondern ein eigenes WLAN mit dem Namen `Fabmobil Pflanzensensor` aufmachen. Zu dem musst du dich dann verbinden, um die Einstellungen wieder herzustellen. Du solltest den Download der Einstellungen also auf einem Gerät mit WLAN machen, sonst kannst du dich später nicht mit deinem Pflanzensensor verbinden um die Daten wiederherzustellen.

* neue Veröffentlichungen findest du hier auf github unter der [Releases](https://github.com/Fabmobil/Pflanzensensor/releases) Seite
  * dort musst du dir die Pflanzensensor Firmware (`firmware.bin`) und Dateisystem (`littlefs.bin`) herunterladen
* Wenn du auf den `Durchsuchen ...` Button klickst kannst du diese Dateien auswählen und auf den Pflanzensensor überspielen
  * Das geht nur mit einer Datei gleichzeitig und dauert etwa 1min. Du musst also beide Dateien hintereinander überspielen. Die Reihenfolge spielt keine Rolle.
> * wenn du nicht alles neu einstellen möchtest kannst du vor dem Upgrade des Filessystems deine Einstellungen speichern indem du auf `Einstellungen herunterladen` und `Sensordaten herunterladen` klickst.
> * Nach dem Update kannst du auf der [[Geräteeinstellungen]]-Seite deine heruntergeladenen Konfigurationsdateien wieder hochladen und deine Einstellungen so wiederherstellen
> * Allerdings hat der Sensor nach dem Update keine WLAN Informationen mehr und wird deshalb sein eigenes, offenes WLAN aufmachen. Es heißt "Fabmobil Pflanzensensor". Du musst dich zu ihm verbinden um dann die Einstellungsseite öffnen zu können. Ihre URL ist immer [http://192.168.4.1/admin](http://192.168.4.1/admin). Falls du das Adminpasswort geändert hast wurde das auch zurück gesetzt. Es lautet jetzt `Fabmobil`.