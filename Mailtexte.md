# Mailtexte

Die Mails deines Sensors gehören dir – Text, Emojis und Farben kannst du komplett umbauen. Du findest die Seite unter [[E-Mail]] beim Knopf **✏️ Mailtexte bearbeiten**.

<img alt="Mailtexte bearbeiten" src="bilder/mailtexte.png" width="700" />

Oben wählst du, welche Mail du bearbeitest: 🌱 **Startmeldung**, 🚨 **Warnung**, 🪴 **Lebenszeichen**. Der vierte Reiter 🎨 **Design** ist für das Aussehen aller drei.

## Betreff

Der **Name deines Sensors steht automatisch vorn**, in eckigen Klammern. Schreibst du als Betreff `🌱 ist wieder wach!`, kommt im Postfach an:

> **[Grüner Balkon]** 🌱 ist wieder wach!

Du musst den Namen also **nicht** selbst eintragen – ein `{geraet}` im Betreff stünde doppelt da.

## Text schreiben

Im großen Feld steht einfach Text – kein HTML, keine spitzen Klammern. Drei Sachen kannst du zum Gestalten benutzen:

| Du schreibst | Kommt raus |
|---|---|
| `# Deine Pflanze meldet sich` | eine große Überschrift |
| `**wichtig**` | **wichtig** in fett |
| `[Jetzt nachschauen](http://{ip})` | ein anklickbarer Link |

Alles andere ist ganz normaler Text. Jede Zeile wird ein Absatz, Leerzeilen sind nur für dich zum Überblick.

## Platzhalter

Platzhalter sind Lücken, die dein Sensor beim Verschicken ausfüllt. Tipp einfach auf einen Knopf, dann landet er im Text.

- `{geraet}` Name deines Sensors · `{ip}` seine Adresse · `{ssid}` das WLAN
- `{neustarts}` wie oft er neu gestartet ist · `{laufzeit}` wie lange er schon läuft
- `{datum}` und `{uhrzeit}`

Die zwei bunten Knöpfe setzen eine **ganze Tabelle** ein:

- `{messwerte}` – alle deine Messwerte mit 🟢🟡🔴
- `{auffaellige}` – nur die, die gerade nicht in Ordnung sind

> [!IMPORTANT]
> Diese beiden müssen **allein in einer Zeile** stehen. Schreibst du Text daneben, bleiben sie einfach als `{messwerte}` in der Mail stehen.

## Emojis

Die Emoji-Knöpfe fügen das Zeichen genau dort ein, wo dein Cursor gerade steht – im Text wie im Betreff. 🌻

## Vorschau

Ganz unten siehst du sofort, wie deine Mail aussehen wird. Sie benutzt Beispielwerte; in echt stehen dort natürlich die Werte deiner Pflanze.

## Design

<img alt="Design der Mails" src="bilder/mailtexte-design.png" width="700" />

Unter 🎨 **Design** stellst du Farben, Schrift und Abstände für **alle drei Mails** ein. Das ist CSS – wenn du das schon mal gemacht hast, fühlst du dich zuhause, sonst probier einfach die Farben aus und schau in der Vorschau, was passiert.

Ansprechen kannst du:

- `body` die ganze Mail · `h1` die Überschrift · `p` ein Absatz · `a` ein Link
- `table.werte` die Werttabelle · `td.name` die Bezeichnung · `td.wert` die Zahl

> [!TIP]
> Verbaut? **Auf Standard zurücksetzen** holt den Originaltext bzw. das Originaldesign zurück. Du kannst also nichts kaputt machen.

## Wie lang darf's sein?

Über dem Textfeld zählt der Sensor mit, wie viele Bytes deine Vorlage hat. Entscheidend ist aber die **fertige Mail**: Text, Design und Werttabelle zusammen dürfen **2000 Bytes** nicht überschreiten – so viel nimmt der Mailbot an.

Mit den mitgelieferten Vorlagen bist du bei rund 1200 Bytes, da ist reichlich Luft. Eng wird es nur, wenn du viele Sensoren angeschlossen hast (jede Zeile in der Tabelle kostet etwa 75 Bytes) und dazu noch viel Text schreibst.

Passt es nicht mehr, meldet der Sensor beim Versand `Mailtext zu lang` und nennt die tatsächliche Länge. Dann kürzt du den Text, machst das Design schlanker – oder nimmst `{auffaellige}` statt `{messwerte}`, das zeigt nur die Werte, die gerade nicht in Ordnung sind.
