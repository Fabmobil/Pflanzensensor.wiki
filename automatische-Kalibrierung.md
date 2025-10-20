# 🎯 Sensor-Autokalibrierung

## 📖 Was ist Autokalibrierung?

Stell dir vor, du hast einen Bodenfeuchtesensor, der Werte misst. Diese Werte können zwischen 0 und 1023 liegen. Aber woher weiß der Computer, was "trocken" und was "feucht" ist?

**Das Problem:** Jede Erde ist anders! In sandigem Boden bedeutet "300" vielleicht schon "sehr feucht", während in lehmiger Erde "300" "ziemlich trocken" bedeutet.

**Wichtig:** Dieser Sensor arbeitet **invertiert** - das bedeutet:
- **Niedriger Messwert (z.B. 200)** = **hohe Feuchtigkeit** (nasse Erde)
- **Hoher Messwert (z.B. 800)** = **niedrige Feuchtigkeit** (trockene Erde)

**Die Lösung:** Der Sensor 🤖 lernt automatisch, was in seiner Umgebung "niedrig" und "hoch" ist!

## 🔧 Wie funktioniert der Algorithmus?

Der Algorithmus merkt sich zwei wichtige Werte:

- **Minimum (min_value):** Der niedrigste Wert, den der Sensor bisher gesehen hat
- **Maximum (max_value):** Der höchste Wert, den der Sensor bisher gesehen hat

### 🧠 Das Besondere: Exponentielles Vergessen

Der Sensor "vergisst" langsam alte Werte! Das geschieht mit einer **exponentiellen Glättungsformel** (EMA - Exponential Moving Average):

```
neuer_wert = alter_wert + α × (messung - alter_wert)
```

Dabei ist:
- **α (Alpha) = 0,005** - die Vergessensrate
- Ein kleines Alpha bedeutet **langsames Vergessen** (nur 0,5% Anpassung pro Messung)
- Ein großes Alpha würde schnelles Vergessen bedeuten

### Schritt für Schritt:

1. **Start:** Der erste Messwert wird als Minimum UND Maximum gespeichert

2. **Neue Messung niedriger als Minimum?**  
   → Sofort als neues Minimum speichern (keine Verzögerung!)

3. **Neue Messung höher als Maximum?**  
   → Sofort als neues Maximum speichern (keine Verzögerung!)

4. **Messung zwischen Minimum und Maximum?**  
   → Minimum wandert langsam nach oben: `min_neu = min_alt + α × (messung - min_alt)`  
   → Maximum wandert langsam nach unten: `max_neu = max_alt + α × (messung - max_alt)`

**Beispiel:**
- Aktuelles Minimum: 100 (sehr feucht)
- Neue Messung: 500 (mittlere Feuchtigkeit)
- Alpha: 0,005
- Berechnung: `100 + 0,005 × (500 - 100) = 100 + 2 = 102`
- Das Minimum steigt also um 2 Punkte (der Sensor "vergisst" langsam die alten sehr feuchten Werte)

## 📊 Visualisierung

<img width="905" height="545" alt="Bildschirmfoto vom 2025-10-20 20-41-59" src="https://github.com/user-attachments/assets/3d37100f-5f62-4d39-924e-630fc9add4d5" />


In der Grafik siehst du:
- **Blaue Linie:** Die tatsächlichen Messwerte des Bodenfeuchtesensors
- **Grüne Linie:** Das Minimum (feuchtester Wert), das langsam nach oben "driftet"
- **Orange Linie:** Das Maximum (trockenster Wert), das langsam nach unten "driftet"

## 💡 Warum ist das nützlich?

- **Automatische Anpassung:** Der Sensor passt sich verschiedenen Bodenarten an, ohne dass du etwas tun musst
- **Flexibel:** Funktioniert in sandiger Erde genauso wie in lehmigem Boden
- **Vergessen:** Alte, nicht mehr relevante Werte werden langsam vergessen (z.B. wenn die Erde früher mal sehr nass war)
- **Prozentrechnung:** Du kannst den Wert zwischen 0% (trocken) und 100% (feucht) umrechnen:

```cpp
prozent = 100 - (messung - min_value) / (max_value - min_value) × 100
```
