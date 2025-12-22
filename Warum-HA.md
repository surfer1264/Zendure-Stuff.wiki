**Warum könnte Home Assistent für mich interessant sein?**

# Grundlage
**Antwort1**: Weil es ein gute Zendure Integration gibt

[Z-HA Integration](https://github.com/Zendure/Zendure-HA)

Diese liefert alle nötigen Sensoren und Steuerungselemente. Man braucht keine **Zendure-APP** mehr. Was für eine Erleichterung!

# Statistik

**Antwort2**: Weil es keine bessere Statistik gibt. Meine Favoriten-Darstellung ist:

<img height="438" alt="image" src="https://github.com/user-attachments/assets/f9834c1d-50ce-42d4-81b3-2773bd36959b" />

natürlich mit Zahlen-Daten-Fakten unterlegt!

# Flexibilität

**Antwort3**: Weil es Euch die Möglichkeit gibt in die Welt der Steuerung und Regelung selbst einzutauchen und exakt Eure Bedürfnisse zu bedienen.

**Antwort4**: Weil man leicht und smart reinwachsen kann. Man startet mit dem Monitoring und später will man mehr

<img height="438" alt="image" src="https://github.com/user-attachments/assets/4b3ea7cb-81c7-48cc-b305-bb563b836109" />


## Meine  Konfiguration

Ich habe mit HA auf Basis der Z-HA Integration ein eigenes Reglersystem erstellt, das ich auf meinem GitHub Account teile:

![image](https://github.com/user-attachments/assets/d2eb6f8b-3f55-464b-98dd-d3b3cc12ae11)

### Doku

Hier reinlesen:

[Doku](https://github.com/surfer1264/Zendure-Stuff/wiki/Regelung-zur-Nulleinspeisung-Nullbezug)

[Einrichtungs-Doku](https://github.com/surfer1264/Zendure-Stuff/wiki/Installationshinweise-zur-HA‐Regelung)

### Reglermodi
- P - Regler (Verstärkung frei konfigurierbar)
- Sollwert frei wählbar (mehr Nulleinspeisung oder mehr Nullbezug)
- Hysterese frei wählbar (Regelbereich) 
- maximale Einspeisegrenze dynamisch frei wählbar (quasi Akkupriomodus ordnet sich der Regelung unter)
- minimale Einspeisegrenze festlegbar

### Reglerausgänge/-aktoren
konfigurierbar für  User mit HA tauglichen Wechselrichtern

- EZ1 (Absolute Ansteuerung) (lokale Ansteuerung): geeignet für User mit APSystem EZ1
- HMS (relative Ansteuerung) (lokale Ansteuerung): geeignet für User mit Hoymiles HMS/HM

oder Nutzung der Z-HA Integration
- MAN (Regelung über die Manuelle Leistungssteuerung): geeignet für Hyper&Co

- Smarte Leistungssteuerung der Z-HA-Integration auch on the fly aktivierbar (disabled alle anderen Modi)

# Start?

[HA Green](https://www.home-assistant.io/green)

oder [HA in Virtual Box](https://www.home-assistant.io/installation/alternative)