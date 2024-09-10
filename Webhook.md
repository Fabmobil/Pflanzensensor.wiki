> [!NOTE]
> Damit der Pflanzensensor dir per Email oder Telegramnachricht Bescheid geben kann, wenn etwas mit deiner Pflanze nicht stimmt, wird der Onlinedienst [make.com](https://www.make.com) verwendet. Hier wird erklärt, wie du dir dort einen Account anlegen und einrichten kannst.

> [!TIP]
> Du musst alle Schritte dieser Seite von oben nach unten durcharbeiten mit einer Ausnahme: wenn du per Mail informiert werden möchtest kannst du [[Benachrichtigung über Telegram einrichten|Webhook#benachrichtigung-%C3%BCber-telegram-einrichten]] weglassen und wenn du per Telegram informiert werden möchtest kannst du [[Benachrichtigung über E-Mail einrichten|Webhook#benachrichtigung-%C3%BCber-e-mail-einrichten]] weglassen.

> [!TIP]
> Wenn du rechts auf `Pages` klickst wird dir ein Inhaltsverzeichnis dieser Seite eingeblendet.

# Erstellen des make.com Accounts

- gehe auf [make.com](https://www.make.com) und klicke auf `Get started free`
- melde dich mit deinem Google, Facebook oder Github Account an bzw. erstelle dir einen neuen Account mit einer Emailadresse
- nach dem Erstellen des Accounts werden dir einige Fragen gestellt, z.B. nach deinem Beruf. Beantworte sie irgendwie, es ist egal.
- das Passwort für den make.com-Account solltest du dir notieren, damit du später Anpassungen vornehmen kannst falls das notwendig ist.

# Benachrichtigung über E-Mail einrichten

## E-Mail-Szenario importieren

- lade die [Dokumentation/make.com Vorlagen/Pflanzensensor_Mail.json](https://github.com/Fabmobil/Pflanzensensor/raw/main/Dokumentation/make.com%20Vorlagen/Pflanzensensor_Mail.json)-Datei mit einem Rechtsklick auf den Link und dem Auswählen von `Ziel speichern unter...` herunter und speichere sie auf deinem PC, z.B. im Downloads-Ordner
- Gehe auf der make.com Seite im Menü Links zu "Scenarios" und wähle `+ Create a new scenario`: 
![image](https://github.com/user-attachments/assets/dc516ec8-3396-4c23-80b7-664b59ee89a6)
- klicke unten bei `Controls` auf die `...` und wähle `Import Blueprint`: 
![image](https://github.com/user-attachments/assets/f400f7c8-84fb-4a2b-845c-e79520ad1529)
- wähle die eben heruntergeladene `Pflanzensensor_Mail.json`-Datei aus

## E-Mail-Szenario anpassen

- klicke ganz links im Ablaufdiagramm auf `Webhooks` und dort auf `Create a webhook`: 
![image](https://github.com/user-attachments/assets/7cadd55e-d346-4078-931d-3b1ea08b0faf)
- gib dem Webhook einen Namen. Die `IP Restrictions` können leer bleiben
- Klicke auf `Copy address to clipboard`. In deiner Zwischenablage sollte jetzt ein Link liegen der ungefähr so aussieht: `https://hook.eu2.make.com/slsbftpr1mtihv07mbp3ab2w3uv664aa`
  - der Teil hinter `https://hook.eu2.make.com` (also in diesem Beispiel `/slsbftpr1mtihv07mbp3ab2w3uv664aa`) ist der Teil, der in deiner [Passwoerter.h-Datei](https://github.com/Fabmobil/Pflanzensensor/blob/c00b721a5abe333f02ff9c1043dade9422e3dc47/Pflanzensensor/passwoerter_Beispiel.h#L11) als `webhookPfad`-Variable eingetragen werden muss. Dazu öffnest du das Pflanzensensor-Projekt in deiner Arduino IDE, suchst oben in der Leiste die passwoerter.h - Datei aus und änderst sie dort.
- klicke ganz rechts auf eins der `Email`-Module und dann auf `Create a connection`. Folgende Einstellungen musst du setzen:
  - `Connection type`: `Others (SMTP)`
  - `Connection name`: ein dir sinnvoll erscheinender Name für die Verbindung
  - `Email provider`: `Other`
  - `Email address`: deine eigene Mailadresse bzw. während des Workshops im Fabmobil: `pflanzensensor@fabmobil.org`
  - `Your full name`: der Name, der in den EMails als Absender stehen soll
  - `SMTP server`: die URL des SMTP Servers deines Emailanbieters bzw. während des Workshops im Fabmobil: `smtp.datenkollektiv.net`
  - `Port`: der Port des SMTP Servers deines Anbieters bzw. während des Workshops im Fabmobil: `587`
  - `Use a secure connection (TLS)`: `Yes`
  - `Use explizit TLS`: `Yes`
  - `User name`: die Mailadresse, die du verwenden möchtest bzw. während des Workshops im Fabmobil: `pflanzensensor@fabmobil.org`
  - `Password`: das Passwort für deinen Mailaccount. Während des Workshops im Fabmobil verraten dir das deine WorkshopleiterInnen
  - so in etwa sieht das dann aus: 
![image](https://github.com/user-attachments/assets/662824a3-5682-4406-a5a7-e4ddc6868b2e)
- jetzt musst du die Adresse unter `To`, `Email address 1` anpassen und die Mailadresse eintragen, unter der du benachrichtigt werden möchtest
- Am Ende bestätigst du mit klick auf `OK` unten rechts.
- öffne nacheinander die anderen drei EMail Module und stelle folgendes ein:
  - unter `Connection` wählst du deine gerade eingerichtete SMTP Verbindung aus
  - unter `Email address 1` trägst du die Mailadresse ein, unter der du benachrichtigt werden möchtest
  - bestätige mit einem klick auf `OK` unten rechts
- die Konfiguration ist jetzt fertig. Speichere sie mit einem Klick auf den Speichern Knopf in der `CONTROLS` Leiste unten: 
![image](https://github.com/user-attachments/assets/e69d2ca0-c410-48ff-b1cb-964e13339117)
- jetzt musst du das Szenario noch aktivieren in dem du den Schalter unter `SCHEDULING` aktivierst: 
![image](https://github.com/user-attachments/assets/d4098fef-deb7-4a1c-9819-cb93f11342bf)

# Benachrichtigung über Telegram einrichten

## Telegram Szenario importieren

- lade die [Dokumentation/make.com Vorlagen/Pflanzensensor_Telegram.json](https://github.com/Fabmobil/Pflanzensensor/raw/main/Dokumentation/make.com%20Vorlagen/Pflanzensensor_Telegram.json)-Datei mit einem Rechtsklick auf den Link und dem Auswählen von `Ziel speichern unter...` herunter und speichere sie auf deinem PC, z.B. im Downloads-Ordner
- Gehe auf der make.com Seite im Menü Links zu "Scenarios" und wähle `+ Create a new scenario`: 
![image](https://github.com/user-attachments/assets/dc516ec8-3396-4c23-80b7-664b59ee89a6)
- klicke unten bei `Controls` auf die `...` und wähle `Import Blueprint`: 
![image](https://github.com/user-attachments/assets/f400f7c8-84fb-4a2b-845c-e79520ad1529)
- wähle die eben heruntergeladene `Pflanzensensor_Telegram.json`-Datei aus

## Telegram Szenario anpassen

- klicke ganz links im Ablaufdiagramm auf `Webhooks` und dort auf `Create a webhook`: 
![image](https://github.com/user-attachments/assets/44243d69-89cc-4ad4-867d-8d4331a7ab47)
- gib dem Webhook einen Namen. Die `IP Restrictions` können leer bleiben
- Klicke auf `Copy address to clipboard`. In deiner Zwischenablage sollte jetzt ein Link liegen der ungefähr so aussieht: `https://hook.eu2.make.com/slsbftpr1mtihv07mbp3ab2w3uv664aa`
  - der Teil hinter `https://hook.eu2.make.com` (also in diesem Beispiel `/slsbftpr1mtihv07mbp3ab2w3uv664aa`) ist der Teil, der in deiner [Passwoerter.h-Datei](https://github.com/Fabmobil/Pflanzensensor/blob/c00b721a5abe333f02ff9c1043dade9422e3dc47/Pflanzensensor/passwoerter_Beispiel.h#L11) als `webhookPfad`-Variable eingetragen werden muss
- Öffne Telegram und schreibe @FabmobilPflanzensensorBot an
- Öffne https://api.telegram.org/bot6493488837:AAFbrlw3zkzUF3gYJQw0_Y-BsN8rMKbbzPc/getUpdates in deinem Browser und lies die ID des Chats ab: 
![image](https://github.com/user-attachments/assets/ed9fb7be-96c3-485c-b607-87b9a21f1da1)
- Öffne nacheinander alle vier `Telegram Bot`-Module und
  - setze die `Connection` auf `Pflanzensensorbot`
  - trage die Chat-ID, die du eben herausgefunden hast, bei `Chat ID` ein
  - bestätige mit `OK` unten rechts.
  - ![image](https://github.com/user-attachments/assets/18226606-540c-45c1-b728-a49aec6a039e)
- die Konfiguration ist jetzt fertig. Speichere sie mit einem Klick auf den Speichern Knopf in der `CONTROLS` Leiste unten: 
![image](https://github.com/user-attachments/assets/e69d2ca0-c410-48ff-b1cb-964e13339117)
- jetzt musst du das Szenario noch aktivieren in dem du den Schalter unter `SCHEDULING` aktivierst: 
![image](https://github.com/user-attachments/assets/d4098fef-deb7-4a1c-9819-cb93f11342bf)

# KeepAlive Szenario einrichten

> [!NOTE]
> make.com deaktiviert deine Webhooks automatisch wenn einige Tage keine Daten angekommen sind. Damit deine Benachrichtigung auch noch funktioniert, wenn du den Pflanzensensor länger nicht am Strom hattest, gibt es das KeepAlive Szenario. Es schickt 1x am Tag Pseudodaten an den Webhook, so dass dieser niemals deaktiviert wird.

- Gehe im Menü links zu `Webhooks` und kopiere die URL des Webhooks, den du für dein Benachrichtungsszenario erstellt hast: 
![image](https://github.com/user-attachments/assets/f844eec0-7a20-4b55-a94f-80f00553f0b1)
- Gehe nun im Menü links zu "Scenarios" und wähle `+ Create a new scenario`: 
![image](https://github.com/user-attachments/assets/dc516ec8-3396-4c23-80b7-664b59ee89a6)
- klicke unten bei `Controls` auf die `...` und wähle `Import Blueprint`: 
![image](https://github.com/user-attachments/assets/f400f7c8-84fb-4a2b-845c-e79520ad1529)
- wähle die [Dokumentation/make.com Vorlagen/Pflanzensensor_KeepAlive.json](https://github.com/Fabmobil/Pflanzensensor/raw/main/Dokumentation/make.com%20Vorlagen/Pflanzensensor_KeepAlive.json)-Datei aus dem Repository und importiere sie
- klicke auf das HTTP-Modul und füge die vorhin kopierte Webhook-URL unter `URL` ein: 
![image](https://github.com/user-attachments/assets/a893edc5-f288-4752-bb7b-d17318e3a173)
- bestätige duch klicken auf `OK` unten rechts
- klicke auf `Every 15 minutes` in der `SCHEDULING` Leiste unten links. Setze die Einstellung von `Run szenario` auf `Every day` und eine beliebige Uhrzeit. Bestätige durch klicken auf `OK` unten rechts: ![image](https://github.com/user-attachments/assets/4ef698ca-b71b-47c0-9cff-62c0643bc362)
- die Konfiguration ist jetzt fertig. Speichere sie mit einem Klick auf den Speichern Knopf in der `CONTROLS` Leiste unten: 
![image](https://github.com/user-attachments/assets/e69d2ca0-c410-48ff-b1cb-964e13339117)
- jetzt musst du das Szenario noch aktivieren in dem du den Schalter unter `SCHEDULING` aktivierst: 
![image](https://github.com/user-attachments/assets/d4098fef-deb7-4a1c-9819-cb93f11342bf)

# Szenario testen

- stelle sicher, dass die `webhookPfad`-Variable in deiner `Passwoerter.h`-Datei richtig gesetzt ist
- stelle sicher, dass das [Webhook-Modul](https://github.com/Fabmobil/Pflanzensensor/blob/c00b721a5abe333f02ff9c1043dade9422e3dc47/Pflanzensensor/Configuration.h#L21) in der [Configuration.h-Datei](https://github.com/Fabmobil/Pflanzensensor/blob/main/Pflanzensensor/Configuration.h) deines Pflanzensensors auf `true` gesetzt ist
- eventuell willst du die [webhookFrequenz](https://github.com/Fabmobil/Pflanzensensor/blob/c00b721a5abe333f02ff9c1043dade9422e3dc47/Pflanzensensor/Configuration.h#L99)- und [webhookPingFrequenz](https://github.com/Fabmobil/Pflanzensensor/blob/c00b721a5abe333f02ff9c1043dade9422e3dc47/Pflanzensensor/Configuration.h#L100)-Variablen noch anpassen
- [[Kompiliere den Quellcode und spiele ihn auf deinen Pflanzensensor|Update]]
- nachdem der Pflanzensensor angeschalten wurde solltest du eine entsprechende Nachricht empfangen: 
![image](https://github.com/user-attachments/assets/79047f18-41f2-424b-b4cc-068bf70f8d22)

> [!TIP]
> Wenn du eine solche Nachricht bekommen hast, sollte dein Pflanzensensor richtig eingrichtet sein damit er dir Nachrichten schicken kann. Falls du Dinge testen möchtest und nicht warten willst, bis `webhookFrequenz` bzw. `webhookPingFrequenz` abgelaufen ist, kannst du auch manuell eine Benachrichtigung auslösen. Wie das geht, steht hier unten drunter.

## manuelles Testen mit CURL

- mit dem Linux und MacOS Kommandozeilenprogramm [curl](https://curl.se/) kannst du eine Testnachricht an den webhook schicken (Achtung! Webhook-URL muss angepasst werden!):
```
curl -X POST https://hook.eu2.make.com/URL_HIER_ANPASSEN -H "Content-Type: application/json" -d '[
    {
        "gruen": [
            {
                "name": "Lufttemperatur",
                "wert": 28,
                "einheit": "°C"
            }
        ],
        "gelb": [
            {
                "name": "Luftfeuchte",
                "wert": 47,
                "einheit": "%"
            }
        ],
        "rot": [
            {
                "name": "Bodenfeuchte",
                "wert": 11,
                "einheit": "%"
            },
            {
                "name": "Helligkeit",
                "wert": 2,
                "einheit": "%"
            },
            {
                "name": "Kleine Pflanze",
                "wert": 172,
                "einheit": "%"
            },
            {
                "name": "Große Pflanze",
                "wert": 173,
                "einheit": "%"
            }
        ],
        "status": "OK",
        "alarmfrequenz": 8,
        "pingfrequenz": 3
    }
]'
```

## manuelles Testen mit Windows Powershell

Unter Microsoft Windows kannst du folgendes Powershellskript verwenden um den Webhook manuell zu testen (Achtung: URL muss angepasst werden!):
```
$uri = "https://hook.eu2.make.com/URL_HIER_ANPASSEN"

$headers = @{
    "Content-Type" = "application/json"
}

$body = @"
[
    {
        "gruen": [
            {
                "name": "Lufttemperatur",
                "wert": 28,
                "einheit": "°C"
            }
        ],
        "gelb": [
            {
                "name": "Luftfeuchte",
                "wert": 47,
                "einheit": "%"
            }
        ],
        "rot": [
            {
                "name": "Bodenfeuchte",
                "wert": 11,
                "einheit": "%"
            },
            {
                "name": "Helligkeit",
                "wert": 2,
                "einheit": "%"
            },
            {
                "name": "Kleine Pflanze",
                "wert": 172,
                "einheit": "%"
            },
            {
                "name": "Große Pflanze",
                "wert": 173,
                "einheit": "%"
            }
        ],
        "status": "OK",
        "alarmfrequenz": 8,
        "pingfrequenz": 3
    }
]
"@

$response = Invoke-RestMethod -Uri $uri -Method Post -Headers $headers -Body $body

Write-Output $response
``` 
- dieses Skript unter dem Namen `pflanzensensor_test.ps1` abspeichern 
- eine Powershell öffnen, in das Verzeichnis mit dem Skript wechseln und dieses ausführen: `.\pflanzensensor_test.ps1`
- falls es zu einer Fehlermeldung bezüglich der Ausführungsrichtlinie kommt, muss möglicherweise die Ausführungsrichtlinie für das aktuelle PowerShell-Fenster geändert werden: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`