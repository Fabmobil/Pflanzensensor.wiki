# Logs

Unter `LOGS` erzählt dir dein Sensor, was er gerade macht. Ein Log ist so etwas wie ein Tagebuch: Jede Zeile ist ein Eintrag. Hier schaust du als Erstes nach, wenn etwas nicht klappt – der Sensor misst nicht, eine Mail kommt nicht an oder eine Seite lädt nicht.

<img alt="Logseite" src="bilder/logs.png" width="300" />

- Neue Zeilen kommen **von allein** dazu, du musst die Seite nicht neu laden. Oben links steht `verbunden`, solange das klappt.
- Vorne in jeder Zeile steht, wie lange der Sensor da schon lief, zum Beispiel `11s`. In eckigen Klammern steht, welcher Teil des Sensors schreibt, zum Beispiel `[Chronik]` oder `[Mail]`.
- **Automatisch scrollen** springt immer zur neuesten Zeile. Wenn du nach oben scrollst, um etwas nachzulesen, hört es von allein auf.
- **Ansicht leeren** macht die Liste leer. Im Sensor wird dabei nichts gelöscht.
- **Log-Datei** lädt die gespeicherten Einträge herunter. Das klappt nur, wenn das Datei-Log eingeschaltet ist (siehe unten).

## Wie gesprächig soll der Sensor sein?

Mit **Level** bestimmst du, wie viel der Sensor erzählt:

| Level | Was du siehst |
|---|---|
| **Debug** | wirklich alles – gut zum Fehlersuchen |
| **Info** | die wichtigen Ereignisse |
| **Warnung** | nur, wenn etwas komisch läuft |
| **Fehler** | nur echte Fehler |

Bei **Debug** kannst du darunter noch auswählen, welche Bereiche du sehen willst, zum Beispiel nur **Mail**, wenn eine Mail nicht ankommt. Ist kein Häkchen gesetzt, siehst du alle Bereiche.

> [!TIP]
> Stell das Level nach dem Fehlersuchen wieder auf **Warnung**. Dann bleibt die Liste übersichtlich.

## Logs aufheben

Die Liste auf der Seite zeigt nur die letzten 100 Zeilen. Willst du die Logs behalten oder jemandem schicken, schalte unter [[Geräteeinstellungen|Geräteeinstellungen#log-einstellungen]] das **Datei-Log** ein. Dann kannst du sie mit **Log-Datei** herunterladen.

> [!NOTE]
> Das Datei-Log braucht Platz, und der ist knapp: Die [[Chronik]] merkt sich dann etwas weniger. Schalte es am besten wieder aus, wenn du es nicht mehr brauchst.
