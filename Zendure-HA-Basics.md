Zendure HA ist die *offizielle* Home Assistent Integration von Zendure

Viele haben diese bereits im Einsatz.
Manche starten ihr Abenteuer mit Home Assistent wegen Z-HA.
Z-HA ist eine sehr komplexe HA Integration und die Dokumentation ist leider nur rudimentär.
Daher werden bei der Inbetriebnahme gerne wichtige Aspekte übersehen.

Ich versuche hier ein paar Basics und Einblicke mitzugeben.

# Hintergrund
Z-HA ist ein OpenSource Projekt und kann über den HACS-Store im HA geladen werden.
Nach meinem Kenntnisstand stecken hinter dem Projekt motivierte Entwickler, die das Projekt in Ihrer Freizeit voran treiben.
Wie das mit „offizieller Zendure HA Integration“ zusammenpasst, müssen wir hier nicht ergründen

https://github.com/Zendure/Zendure-HA

# Was ist Z-HA?

Der Anspruch ist sehr vielfältig
- Monitoring Plattform (Nur Lesen aller Daten)
- Hubs steuern/konfigurieren (Entladegrenzen einstellen, etc.)
- komplette Regelung übernehmen
- Regelung aller Hubs eines Haushaltes unter Berücksichtigung der untersch. Akkukonfigurationen

https://github.com/Zendure/Zendure-HA/wiki/Power-distribution-strategy


# Installation

https://github.com/surfer1264/Zendure-Stuff/wiki/Install-Zendure-HA

Nach der Installation findet Ihr 2..X neue Geräte im HA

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

2. Wenn Z-HA Steuerungs- und Regelungsfunktionen übernehmen soll, dann müssen solche Funktionen wie HEMS & Co (Smart CT, etc.) deaktiviert werden. Das wird oft vergessen.


Keine Stolperfalle aber Pflicht für die Regelung: ein Smartmeter Eurer Wahl, der über Sensoren im HA verfügt. 


## Zendure Manager 

…bietet diverse Modis

* Smarte Leistungsregelung
* Manuelle Leistungsregelung
* Smartes Laden
* Smartes Entladen

### Smarte Leistungssteuerung

Eine Regelung auf den Sollwert Null. Hier gibt es keine Einflussmöglichkeiten (Alternative zu Smart CT)

### Manuelle Leistungsregelung

Durch Vorgabe eines positiven (_Entladen_) oder negativen (_Laden_) Wertes, kann das Laden oder Entladen angesteuert werden.
Ich steuere mit meinem eigenen in NodeRed programmierten Regelwerk genau diesen Aktor an. Z-HA ist quasi meine Wechselrichteransteuerung. Mein Hub macht exakt das, was ich ihm vorgebe!

### Smartes Laden / Entladen

Dazu kann ich nichts sagen, ich habe nur einen SF1200

# Cloud versus Local

Z-HA ist geeignet die Hubs lokal zu betreiben.
Die Hubs haben keinen Zugang zur Cloud mehr, die Zendure App verliert Ihre Funktion, die Hubs sind in vollständiger Kontrolle von Z-HA. Mann kann zwischen Cloud und Local wechseln.

**Achtung**: Das ist eine Expertenfunktion, man sollte hier wissen was man tut. Meint: hinreichend gute Erfahrung mit den Betriebsmodus des Hub, hinreichend Erfahrung im Betrieb von Home Assistent. 



# Meine Nutzung

- Monitor
- Grundlage meines eigenen [Regelframeworks](https://github.com/surfer1264/Zendure-Stuff/wiki/Regeln-mit-HomeAssistent)
- Cloudmodus



