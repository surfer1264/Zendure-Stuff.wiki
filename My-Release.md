# Grundlage
[Z-HA Integration](https://github.com/Zendure/Zendure-HA)

liefert alle nötigen Sensoren und Steuerungselemente. Man braucht keine **Zendure-APP** mehr. Was für eine Erleichterung

# Statistik
<img width="858" height="438" alt="image" src="https://github.com/user-attachments/assets/f9834c1d-50ce-42d4-81b3-2773bd36959b" />

natürlich mit Zahlen-Daten-Fakten



# Meine Konfiguration
![image](https://github.com/user-attachments/assets/d2eb6f8b-3f55-464b-98dd-d3b3cc12ae11)

# Reglermodi
- P - Regler (Verstärkung frei konfigurierbar)
- Sollwert frei wählbar (mehr Nulleinspeisung oder mehr Nullbezug)
- Hysterese frei wählbar (Regelbereich) 
- maximale Einspeisegrenze dynamisch frei wählbar (quasi Akkupriomodus ordnet sich der Regelung unter)
- minimale Einspeisegrenze festlegbar

# Reglerausgänge/-aktoren
konfigurierbar für  User mit HA tauglichen Wechselrichtern

- EZ1 (Absolute Ansteuerung) (lokale Ansteuerung): geeignet für User mit APSystem EZ1
- HMS (relative Ansteuerung) (lokale Ansteuerung): geeignet für User mit Hoymiles HMS/HM

oder Nutzung der Z-HA Integration
- MAN (Regelung über die Manuelle Leistungssteuerung): geeignet für Hyper&Co

Smarte Leistungssteuerung der Z-HA-Integration auch onthefly aktivierbar (disabled alle anderen Modi)

Smartmeter (hier Shelly3EM Pro) wird lokal ausgelesen!


# Zendure Hub
muss im Basismodus laufen (ohne aktivierte Energiepläne), Outputlimit auf MAX (oder gewünschten Wert) setzen

# Regelschema

[Schema](https://raw.githubusercontent.com/surfer1264/Zendure-Stuff/main/Schema%20HARegelung.jpg)

# Doku
[Doku](https://github.com/surfer1264/Zendure-Stuff/wiki/Regelung-zur-Nulleinspeisung-Nullbezug)
[Einrichtungs-Doku](https://github.com/surfer1264/Zendure-Stuff/wiki/Installationshinweise-zur-HA‐Regelung)