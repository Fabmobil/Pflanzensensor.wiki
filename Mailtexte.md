# Mailtexte

Die Mails deines Sensors kannst du komplett selbst gestalten: Text, Emojis und Farben. Du findest die Seite unter [[E-Mail]] beim Knopf **Mailtexte bearbeiten**.

<img alt="Mailtexte bearbeiten" src="bilder/mailtexte.png" width="300" />

Oben wählst du aus, welche Mail du bearbeitest:

- **Startmeldung** – kommt nach einem Neustart
- **Warnung** – kommt, wenn ein Wert gelb oder rot wird
- **Lebenszeichen** – kommt regelmäßig, auch wenn alles gut ist
- **Design** – Farben und Schrift für alle drei Mails

Neben der Überschrift steht, ob du gerade die **Standardvorlage** siehst oder schon etwas geändert hast.

## Betreff

Der Betreff ist die Zeile, die du in deinem Postfach zuerst siehst. Der **Name deines Sensors kommt automatisch nach vorn**, in eckigen Klammern. Schreibst du als Betreff `🌱 ist wieder wach!`, kommt bei dir an:

> **[Grüner Balkon]** 🌱 ist wieder wach!

Den Namen musst du also **nicht** selbst in den Betreff schreiben. Unter dem Feld siehst du gleich, wie der Betreff am Ende aussieht.

## Text schreiben

Ins große Feld schreibst du einfach Text. Drei Sachen kannst du zum Gestalten benutzen:

| Du schreibst | Das kommt raus |
|---|---|
| `# Deine Pflanze meldet sich` | eine große Überschrift |
| `**wichtig**` | **wichtig** in fett |
| `[Jetzt nachschauen](http://{name})` | ein Link, den man antippen kann |

Alles andere ist ganz normaler Text. Jede Zeile wird ein eigener Absatz. Leere Zeilen sind nur für dich, damit es übersichtlich bleibt.

## Emojis

Tippe auf ein Emoji, dann landet es genau da, wo dein Cursor gerade steht – im Text oder im Betreff. 🌻

## Platzhalter

Platzhalter sind Lücken in geschweiften Klammern. Dein Sensor füllt sie beim Verschicken aus. Tippe auf einen Platzhalter-Knopf, dann landet er im Text.

| Platzhalter | Wird ersetzt durch |
|---|---|
| `{geraet}` | den Namen deines Sensors |
| `{name}` | seinen Namen im Netzwerk, zum Beispiel `gruener-balkon.local` |
| `{ip}` | seine Adresse, zum Beispiel `192.168.178.42` |
| `{ssid}` | den Namen des WLANs |
| `{neustarts}` | wie oft er schon neu gestartet ist |
| `{laufzeit}` | wie lange er schon läuft |
| `{datum}` und `{uhrzeit}` | Datum und Uhrzeit |

Zwei Platzhalter setzen eine **ganze Tabelle** ein:

- `{messwerte}` – alle deine Messwerte mit 🟢🟡🔴
- `{auffaellige}` – nur die Messwerte, die gerade gelb oder rot sind

> [!IMPORTANT]
> Diese beiden müssen **allein in einer Zeile** stehen. Schreibst du noch Text dazu, bleibt in der Mail einfach `{messwerte}` stehen.

## Prüfung

Unter den Knöpfen prüft die Seite deinen Text. Hast du dich zum Beispiel bei einem Platzhalter vertippt oder `{messwerte}` nicht allein in eine Zeile geschrieben, steht das hier. Ist alles gut, steht dort **Keine Auffälligkeiten**.

Bist du fertig, tippe auf **Speichern**.

## Vorschau

<img alt="Vorschau der Mail" src="bilder/mailtexte-vorschau.png" width="300" />

Ganz unten siehst du sofort, wie deine Mail aussehen wird. Die Vorschau benutzt Beispielwerte. In der echten Mail stehen natürlich die Werte von deiner Pflanze.

## Design

<img alt="Design der Mails" src="bilder/mailtexte-design.png" width="300" />

Unter **Design** stellst du Farben, Schrift und Abstände für **alle drei Mails** ein. Das ist **CSS**, die Sprache, mit der man das Aussehen von Webseiten beschreibt. Kennst du CSS noch nicht? Kein Problem: Ändere einfach mal eine Farbe und schau in der Vorschau, was passiert.

Diese Teile der Mail kannst du gestalten:

| Name | Teil der Mail |
|---|---|
| `body` | die ganze Mail |
| `h1` | die Überschrift |
| `p` | ein Absatz |
| `a` | ein Link |
| `table.werte` | die Tabelle mit den Messwerten |
| `td.name` | der Name in der Tabelle |
| `td.wert` | die Zahl in der Tabelle |

Ein Beispiel: `h1 { color: green; }` macht die Überschrift grün.

> [!TIP]
> Verbaut? **Auf Standard zurücksetzen** holt den Originaltext oder das Originaldesign zurück. Du kannst also nichts kaputt machen.

## Wie lang darf's sein?

Unter jedem Feld zählt die Seite mit, wie viele **Bytes** du schon benutzt hast. Ein Byte ist ungefähr ein Buchstabe. Umlaute brauchen zwei Bytes und Emojis vier.

| Feld | Höchstens |
|---|---|
| Betreff | 120 Bytes |
| Text | 1600 Bytes |
| Design | 1200 Bytes |

Außerdem darf die **fertige Mail** – Text, Design und Messwert-Tabelle zusammen – nicht länger als **2000 Bytes** sein. Mehr nimmt der Mailbot nicht an.

Mit den mitgelieferten Vorlagen ist noch viel Platz. Eng wird es nur, wenn du viele Sensoren angeschlossen hast (jede Zeile in der Tabelle braucht etwa 75 Bytes) und dazu sehr viel Text schreibst.

Passt es nicht mehr, meldet der Sensor beim Versand `Mailtext zu lang`. Dann kannst du:

- den Text kürzen,
- das Design kürzen oder
- `{auffaellige}` statt `{messwerte}` nehmen – dann stehen nur die Werte in der Tabelle, die gerade nicht in Ordnung sind.
