# Meine Konfiguration
![image](https://github.com/user-attachments/assets/d2eb6f8b-3f55-464b-98dd-d3b3cc12ae11)

# Reglermodi
- P
- PI (experimentell)
- PID (experimentell)

- Sollwert frei wählbar
- Hysterese frei wählbar
- maximale Einspeisegrenze dynamisch frei wählbar (quasi Akkupriomodus ordnet sich der Regelung unter)
- minimale Einspeisegrenze festlegbar

# Reglerausgänge/-aktoren
konfigurierbar

- EZ1 (Absolute Ansteuerung) (lokale Ansteuerung): geeignet für APSystem EZ1
- HMS (relative Ansteuerung) (lokale Ansteuerung): geeignet für Hoymiles HMS/HM
- MAN (Regelung über Manuelle Leistungssteuerung der FireSon-Integration): geeignet auch für Hyper&Co

Smarte Leistungssteuerung der FireSon-Integration aktivierbar (disabled alle anderen Modi)

Reglerausgänge (Sensornamen) sind als Flowvariablen hinterlegbar/konfigurierbar!

Smartmeter (hier Shelly3EM Pro) wird lokal ausgelesen!

benötigte Helfervariablen sind als Datei kopierbar (Übernahme in configuration.yaml)!

ein Dashboard ist vorbereitet und angelegt!

<img width="1175" height="724" alt="image" src="https://github.com/user-attachments/assets/dce0ce45-e983-4920-a28f-c25d7a5e42ef" />


# Zendure Hub
muss im Basismodus laufen (ohne aktivierte Energiepläne), Outputlimit auf MAX (oder gewünschten Wert) setzen

# Regelschema

[Schema](https://raw.githubusercontent.com/surfer1264/Zendure-Stuff/main/Schema%20HARegelung.jpg)

# Doku
[Doku](https://github.com/surfer1264/Zendure-Stuff/wiki/Regelung-zur-Nulleinspeisung-Nullbezug)
[Einrichtungs-Doku](https://github.com/surfer1264/Zendure-Stuff/wiki/Installationshinweise-zur-HA‐Regelung)