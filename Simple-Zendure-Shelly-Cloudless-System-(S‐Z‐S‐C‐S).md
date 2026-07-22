
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0267db3d-7941-472e-87de-e134ada66dea" />


## Simple Zendure Shelly Cloudless System

* Ihr habt **EINEN** oder **MEHRERE** Solarflow (SF800, oder neuer)!
* Ihr habt einen Shelly 3EMPro oder REST-API-fähigen Smart-Meter (Zendure D0/CT.....)!
* Ihr findet die Zendure Cloud unzuverlässig!
* Lokale Regelung wäre cool!
* Aufwand wollt Ihr auch nicht! (minimal)
* Ihr wollt simple to use?
* Home Assistent und Co ist (noch) keine Alternative!

_Prinzip_: **Install** - **Run** - **Forget**

🎉 HERE YOU ARE 🎉 


## Voraussetzungen
* idealerweise ein Shelly Pro3EM oder Smartmeter der per REST-API angesprochen werden kann
* irgendeinen PC/Laptop/NAS mit einer Python-Umgebung
  * https://www.python.org/downloads/
* IP-Adresse Eurer Solarflows
* Idealerweise einen API-Key von Callmebot (keine Pflicht) für die Benachrichtigungsfunktion (Signal oder Whatsapp)

**Drei Dinge braucht man dann**
1. Regelung
2. grafischen Monitor und Datenhaltung für Statistik
3. Nachrichtenmodul und Zustandsüberwachung (Whatsapp/Signal)

**Drei Tools - völlig unabhängig voneinander.** - **Cloudless**

## 1. Die Regelung

* regelt auf **Sollwert**
* mit **Hysterese**
* mit **Dämpfung**
* **Laden & Entladen**
* [Shelly-Zendure-Multi-Controller](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-‐-Zendure-‐-MultiController)
* abgekündigt => [Shelly-Zendure-Single-Control](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Zendure-Dynamic-Output-Controller-(SZ‐DOC))

_**ToDo:**_
* Shelly Script Download
* IP Adresse eintragen
* Script in den Shelly laden
* Script starten
* Fertig
* Optional: Nachrichtenmodul für Fehlermeldungen (Whatsapp/Signal)


## 2. Der Datenlogger Livedashboard und -monitor

* **Live-Dashboard** - grafische Aufbereitung 
* **Datenlogger** zeichnet auf in einer SQL-Lite-DB, oder optional in eine CSV (Excel kann jeder)
* **Tagesstatistik** wird abgespeichert in DB
* [Simple Monitor](https://github.com/surfer1264/Zendure-Stuff/wiki/Einfacher-Datenmonitor)
* Aktuell nur Single-Support, für Multi-Device => starte das Script für jedes Device
* Die Grundlagen für MultiDeviceSupport sind gelegt (aber noch nicht umgesetzt)

_**ToDo:**_
* Script Download
* IP Adresse eintragen
* Python Umgebung installieren (easy)
* Script starten
* Fertig
* Optional: Nachrichtenmodul für Status und Warnmeldungen (Whatsapp/Signal)

## 3. Der Nachrichtendienst und Akku-WatchDog

* zwei **Tagesmeldungen** (Morgens/Abends)
* Meldung von **Akku voll**
* **Warnmeldungen**, wenn Zellspannungen zu tief oder Gerätetemperatur zu hoch
* [Shelly Zendure Akku WatchDog](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen)
* EIN Script unterstützt EINEN Solarflow, für mehrere Solarflows muss das Script mehrfach (entsprechend konfiguriert) laufen

_**ToDo:**_
* Shelly Script Download
* IP Adresse eintragen
* Script in den Shelly laden
* Script starten
* Fertig
* Optional: Nachrichtenmodul für Status und Warnmeldungen (Whatsapp/Signal)



## Fazit
* Alles lokal
* keine Cloudnutzung
* keine Ausreden mehr: "Mein System geht nicht, oder die Cloud ist wieder kaputt"
* für alle Hubs mit zenSDK
