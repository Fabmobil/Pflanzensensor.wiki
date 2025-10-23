## Gesicht der Blume

<img alt="Einstellung: Gesicht der Blume" src="https://github.com/user-attachments/assets/fe78efe5-ebd3-4a0b-ade5-34f4e73ca91b" />

- Hier wählst du den Sensor, der das "Gesicht der Blume" auf der Startseite steuert.
- Du kannst alle verfügbaren Sensoren dafür auswählen.

## LED-Ampel Einstellungen

<img alt="LED-Ampel Einstellungen" src="https://github.com/user-attachments/assets/4c1b10ce-ba38-4a0d-a910-2b28761650cb" />

- LED-Ampel Modus: Auswahlfeld mit den verschiedenen Modi der LED-Ampel:
  - **Modus 0: LED Ampel aus** -- deine LED Ampel ist deaktiviert
  - **Modus 1: Alle Messungen anzeigen** -- deine LED Ampel zeigt den Status des Sensors, der gerade auf dem Display angezeigt wird. Wenn der Sensor auf dem Display wechselt, wechselt auch die Anzeige der LED Ampel
  - **Modus 2: Nur ausgewählte Messung anzeigen** -- deine LED Ampel zeigt immer den Status der von dir darunter ausgewählten Messung an.

3) Sensor-Konfiguration (pro Sensorblock)
Jeder Sensorblock enthält die wichtigsten Konfigurationsfelder:
- Messintervall: Anzahl Sekunden zwischen automatischen Messungen. Direkter "Messen"-Button löst eine sofortige Messung aus.
- Sensorname: Freier Text zur leichteren Identifikation.
- Skala invertieren: Checkbox. Bei aktiver Invertierung werden hohe Rohwerte als niedrige Prozentwerte interpretiert (nützlich für bestimmte Sensorcharakteristiken).

3.1) Letzter Messwert & Min/Max
- Letzter Messwert: Anzeige des zuletzt gemessenen Wertes und evtl. Fehlercode.
- Min / Max Felder: Angezeigte berechnete minimal/maximal-Werte basierend auf Messhistorie; "Zurücksetzen" entfernt die aktuellen Min/Max-Werte.

3.2) Schwellwerte
- Gelb min / Grün min / Grün max / Gelb max: Prozentuale Schwellenwerte zur Einordnung in Ampelfarben. Werden für Anzeige (Ampel, Startseite) und Alarmierung verwendet.
- UI: Schwellenwerte können per Eingabe oder Slider gesetzt werden; die Visualisierung zeigt die aktuelle Position relativ zu den Grenzwerten.

3.3) Rohwerte Berechnungslimits
- Min / Letzter / Max: Rohwerte in Sensoreinheit (z. B. ADC-Werte). Diese Limits begrenzen die Umrechnung zu Prozentwerten.
- Autokalibrierung aktivieren: Wenn aktiv, passt das Gerät die Min/Max automatisch an beobachtete Rohwerte an (vorsichtig verwenden).

3.4) Rohwerte Extremesswerte
- Min / Max: Härtere Grenzen für Rohwerte; werden zur Validierung und Filterung extremer Messwerte genutzt.

4) Mehrere Sensoren: Jeder sensorrelevante Abschnitt wiederholt die oben genannten Felder für unterschiedliche physische oder virtuelle Sensoren (z. B. Lichtstärke, Bodenfeuchte).

5) Bedienungs- und Fehlerhinweise
- Speicher- und Validierungsfehler: Felder zeigen Fehlerstatus an (z. B. ungültige Werte, fehlende Berechtigungen).
- Fehlercodes: Bei Messfehlern wird ein Fehlercode angezeigt; Logging mittels Debug-Einstellungen hilft bei der Ursachenanalyse.
- RAM/Performance: Häufige Messintervalle und aktives Debugging erhöhen Speicher- und CPU-Last.

6) Empfehlungen
- Vor dem Aktivieren von Autokalibrierung: Erst manuell Kalibrieren und prüfen, dass Rohwerte innerhalb erwarteter Bereiche liegen.
- Schwellenwerte: Zuerst konservative Werte setzen, beobachten und dann feinjustieren.
- Backup: Konfiguration immer exportieren bevor größere Änderungen (z. B. Reset, Firmware-Update).

7) Kurze Checkliste für typische Aufgaben
- Sensor hinzufügen/umbenennen: Sensorname eintragen → Speichern → optional messen.
- Schwellen anpassen: Werte ändern → Speichern → reale Messung beobachten.
- Autokalibrierung testen: Aktivieren → mehrere Messungen durchführen → prüfen ob Min/Max plausibel sind → ggf. deaktivieren.

