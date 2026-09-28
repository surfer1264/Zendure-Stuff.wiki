# Simple Zendure Shelly Cloudless System

**Spend me a Coffee!**

<a href="https://ko-fi.com/surfer1264">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/73f858ad-fb66-4f07-8d15-da2ff328c756" />
</a>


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

* **zwei Shelly-Geräte** – einer davon idealerweise ein Shelly Pro3EM, alternativ ein Smartmeter, der per REST-API angesprochen werden kann
* irgendeinen PC/Laptop/NAS mit einer Python-Umgebung, wenn man das Dashboard nutzen will !!! (nur dann braucht man Python)
  * https://www.python.org/downloads/
  * mittlerweile gibts aber auch eine Exe, um das Dashboard zu nutzen, Install and Run! => siehe Punkt 5
* IP-Adresse Eurer Solarflows und Shelly-Geräte
* Idealerweise einen API-Key von Callmebot (keine Pflicht) für die Benachrichtigungsfunktion (Signal oder Whatsapp) – alternativ geht auch ein Webhook, z. B. nach Home Assistant

**vier Dinge braucht man dann**

1. Den Controller - die Regelmaschine für Eure Solarflow-Flotte
2. Dashboard - für eine einfache Visualisierung und Eingriffe in die Regelung
3. Watchdog - Nachrichtenmodul und Zustandsüberwachung (Whatsapp/Signal/Webhook)
4. Configurator - der Installer macht Einrichten zum Kinderspiel.

**Drei Funktionen auf zwei Shellys** - frei kombinierbar - **Cloudless**

| Shelly | Script | Funktionen |
|---|---|---|
| **Controller-Shelly** | `zerooutput_multi_kvs` | Controller (Regelung) + KVS für live änderbare Einstellungen |
| **Dashboard-Shelly** | `zendash_watch` | zenDash-API (Daten fürs Dashboard) + Watchdog – ein gemeinsames Script, beide Funktionen einzeln abschaltbar |

## 1. Der Controller - Die Regelung

* regelt auf **Sollwert**
* mit **Hysterese**
* mit **Dämpfung**
* **Laden & Entladen**
* stellt Schnittstelle für Automatisierung bereit (KVS)
* [Doku - Der Einstieg](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-%E2%80%90-SMDC-%E2%80%90-Benutzerdokumentation)
* [Doku - Alle Details](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-%E2%80%90-Zendure-%E2%80%90-MultiController)
* [Doku - Getting Started für die Schnellen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/readme.md)

* läuft allein auf dem **Controller-Shelly** (bei einem Pro3EM direkt auf diesem)

## 2. Dashboard - Visualisierung

* **Live-Dashboard** - der Regelung
* Eingriff in die Regelung möglich: minSoc, Sollwert, AC Laden, Festwert
* **manuelles Laden mit Auto-Stop** – ist der Akku voll, schaltet das Script selbstständig in die Regelung zurück (auch bei geschlossenem Dashboard)
* [Doku - Dashboard](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash/readme.md)
* [Doku - zenDash-API + Watchdog (Shelly-Script)](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash_watch_API_ZenSDK/readme.md)

* die Daten liefert die **zenDash-API** im Script `zendash_watch` auf dem **Dashboard-Shelly**
* **Hinweis:** Die Dashboard-Doku nennt als Shelly-Script noch das frühere Einzelscript `zendash_api_mini.js`. An dessen Stelle tritt `zendash_watch_mini.js` – die Schnittstelle zum Dashboard ist unverändert, Dashboard-Seite und Python-Proxy bleiben, wie sie sind
* dazu einen Python-Proxy auf extra HW (jeder PC, NAS, HA Green, Raspi....)

Mittlerweile gibt es den 

| Dashboard-Proxy | für |
|---|---|
| **[⬇️ zendure_proxy-windows.exe](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_proxy-windows.exe)** | Windows 64 Bit |
| **[⬇️ zendure_proxy-macos](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_proxy-macos)** | macOS |


## 3. Der Nachrichtendienst und Akku-WatchDog

* zwei **Tagesmeldungen** (Morgens/Abends)
* Meldung von **Akku voll**
* **Warnmeldungen**, wenn Zellspannungen zu tief oder Gerätetemperatur zu hoch
* Meldung, wenn ein **Solarflow nicht erreichbar** ist – und Entwarnung, sobald er wieder da ist
* Versand per **Signal**, **WhatsApp** oder **Webhook**
* [Doku - Getting Started für die Schnellen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash_watch_API_ZenSDK/readme.md)
* [Hintergrund - Akkudaten auslesen](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen)

* läuft im selben Script wie die zenDash-API auf dem **Dashboard-Shelly** – je Solarflow einstellbar, ob er überwacht wird

## 4 Setup

Für alle drei Funktionen braucht man **immer zwei Shellys**: den Controller-Shelly und den Dashboard-Shelly. zenDash-API und Watchdog teilen sich dabei ein gemeinsames Script – das spart Speicher und entlastet die Solarflows, weil jedes Gerät nur einmal abgefragt wird.

### Shelly-3EMPro ist verfügbar

Der Pro3EM ist gleichzeitig der Controller-Shelly. Dazu kommt ein zweiter Shelly als Dashboard-Shelly – insgesamt also zwei Shellys (den 3EM Pro inbegriffen).

<img width="350" alt="IMG_1246" src="https://github.com/user-attachments/assets/c8821089-7e87-437f-ad29-6715f1554cfb" />

### Ein Smartmeter eines anderen Herstellers wird genutzt

Der Controller läuft auf einem beliebigen Shelly und liest den Smartmeter übers Netzwerk. Dazu kommt der Dashboard-Shelly – auch hier also zwei Shellys.

<img width="600" alt="IMG_1247" src="https://github.com/user-attachments/assets/4758a842-f361-47d7-8260-c23fc1ae1bde" />

### Dashboard

Während Controller, zenDash-API und Watchdog reine Shelly-Scripte sind, braucht man für die Dashboard-Seite zusätzlich einen Webproxy (in Python realisiert). Dieser kann auf jeder HW-Plattform / Betriebssystem-Plattform eingerichtet werden. (Raspi, Windows, Linux, HA Green, diverse NAS-Systeme, Synology)

Python lässt sich leicht auf allen Plattformen nach installieren.

Mittlerweile kann man aber eine ausführbare Exe laden und das Dasboard nutzen (ohne spezifische Python Umgebung)

## 5 Einen Konfigurator (Installer) für alle drei Funktionen

**Der Installer**

Ein Konfigurator hilft, die Tools sauber auf Deine Infrastruktur abzustimmen. Besonders hilfreich ist der Installer, der durch die Konfiguration führt und die Shelly-Scripte direkt auf die beiden Ziel-Shellys lädt.

| INSTALLER/Configurator | für |
|---|---|
| **[⬇️ zendure_local_helper-windows.exe](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_local_helper-windows.exe)** | Windows 64 Bit |
| **[⬇️ zendure_local_helper-windows-x86](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_local_helper-windows-x86.exe)** | Windows 32 Bit |
| **[⬇️ zendure_local_helper-macos](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_local_helper-macos)** | macOS |

| Dashboard-Proxy | für |
|---|---|
| **[⬇️ zendure_proxy-windows.exe](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_proxy-windows.exe)** | Windows 64 Bit |
| **[⬇️ zendure_proxy-macos](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_proxy-macos)** | macOS |

Der **Installer** startet den Web-Configurator automatisch im Browser — **dann ist auch zusätzlich das direkte Hochladen und die Speicherprüfung freigeschaltet**

Der **Dashboard-Proxy** startet das Dashboard automatisch im Browser.

**Alternativ (ohne Shelly Upload Funktion) der Web-Configurator PUR**

[Multi Language Multi-Tool-Konfigurator ohne Shelly-Upload](https://raw.githack.com/surfer1264/Zendure-Stuff/main/shelly_script/Multiconfigurator/zendure-multi-configurator_multilang.html)

**Was der Configurator erledigt:**

* fragt Geräte, Netzquelle und Benachrichtigungen **nur einmal** ab und erstellt daraus die Konfiguration für **beide Shellys**
* merkt sich die **IP-Adressen beider Shellys** in den Konfigurationen – beim nächsten Update einfach die bestehende Konfiguration einlesen, nichts muss neu eingegeben werden
* zeigt die **Regelparameter** des Controllers (Sollwert, Hysterese, Verteilung auf die Geräte) vorausgefüllt zur Kontrolle
* zeigt am Ende die **aktuellen Versionen** von Controller, zenDash-API und Watchdog
* lädt die fertigen Scripte mit einem Klick auf den **richtigen Shelly** (nur mit Installer)
* [Doku - Configurator](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Multiconfigurator/readme.md)

<img width="800" alt="image" src="https://github.com/user-attachments/assets/7f1e6fed-1995-4765-a45f-63fc71d5820d" />

**Achtung:** Der Konfigurator ersetzt nicht den Blick in die Dokumentation.

**Umstieg von älteren Versionen:** Früher waren zenDash-API und Watchdog zwei getrennte Scripte. Nach dem Einrichten des gemeinsamen Scripts die alten Scripte stoppen und deren Autostart ausschalten – sonst laufen sie parallel weiter. Details in der [Doku zu zenDash-API + Watchdog](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash_watch_API_ZenSDK/readme.md).

## Fazit

* Alles lokal
* keine Cloudnutzung
* keine Ausreden mehr: "Mein System geht nicht, oder die Cloud ist wieder kaputt"
* für alle Hubs mit zenSDK