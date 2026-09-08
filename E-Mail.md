# E-Mail

Dein Sensor kann dir schreiben, wenn es deiner Pflanze schlecht geht. Ein eigenes Mailpostfach brauchst du dafür nicht: der Sensor gibt die Nachricht an den **Fabmobil-Mailbot** weiter, und der verschickt sie.

<img alt="E-Mail Einstellungen" src="bilder/mail-einstellungen.png" width="700" />

## Zugang

- **Mailbot-Adresse**: steht schon drin. Nur ändern, wenn du einen eigenen Mailbot betreibst.
- **Geräte-ID** und **Geheimschlüssel**: bekommst du vom Fabmobil. Beides wird im Adminbereich des Mailbots für deinen Sensor angelegt und dort **nur ein einziges Mal angezeigt** – also gleich eintragen.
- **Empfängeradresse**: wohin die Mail geht. Deine eigene Adresse.

> [!IMPORTANT]
> Empfänger, Betreff und Inhalt sind unterwegs verschlüsselt, mitlesen kann sie niemand. Behandle den Geheimschlüssel trotzdem wie ein Passwort: wer ihn hat, kann in deinem Namen Mails über den Mailbot verschicken. Er steht nirgends im Klartext auf der Seite – einmal gespeichert, zeigt das Feld nur noch „gespeichert".

> [!TIP]
> Der Mailbot lässt pro Sensor **20 Mails am Tag** durch. Das reicht im Normalbetrieb bei weitem; wenn du viel ausprobierst, kann es knapp werden.

## Warnmeldungen

- **Für diese Messwerte warnen**: setz die Häkchen bei allem, was dich interessiert. Ohne Häkchen werden alle überwacht.
- **Warnen ab**:
  - 🟡 **gelb** – du hörst früh von jedem Wert, der aus dem Wohlfühlbereich wandert
  - 🔴 **rot** – du wirst nur gestört, wenn es der Pflanze wirklich schlecht geht
- **Höchstens eine Warnung alle … Stunden**: damit dich der Sensor nicht zuspamt. Vier Stunden sind ein guter Anfang.

## Weitere Meldungen

- **Beim Neustart eine Mail schicken**: praktisch, um zu merken, wenn dein Sensor unbemerkt neu gestartet ist. Sie kommt, sobald alle Sensoren einmal gemessen haben – so stehen auch echte Werte drin.
- **Lebenszeichen**: alle paar Stunden eine Mail mit den aktuellen Werten, auch wenn alles in Ordnung ist.

## Ausprobieren

**Nur Testmail senden** schickt sofort eine Mail. Das Ergebnis erscheint ein paar Sekunden später unter den Knöpfen: entweder `Versand erfolgreich` oder eine Fehlermeldung.

> [!TIP]
> Klappt es nicht, schau unter [[Logs]] nach und setz dort das Häkchen bei `Debug Mail`. Dann siehst du genau, an welcher Stelle es hakt. Die häufigsten Fälle:
>
> | Meldung | Woran es liegt |
> |---|---|
> | `Verbindungsaufbau zum Mailbot fehlgeschlagen` | Der Sensor erreicht den Mailbot nicht – Adresse falsch oder kein Internet. |
> | `Mailbot lehnte ab (401)` | Geräte-ID oder Geheimschlüssel stimmen nicht. |
> | `Mailbot lehnte ab (403)` | Der Schlüssel gehört zu einem anderen Sensor. Jeder Sensor braucht seinen eigenen. |
> | `Mailbot lehnte ab (429)` | Tageslimit erreicht, morgen geht es weiter. |
> | `Mailbot lehnte ab (500)` | Am Mailbot klemmt etwas – da kannst du nichts machen, meld dich beim Fabmobil. |
> | `Zu lang für den Mailbot` | Deine Vorlage passt nicht mehr in eine Mail, siehe [[Mailtexte]]. |

> [!NOTE]
> Du gibst einen Workshop und richtest mehrere Sensoren ein? Dann ist [[Mail im Workshop]] die Seite für dich.

## Und was steht drin?

Was in den Mails steht und wie sie aussehen, bestimmst du selbst: [[Mailtexte]].
