# Einrichten des make.com Accounts

Damit der Pflanzensensor dir per Email oder Telegramnachricht Bescheid geben kann, wenn etwas mit deiner Pflanze nicht stimmt, wird der Onlinedienst [https://www.make.com](make.com) verwendet. Hier wird erklärt, wie du dir dort einen Account anlegen und einrichten kannst.

## Erstellen des make.com Accounts

- gehe auf [https://www.make.com](make.com) und klicke auf `Get started free`
- melde dich mit deinem Google, Facebook oder Github Account an bzw. erstelle dir einen neuen Account mit einer Emailadresse

## Benachrichtigung über E-Mail einrichten

### E-Mail-Szenario importieren

- Gehe im Menü Links zu "Scenarios" und wähle `+ Create a new scenario`: 
![image](https://github.com/user-attachments/assets/dc516ec8-3396-4c23-80b7-664b59ee89a6)
- klicke unten bei `Controls` auf die `...` und wähle `Import Blueprint`: 
![image](https://github.com/user-attachments/assets/f400f7c8-84fb-4a2b-845c-e79520ad1529)
- wähle die [Dokumentation/make.com Vorlagen/Pflanzensensor_Mail.json](https://github.com/Fabmobil/Pflanzensensor/raw/main/Dokumentation/make.com%20Vorlagen/Pflanzensensor_Mail.json)-Datei aus dem Repository und importiere sie

### E-Mail-Szenario anpassen

- klicke ganz links im Ablaufdiagramm auf `Webhooks` und dort auf `Create a webhook`: 
![image](https://github.com/user-attachments/assets/e2b15d01-cc4a-4544-9967-75de036d1aa2)
- gib dem Webhook einen Namen. Die `IP Restrictions` können leer bleiben
- Klicke auf `Copy address to clipboard`. In deiner Zwischenablage sollte jetzt ein Link liegen der ungefähr so aussieht: `https://hook.eu2.make.com/slsbftpr1mtihv07mbp3ab2w3uv664aa`
  - der Teil hinter `https://hook.eu2.make.com` (also in diesem Beispiel `/slsbftpr1mtihv07mbp3ab2w3uv664aa`) ist der Teil, der in deiner [Passwoerter.h-Datei](https://github.com/Fabmobil/Pflanzensensor/blob/c00b721a5abe333f02ff9c1043dade9422e3dc47/Pflanzensensor/passwoerter_Beispiel.h#L11) als `webhookPfad`-Variable eingetragen werden muss

## Benachrichtigung über Telegram einrichten

### Telegram Szenario importieren

- Gehe im Menü Links zu "Scenarios" und wähle `+ Create a new scenario`: 
![image](https://github.com/user-attachments/assets/dc516ec8-3396-4c23-80b7-664b59ee89a6)
- klicke unten bei `Controls` auf die `...` und wähle `Import Blueprint`: 
![image](https://github.com/user-attachments/assets/f400f7c8-84fb-4a2b-845c-e79520ad1529)
- wähle die [Dokumentation/make.com Vorlagen/Pflanzensensor_Telegram.json](https://github.com/Fabmobil/Pflanzensensor/raw/main/Dokumentation/make.com%20Vorlagen/Pflanzensensor_Telegram.json)-Datei aus dem Repository und importiere sie

### Telegram Szenario anpassen

- klicke ganz links im Ablaufdiagramm auf `Webhooks` und dort auf `Create a webhook`: 
![image](https://github.com/user-attachments/assets/44243d69-89cc-4ad4-867d-8d4331a7ab47)
- gib dem Webhook einen Namen. Die `IP Restrictions` können leer bleiben
- Klicke auf `Copy address to clipboard`. In deiner Zwischenablage sollte jetzt ein Link liegen der ungefähr so aussieht: `https://hook.eu2.make.com/slsbftpr1mtihv07mbp3ab2w3uv664aa`
  - der Teil hinter `https://hook.eu2.make.com` (also in diesem Beispiel `/slsbftpr1mtihv07mbp3ab2w3uv664aa`) ist der Teil, der in deiner [Passwoerter.h-Datei](https://github.com/Fabmobil/Pflanzensensor/blob/c00b721a5abe333f02ff9c1043dade9422e3dc47/Pflanzensensor/passwoerter_Beispiel.h#L11) als `webhookPfad`-Variable eingetragen werden muss
- @FabmobilPflanzensensorBot anschreiben
- ID unter https://api.telegram.org/bot6493488837:AAFbrlw3zkzUF3gYJQw0_Y-BsN8rMKbbzPc/getUpdates ablesen: 
![image](https://github.com/user-attachments/assets/ed9fb7be-96c3-485c-b607-87b9a21f1da1)
