# Disclaimer
**Work in Progress**
Folgende Implementierung zeigt eine Reglerimplementierung, die sehr genau und zeitnah einen gewünschten Energiebedarf bereitstellt. Je nach Konfiguration ist diese als Nulleinspeisung oder Nullbezug einsetzbar.

**Use at your own risk!**

Die folgende Beschreibung richtet sich an Kenner und Nutzer vom HomeAssistent.

# Funktion des Reglers

|Funktion|Zendure|mein Regler|
|---|---|---|
|Sollwert einstellbar|Ja, Basismodus, Grundeinstellung| Ja|
|frei wählbarer Sollwert|Nein|Ja, -20W..+20W|
|Nulleinspeisung|Ja, SmartCT, bleibt allerdings immmer 20..30W unter dem Nullwert|Ja, durch Einstellung des Sollwertes auf +20W|
|Nullbezug|Nein|Ja, durch Einstellung des Sollwertes auf -20W|
|Hysterese einstellbar|Nein|Ja, 5...20W|
|Geschwindigkeit|Hub1200/Hub2000 sehr langsam|sofort, <3..5 Sekunden, je nach Taktung|



# Benutzung

# Installation
## Vorbereitung
### Sensoren anlegen

### Dashboard einrichten

### NodeRed-Flows einrichten

### Konfiguration