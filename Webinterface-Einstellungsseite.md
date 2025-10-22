Diese Dokumentation erklärt die Admin-Seite des Pflanzensensors kompakt und übersichtlich. Ziel ist, die wichtigsten Bereiche, Bedienelemente und ihr Verhalten verständlich zu beschreiben.

## Übersicht
Die Admin-Seite gliedert sich in folgende Bereiche:
- Systemeinstellungen
- Systemaktionen
- WiFi-Einstellungen
- Systeminformationen
- Debug-Einstellungen
- Navigation / Footer

## Systemeinstellungen
- Gerätename: Anzeige- und Konfigurationsname des Geräts. Wird z. B. für den Access Point-Name und den Namen in der Wolke verwendet. 
- Administrator-Passwort: Neues Passwort eingeben, wiederholen und speichern. Schützt Admin-Funktionen vor unbefugten Zugriffen.

## Systemaktionen
- Einstellungen zurücksetzen: Setzt Konfigurationen auf Werkseinstellungen zurück. Alle benutzerdefinierten Einstellungen gehen verloren.
- Neustart durchführen: Sofortiger Neustart des Geräts.
- Einstellungen herunterladen: Geräteeinstellungen als JSON-Datei herunterladen (als Backup und vor Updates).
- Sensordaten herunterladen: Sensoreinstellungen herunterladen (als Backup und vor Updates).
- Einstellungen/Sensordaten hochladen: Upload einer Geräteeinstellungs- oder Sensordatei. Über "Browse...". Kann Konfigurationen ersetzen oder ergänzen.

## WiFi Einstellungen
- SSID 1–3: Bis zu drei Netzwerke können eingetragen werden. Das Gerät versucht nacheinander sich zu diesen zu verbinden.
- Passwort 1–3: Zu den SSIDs passende Passwörter.
- Speichern: Überträgt die Angaben in die laufende Konfiguration. Danach ggfs. Sensor neustarten!

## Systeminformationen
Zeigt den aktuellen Status des Geräts an (für Diagnose und Monitoring):
- Freier Heap, Heap-Fragmentierung, Max. Block-Größe: Speicherlage (RAM).
- Laufzeit: Betriebszeit seit letztem Boot.
- WiFi SSID, Signalstärke, IP-Adresse, MAC-Adresse: Netzwerkstatus.
- Dateisystem (LittleFS): Gesamt / Belegt / Frei.

## Log Einstellungen
- Logs in Datei speichern: Aktiviert persistenten Log-Speicher (auf LittleFS).
- Debug-Kanäle: Einzelne Bereiche (z. B. RAM, Messzyklus, Sensor, Display, WebSocket) separat aktivieren/ deaktivieren.
- Log-Level: Globales Logging-Level (z. B. DEBUG, INFO, WARN, ERROR).