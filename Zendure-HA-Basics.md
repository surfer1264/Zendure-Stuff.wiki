Zendure HA ist die *offizielle* unterstützte Home Assistent Integration von Zendure

Viele haben diese bereits im Einsatz.
Manche starten ihr Abenteuer mit Home Assistent wegen Z-HA.
Z-HA ist eine sehr komplexe HA Integration und die Dokumentation ist leider nur rudimentär.
Daher werden bei der Inbetriebnahme gerne wichtige Aspekte übersehen.

Ich versuche hier ein paar Basics und Einblicke mitzugeben.

# Hintergrund
Z-HA ist ein OpenSource Projekt und kann über den HACS-Store im HA geladen werden.

https://github.com/Zendure/Zendure-HA

# Was ist Z-HA?

Der Anspruch ist sehr vielfältig
- Monitoring Plattform (Nur Lesen aller Daten)
- Hubs steuern/konfigurieren (Entladegrenzen einstellen, etc.)
- komplette Regelung übernehmen
- Regelung aller Hubs (von SF1200 bis SF2400Pro) eines Haushaltes unter Berücksichtigung der untersch. Akkukonfigurationen

https://github.com/surfer1264/Zendure-Stuff/wiki/Leistungsverteilung-mit-Z%E2%80%90HA

Und

https://github.com/Zendure/Zendure-HA/wiki/Power-distribution-strategy


# Installation

https://github.com/surfer1264/Zendure-Stuff/wiki/Install-Zendure-HA

Nach der Installation findet Ihr 2 plus X neue Geräte im HA.

- Zendure Manager
- Hub (Kopfgerät)
- Akku 1
- Akku 2
- Etc.

# Betriebsmodus 

## Monitoring Plattform

*Ihr wollt nur die Daten Eurer Geräte sehen, dann seit Ihr hier schon fertig, wenn die Installation erfolgreich verlaufen ist.*

## Steuerungs- und Regelungsfunktion

*Ihr wollt die Regelungs- und Steuerungsfunktionen von Z-HA nutzen.*

Hier gibt es zwei **Stolperfallen**.

1. Auf der Seite des *Hub (Kopfgerät)* unbedingt eine **Sicherungsgruppe** auswählen.
Hiermit legt Ihr fest, nach welchen regionalen Regelungen die Z-HA Regelung arbeiten soll.
Eine *Sicherungsgruppe max. 800W* steht z.B. für die klassische Anbindung eines BKW in Deutschland

https://github.com/Zendure/Zendure-HA/wiki/Fuse-Group

2. Wenn Z-HA Steuerungs- und Regelungsfunktionen übernehmen soll, dann müssen solche Funktionen wie HEMS & Co (Smart CT, etc.), OpenDTU…. **deaktiviert** werden. Das wird oft vergessen.


Keine Stolperfalle aber Pflicht für die Regelung: ein Smartmeter Eurer Wahl, der über Sensoren im HA verfügt. ZHA fragt eingangs nach einem P1 Sensor. Das ist der relevante Powersensor Eures Smartmeters, an dem sich die Regelung orientiert.


## Zendure Manager 

…bietet diverse Modis

* Smarte Leistungsregelung
* Manuelle Leistungsregelung
* Smartes Laden
* Smartes Entladen

### Smarte Leistungssteuerung

Eine Regelung auf den Sollwert Null. Hier gibt es keine Einflussmöglichkeiten (Alternative zu Smart CT)

Um einen Sollwert vorgeben zu können, kann man sich mit einem [virtuellen P1-Sensor](https://github.com/surfer1264/Zendure-Stuff/wiki/Virtueller-P1‐Sensor) behelfen.

### Manuelle Leistungsregelung

Durch Vorgabe eines positiven (_Entladen_) oder negativen (_Laden_) Wertes, kann das Laden oder Entladen angesteuert werden.
Ich steuere mit meinem eigenen in NodeRed programmierten Regelwerk genau diesen Aktor an. Z-HA ist quasi meine Wechselrichteransteuerung. Mein Hub macht exakt das, was ich ihm vorgebe!

### Smartes Laden / Entladen

- Smartes Entladen

wie „Smart“, jedoch Überschuss-Laden deaktiviert 

- Smartes Laden

wie „Smart“, jedoch ohne Null-Einspeisung/0-W-System und nur mit Überschuss-Laden aktiv


# Cloud versus Local

Z-HA ist geeignet die Hubs lokal zu betreiben


## MQTT basiert

SF1200, SF2000, Hyper,

Die Hubs haben keinen Zugang zur Cloud mehr, die Zendure App verliert Ihre Funktion, die Hubs sind in vollständiger Kontrolle von Z-HA. Man kann zwischen Cloud und Local wechseln.

**Achtung**: Das ist eine Expertenfunktion, man sollte hier wissen was man tut. Meint: hinreichend gute Erfahrung mit den Betriebsmodus des Hub, hinreichend Erfahrung im Betrieb von Home Assistent. 

**Achtung**: HA muss Bluetooth-fähig sein.

## zenSDK basiert

Alle System ab SF800 und neuer bis SF2400Pro

Hier erfolgt in ZHA die Umschaltung, sehr einfach und sicher. MQTT und Bluetooth ist nicht erforderlich. Die App kann weiter benutzt werden.



## Dashboard

Design your own Dashboard

<img width="900" alt="image" src="https://github.com/user-attachments/assets/7c5cef85-cc5f-4d17-a32c-32fde8065e11" />






