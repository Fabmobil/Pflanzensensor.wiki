# Einstellungen

Unter `ADMIN` → **Einstellungen** stellst du alles ein, was den ganzen Sensor betrifft: seinen Namen, das Passwort und das WLAN. Die Seite hat fünf Kästen:

- [Systemeinstellungen](#systemeinstellungen) – Name und Passwort
- [Systemaktionen](#systemaktionen) – Neustart, Zurücksetzen, Sichern
- [WLAN](#wlan)
- [Systeminformation](#systeminformation)
- [Log-Einstellungen](#log-einstellungen)

> [!TIP]
> Fast alles auf dieser Seite wird **sofort gespeichert**, sobald du etwas änderst. Einen Speichern-Knopf gibt es nur beim Passwort und beim WLAN.

## Systemeinstellungen

<img alt="Systemeinstellungen" src="bilder/einstellungen-system.png" width="300" />

- **Gerätename**: So heißt dein Sensor. Der Name steht in der Wolke, auf dem Display, in deinen Mails und im Netzwerk. Darunter siehst du gleich, unter welcher Adresse mit `.local` du den Sensor dann findest.
- **Prüfsumme (MD5) bei Updates verlangen**: Nur für Fortgeschrittene. Ist das Häkchen gesetzt, musst du beim [[Update]] eine Prüfsumme mit eingeben. Lass es am besten aus.
- **Admin-Passwort**: Trag zweimal dasselbe neue Passwort ein und tippe auf **Passwort ändern**. Erlaubt sind 1 bis 32 Zeichen, aber keine Umlaute (ä, ö, ü) und kein ß. Andere Handys oder Computer, die gerade angemeldet sind, müssen sich danach neu anmelden.

> [!IMPORTANT]
> Merk dir dein neues Passwort gut! Wenn du es vergisst, kommst du nicht mehr in die Einstellungen. Dann hilft nur noch der [[Webflasher]]: Dort kannst du beim Aufspielen der Software ein neues Adminpasswort eintragen. Dafür brauchst du einen Computer und ein USB-Kabel.

## Systemaktionen

<img alt="Systemaktionen" src="bilder/einstellungen-aktionen.png" width="300" />

- **Neustart**: Startet den Sensor neu. Die Seite wartet, bis er wieder da ist, und lädt sich dann neu.
- **Auf Werkseinstellungen zurücksetzen**: Löscht alle Einstellungen, alle WLAN-Zugänge, das Passwort und deine Mailtexte. Danach ist der Sensor wie neu: Er heißt wieder `Fabmobil Pflanzensensor`, das Passwort ist wieder `Fabmobil`, und weil er dein WLAN nicht mehr kennt, macht er sein eigenes WLAN auf (siehe [[Loslegen]]) – außer im Fabmobil, dort verbindet er sich wieder mit `Fabmobil Gäste`. Die [[Chronik]] und das Datei-Log bleiben erhalten.
- **Log herunterladen**: Lädt das Datei-Log herunter (nur, wenn es eingeschaltet ist).
- **Konfiguration herunterladen**: Speichert alle deine Einstellungen in einer Datei `config.json` auf deinem Handy oder Computer. Das ist deine Sicherheitskopie.
- **Konfiguration hochladen**: Wähle eine gespeicherte `config.json` aus und tippe auf **Hochladen und neu starten**. Dann übernimmt der Sensor die Einstellungen aus der Datei und startet neu. Das geht auch mit Dateien von der alten Firmware 2.

> [!NOTE]
> Passwörter und Schlüssel stehen **nicht** in der Datei. Nach dem Hochladen musst du WLAN-Passwörter, das Adminpasswort und den Mail-Schlüssel selbst wieder eintragen. Dafür kannst du die Datei ohne Sorge weitergeben.

> [!TIP]
> Mit der Datei kannst du auch die Einstellungen von einem Sensor auf einen anderen übertragen.

## WLAN

<img alt="WLAN-Einstellungen" src="bilder/einstellungen-wlan.png" width="300" />

Dein Sensor kann sich **drei WLANs** merken, zum Beispiel das von zu Hause, das in der Schule und das im Fabmobil. Beim Start probiert er sie der Reihe nach aus und nimmt das erste, das klappt.

- **SSID** ist der Name des WLANs, **Passwort** sein Passwort.
- Tippe bei dem WLAN, das du geändert hast, auf **Speichern**.
- Setzt du vorher das Häkchen bei **Nach dem Speichern neu verbinden**, versucht der Sensor gleich, sich neu zu verbinden. Sonst nimmt er die neuen Daten erst später, spätestens beim nächsten Neustart.
- Das WLAN, mit dem der Sensor gerade verbunden ist, steht mit **(aktiv)** da und lässt sich nicht ändern. So kannst du dich nicht aus Versehen aussperren.

> [!TIP]
> Lässt du das Passwortfeld leer, bleibt das gespeicherte Passwort, wie es ist. Für ein WLAN ganz ohne Passwort setzt du das Häkchen bei **Passwort löschen (offenes Netz)**.

> [!NOTE]
> Bei Sensoren vom Fabmobil ist **WLAN 3** schon mit `Fabmobil Gäste` belegt. Lass das am besten so, dann verbindet sich dein Sensor im Fabmobil von allein.

> [!NOTE]
> Findet der Sensor keins seiner WLANs, macht er sein eigenes auf. Wie du dich damit verbindest, steht unter [[Loslegen]].

## Systeminformation

<img alt="Systeminformation" src="bilder/einstellungen-info.png" width="300" />

Hier stehen technische Infos über deinen Sensor. Du brauchst sie meistens nicht, aber sie helfen beim Fehlersuchen:

- **Freier Heap, Minimum seit Start, Größter Block, Fragmentierung**: Wie viel Arbeitsspeicher noch frei ist. Der Sensor hat nur etwa 80 KB davon – weniger als ein einziges Handyfoto!
- **Laufzeit**: Wie lange der Sensor seit dem letzten Start läuft.
- **SSID, RSSI, IP, MAC**: Das WLAN, wie gut der Empfang ist (je näher an 0, desto besser), die Adresse im Netzwerk und die Seriennummer des WLAN-Chips.
- **Dateisystem**: Wie voll der Speicher für Einstellungen, Chronik und Log ist.
- **Log-Datei**: Wie groß das Datei-Log gerade ist.
- **Version**: Welche Software-Version auf dem Sensor läuft.
- **Hardware**: Welche Sensoren angeschlossen sind und woher der Sensor das weiß – aus der Voreinstellung oder aus dem [[Webflasher]].

## Log-Einstellungen

<img alt="Log-Einstellungen" src="bilder/einstellungen-log.png" width="300" />

- **Log-Level**: Wie viel der Sensor in seine [[Logs]] schreibt, von `DEBUG` (alles) bis `ERROR` (nur Fehler).
- **Datei-Log**: Speichert die Logs zusätzlich im Sensor, höchstens 16 KB. Dann kannst du sie später herunterladen.
- **Debug-Ausgaben**: Wählt aus, welche Bereiche bei Level `DEBUG` ins Log kommen. Ohne Häkchen kommen alle.

Level und Debug-Ausgaben kannst du auch direkt auf der Seite [[Logs]] umstellen.

> [!NOTE]
> Das Datei-Log braucht Platz. Die [[Chronik]] merkt sich dann etwas weniger. Schalte es am besten wieder aus, wenn du es nicht mehr brauchst.
