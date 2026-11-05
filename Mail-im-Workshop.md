# Mail im Workshop

Diese Seite richtet sich an **Workshopgebende**, die mehrere Sensoren für den Mailversand vorbereiten. Wie die Mailseite aus Sicht der Teilnehmenden funktioniert, steht unter [[E-Mail]] und [[Mailtexte]].

## Wie der Versand läuft

Der Sensor verschickt keine Mail selbst – dafür reicht sein Speicher nicht. Er verschlüsselt Empfänger, Betreff und Text (AES-256-GCM) und schickt das Paket an den **Fabmobil-Mailbot**, der die Mail dann verschickt.

```
Sensor  ──HTTP, verschlüsselt──▶  Mailbot  ──SMTP──▶  Postfach der Teilnehmenden
```

Daraus folgt das Wichtigste für dich: **jeder Sensor braucht seine eigenen Zugangsdaten vom Mailbot.** Die legst du vorher an.

| | Adresse |
|---|---|
| Adminpanel | <https://pflanzensensormailbot.fabmobil.org/admin/> |

## Für jeden Sensor ein Gerät anlegen

- Unter https://pflanzensensormailbot.fabmobil.org/admin/ anmelden (das Passwort steht im Wiki auf der Passwortseite).
- Im Adminpanel unter „Neues Gerät anlegen":

<img alt="Bildschirmfoto vom 2026-09-08 14-58-55" src="https://github.com/user-attachments/assets/3fb8d9e9-a328-4cd4-b384-f996deac63cd" />

- **Label**: nur für **dich** in der Geräteliste des Adminpanels – in der Mail taucht es nicht auf. Nimm etwas, mit dem du den Sensor in der Liste wiederfindest, „Tisch 3" oder „Sensor 07". Am besten denselben Namen, den du auch dem Sensor gibst, dann passen Liste und Postfach zusammen.
- **Tageslimit**: Vorgabe sind 20 Mails. Für einen Workshop, in dem viel ausprobiert wird, setz es lieber auf **50**. Im Panel lässt es sich nachträglich nicht ändern – dann bleibt nur, das Gerät neu anzulegen.

Nach dem Anlegen zeigt die Seite **Geräte-ID und Geheimschlüssel**. Die Geräte-ID steht danach weiter in der Liste, der **Geheimschlüssel wird nur dieses eine Mal angezeigt** – auch du kommst später nicht mehr an ihn heran. Schreib ihn gleich mit, zusammen mit der Nummer des Sensors.

> [!TIP]
> Leg dir eine Liste an: `Sensor 07 | a1b2c3d4e5f60718 | kJ8f…`. Bei zwanzig Geräten ist das Gold wert – und die Sensoren tragen ihre Zugangsdaten nirgends sichtbar.

## Einen Sensor einrichten

1. **Gerätename vergeben** unter [[Geräteeinstellungen]]. Der Name muss eindeutig sein: er landet im Netzwerk als `name.local`, und bei zwei „Pflanzensensor" im selben WLAN erwischt man den falschen. Er steht außerdem **im Betreff jeder Mail**, als `[Name] 🌱 ist wieder wach!` – im Postfach ist damit auf einen Blick klar, welcher Sensor sich meldet.
2. Auf der Seite [[E-Mail]]: `Mails verschicken` anhaken.
3. **Mailbot-Adresse** steht schon drin – so lassen.
4. **Geräte-ID** und **Geheimschlüssel** aus deiner Liste eintragen. Der Schlüssel wird nie wieder angezeigt; das Feld zeigt danach nur noch „(gespeichert - leer lassen = behalten)".
5. **Empfängeradresse**: im Zweifel erst mal deine eigene. Die Teilnehmenden tragen später ihre ein.
6. **Speichern und Testmail**.

Das Ergebnis erscheint unten auf der Seite, nach ein paar Sekunden. Der Sensor probiert es bis zu **zwei Minuten** lang, wenn gerade zu wenig Speicher frei ist – ein „Wird gleich noch einmal versucht" ist also kein Fehler.

## Was die Teilnehmenden selbst machen

Alles, was nicht mit Zugang zu tun hat, können sie ohne dich einstellen:

- **Empfängeradresse** – ihre eigene
- **Warnen ab 🟡 gelb / 🔴 rot** und der Mindestabstand zwischen Warnungen
- **Startmeldung** und **Lebenszeichen** an- und ausschalten
- Text, Emojis und Design der Mails unter [[Mailtexte]]

Für diesen Teil ist [[E-Mail]] die passende Seite zum Draufzeigen.

## Fallstricke

### Ein Token gehört zu genau einem Sensor

Beim ersten erfolgreichen Versand merkt sich der Mailbot die **MAC-Adresse** des Sensors. Ab dann wird jede Sendung mit derselben Geräte-ID von einem anderen Gerät abgewiesen (`403 mac_mismatch`).

Das ist Absicht: es fällt sofort auf, wenn dieselben Zugangsdaten versehentlich auf zwei Sensoren landen. Wenn du einen Sensor tauschst oder den ESP ersetzt, drück im Adminpanel bei diesem Gerät auf **MAC-Bindung zurücksetzen**. Die nächste Sendung bindet dann die neue MAC.

### Was die Zugangsdaten löscht

Updates lassen die Mailzugangsdaten in Ruhe – egal ob über die [[Update]]-Seite, den [[Webflasher]] oder `pio run -t upload`. Weg sind sie in diesen Fällen:

- **Werksreset** unter [[Geräteeinstellungen|Geräteeinstellungen#systemaktionen]],
- im [[Webflasher]] das Häkchen **Gerät löschen**,
- der erste Start nach einem Umstieg von **Firmware 2.x** auf 3.

Danach musst du Geräte-ID und Schlüssel neu eintragen, und ohne deine Liste kannst du das nicht.

> [!IMPORTANT]
> Die Datei `config.json` aus `Konfiguration herunterladen` enthält die Mailzugangsdaten **nicht**. Sie ist also kein Ersatz für deine Liste – aber immerhin kannst du sie bedenkenlos herumreichen.

### Das Tageslimit ist rollierend

Gezählt werden die letzten 24 Stunden, nicht der Kalendertag. Es füllt sich also stundenweise wieder auf, nicht um Mitternacht auf einen Schlag.

Was sich unbemerkt bedient:

- jeder Neustart, wenn die **Startmeldung** an ist – beim Ausprobieren startet ein Sensor schnell zehnmal neu
- das **Lebenszeichen**, in der Vorgabe einmal am Tag
- jede Testmail

Für Workshoptage: Startmeldung erst am Ende anschalten, oder das Limit gleich hochsetzen.

### Ohne Uhrzeit kein Versand

Jedes Paket trägt einen Zeitstempel. Weicht er mehr als **fünf Minuten** von der Serverzeit ab, lehnt der Mailbot ab (`stale_timestamp`) – so lassen sich mitgeschnittene Pakete nicht später noch einmal einspielen. Der Sensor holt sich die Zeit beim Start per NTP; klappt das nicht, meldet er `Keine gültige Uhrzeit` und versucht es gar nicht erst.

Merkst du das erst im Workshop: Sensor neu starten, sobald das WLAN steht.

### Die Mail darf nicht zu lang werden

Der Mailbot nimmt **120 Bytes Betreff** und **2000 Bytes Inhalt**; im Editor sind außerdem Text (1600 Bytes) und Design (1200 Bytes) einzeln begrenzt. Die mitgelieferten Vorlagen liegen bei rund 1200 Bytes. Eng wird es erst, wenn jemand viel Text schreibt **und** viele Sensoren angeschlossen sind – jede Zeile der Werttabelle kostet etwa 75 Bytes. Details und Auswege stehen unter [[Mailtexte]].

## Fehlermeldungen

Der Text steht auf der Mailseite des Sensors unter „Letzter Versand". Ausführlicher wird es, wenn du unter [[Logs]] das Level `Debug` wählst und nur das Häkchen `Mail` setzt.

| Meldung | Ursache | Was hilft |
|---|---|---|
| `Verbindungsaufbau zum Mailbot fehlgeschlagen` | Port 45480 gesperrt, kein Internet oder Adresse vertippt | Netzwerk prüfen: ausgehend TCP-Port 45480 muss offen sein |
| `Keine WLAN-Verbindung` | Sensor hängt im eigenen Access Point | WLAN-Zugang unter [[Geräteeinstellungen]] eintragen |
| `Keine gültige Uhrzeit` | Zeit nicht synchronisiert | UDP 123 freigeben, Sensor neu starten |
| `Mailbot-Zugang unvollständig (…)` | URL, Geräte-ID oder Schlüssel fehlt | Felder prüfen |
| `Empfängeradresse fehlt oder ist unbrauchbar` | Empfänger leer oder vertippt | Adresse prüfen |
| `Mailbot-URL ungültig (nur http://)` | URL verändert | Standard `http://pflanzensensormailbot.fabmobil.org:45480` eintragen |
| `Geräteschlüssel ungültig (nicht 32 Byte Base64)` | Schlüssel unvollständig kopiert | noch einmal aus der Liste einfügen, ohne Leerzeichen |
| `Mailbot lehnte ab (401): invalid_token` | Geräte-ID unbekannt oder Gerät widerrufen | ID prüfen, Adminpanel prüfen |
| `Mailbot lehnte ab (401): rejected_auth_tag` | Geheimschlüssel gehört nicht zur Geräte-ID | Schlüssel neu eintragen |
| `Mailbot lehnte ab (401): stale_timestamp` | Uhrzeit des Sensors falsch | siehe NTP oben |
| `Mailbot lehnte ab (403): mac_mismatch` | Zugangsdaten auf einem anderen Gerät gebunden | MAC-Bindung zurücksetzen, oder eigenes Gerät anlegen |
| `Mailbot lehnte ab (429): rate_limit_exceeded` | Tageslimit erreicht | warten, oder Gerät mit höherem Limit neu anlegen |
| `Mailtext zu lang: … von … Bytes` / `Betreff zu lang` | Vorlage zu lang | siehe [[Mailtexte]] |
| `Mailbot lehnte ab (400): payload_too_large` | Vorlage zu lang | siehe [[Mailtexte]] |
| `Wird gleich noch einmal versucht - …` | gerade zu wenig Speicher frei | kein Fehler, abwarten |
| `Mailbot lehnte ab (500)` | Fehler beim Verschicken auf dem Server | am Gerät nicht zu beheben, beim Fabmobil melden |

Im Adminpanel siehst du zu jedem Gerät außerdem, wann es zuletzt gesendet hat und wie viele Mails heute durchgingen – oft schneller als ein Blick ins Log am Sensor.
