# Disclaimer
**Work in Progress**
Folgende Implementierung zeigt eine Reglerimplementierung, die sehr genau und zeitnah einen gewünschten Energiebedarf bereitstellt. Je nach Konfiguration ist diese als Nulleinspeisung oder Nullbezug einsetzbar.

**Use at your own risk!**

Die folgende Beschreibung richtet sich an Kenner und Nutzer vom HomeAssistent.

# Funktion des Reglers
Die Implementierung kombiniert 
- eine intelligente Regelung mit frei wählbarem Sollwert
- einer Hysteres
- einer Einspeisebegrenzung (Akkupriorität)

**Vergleich mit den Zendurefunktionen**
|Funktion|Zendure|mein Regler|
|---|---|---|
|Grundeinspeisung einstellbar|Ja, entspricht Basismodus, Grundeinstellung, | Ja|
|frei wählbarer Sollwert für Regelung|Nein|Ja, -20W..+20W|
|Nulleinspeisung|Ja, vergleichbar mit SmartCT, bleibt allerdings immmer 20..30W unter dem Nullwert|Ja, durch Einstellung des Sollwertes auf +20W|
|Nullbezug|Nein|Ja, durch Einstellung des Sollwertes auf -20W|
|Hysterese einstellbar|Nein|Ja, 5...20W, Hiermit entsteht ein Regelbereich|
|Geschwindigkeit|Hub1200/Hub2000 sehr langsam|sofort, <3..5 Sekunden, je nach Taktung|
|Übreschusspriorisierung|Ja, Akkuprioritätsmodus, allerdings nur mit festem Einspeisewert (100W)|Ja, Einspeisegrenze beliebig wählbar, der Regler arbeitet unterhalb dieser Grenze weiter auf den Sollwert|




# Benutzung

# Installation
## Vorbereitung
### Sensoren anlegen

### Dashboard einrichten

### NodeRed-Flows einrichten

### Konfiguration