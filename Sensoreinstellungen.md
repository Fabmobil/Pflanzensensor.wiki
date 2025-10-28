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

## Sensor-Konfiguration 

### Analogsensoren

> [!tip]
> Analogsensoren bei deinem Pflanzensensor sind der Lichtstärkesensor und die Bodenfeuchtesensoren.

<img width="903" height="1191" alt="image" src="https://github.com/user-attachments/assets/c1a16c9d-df95-44ec-9758-d378945be49b" />

Die Analogsensorbox ist in verschiedene Bereiche unterteilt:
- **Messintervall**: Anzahl Sekunden zwischen automatischen Messungen.
  - Der **Messen-Button** löst eine sofortige Messung aus (sofort bedeutet: in den nächsten 10 Sekunden. Unser kleiner Sensor hat viel zu tun und kann nicht immer sofort reagieren).
- **Sensorname**: Hier kannst du den Namen deiner Messung verändern
- **Skala invertieren**: Wenn diese Checkbox ausgewählt wird geschieht die Umrechnung der Messwerte invertiert: ein hoher Rohmesswert führt zu einem niedrigen Prozentwert und umgedreht. Das ist bei den Bodenfeuchtesensoren wichtig, denn diese funktionieren invertiert.
- **relative Messwerte** Box mit folgenden Inhalten:
  - es wird dir der **letzte Messwert** angezeigt
  - außerdem der **kleinste** (`Min`) und **größte** (`Max`) **Messwert** den der Sensor bisher gemessen hat
    - mit dem **Zurücksetzen** Button können diese Werte gelöscht werden
  - **Schwellwerte** erlauben es, die Grenzen für den roten, gelben und grünen Bereich festzulegen:
    - entweder über die Eingabefelder oder durch das ziehen der Zahlen auf der Skala darunter
    - auf der Unterseite der Skala wird der letzte Messwert und das bisher gemessene Minimum und Maximum dargestellt
- **Rohwerte Berechnungslimits** erlaubt es dir, das Minimum und Maximum der aufgenommenen Rohwerte zu bestimmen:
  - die hier eingesetzten Analogsensoren können einen Wert zwischen 0 und 1023 darstellen. Das bedeutet aber nicht automatisch, dass sie immer bis 0 runter oder bis 1023 hoch messen werden.
  - du kannst deinen Analogsensor [[kalibrieren|automatische-Kalibrierung]] und dann dort deine Werte eintragen
  - es gibt außerdem die Möglichkeit eine Autokalibration zu aktivieren. Was das bedeutet und wie es funktioniert ist [[hier|automatische-Kalibrierung]] erklärt.

## DHT-Sensor

<img width="898" height="798" alt="image" src="https://github.com/user-attachments/assets/922ed0d5-64b4-4e5c-9f06-3171c01322f1" />

Der DHT Sensor gibt immer die korrekten Messwerte aus und muss nicht kalibriert werden. Er hat die gleichen Einstellmöglichkeiten wie die Analogsensoren, ihm fehlt nur die Boxen zu den Rohwerten, weil diese nicht benötigt werden.