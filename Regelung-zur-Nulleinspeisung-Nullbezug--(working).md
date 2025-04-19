# Disclaimer
**Work in Progress**

Folgende Implementierung zeigt eine Reglerimplementierung, die sehr genau und zeitnah einen gewünschten Energiebedarf bereitstellt. Je nach Konfiguration ist diese als Nulleinspeisung oder Nullbezug einsetzbar.

**Use at your own risk!**

Die folgende Beschreibung richtet sich an Kenner und Nutzer vom HomeAssistent.

# Funktion des Reglers
Die Implementierung kombiniert 
- eine intelligente Regelung mit frei wählbarem Sollwert mit
- einer konfigurierbaren Hysterese und mit
- einer konfigurierbaren Einspeisebegrenzung (Akkupriorität)

**Vergleich mit den Zendurefunktionen**
|Funktion|Zendure|mein HA Regler|
|---|---|---|
Grundeinspeisung einstellbar|Ja, entspricht Basismodus, Grundeinstellung, | Ja|
|frei wählbarer Sollwert für Regelung|Nein|Ja, -20W..+20W|
|Nulleinspeisung|Ja, vergleichbar mit SmartCT, bleibt allerdings immmer 20..30W unter dem Nullwert|Ja, durch Einstellung des Sollwertes auf +20W|
|Regelung auf Null|Nein|Ja|
|Nullbezug|Nein|Ja, durch Einstellung des Sollwertes auf -20W|
|Hysterese einstellbar|Nein|Ja, 5...20W, Hiermit entsteht ein Regelbereich|
|Geschwindigkeit|Hub1200/Hub2000 sehr langsam|sofort, <3..5 Sekunden, je nach Taktung|
|Übreschusspriorisierung|Ja, Akkuprioritätsmodus, allerdings nur mit festem Einspeisewert (100W)|Ja, Einspeisegrenze beliebig wählbar, der Regler arbeitet unterhalb dieser Grenze weiter auf den Sollwert|

# Benutzung
![image](https://github.com/user-attachments/assets/cbd57b45-e5de-4d05-92e3-a6ac8ae4a3e6)

* Der Regelalgorithmus kann aktiviert/deaktiviert werden.
* Der Regler kann nach oben begrenzt werden. Anforderungen oberhalb des Grenzwertes werden beschnitten, unterhalb des Grenzwertes exakt nach Bedarf ausgeregelt. Ist der Regler deaktiviert, entspricht die Einspeisebegrenzung exakt dem Einspeisewert.
* Sollwert, definiert den anzustrebenden Sollwert
  * +20W, strebt eine Nulleinspeisung an
  * 0W
  * -20W, strebt einen Nullbezug an

# Installation
## Vorbereitung
### Hilfs-Sensoren anlegen

|Sensorname|Entität|typ|
|---|---|---|
|Regler aktiv|input_boolean.regler_aktiv|Boolsche EIngabe, Schalter|
|Regler Hysterese|input_number.regler_hysterese|Zahlenwert-Eingabe|
|Regler maximale Einspeisung|input_number.regler_maximale_einspeisung|Zahlenwert-Eingabe|
|Regler Sollwert|input_number.regler_sollwert|Zahlenwert-Eingabe|

### Verwendete (notwendige) Sensoren

### Dashboard einrichten

### NodeRed-Flows einrichten

### Konfiguration