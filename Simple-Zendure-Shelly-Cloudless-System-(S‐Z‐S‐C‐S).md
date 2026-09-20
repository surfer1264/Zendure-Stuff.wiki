# Simple Zendure Shelly Cloudless System

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0267db3d-7941-472e-87de-e134ada66dea" />

* Ihr habt **EINEN** oder **MEHRERE** Solarflow (SF800, oder neuer)!
* Ihr habt einen Shelly 3EMPro oder REST-API-fähigen Smart-Meter (Zendure D0/CT.....)
* Lokale Regelung wäre cool!
* Aufwand wollt Ihr auch nicht! (minimal)
* Ihr wollt simple to use?
* Home Assistent und Co ist (noch) keine Alternative!

_Prinzip_: **Install** - **Run** - **Forget**

🎉 HERE YOU ARE 🎉

## Voraussetzungen

* idealerweise ein Shelly Pro3EM oder Smartmeter der per REST-API angesprochen werden kann
* irgendeinen PC/Laptop/NAS mit einer Python-Umgebung, wenn man das Dashboard nutzen will !!! (nur dann braucht man Python)
  * https://www.python.org/downloads/
* IP-Adresse Eurer Solarflows
* Idealerweise einen API-Key von Callmebot (keine Pflicht) für die Benachrichtigungsfunktion (Signal oder Whatsapp)

**Drei Dinge braucht man dann**

1. Regelung
2. grafischen Monitor / Dashboard
3. Nachrichtenmodul und Zustandsüberwachung (Whatsapp/Signal)

**Drei Tools - völlig unabhängig voneinander.** - **Cloudless**

## 1. Die Regelung

* regelt auf **Sollwert**
* mit **Hysterese**
* mit **Dämpfung**
* **Laden & Entladen**
* stellt Schnittstelle für Automatisierung bereit
* [Shelly-Zendure-Multi-Controller](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/readme.md)

_**ToDo:**_

* Shelly Script Download
* IP Adresse eintragen
* Script in den Shelly laden
* Script starten
* Fertig
* Optional: Nachrichtenmodul für Fehlermeldungen (Whatsapp/Signal)

## 2. ZenDash der Monitor

* **Live-Dashboard** - der Regelung
* [Dashboard](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash/readme.md)
* EIngriff in die Regelung möglich, minSOc, Sollwert, AC Laden

_**ToDo:**_

* Script Download
* IP Adresse eintragen
* Python Umgebung installieren (easy)
* Script starten
* Fertig

## 3. Der Nachrichtendienst und Akku-WatchDog

* zwei **Tagesmeldungen** (Morgens/Abends)
* Meldung von **Akku voll**
* **Warnmeldungen**, wenn Zellspannungen zu tief oder Gerätetemperatur zu hoch
* [Shelly Zendure Akku WatchDog](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen)

_**ToDo:**_

* Shelly Script Download
* IP Adresse eintragen
* Script in den Shelly laden
* Script starten
* Fertig
* Optional: Nachrichtenmodul für Status und Warnmeldungen (Whatsapp/Signal)

## 4 Einen Konfigurator für alle drei Tools

[NEU der Multi-Tool-Konfigurator](https://raw.githack.com/surfer1264/Zendure-Stuff/main/shelly_script/Multiconfigurator/zendure-multi-configurator.html)

[NEU Multi Language Multi-Tool-Konfigurator](https://raw.githack.com/surfer1264/Zendure-Stuff/main/shelly_script/Multiconfigurator/zendure-multi-configurator_multilang_only.html)

[NEU Install Exe](https://github.com/surfer1264/Zendure-Stuff/tree/main/shelly_script/install)

## Fazit

* Alles lokal
* keine Cloudnutzung
* keine Ausreden mehr: "Mein System geht nicht, oder die Cloud ist wieder kaputt"
* für alle Hubs mit zenSDK
