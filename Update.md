# Update

> [!tip]
> Es gibt zwei Wege die Firmware des Pflanzensensors zu aktualisieren: über den Webbrowser und WLAN und über USB Kabel und platform.io. Beide Wege sind hier beschrieben.

## Update über Webinterface

> [!important]
> Beim Überspielen des Dateisystems (`littlefs.bin`) werden alle deine Einstellungen überschrieben: Sensorname, WLAN Zugangsdaten, Einstellungen für Sensoren usw. 
> Lies dir diese Anleitung bis zum Ende durch damit du verstehst, wie du vermeiden kannst, alles neu einstellen zu müssen!

<img width="690" height="1117" alt="image" src="https://github.com/user-attachments/assets/8006b0c0-0007-441f-bc4f-93c9d7fd1c9d" />

* auf dieser Seite kannst du die Software deines Pflanzensensors upgraden
* da während des Updates alle Einstellungen überschrieben werden ist es sinnvoll, diese vorher zu sichern, damit du später nicht alles neu einstellen musst. Das kannst du tun, indem du erst auf den `Einstellungen herunterladen` und dann auf den `Sensordaten herunterladen` Button klickst. Dein Browser sollte dann zwei Dateien von deinem Sensor bekommen: `config.json` und `sensors.json`.

> [!important]
> Der Pflanzensensor wird nach dem Update kurz nicht mehr in deinem WLAN sein sondern ein eigenes WLAN mit dem Namen `Fabmobil Pflanzensensor` aufmachen. Zu dem musst du dich dann verbinden, um die Einstellungen wieder herzustellen. Du solltest den Download der Einstellungen also auf einem Gerät mit WLAN machen, sonst kannst du dich nach dem Update nicht mit deinem Pflanzensensor verbinden.

* neue Veröffentlichungen findest du hier auf github unter der [Releases](https://github.com/Fabmobil/Pflanzensensor/releases/latest) Seite
  * dort musst du dir die Pflanzensensor Firmware (`firmware.bin`) und Dateisystem (`littlefs.bin`) herunterladen: 
<img width="960" height="470" alt="image" src="https://github.com/user-attachments/assets/40287252-1b18-466d-aa63-a10fa24ba6a7" />
* Jetzt kannst du auf der Update Seite des Pflanzensensors auf den `Durchsuchen ...` Button klicken. Wähle dann `firmware.bin` aus. Das Update dauert etwa 1-2 Minuten.
* Wenn dein Pflanzensensor neu gestartet hat musst du noch einmal auf die Updateseite deines Pflanzensensors gehen. Klicke noch einmal auf `Durchsuchen ...` und wähle diesmal `littlefs.bin` aus. Auch hier dauert das Update etwa 1-2 Minuten
* Jetzt werden deine Einstellungen überschrieben und dein Pflanzensensor vergisst u.a. seine WLAN Einstellungen und seinen Namen. Er wird ein eigenes WLAN aufmachen mit dem Namen `Fabmobil Pflanzensensor`. Verbinde dich zu diesem. Falls du eine Warnung bekommst, dass das WLAN keine Verbindung zum Internet hast kannst du diese ignorieren.
* Gehe auf die [[Geräteeinstellungen]] Seite deines Pflanzensensors. Sie sollte unter [http://192.168.4.1/admin](http://192.168.4.1/admin) erreichbar sein. 
> [!tip]
> Falls du dein Adminpasswort geändert hattest, hat der Pflanzensensor das auch vergessen. Falls du nach einem Login gefragt wirst ist der Benutzername `admin` und das Passwort `Fabmobil`. 

* Auf der Geräteeinstellungsseite kannst du jetzt die heruntergeladenen Konfigurationsdateien `config.json` und `sensors.json` wieder hochladen und so deine Einstellungen wiederherstellen.
* Danach starte den Sensor neu und er sollte sich wieder unter altem Namen und mit alten Einstellungen mit deinem WLAN verbinden.
* :tada: Du hast die Software deines Pflanzensensors erfolgreich aktualisiert!