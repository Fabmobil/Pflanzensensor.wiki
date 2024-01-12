# Erklärungen

Der Quellcode ist der Übersichtlichkeit halber modularisiert. Wir haben versucht, alles gut zu kommentieren und hoffen, dass der Quellcode mehr oder minder selbsterklärend ist. Folgendes ist in den unterschiedlichen Dateien zu finden:

| Dateiname | Inhalt |
|-----------|--------|
| Pflanzensensor.ino | Hauptdatei. Diese muss in der Arduino IDE geöffnet werden und läd alle anderen Dateien nach. |
| [[Configuration.h]] | Konfigurationsdatei: hier werden alle Einstellungen zu den Modulen usw getätigt. |
| modul_bodenfeuchte.h | Code für das Bodenfeuchte-Modul. |
| modul_dht.h | Code für das Lufttemperatur und -feuchte-Modul. |
| modul_display.h | Code für das Display-Modul. |
| modul_display_bilder.h | Bilder, die auf dem Display angezeigt werden können. |
| modul_ifttt.h | ifttt.com Modul, mit dem zB Mails oder Telegramnachrichten verschickt werden können |
| modul_ledampel.h | Code für das LED-Ampel-Modul. |
| modul_lichtsensor.h | Code für das Lichtsensor-Modul. |
| modul_multiplexer.h | Code für den Analogmultiplexer (wird bei gleichzeitigem Verwenden von Lichtsensor-Modul und Bodenfeuchte-Modul benötigt). |
| modul_wifi.h | Code für das WiFi-Modul. |
| modul_wifi_bilder.h | Base64 codierte Bilder für die Webseite des Sensors. |
| modul_wifi_header.h | Der (immer gleiche) Anfang der HTML-Seiten des Sensors inklusive der CSS Formatierungsinformationen. |
| modul_wifi_footer.h | Das (immer gleiche) Ende der HTML-Seiten des Sensors. |