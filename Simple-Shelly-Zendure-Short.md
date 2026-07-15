## Simple Zendure Shelly Cloudless System

[Simple Zendure Shelly Cloudless System](https://github.com/surfer1264/Zendure-Stuff/wiki/Simple-Zendure-Shelly-Cloudless-System-(S‐Z‐S‐C‐S))

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0267db3d-7941-472e-87de-e134ada66dea" />

**Drei Tools - völlig unabhängig voneinander.** - **Cloudless**

## 1. Die Regelung

* regelt auf **Sollwert**
* mit **Hysterese**
* mit **Dämpfung**
* **Laden & Entladen**
* [Shelly-Zendure-Control](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Zendure-Dynamic-Output-Controller-(SZ‐DOC))

## 2. Der Datenlogger Live-Dashboard und -monitor

* **Live-Dashboard** - grafische Aufbereitung 
* **Datenlogger** zeichnet auf in einer SQL-Lite-DB, oder optional in eine CSV (Excel kann jeder)
* **Tagesstatistik** wird abgespeichert in DB
* [Simple Monitor](https://github.com/surfer1264/Zendure-Stuff/wiki/Einfacher-Datenmonitor)

## 3. Der Nachrichtendienst und Akku-WatchDog

* zwei **Tagesmeldungen** (Morgens/Abends)
* Meldung von **Akku voll**
* **Warnmeldungen**, wenn Zellspannungen zu tief oder Gerätetemperatur zu hoch
* [Shelly Zendure Akku WatchDog](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen)

## Fazit
* Alles lokal
* keine Cloudnutzung
* keine Ausreden mehr: "Mein System geht nicht, oder die Cloud ist wieder kaputt"

## Voraussetzungen
* EIN Solarflow (SF800 aufwärts, zenSDK-Devices)
* idealerweise ein Shelly Pro3EM
* irgendeinen PC/Laptop/NAS mit einer Python-Umgebung
  * https://www.python.org/downloads/
* IP-Adresse Eures Solarflows
* Idealerweise einen API-Key von Callmebot (keine Pflicht)
