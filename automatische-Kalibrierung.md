# 🎯 Automatische Kalibrierung

## Das Problem

Ein Bodenfeuchtesensor liefert eine Zahl zwischen 0 und 1023, den **Rohwert**. Aber jede Erde ist anders. In sandiger Erde kann „300“ schon „sehr feucht“ bedeuten, in lehmiger Erde dagegen noch „ziemlich trocken“.

Damit der Sensor richtig in Prozent umrechnet, muss er wissen, welcher Rohwert in **deinem** Topf „ganz nass“ und welcher „ganz trocken“ ist. Das kannst du ihm selbst beibringen (siehe [[Sensoreinstellungen|Sensoreinstellungen#so-kalibrierst-du-die-bodenfeuchte]]) – oder er lernt es allein. Das ist die **automatische Kalibrierung**.

## So schaltest du sie ein

1. Geh zu `ADMIN` → **Sensoren**.
2. Such den Kasten mit dem Messwert, zum Beispiel **Bodenfeuchte**.
3. Setz im Abschnitt **Analog** das Häkchen bei **Automatische Kalibrierung**.
4. Wähl darunter die **Halbwertszeit** aus (was das ist, steht weiter unten).

Solange die automatische Kalibrierung an ist, kannst du die **Rohgrenzen** nicht von Hand ändern – die stellt jetzt der Sensor selbst ein.

## Wie lernt der Sensor?

Der Sensor merkt sich zwei Grenzen: den **kleinsten** und den **größten** Rohwert, den er kennt. Bei der Bodenfeuchte heißt das: den nassesten und den trockensten Zustand.

### 1. Neue Rekorde gelten sofort ⚡

Misst der Sensor einen Wert, der **kleiner** als seine untere Grenze oder **größer** als seine obere Grenze ist, verschiebt er die Grenze sofort dorthin.

**Beispiel:**
- Bisher kleinster Wert: 300
- Neue Messung: 250 (noch nasser!)
- → Die untere Grenze ist jetzt 250 ✅

### 2. Alte Rekorde werden langsam vergessen 🕒

Liegen die Messungen **zwischen** den Grenzen, wandern die Grenzen ganz langsam auf die Messwerte zu:

- Die **untere** Grenze wandert langsam **nach oben**.
- Die **obere** Grenze wandert langsam **nach unten**.

So vergisst der Sensor nach und nach Ausreißer von früher – zum Beispiel den Tag, an dem du ihn zum Testen in ein Wasserglas gestellt hast.

## Was ist die Halbwertszeit?

Die **Halbwertszeit** bestimmt, wie schnell der Sensor alte Rekorde vergisst. Nach einer Halbwertszeit ist der Abstand zwischen der gespeicherten Grenze und den aktuellen Messwerten nur noch **halb so groß**.

**Beispiel** mit einer Halbwertszeit von 1 Tag: Die untere Grenze steht bei 200, gemessen wird aber die ganze Zeit 400.

| Zeitpunkt | Untere Grenze | Abstand zu 400 |
|-----------|---------------|----------------|
| Start | 200 | 200 |
| nach 1 Tag | 300 | 100 (halbiert!) |
| nach 2 Tagen | 350 | 50 (wieder halbiert!) |
| nach 3 Tagen | 375 | 25 (wieder halbiert!) |

## Welche Halbwertszeit soll ich nehmen?

Du kannst zwischen **6 Stunden, 12 Stunden, 1 Tag, 3 Tagen, 7 Tagen und 30 Tagen** wählen.

| Halbwertszeit | Wofür | Beispiel |
|---------------|-------|----------|
| **6 oder 12 Stunden** | Werte, die sich schnell ändern | Lichtsensor am Fenster 💡 |
| **3 Tage** | Werte, die sich langsam ändern | Bodenfeuchte im kleinen Topf 🪴 |
| **7 oder 30 Tage** | Werte, die sich sehr langsam ändern | Bodenfeuchte im großen Kübel oder im Beet 🌳 |

> [!TIP]
> Je kürzer die Halbwertszeit, desto schneller passt sich der Sensor an. Aber Vorsicht: Ist sie zu kurz, „gewöhnt“ er sich an trockene Erde und zeigt irgendwann wieder grün, obwohl die Pflanze Wasser braucht.

## So sieht das aus

<img alt="Visualisierung automatische Kalibrierung" src="https://github.com/user-attachments/assets/e6149425-db35-4378-a942-656782c0687c" />

- **🔵 Blaue Linie:** die Messwerte des Sensors
- **🟢 Grüne Linie:** die untere Grenze – springt sofort nach unten bei neuen Tiefstwerten, wandert sonst langsam nach oben
- **🟠 Orange Linie:** die obere Grenze – springt sofort nach oben bei neuen Höchstwerten, wandert sonst langsam nach unten
