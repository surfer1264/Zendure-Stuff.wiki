# Simple Zendure Shelly Cloudless System

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0267db3d-7941-472e-87de-e134ada66dea" />

* Ihr habt **EINEN** oder **MEHRERE** Solarflow (SF800, oder neuer, zenSDK tauglich)!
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
* IP-Adresse Eurer Solarflows und Shelly-Geräte
* Idealerweise einen API-Key von Callmebot (keine Pflicht) für die Benachrichtigungsfunktion (Signal oder Whatsapp)

**vier Dinge braucht man dann**

1. Den Controller - die Regelmaschine für Eure Solarflow-FLotte
2. Dashboard - für eine einfache Visualisierung
3. Watchdog - Nachrichtenmodul und Zustandsüberwachung (Whatsapp/Signal)
4. Configurator - macht Einrichten zum Kinderspiel.

**Drei Tools - völlig unabhängig voneinander.** - **Cloudless**

## 1. Der Controller - Die Regelung

* regelt auf **Sollwert**
* mit **Hysterese**
* mit **Dämpfung**
* **Laden & Entladen**
* stellt Schnittstelle für Automatisierung bereit
* [Doku - Der Einstieg](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-%E2%80%90-SMDC-%E2%80%90-Benutzerdokumentation)
* [Doku - Alle Details](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-%E2%80%90-Zendure-%E2%80%90-MultiController)
* [Doku - Getting Started für die Schnellen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/readme.md)

* braucht nur ein Shelly-Device 

## 2. Dashboard - Visualisierung

* **Live-Dashboard** - der Regelung
* [Dashboard](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash/readme.md)
* Eingriff in die Regelung möglich, minSOc, Sollwert, AC Laden, Festwert

* braucht nur ein Shelly-Device aber auch einen Python-Proxy auf extra HW (jeder PC, NAS, HA Green, Raspi....)

## 3. Der Nachrichtendienst und Akku-WatchDog

* zwei **Tagesmeldungen** (Morgens/Abends)
* Meldung von **Akku voll**
* **Warnmeldungen**, wenn Zellspannungen zu tief oder Gerätetemperatur zu hoch
* [Doku - Ausführlich](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen) 
* [Doku - Gettimg Started für die Schnellen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/WatchdogZenSDK/readme.md)

* braucht nur ein Shelly-Device 

## 4 Setup

Unterschiedliche Setups sind möglich, wenn man alle drei Tools einsetzen möchte. Ich stelle hier die zwei wesentlichen Szenarien vor:

### Shelly-3EMPro ist verfügbar 

Für alle drei Tools wird man zwei Shelly's benötigen (den 3EM Pro inbegriffen).

<img width="350" alt="IMG_1246" src="https://github.com/user-attachments/assets/c8821089-7e87-437f-ad29-6715f1554cfb" />

### Ein Smartmeter eines anderen Herstellers wird genutzt

Für alle drei Tools wird man auch hier zwei Shelly's benötigen.

<img width="600" alt="IMG_1247" src="https://github.com/user-attachments/assets/4758a842-f361-47d7-8260-c23fc1ae1bde" />

### Dashboard

Während für den Controller und den Watchdog nur ein Shelly-Script benötigt wird, braucht man für das Dashboard einen Webproxy (in Python realisiert). Dieser kann auf jeder HW-Plattform / Betriebssystem-Plattform eingerichtet werden. (Raspi, Windows, Linux, HA Green, diverse NAS-Systeme, Synology) 

Python lässt sich leicht auf allen Plattformen nach installieren.

## 5 Einen Konfigurator für alle drei Tools

**Der Installer**

Ein Konfigurator hilft die Tools sauber auf Deine Infrastruktur abzustimmen. Besonders hilfreich ist die neue "Exe", die durch die Konfiguration führt und die Shelly Scripte auf die jeweiligen Ziel-Shelly-Geräte lädt.

[diverse Installer hier runterladen](https://github.com/surfer1264/Zendure-Stuff/releases/latest) (macOS, Windows, Windows-x86 (32Bit))

oder [Windows-Exe:](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_local_helper-windows.exe) direkt.

Der **Installer** startet den Web-Configurator automatisch im Browser — **dann ist auch zusätzlich das direkte Hochladen und die Speicherprüfung freigeschaltet**

**Alternativ (ohne Shelly Upload Funktion) der Web-Configurator PUR**

[Multi Language Multi-Tool-Konfigurator ohne Shelly-Upload](https://raw.githack.com/surfer1264/Zendure-Stuff/main/shelly_script/Multiconfigurator/zendure-multi-configurator_multilang.html)



<img width="800" alt="image" src="https://github.com/user-attachments/assets/7f1e6fed-1995-4765-a45f-63fc71d5820d" />



**Achtung:** Der Konfigurator ersetzt nicht den Blick in die Dokumentation.  

## Fazit

* Alles lokal
* keine Cloudnutzung
* keine Ausreden mehr: "Mein System geht nicht, oder die Cloud ist wieder kaputt"
* für alle Hubs mit zenSDK
