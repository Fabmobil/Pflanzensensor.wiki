# Sensoren

Unter `ADMIN` → **Sensoren** stellst du ein, wie dein Sensor misst und wann ein Wert grün, gelb oder rot ist.

> [!TIP]
> Alles auf dieser Seite wird **von allein gespeichert**, kurz nachdem du etwas geändert hast. Einen Speichern-Knopf gibt es nicht.

## Gesicht der Blume

<img alt="Gesicht der Blume" src="bilder/sensoren-gesicht.png" width="300" />

Die Blume auf der [[Startseite|Webinterface#die-startseite]] hat ein Gesicht. Hier wählst du, welcher Messwert das Gesicht steuert. Meistens ist das die **Bodenfeuchte** – dann lacht die Blume, wenn die Erde gut feucht ist, und schaut traurig, wenn sie zu trocken ist.

## LED-Ampel

<img alt="LED-Ampel" src="bilder/sensoren-led-ampel.png" width="300" />

Die kleine Ampel auf dem Sensor zeigt dir ohne Handy, wie es deiner Pflanze geht.

- **Modus**:
  - **Aus** – die Ampel bleibt dunkel.
  - **Folgt dem Display** – die Ampel zeigt den Messwert, der gerade auf dem Display zu sehen ist. Wechselt das Display, wechselt auch die Ampel.
  - **Fester Messwert** – die Ampel zeigt immer denselben Messwert. Welchen, wählst du darunter bei **Messwert** aus.
- **Nur Rot**: Die Ampel leuchtet nur, wenn es wirklich schlecht steht. Grün und gelb bleiben aus. Praktisch, wenn dich das Leuchten nachts stört.

## Sensoren und Messwerte

Darunter kommt für jeden angeschlossenen Sensor ein eigener Kasten. Beim Sensor-PCB vom Fabmobil sind das zwei:

- **ANALOG** – misst die **Lichtstärke** und die **Bodenfeuchte**
- **DHT** – misst die **Lufttemperatur** und die **Luftfeuchte**

Ein Sensor kann also mehrere **Messwerte** liefern. Jeder Messwert hat darin noch mal einen eigenen kleinen Kasten.

### Der Sensor

<img alt="Kopf eines Sensors" src="bilder/sensoren-kopf.png" width="300" />

- Oben rechts steht, wie es dem Sensor geht: **OK**, **misst …**, **Aufwärmen** oder **Fehler, neuer Versuch läuft**. Steht dort **dauerhaft fehlerhaft**, ist vermutlich ein Kabel locker.
- **Sensor aktiviert**: Nimm das Häkchen weg, wenn ein Sensor gar nicht angeschlossen ist.
- **Messintervall**: Wie viele Sekunden zwischen zwei Messungen liegen. Erlaubt sind 10 bis 3600 Sekunden (eine Stunde).
- **Messen**: Der Sensor misst sofort, ohne auf das Intervall zu warten.

### Ein Messwert

<img alt="Messwert Lufttemperatur" src="bilder/sensoren-dht-kanal.png" width="300" />

- **aktiv** und **Name**: Hier kannst du einen Messwert ausschalten oder umbenennen, zum Beispiel „Erde Kaktus“ statt „Bodenfeuchte“. Der Name erscheint dann überall: auf der Startseite, auf dem Display und in den Mails.
- **Aktuell**: der letzte Messwert und sein Status.
- **Beobachtet**: der kleinste und der größte Wert, seit du zuletzt auf **Zurücksetzen** getippt hast.

### Schwellen: Wann ist es grün, gelb oder rot?

Mit den vier **Schwellen** legst du fest, welcher Bereich gut für deine Pflanze ist:

```
   rot    |   gelb   |      grün      |   gelb   |   rot
     Gelb unten  Grün unten      Grün oben   Gelb oben
```

Im Bild oben bei der Lufttemperatur heißt das:

- zwischen 15 und 25 °C ist alles **grün** – der Pflanze geht es gut,
- zwischen 10 und 15 °C oder zwischen 25 und 30 °C ist es **gelb** – schon ein bisschen zu kalt oder zu warm,
- unter 10 °C oder über 30 °C ist es **rot** – jetzt braucht die Pflanze Hilfe.

Du kannst die Zahlen eintippen oder die Kreise auf dem Regler mit dem Finger verschieben. Unter dem Regler zeigt die blaue Markierung den aktuellen Messwert. Der dünne dunkle Strich im Regler zeigt, zwischen welchen Werten der Sensor bisher gemessen hat.

> [!TIP]
> Jede Pflanze mag es anders. Ein Kaktus will trockene Erde, ein Farn feuchte. Schau nach, was deine Pflanze braucht, und stell die Schwellen passend ein.

> [!NOTE]
> Bei manchen Sensoren ist nur „zu viel“ schlecht, zum Beispiel bei Feinstaub oder CO₂. Dort gibt es nur die zwei oberen Schwellen.

## Analogsensoren: Lichtstärke und Bodenfeuchte

<img alt="Messwert Bodenfeuchte" src="bilder/sensoren-analog-kanal.png" width="300" />

Lichtstärke und Bodenfeuchte heißen **Analogsensoren**. Sie liefern keine fertigen Prozent, sondern eine Zahl zwischen 0 und 1023. Das ist der **Rohwert**. Der Sensor rechnet ihn in Prozent um. Dafür muss er wissen, welcher Rohwert 0 % und welcher 100 % bedeutet. Diese Einstellungen stehen im Abschnitt **Analog**:

- **Skala invertieren**: dreht die Umrechnung um, sodass ein hoher Rohwert 0 % bedeutet. Das braucht die Bodenfeuchte: Ihr Rohwert ist **hoch, wenn die Erde trocken ist**, und niedrig, wenn sie nass ist.
- **Rohgrenzen**: der kleinste und der größte Rohwert, mit dem gerechnet wird.
- **Rohwert**: der Rohwert der letzten Messung.
- **Roh beobachtet**: der kleinste und größte Rohwert seit dem letzten **Zurücksetzen**.

### So kalibrierst du die Bodenfeuchte

Kalibrieren heißt: Du bringst dem Sensor bei, was „ganz trocken“ und „ganz nass“ ist.

1. Tippe bei **Roh beobachtet** auf **Zurücksetzen**.
2. Halte den Bodenfeuchtesensor in die Luft, sodass er ganz trocken ist. Tippe oben auf **Messen** und warte, bis ein neuer **Rohwert** da ist.
3. Stell den Sensor in ein Glas Wasser – aber nur bis zur Linie auf dem Sensor, die Elektronik oben darf nicht nass werden! Tippe wieder auf **Messen**.
4. Bei **Roh beobachtet** stehen jetzt der nasse (kleine) und der trockene (große) Rohwert.
5. Trag diese beiden Zahlen bei **Rohgrenzen** ein: die kleine links, die große rechts.
6. Prüf, dass bei der Bodenfeuchte **Skala invertieren** angehakt ist.

Fertig! Jetzt zeigt der Sensor in der Luft etwa 0 % und im Wasser etwa 100 %.

> [!TIP]
> Du willst nicht selbst kalibrieren? Dann schalte die **Automatische Kalibrierung** ein. Der Sensor lernt dann selbst, was in deinem Topf trocken und nass ist. Wie das funktioniert, steht unter [[automatische Kalibrierung|automatische-Kalibrierung]]. Solange sie an ist, kannst du die Rohgrenzen nicht von Hand ändern.
