## Gesicht der Blume (Auswahl)
- Zweck: Wähle den Sensor, der das "Gesicht der Blume" auf der Startseite steuert (visuelle Anzeige).
- Eingabe: Dropdown mit verfügbaren Sensoren. Auswahl wirkt sofort nach dem Speichern der Einstellungen.

## LED-Ampel Einstellungen
- LED-Ampel Modus: Auswahlfeld mit mehreren Modi (z. B. komplette Anzeige, nur ausgewählte Messung, aus).
- Ausgewählte Messung: Dropdown, welches die spezifische Messung auswählt, die im Ampelmodus gezeigt werden soll.
- Hinweise: Bei Änderung gilt die Einstellung nach Speichern; die LED-Anzeige wird entsprechend der aktuellen Messwerte aktualisiert.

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

