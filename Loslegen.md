# Loslegen

Hier erfährst du, wie du deinen Pflanzensensor zum ersten Mal einschaltest und mit deinem WLAN verbindest.

## 1. Strom anschließen

Steck ein USB-Kabel in den Sensor und in ein Handy-Ladegerät. Auf der Platine gibt es zwei USB-Buchsen. Für Strom kannst du beide nehmen.

Nach ein paar Sekunden geht der kleine Bildschirm an. Er zeigt nacheinander verschiedene Bilder: die Messwerte, eine Blume, die Uhrzeit, einen QR-Code und den Netzwerk-Bildschirm mit Name und Adresse deines Sensors.

## 2. Ist der Sensor schon im WLAN?

Schau auf den **Netzwerk-Bildschirm** auf dem Display:

- Steht dort ein WLAN-Name und eine Adresse wie `192.168.178.42`? Super, dann ist dein Sensor schon verbunden. Weiter bei [Schritt 4](#4-die-webseite-öffnen).
- Hat dein Sensor noch kein WLAN gefunden, macht er nach etwa einer halben Minute **sein eigenes WLAN** auf. Dann geht es mit Schritt 3 weiter.

> [!NOTE]
> Sensoren vom Fabmobil kennen schon das WLAN `Fabmobil Gäste`. Im Fabmobil verbinden sie sich deshalb von allein.

## 3. Dein WLAN eintragen

1. Öffne auf deinem Handy die WLAN-Einstellungen. Dort taucht ein neues WLAN auf. Es heißt so wie dein Sensor, zum Beispiel `Fabmobil Pflanzensensor`. Es hat kein Passwort.
2. Verbinde dich damit. Meckert dein Handy, dass es dort kein Internet gibt? Das ist richtig so. Sag dem Handy, dass es trotzdem verbunden bleiben soll.
3. Meistens öffnet sich jetzt von allein eine Seite zum Anmelden. Wenn nicht, öffne den Browser und tippe `http://192.168.4.1` ein.
4. Gib das Adminpasswort ein. Ab Werk ist das `Fabmobil` (mit großem F).
5. Du landest auf der Seite **Einstellungen**. Scroll runter bis zum Kasten **WLAN**. Trag bei **WLAN 1** den Namen (`SSID`) und das Passwort von deinem WLAN ein.
6. Setz unten das Häkchen bei **Nach dem Speichern neu verbinden** und tippe bei WLAN 1 auf **Speichern**.

Jetzt versucht der Sensor, sich mit deinem WLAN zu verbinden. Dabei verschwindet sein eigenes WLAN wieder, und dein Handy verliert die Verbindung zu ihm. Das ist normal. Verbinde dein Handy wieder mit deinem normalen WLAN.

Mehr zu den WLAN-Einstellungen steht unter [[Geräteeinstellungen|Geräteeinstellungen#wlan]].

> [!TIP]
> Hat sich ein Tippfehler eingeschlichen? Kein Problem: Findet der Sensor kein WLAN, macht er wieder sein eigenes auf. Dann fängst du einfach bei Punkt 1 noch mal an. Alle 5 Minuten schaut er außerdem nach, ob eins seiner WLANs inzwischen erreichbar ist.

> [!TIP]
> Du kannst das WLAN auch schon beim Aufspielen der Software mit dem [[Webflasher]] eintragen.

## 4. Die Webseite öffnen

Dein Handy und dein Sensor müssen im **selben WLAN** sein. Dann hast du drei Möglichkeiten:

- **QR-Code scannen:** Warte, bis das Display den QR-Code zeigt, und scanne ihn mit der Kamera deines Handys.
- **Name eintippen:** Dein Sensor hat im WLAN einen Namen, der auf `.local` endet, zum Beispiel `http://fabmobil-pflanzensensor.local`. Den Namen siehst du auf dem Netzwerk-Bildschirm.
- **Adresse eintippen:** Tippe die Zahlen vom Netzwerk-Bildschirm in deinen Browser, zum Beispiel `http://192.168.178.42`.

Wie es dann weitergeht, steht unter [[Webinterface]].

> [!TIP]
> Gib deinem Sensor als Erstes einen eigenen Namen, zum Beispiel „Kaktus Karl“. Das geht unter [[Geräteeinstellungen]]. Gerade wenn mehrere Sensoren im selben WLAN sind, weißt du dann immer, welcher deiner ist.

> [!TIP]
> Ändere auch das Adminpasswort. Sonst kann jede Person im WLAN, die das Standardpasswort kennt, deinen Sensor umstellen.
