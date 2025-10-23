> [!tip]
> Diese Dokumentation erklärt die Admin-Seite des Pflanzensensors kompakt und übersichtlich. Ziel ist, die wichtigsten Bereiche, Bedienelemente und ihr Verhalten verständlich zu beschreiben.

## Übersicht
Die Seite mit den Geräteeinstellungen gliedert sich in folgende Bereiche:
- [[Systemeinstellungen|Geräteeinstellungen#systemeinstellungen]]
- [[Systemaktionen|Geräteeinstellungen#systemaktionen]]
- [[WiFi-Einstellungen|Geräteeinstellungen#wifi-einstellungen]]
- [[Systeminformationen|Geräteeinstellungen#systeminformationen]]
- [[Log Einstellungen|Geräteeinstellungen#log-einstellungen]]
- Navigation / Footer

## Systemeinstellungen

<img alt="Systemeinstellungen" src="https://github.com/user-attachments/assets/40965ff6-e04c-4944-ba8b-b59e85aa260a" />

- **Gerätename**: Anzeige- und Konfigurationsname des Geräts. Wird z. B. für den Access Point-Name und den Namen in der Wolke verwendet. 
- **Administrator-Passwort**: Neues Passwort eingeben, wiederholen und speichern. Schützt Admin-Funktionen vor unbefugten Zugriffen.

## Systemaktionen

<img alt="Systemaktionen" src="https://github.com/user-attachments/assets/326a7036-3981-4ef9-ba4f-01ba005e2e68" />

- **Einstellungen zurücksetzen**: Setzt Konfigurationen auf Werkseinstellungen zurück. Alle benutzerdefinierten Einstellungen gehen verloren.
- **Neustart durchführen**: Sofortiger Neustart des Geräts.
- **Einstellungen herunterladen**: Geräteeinstellungen als JSON-Datei herunterladen (als Backup und vor Updates).
- **Sensordaten herunterladen**: Sensoreinstellungen herunterladen (als Backup und vor Updates).
- **Einstellungen oder Sensordaten hochladen**: Upload einer Geräteeinstellungs- oder Sensordatei. Über "Durchsuchen..." können `settings.json` oder `sensors.json` von deinem Gerät ausgewählt und hochgeladen werden.

***


## WiFi Einstellungen

<img alt="Wifi Einstellungen" src="https://github.com/user-attachments/assets/0d003fcf-240d-4e44-ad24-97272c79e396" />

- **SSID 1–3**: Bis zu drei WLANs können eingetragen werden. Das Gerät versucht nacheinander sich zu diesen zu verbinden.
- **Passwort 1–3**: Zu den SSIDs passende Passwörter.
- **WiFi Einstellungen speichern** überträgt die Angaben in die laufende Konfiguration. Danach ggfs. den Sensor neustarten damit er sich zum WLAN verbindet!

## Systeminformationen

<img alt="Systeminformationen" src="https://github.com/user-attachments/assets/7a7c1ce4-90f7-443a-9b20-a8c51a7f5cba" />

Zeigt den aktuellen Status des Geräts an (für Diagnose und Monitoring):
- Freier Heap, Heap-Fragmentierung, Max. Block-Größe: Speicherlage (RAM).
- Laufzeit: Betriebszeit seit letztem Boot.
- WiFi SSID, Signalstärke, IP-Adresse, MAC-Adresse: Netzwerkstatus.
- Dateisystem (LittleFS): Gesamt / Belegt / Frei.

## Log Einstellungen

<img alt="Log Einstellungen" src="https://github.com/user-attachments/assets/9909c4ad-4ea5-4eb2-a613-d801c4d5f5b4" />

- **Logs in Datei speichern** aktiviert das speichern der Gerätelogs auf dem ESP8266.
- **Debug-Kanäle**: Einzelne Bereiche (z. B. RAM, Messzyklus, Sensor, Display, WebSocket) separat aktivieren/ deaktivieren.
- **Log-Level**: Globales Logging-Level: DEBUG, INFO, WARN, ERROR.
- der **Log herunterladen** Button erscheint erst, wenn `Logs in Datei speichern` aktiviert ist. Dann kann damit das Log heruntergeladen werden.
