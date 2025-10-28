Dein Pflanzensensor bietet eine Webseite an mit deren Hilfe du:
- die Sensordaten abgelesen,
- die Sensoren kalibrieren,
- verschiedene Einstellungen verändern,
- das Gerät aktualisieren und
- dir die Logs des Sensors im Browser ansehen kannst.

Die Website wird in einem Browser auf einem Gerät im selben (W)LAN geöffnet. Dafür wird die IP des Pflanzensensors benötigt. Diese wird regelmäßig auf dem Display des Sensors angezeigt und sollte sich eigentlich nicht ändern so lange der Sensor im gleichen Netzwerk bleibt. 

> [!TIP]
> Der verwendete ESP8266 ist nicht sonderlich schnell und hat sehr wenig Speicher. Manchmal dauert das Laden der Seite etwas, ab und an kann es sogar abbrechen. In dem Fall lade die Seite einfach noch mal neu bzw. starte deinen Sensor neu:
![image](https://github.com/user-attachments/assets/91852705-50ad-43c6-b5e8-fe35560f903c)

# Startseite

Die Startseite deines Sensors erreichst du, in dem du die IP deines Sensors in deinem Browser eingibst: `http://IP-DEINES-SENSORS`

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
- Unten im "Erdhaufen" befindet sich links das Navigationsmenü. 
  - Du befindest dich momentan  auf der Startseite. 
  - über `LOGS` kommst du zur Anzeige der Logdateien deines Sensors
  - ein Klick auf `ADMIN` öffnet rechts im Erdhaufen das Administrationsmenü mit Links zu folgenden Bereichen:
    - [[Geräteeinstellungen]]
    - [[Sensoreinstellungen]]
    - [[Displayeinstellungen]]
    - [[Update]]seite



- Ist ein Alarm für einen Sensor aktiviert, wird hinter dem Sensornamen ein Alarmsymbol (
![image](https://github.com/user-attachments/assets/feb2434c-8719-408f-8552-33b643192f32)) angezeigt
- ganz unten befinden sich Links zur Adminseite, diesem Github repository hier und der Fabmobil Homepage.

> [!TIP]
> Die Seite läd jede Minute neu, so dass du immer aktuelle Sensorwerte angezeigt bekommmst.

# Administrationsseite

Die Administratrionsseite deines Sensors erreichst du in dem
- du den Link unten auf der Startseite anklickst oder
- `http://IP-DEINES-SENSORS/admin.html` manuell aufrufst

Die Administrationsseite sieht ungefähr so aus:

![image](https://github.com/user-attachments/assets/b47d533e-52b7-40f8-bb34-3d65b4906200)

Grundsätzlich ist es so, dass in den Eingabefeldern dieser Seite die momentan gesetzen Werte voreingetragen sind. Wenn du sie nicht änderst, bleiben sie so. Wenn du sie änderst, werden nach dem Speichern die Änderungen übernommen.

Hier die Erklärung zu den unterschiedlichen Einstellungen:
- **Webhook Modul**
  - Das Häkchen hinter `Webhook aktiv?` schaltet Benachrichtigungen über Telegram oder Mail global an und aus. Wenn der Haken hier fehlt wird sich der Sensor nicht bei dir melden, auch wenn du bei den einzelnen Sensoren Alarme angeschalten hast
  - `Alarm-Benachrichtigungsfrequenz in Stunden` gibt an, aller wie vieler Stunden dich der Sensor benachrichtigen soll, wenn ein Sensor mit gesetzem Alarm im roten Bereich ist. So lange mindestens ein Sensor im roten Bereich ist wird dich der Sensor mit einer Frequenz in Stunden die du hier setzt immer wieder bei dir melden. Wenn kein Alarm mehr aktiv ist wird dir das nur ein mal gemeldet und dann nicht wieder (bis wieder ein Alarm ausgelöst wird): 
  - `Ping-Benachrichtigungsfrequenz in Stunden` gibt die Frequenz in Stunden an, mit der der Pflanzensensor sich bei dir meldet, auch wenn kein Alarm ausgelöst wurde. Setze hier ruhig einen hohen Wert. Diese Benachrichtigung ist dafür da das du dir sicher sein kannst, dass der Pflanzensensor noch online ist und ihn niemand vom Strom genommen hat oder ähnliches.
  - `Domain des Webhooks` ist der vordere Teil der URL des Webhooks, zu der der Pflanzensensor seine Daten schickt damit du benachrichtigt werden kannst. Wenn du der Anleitung hier folgst, sollte es immer `hook.eu2.make.com` sein
  - `Schlüssel/Pfad des Webhooks` ist der hintere Teil der URL. Er beginnt immer mit `/`, gefolgt von einer längeren Folge aus Buchstaben und Zahlen
- **LED Ampel**
  - Das Häkchen hinter `LED Ampel angeschalten?` stellt ein, ob deine LED Ampel an- oder ausgeschalten ist
  - `Modus` darf entweder `0` oder `1` sein:
    - `0` bedeutet, dass die LED Ampel immer die Bodenfeuchte des ersten Bodenfeuchtesensors an `X6` anzeigt
    - `1` bedeutet, dass die LED Ampel hintereinander den Bereich aller Sensoren anzeigt und zwar parallel zur Anzeige auf dem Display. Wenn also zum Beispiel auf dem Display die Luftfeuchte angezeigt wird, zeigt die Ampel auch den Bereich für die Luftfeuchte usw.
- **Display**
  - Das Häkchen hinter `Display angeschalten` stellt ein, ob dein Display aktiviert ist oder nicht
- **Bodenfeuchte / Helligkeitssensor / zusätzliche Analogsensoren / Lufttemperatur / Luftfeuchte**
  - Das Häkchen hinter `Alarm aktiv?` stellt ein, ob der entsprechende Sensor für Alarmbenachrichtigungen aktiviert wird oder nicht. Achtung: wenn `Webhook aktiv?` weiter oben deaktiviert ist, bekommst du keine Benachrichtungen auch wenn hier der Alarm aktiv ist!
  - `Sensorname` ist der Name deines Sensors. Du kannst ihn frei wählen und der Sensor wird unter diesem Namen auf der Startseite und in den Benachrichtigungen auftauchen
  - `aktueller Messwert` ist der zu letzt gemessene Absolutmesswert dieses Analogsensors. Dies dient nur deiner Information und soll dir beim Kalibrieren helfen. Du kannst ihn nicht verändern.
  - der Absolutmesswert der Analogsensoren wird in einen Prozentwert umgerechnet. Dieser Prozentwert wird dann ausgewertet und angezeigt. `Minimum` und `Maximum` sind die Minimal- und Maximalwerte für diese Umrechnung. Du musst sie kalibrieren, damit der Sensor ordentlich funktioniert (z.B.: absolute Dunkelheit und grelles Sonnenlicht als Minimum und Maximum für den Helligkeitssensor oder sehr trockene  und total feuchte Erde als Minimum und Maximum für den Bodenfeuchtesensor)
  - `unterer gelber Schwellwert`, `unterer grüner Schwellwert`, `oberer grüner Schwellwert` und `oberer gelber Schwellwert` gibt die Schwellwerte für die LED Ampel und die Benachrichtigungen (falls der Alarm aktiviert ist) für diesen Sensor an. Ein Alarm per Benachrichtigung wird erst ausgelöst, wenn der Sensor im roten Bereich ist.
![image](https://github.com/user-attachments/assets/b8388e00-bf9f-40ee-8a5e-05081e141ab3)
- **Einstellungen löschen**
  - wenn du in das Eingabgefeld dort `JA!` eingibst und auf `Absenden` klickst, werden alle Einstellungen, die du gemacht hast, zurückgesetzt. Dein Pflanzensensor wird dann wieder auf die Einstellungen zurückgesetzt, die du beim Flashen gesetzt hast
- **Passwort**
  - in das `Passwort` Eingabefeld gibst du das Passwort ein, welches du in der [Configuration.h-Datei](https://github.com/Fabmobil/Pflanzensensor/blob/c00b721a5abe333f02ff9c1043dade9422e3dc47/Pflanzensensor/Configuration.h#L104) als `wifiAdminPasswort` gesetzt hast. Nur wenn das Passwort übereinstimmt, werden deine Änderungen übernommen sobald du auf `Absenden` klickst:
    - wenn das Passwort richtig war wirst du auf diese Seite weitergeleitet: 
![image](https://github.com/user-attachments/assets/e01d3a28-eeb0-4eb7-86cc-720473ef9dc5)
    - wenn das Passwort falsch war wirst du auf diese Seite weitergeleitet:
![image](https://github.com/user-attachments/assets/0e17aae7-f755-49ea-a005-c4f7600ccdcf)
    - in beiden Fällen hast du unten Links zur Startseite und zur Adminseite.

