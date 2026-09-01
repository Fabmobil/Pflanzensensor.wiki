Dein Pflanzensensor bietet eine Webseite an mit deren Hilfe du:
- die Sensordaten abgelesen,
- den Verlauf der Messwerte als Diagramm ansehen,
- die Sensoren kalibrieren,
- verschiedene Einstellungen verändern,
- dir Mails schicken lassen, wenn es der Pflanze schlecht geht,
- das Gerät aktualisieren und
- dir die Logs des Sensors im Browser ansehen kannst.

Die Website wird in einem Browser auf einem Gerät im selben (W)LAN geöffnet. Dafür wird die IP des Pflanzensensors benötigt. Diese wird regelmäßig auf dem Display des Sensors angezeigt und sollte sich eigentlich nicht ändern so lange der Sensor im gleichen Netzwerk bleibt. 

> [!TIP]
> Der verwendete ESP8266 ist nicht sonderlich schnell und hat sehr wenig Speicher. Manchmal dauert das Laden der Seite etwas, ab und an kann es sogar abbrechen. In dem Fall lade die Seite einfach noch mal neu bzw. starte deinen Sensor neu:
![image](https://github.com/user-attachments/assets/91852705-50ad-43c6-b5e8-fe35560f903c)

# Startseite

Die Startseite deines Sensors erreichst du, in dem du die IP deines Sensors in deinem Browser eingibst: `http://IP-DEINES-SENSORS`

> [!TIP]
> Einfacher geht es über den Namen: dein Sensor meldet sich im Netzwerk als `http://GERÄTENAME.local`. Heißt er „Frameclaw PS", tippst du `http://frameclaw-ps.local` – Leerzeichen werden zu Bindestrichen, Großbuchstaben klein, Umlaute ausgeschrieben („Grüner Balkon" wird zu `gruener-balkon.local`). Die IP musst du dir dann nicht merken, und sie darf sich auch ändern.
>
> Das klappt unter Windows, macOS, Linux und iOS ohne Zusatzsoftware. Bei Android hängt es vom Gerät ab – dort nimmst du weiter die IP. Wenn du deinen Sensor umbenennst, ändert sich auch der Name im Netzwerk, sofort und ohne Neustart.

> [!IMPORTANT] 
> Der Pflanzensensor unterstützt kein SSL. Stelle sicher, dass du `http://IP-DEINES-SENSORS` und nicht `https://IP-DEINES-SENSORS` aufrufst

Die Startseite des Pflanzensensors sieht in etwa so aus:

<img alt="webinterface" src="https://github.com/user-attachments/assets/71321c6b-6bd0-4829-a01f-30e55173c688" />

Folgende Dinge sind zu erkennen:
- Ganz oben ist die Wolke mit dem Namen deines Sensors
- Die Blüte der Blume hat ein Gesicht und ist fröhlich bis traurig, je nachdem in welchem Bereich sich der Sensor befindet, [der für das Gesicht ausgewertet wird](https://github.com/Fabmobil/Pflanzensensor/wiki/Sensoreinstellungen#gesicht-der-blume)
- Alle aktivierten Sensoren werden als Blatt der Blume angezeigt. 
  - Je nachdem wie der Status des Sensors ist (grün, gelb, rot) sieht das Blatt entsprechend aus: <img alt="Sensor grün" src="https://github.com/user-attachments/assets/af47e10e-bf88-4ff1-bdae-7c4c109c8646" /><img alt="Sensor gelb" src="https://github.com/user-attachments/assets/7d81ac55-7444-4b13-bc03-499218b9a869" /><img alt="Sensor rot" src="https://github.com/user-attachments/assets/eb26e1a7-646d-47e2-baef-8b9357479ff9" />

- jeder Sensor zeigt folgende Werte an:
  - seinen Namen
  - den letzten Messwert
  - die vergangene Zeit seit der letzten Messung und das Messintervall

> [!TIP]
> Tipp auf ein Blatt, dann misst dieser Sensor sofort neu – du musst nicht auf das nächste Messintervall warten. Kommt ein neuer Wert an, wackelt das Blatt kurz. So siehst du auch aus dem Augenwinkel, dass sich etwas getan hat.

> [!TIP]
> Die Messwerte deiner Sensoren aktualisieren sich automatisch nach einer neuen Messung. Du musst die Seite nicht manuell neu laden!

- Unten im "Erdhaufen" befindet sich links das Navigationsmenü.
  - Du befindest dich momentan  auf der Startseite. 
  - über `CHRONIK` siehst du den [[Verlauf deiner Messwerte als Diagramm|Chronik]]
  - über `LOGS` kommst du zur [[Anzeige der Logs deines Sensors|Logs]]
  - ein Klick auf `ADMIN` öffnet rechts im Erdhaufen das Administrationsmenü mit Links zu folgenden Bereichen, welche in eigenen Wikiseiten erklärt sind:
    - [[Geräteeinstellungen]]
    - [[Sensoreinstellungen]]
    - [[Displayeinstellungen]]
    - [[E-Mail]]
    - [[Update]]
<img alt="Administrationsmenü" src="https://github.com/user-attachments/assets/fb101dc1-bd0b-4cd7-b6dd-55d9f66fada3" />

- Wenn das Administrationsmenü nicht aktiv ist siehst du unten rechts im Erdhaufen einige Informationen zu deinem Pflanzensensor: 
<img alt="Pflanzensensor Systeminformationen" src="https://github.com/user-attachments/assets/a0c4a589-fe82-40a6-835b-df73ad9d8fce" />