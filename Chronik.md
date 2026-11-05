# Chronik

Dein Sensor merkt sich seine Messwerte. Unter `CHRONIK` siehst du sie als Diagramm. So erkennst du zum Beispiel, wie schnell die Erde nach dem Gießen wieder trocken wird oder wann die Sonne aufs Fensterbrett scheint.

<img alt="Chronik" src="bilder/chronik.png" width="300" />

## Was du machen kannst

- **1 h / 6 h / 24 h / Alles** – wähle, wie weit du zurückschauen willst: eine Stunde, sechs Stunden, einen Tag oder alles, was der Sensor gespeichert hat.
- **Wischen** (am Computer: ziehen) verschiebt das Diagramm. Mit **zwei Fingern** (am Computer: Mausrad) zoomst du hinein.
- **Antippen in der Legende** blendet eine Messreihe aus oder wieder ein. Hinter jedem Namen stehen drei Zahlen: der kleinste Wert, der Durchschnitt und der größte Wert in dem Stück, das du gerade siehst.
- **CSV** lädt alle Werte als Tabelle herunter. Die kannst du mit Excel, LibreOffice oder Google Tabellen öffnen und selbst weiterrechnen.

> [!TIP]
> Blende alles bis auf **eine** Messreihe aus. Dann zeigt das Diagramm zusätzlich die Grenzen: den grünen Bereich als Fläche, gelb und rot als Linien. So siehst du sofort, wann es deiner Pflanze nicht gut ging.

> [!NOTE]
> Durchgestrichen in der Legende stehen die **Rohwerte** der Lichtstärke und der Bodenfeuchte – also die Zahlen, die direkt aus dem Sensor kommen, bevor sie in Prozent umgerechnet werden. Die brauchst du nur zum [[Kalibrieren|Sensoreinstellungen#analogsensoren-lichtstärke-und-bodenfeuchte]]. Antippen blendet sie ein.

## Wie viel passt da rein?

Der Speicher deines Sensors ist winzig. Ist er voll, fliegen die ältesten Werte raus. Du siehst also immer die letzten Tage, aber nicht die letzten Monate. Lade die CSV-Datei herunter, wenn du Werte länger aufheben willst.

Im Kasten unter dem Diagramm steht, wie viel Speicher gerade belegt ist und ob der Sensor gerade aufzeichnet.

> [!NOTE]
> Die Chronik bleibt bei einem [[Update]] erhalten. Auch beim Zurücksetzen auf Werkseinstellungen geht sie nicht verloren.

> [!NOTE]
> Der Sensor schreibt nur Werte mit richtiger Uhrzeit in die Chronik. Die Uhrzeit holt er sich aus dem Internet. Hat er gerade kein Internet, entsteht eine Lücke.

> [!NOTE]
> Schaltest du unter [[Geräteeinstellungen|Geräteeinstellungen#log-einstellungen]] das **Datei-Log** ein, braucht das ein bisschen Platz. Die Chronik merkt sich dann etwas weniger.
>
> Steht im Kasten **„Aufzeichnung: aus (zu wenig Platz)“**, ist der Speicher wirklich voll. Schalte dann das Datei-Log aus.
