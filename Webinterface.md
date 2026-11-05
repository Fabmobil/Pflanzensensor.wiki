# Webinterface

Dein Pflanzensensor hat eine eigene Webseite. Darauf kannst du:

- die Messwerte ablesen,
- in der [[Chronik]] sehen, wie sich die Werte über die Zeit verändert haben,
- die Sensoren einstellen,
- dir Mails schicken lassen, wenn es deiner Pflanze schlecht geht,
- eine neue Software aufspielen und
- in den [[Logs]] nachlesen, was der Sensor gerade macht.

Die Webseite ist für das **Handy** gemacht. Am Computer funktioniert sie aber genauso.

## So kommst du zur Webseite

Dein Handy muss im **selben WLAN** sein wie der Sensor. Dann tippst du in den Browser:

- den **Namen** deines Sensors mit `.local` dahinter, zum Beispiel `http://fabmobil-pflanzensensor.local`, oder
- seine **Adresse**, zum Beispiel `http://192.168.178.42`.

Beides zeigt dir der Sensor auf seinem Display. Noch einfacher: Scanne den QR-Code auf dem Display mit deiner Handykamera.

> [!TIP]
> Der Name im Netzwerk wird aus dem Gerätenamen gebaut: Leerzeichen werden zu Bindestrichen, große Buchstaben zu kleinen, und aus ä, ö, ü, ß wird ae, oe, ue, ss. Aus „Grüner Balkon“ wird also `gruener-balkon.local`.
>
> Das klappt auf iPhones, Windows, Mac und Linux. Auf manchen Android-Handys geht es nicht – nimm dort die Adresse mit den Zahlen.

> [!IMPORTANT]
> Schreib `http://` und **nicht** `https://`. Der Sensor ist zu klein für verschlüsselte Webseiten.

> [!TIP]
> Der Sensor ist ein sehr kleiner Computer. Wenn eine Seite mal nicht lädt, warte kurz und lade sie neu.

## Die Startseite

<img alt="Startseite" src="bilder/startseite.png" width="300" />

Das siehst du auf der Startseite:

- **Oben die Wolke** mit dem Namen deines Sensors.
- **Die Blume** hat ein Gesicht. Es lacht, wenn alles gut ist, und wird traurig, wenn es der Pflanze schlecht geht. Welcher Messwert das Gesicht steuert, stellst du unter [[Sensoreinstellungen|Sensoreinstellungen#gesicht-der-blume]] ein.
- **Jedes Blatt** ist ein Messwert. Auf dem Blatt stehen:
  - der Name, zum Beispiel `BODENFEUCHTE`,
  - der letzte Messwert,
  - der Status: **OK** (grün), **Warnung** (gelb) oder **Kritisch** (rot),
  - in Klammern, wie lange die letzte Messung her ist und wie oft gemessen wird. `(18s/60s)` heißt: vor 18 Sekunden gemessen, gemessen wird alle 60 Sekunden.

Das Blatt hat dieselbe Farbe wie sein Status. So siehst du schnell, wo es klemmt.

> [!TIP]
> **Tipp auf ein Blatt**, dann misst der Sensor sofort neu. Kommt der neue Wert an, wackelt das Blatt kurz.

> [!TIP]
> Die Werte erneuern sich von allein. Du musst die Seite nicht neu laden.

## Der Erdhaufen unten

<img alt="Erdhaufen mit Menü und Infos" src="bilder/startseite-erdhaufen.png" width="300" />

Ganz unten ist der Erdhaufen. Links ist das **Menü**:

- `START` – die Startseite
- `CHRONIK` – deine Messwerte als Diagramm, siehe [[Chronik]]
- `LOGS` – was der Sensor gerade macht, siehe [[Logs]]
- `ADMIN` – die Einstellungen

Rechts stehen ein paar Infos über deinen Sensor: Uhrzeit, WLAN, Name, Adresse, wie gut das WLAN ist (`WIFI`, je näher an 0, desto besser), wie lange er schon läuft (`UPTIME`) und wie oft er schon neu gestartet ist (`RESTARTS`). Unten rechts steht die Version der Software.

## Der Admin-Bereich

<img alt="Admin-Menü" src="bilder/startseite-adminmenue.png" width="300" />

Tippst du auf `ADMIN`, erscheinen rechts die Einstellungsseiten. Jede hat eine eigene Wiki-Seite:

- **Einstellungen** – Name, Passwort, WLAN, Neustart: [[Geräteeinstellungen]]
- **Sensoren** – Grenzwerte, Kalibrieren, LED-Ampel: [[Sensoreinstellungen]]
- **Display** – was der kleine Bildschirm zeigt: [[Displayeinstellungen]]
- **E-Mail** – Mails, wenn die Pflanze Hilfe braucht: [[E-Mail]]
- **Update** – neue Software aufspielen: [[Update]]
- **Abmelden** – meldet dich wieder ab

### Anmelden

<img alt="Anmelden" src="bilder/anmelden.png" width="300" />

Die Einstellungen sind mit einem **Adminpasswort** geschützt, damit nicht jede Person im WLAN deinen Sensor verstellen kann. Ab Werk ist das Passwort `Fabmobil` (mit großem F). Ändern kannst du es unter [[Geräteeinstellungen]].

Du bleibst angemeldet, bis du auf **Abmelden** tippst oder der Sensor neu startet.

> [!TIP]
> Fünfmal falsch eingetippt? Dann musst du 30 Sekunden warten, bevor du es noch mal versuchen kannst.

> [!NOTE]
> Startseite, Chronik und Logs kann jede Person im WLAN ohne Passwort ansehen.
