# Webflasher

Mit dem **Webflasher** spielst du die Firmware direkt aus dem Browser auf deinen Sensor – nur mit einem USB-Kabel, ohne Programmierumgebung. „Flashen“ heißt: die Software in den Speicher des Sensors schreiben.

👉 **[fabmobil.github.io/Pflanzensensor](https://fabmobil.github.io/Pflanzensensor/)**

<img alt="Webflasher" src="bilder/webflasher.png" width="500" />

## Was du brauchst

- einen **Computer** (Windows, Mac, Linux oder Chromebook). Mit dem Handy geht es leider nicht.
- den Browser **Chrome**, **Edge** oder **Opera**. Firefox und Safari können nicht auf USB-Geräte zugreifen.
- ein **USB-Datenkabel**. Achtung: Manche Kabel können nur laden und keine Daten übertragen. Wenn es nicht klappt, probier ein anderes Kabel.

> [!IMPORTANT]
> Steck das Kabel in die **Micro-USB-Buchse am ESP8266** (das ist die kleine Platine mit dem Chip). Die USB-C-Buchse auf der großen Platine liefert nur Strom.

## Schritt für Schritt

### 1. Version

<img alt="Version wählen" src="bilder/webflasher-version.png" width="500" />

Hier steht schon die neueste Version. Lass sie so. Über **Änderungen** kannst du nachlesen, was neu ist.

### 2. Gerät

<img alt="Gerät wählen" src="bilder/webflasher-geraet.png" width="500" />

Wähle aus, was für einen Sensor du hast:

- **Pflanzensensor-PCB (ESP8266, NodeMCU)** – das ist der Sensor vom Fabmobil. Meistens ist das die richtige Wahl.
- **ESP32-DevKit** – nur, wenn du den Sensor selbst mit einem ESP32 gebaut hast.
- **Nur Firmware aktualisieren** – spielt nur die neue Firmware auf. Was du früher im Webflasher bei den Sensoren eingestellt hast, bleibt dann, wie es ist.

Hast du an deinen Sensor noch mehr angeschlossen, klappst du **Sensoren und Pins anpassen** auf. Mehr dazu steht unter [[Erweiterungen]].

Darunter siehst du, ob alles zusammenpasst. Steht dort **✓ Passt.**, ist alles gut.

### 3. Einstellungen (freiwillig)

<img alt="Einstellungen" src="bilder/webflasher-einstellungen.png" width="500" />

Hier kannst du deinem Sensor schon vorab ein paar Dinge mitgeben. Du musst nichts ausfüllen. **Leere Felder ändern nichts** – dann bleibt auf dem Sensor alles, wie es war.

- **Gerätename** – wie dein Sensor heißen soll, zum Beispiel „Kaktus Karl“.
- **Adminpasswort** – ein neues Passwort für die Einstellungen. Praktisch, wenn du dein altes vergessen hast.
- **WLAN** – bis zu drei WLANs mit Name (SSID) und Passwort. In **Slot 3** steht schon das Fabmobil-WLAN. Lass das am besten so.
- **Namen der Messkanäle** – hier kannst du die Messwerte umbenennen, zum Beispiel „Erde Kaktus“ statt „Bodenfeuchte“.
- **Feste IP-Adresse** – nur für Fortgeschrittene. Normalerweise bekommt der Sensor seine Adresse automatisch vom WLAN-Router.

Der Sensor übernimmt diese Angaben **einmal** beim ersten Start nach dem Flashen. Danach änderst du sie wie gewohnt auf der Webseite des Sensors.

### 4. Anschließen und installieren

<img alt="Installieren" src="bilder/webflasher-installieren.png" width="500" />

1. Schließ den Sensor mit dem USB-Kabel an den Computer an.
2. Klick auf **Verbinden und installieren**.
3. Der Browser zeigt eine Liste mit Geräten. Wähl deinen Sensor aus. Er heißt meistens so ähnlich wie `CP2102` oder `USB Serial`. Klick auf **Verbinden**.
4. Klick auf **Installieren**. Das Häkchen bei **Gerät löschen** lässt du weg – sonst sind alle deine Einstellungen weg.
5. Warte, bis der Balken durchgelaufen ist. Das dauert ungefähr eine Minute. Zieh in der Zeit das Kabel nicht ab!

Hat dein Sensor danach noch kein WLAN, fragt dich der Webflasher gleich nach deinem WLAN-Namen und Passwort. Das kannst du auch überspringen – dann macht der Sensor sein eigenes WLAN auf, siehe [[Loslegen]].

:tada: Fertig!

> [!TIP]
> **Dein Sensor taucht nicht in der Liste auf?**
> - Probier ein anderes USB-Kabel. Viele Kabel können nur laden.
> - Unter Windows und auf dem Mac brauchst du vielleicht einen Treiber für den USB-Chip: [CP210x](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) oder [CH340](https://www.wch-ic.com/downloads/CH341SER_ZIP.html). Welchen, siehst du auf dem kleinen Chip neben der USB-Buchse.
> - Ist noch ein anderes Programm mit dem Sensor verbunden, zum Beispiel VSCode? Dann schließ es.

## Was bleibt erhalten?

Beim Flashen werden nur die Firmware und die Angaben zu den Sensoren geschrieben. **Deine Einstellungen, das WLAN, die Chronik und das Log bleiben.** Nur wenn du das Häkchen bei **Gerät löschen** setzt, ist danach alles weg.

Spätere Updates kannst du auch ohne Kabel über die Webseite des Sensors machen, siehe [[Update]].
