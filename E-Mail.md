# E-Mail

Dein Sensor kann dir eine Mail schreiben, wenn es deiner Pflanze schlecht geht. Ein eigenes Mailpostfach braucht er dafür nicht: Er schickt die Nachricht an den **Fabmobil-Mailbot**, und der verschickt sie an dich.

<img alt="E-Mail-Einstellungen" src="bilder/mail-einstellungen.png" width="300" />

Du findest die Seite unter `ADMIN` → **E-Mail**. Setz zuerst ganz oben das Häkchen bei **Mails verschicken**. Erst dann erscheinen die Felder darunter.

> [!IMPORTANT]
> Anders als die anderen Seiten speichert diese Seite **nicht** von allein. Tippe am Ende auf **Speichern**.

## Zugang zum Mailbot

- **Mailbot-URL**: steht schon drin. Lass sie, wie sie ist.
- **Geräte-ID** und **Schlüssel**: Die bekommst du vom Fabmobil. Damit weiß der Mailbot, dass die Mail wirklich von deinem Sensor kommt.
- **Empfänger**: Deine Mailadresse. Dahin schickt der Sensor die Mails.

> [!IMPORTANT]
> Behandle den Schlüssel wie ein Passwort und zeig ihn niemandem. Nach dem Speichern zeigt das Feld nur noch „gespeichert“. Lässt du es später leer, bleibt der gespeicherte Schlüssel, wie er ist.

<img alt="Wie das funktioniert" src="bilder/mail-hinweis.png" width="300" />

> [!NOTE]
> Was in der Mail steht, ist unterwegs **verschlüsselt**. Das heißt: Es ist so verschlüsselt, dass niemand mitlesen kann – erst der Mailbot packt es wieder aus.

## Warnungen

- **Warnen ab**:
  - **Gelb** – du erfährst früh, wenn ein Wert aus dem grünen Bereich rutscht.
  - **Rot** – du bekommst nur eine Mail, wenn es der Pflanze wirklich schlecht geht.
- **Höchstens eine Warnung alle … Stunden**: Damit dir der Sensor nicht ständig schreibt. 4 Stunden sind ein guter Anfang.
- **Überwachte Messwerte**: Setz Häkchen bei allem, wofür du Warnungen haben willst. Ist kein Häkchen gesetzt, werden alle überwacht.

Wann ein Wert gelb oder rot ist, stellst du bei den Schwellen unter [[Sensoreinstellungen|Sensoreinstellungen#schwellen-wann-ist-es-grün-gelb-oder-rot]] ein.

## Weitere Mails

- **Startmeldung nach jedem Neustart**: Du bekommst eine Mail, wenn dein Sensor neu gestartet ist. Sie kommt erst, wenn alle Sensoren einmal gemessen haben. So stehen gleich echte Werte drin.
- **Lebenszeichen**: Der Sensor meldet sich regelmäßig mit den aktuellen Werten, auch wenn alles in Ordnung ist. Wie oft, stellst du darunter ein – zum Beispiel alle 24 Stunden, also einmal am Tag.

## Ausprobieren

- **Speichern und Testmail** speichert und schickt dir sofort eine Mail.
- **Nur Testmail** schickt eine Mail, ohne vorher zu speichern.

Ein paar Sekunden später steht unten bei **Letzter Versand**, ob es geklappt hat: `Versand erfolgreich` oder eine Fehlermeldung.

> [!TIP]
> Der Mailbot verschickt für jeden Sensor höchstens **20 Mails am Tag**. Das reicht normalerweise locker. Wenn du viel ausprobierst, kann es aber knapp werden.

## Wenn es nicht klappt

Die häufigsten Meldungen:

| Meldung | Woran es liegt |
|---|---|
| `Keine WLAN-Verbindung` | Dein Sensor ist nicht mit dem WLAN verbunden. |
| `Keine gültige Uhrzeit` | Der Sensor kennt die Uhrzeit noch nicht, weil er kein Internet hat. Starte ihn neu, wenn das WLAN wieder geht. |
| `Verbindungsaufbau zum Mailbot fehlgeschlagen` | Der Sensor erreicht den Mailbot nicht – vielleicht gibt es kein Internet. |
| `Mailbot-Zugang unvollständig …` | Geräte-ID oder Schlüssel fehlt. |
| `Empfängeradresse fehlt oder ist unbrauchbar` | Prüf deine Mailadresse. |
| `Mailbot lehnte ab (401)` | Geräte-ID oder Schlüssel stimmen nicht. |
| `Mailbot lehnte ab (403)` | Der Schlüssel gehört zu einem anderen Sensor. Jeder Sensor braucht seinen eigenen. |
| `Mailbot lehnte ab (429)` | Für heute sind alle Mails verbraucht. Morgen geht es weiter. |
| `Mailbot lehnte ab (500)` | Beim Mailbot klemmt etwas. Da kannst du nichts machen – sag dem Fabmobil Bescheid. |
| `Mailtext zu lang …` | Deine Mail ist zu lang geworden, siehe [[Mailtexte|Mailtexte#wie-lang-darfs-sein]]. |
| `Wird gleich noch einmal versucht …` | Kein Fehler: Der Sensor hat gerade zu viel zu tun und versucht es gleich noch mal. |

> [!TIP]
> Mehr erfährst du unter [[Logs]]: Stell dort das Level auf **Debug** und setz das Häkchen bei **Mail**. Dann siehst du genau, an welcher Stelle es hakt.

> [!NOTE]
> Du leitest einen Workshop und richtest mehrere Sensoren ein? Dann ist [[Mail im Workshop]] die Seite für dich.

## Und was steht in der Mail?

Was in den Mails steht und wie sie aussehen, bestimmst du selbst. Tippe auf **Mailtexte bearbeiten** und lies weiter unter [[Mailtexte]].
