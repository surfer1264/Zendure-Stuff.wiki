# Zendure Multi-Device Controller – Gesamtdokumentation  - V3.2.0

**Controller** zur lokalen, **cloud-unabhängigen** Regelung der Lade-/Entladeleistung
von **einem oder mehreren** Zendure-SolarFlow-Systemen. Das Script unterstützt alle Zendure-Geräte mit
zenSDK-Schnittstelle (SF800 und neuer).

![alt](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/shelly_zendure_hero.gif)

Der Controller ist eine **Alternative** zu Home Assistant oder ähnlichem und
läuft direkt als Shelly-Script auf einem Shelly Gen2/3/4-Gerät – ohne zusätzliche
Infrastruktur (Server, Cloud, App) außer dem Shelly selbst und den
Zendure-Geräten im lokalen Netz.

* [Getting Started hier](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Zendure-Muli-Device-Controller-‐-Getting-Started)
* [Changelog](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/ChangLog%20MultiDevice.md)
* [Aktueller Codestand](https://github.com/surfer1264/Zendure-Stuff/tree/main/shelly_script/Controller)
* Support über meinen Github Account ([Issues](https://github.com/surfer1264/Zendure-Stuff/issues) bei Problemen, [Discussion](https://github.com/surfer1264/Zendure-Stuff/discussions) für Austausch, Anforderungen, Analysen)
* [Betriebs Protokolle liefern](https://github.com/surfer1264/Zendure-Stuff/tree/main/shelly_script/Script_poller)

> **Achtung:** Ihr betreibt den Controller auf eigene Gefahr ⚠️ und Verantwortung.
> Der Betrieb entbindet Euch nicht von der Einhaltung regulatorischer Regeln

> ℹ️ **Neu in 3.2.0** (Update dieser Doku von V3.0.0 auf den aktuellen Codestand):
> - `CONFIG.immerBypass` (Boolean) wurde durch `CONFIG.gridReverseMode` (`"dynamic"` / `"always1"` / `"always2"`) ersetzt – zusätzlich zum bisherigen automatischen Modus und dem dauerhaften "immer erlaubt" gibt es jetzt auch ein dauerhaftes "immer verboten" (`"always2"`). Siehe Kapitel 4 und 6d.
> - Die fleet-weite `gridReverse`-Sperrlogik läuft jetzt über eine eigene Funktion (`updateGridReverseLock()`), die **einmal pro Zyklus garantiert** ausgeführt wird – unabhängig davon, ob der Zyklus lädt, entlädt oder beides. Vorher war die Prüfung auf die Lade- bzw. Entladeverteilung verteilt und lief nur mit, wenn der jeweilige Pfad in diesem Zyklus überhaupt ausgeführt wurde. Siehe Kapitel 6d.
> - Das Ladeziel (`chargeTarget`) wird jetzt zusätzlich um `excessSocLimit1` korrigiert: Liefert ein bereits ladegesperrtes Gerät (`socLimit = 1`) real mehr Leistung, als zuletzt kommandiert, wird dieser Überschuss vom Ladeziel abgezogen, statt das Regelsignal unkontrolliert zu verfälschen. Siehe Kapitel 8.1.
>
> Details siehe [Changelog](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/ChangLog%20MultiDevice.md).

## Inhaltsverzeichnis
- [Zendure Multi-Device Controller – Gesamtdokumentation  - V3.2.0](#zendure-multi-device-controller--gesamtdokumentation----v320)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
  - [1) Zweck](#1-zweck)
  - [2) Möglichkeiten und Flexibilität, Features](#2-möglichkeiten-und-flexibilität-features)
  - [3) Voraussetzungen](#3-voraussetzungen)
    - [3.1 Shelly](#31-shelly)
  - [4) Konfiguration](#4-konfiguration)
    - [4a) Plausibilitätsprüfungen (CONFIG-Validierung beim Start)](#4a-plausibilitätsprüfungen-config-validierung-beim-start)
    - [4b) Mehrere Solarflow-Geräte einpflegen](#4b-mehrere-solarflow-geräte-einpflegen)
    - [4c) Testmodus: `dryRun`](#4c-testmodus-dryrun)
  - [5) Smartmeter Anbindung - Die drei Grid-Quellen im Überblick](#5-smartmeter-anbindung---die-drei-grid-quellen-im-überblick)
    - [5.1) Eigene/weitere Smart Meter einbinden “http\_json”](#51-eigeneweitere-smart-meter-einbinden-http_json)
    - [5.2) Vorzeichen bei `"http_json"` prüfen](#52-vorzeichen-bei-http_json-prüfen)
  - [6) Regelverhalten](#6-regelverhalten)
    - [6a) Entladen](#6a-entladen)
    - [6b) Laden (vom Netz)](#6b-laden-vom-netz)
    - [6c) Sanfter Ausgleich (Rebalance)](#6c-sanfter-ausgleich-rebalance)
    - [6d) Bypass-Verhalten](#6d-bypass-verhalten)
  - [7) Lastaufteilung / Wie wirken `concentrateBelow` und `spreadAbove`](#7-lastaufteilung--wie-wirken-concentratebelow-und-spreadabove)
    - [7a) Mindestlast ist richtungsabhängig](#7a-mindestlast-ist-richtungsabhängig)
    - [7b) Empfehlung für Ersteinstellung](#7b-empfehlung-für-ersteinstellung)
  - [8) Detailfunktionalität](#8-detailfunktionalität)
    - [8.1) Ablauf eines Regelzyklus](#81-ablauf-eines-regelzyklus)
    - [8.2) Dämpfung der Lade-/Entladesignale](#82-dämpfung-der-lade-entladesignale)
    - [8.3) Watchdog / Timer](#83-watchdog--timer)
    - [8.4) Fehlerzähler \& Benachrichtigung](#84-fehlerzähler--benachrichtigung)
    - [8.5) Signal-Benachrichtigung (CallMeBot) – inkl. WhatsApp](#85-signal-benachrichtigung-callmebot--inkl-whatsapp)
    - [8.6) SoC-Grenzwerte: Start-Synchronisierung \& Laufzeit-Meldung (`socLimit`)](#86-soc-grenzwerte-start-synchronisierung--laufzeit-meldung-soclimit)
    - [8.7) Startprotokoll (Banner)](#87-startprotokoll-banner)
    - [8.8) Zeitlich gekoppelte Hysterese (spread → single)](#88-zeitlich-gekoppelte-hysterese-spread--single)
    - [8.9) Start/Stop-Hysterese (Laden \& Entladen)](#89-startstop-hysterese-laden--entladen)
    - [8.10) Richtungswechsel-Bremse (Beispiel)](#810-richtungswechsel-bremse-beispiel)
    - [8.11) Bedeutung von `smartMode` (0 vs. 1)](#811-bedeutung-von-smartmode-0-vs-1)
  - [9) Ablauf der Regelung (Diagramm)](#9-ablauf-der-regelung-diagramm)
  - [10) Hinweis: Performance, Grenzen und Status-Prüfung des Shelly](#10-hinweis-performance-grenzen-und-status-prüfung-des-shelly)
  - [11) Bekannte Einschränkung](#11-bekannte-einschränkung)
  - [12) Logging](#12-logging)
    - [12.1) Start-Banner (einmalig beim Start)](#121-start-banner-einmalig-beim-start)
    - [12.2) Zyklus-Kopfzeile ("Netzsaldo"-Zeile)](#122-zyklus-kopfzeile-netzsaldo-zeile)
    - [12.3) Pro-Geräte-Statuszeile](#123-pro-geräte-statuszeile)
    - [12.4) Aktionszeilen (nur bei tatsächlicher Änderung)](#124-aktionszeilen-nur-bei-tatsächlicher-änderung)
    - [12.5) Ereigniszeilen (Zustandsänderungen)](#125-ereigniszeilen-zustandsänderungen)
    - [12.6) Fehlermeldungen](#126-fehlermeldungen)
    - [12.7) Sonstige Meldungen](#127-sonstige-meldungen)
    - [12.8) Wertetabellen (Kurzreferenz)](#128-wertetabellen-kurzreferenz)
    - [12.9) Debug](#129-debug)
  - [13) Live-Override der Regelparameter per KVS (z. B. Home Assistant)](#13-live-override-der-regelparameter-per-kvs-z-b-home-assistant)



**In Kürze**

- **Install & Run:** Pro Gerät nur die IP-Adresse in `CONFIG.devices[]` eintragen – und die Grundeinstellungen pro Gerät, wie SoC-Grenzen und Leistungswerte, alles andere ist sinnvoll voreingestellt. [Script herunterladen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/zerooutput_multi_kvs.js)
- Konfigurierbar ist aber z.B.:
  - Sollwert
  - Hysterese
  - Dämpfung
  - Taktung
  - maximale Leistung je Gerät
  - Minimale und Maximale Soc-Einstellung mit Übergabe an die Solarflows
  - Start/Stop-Schwellen für Laden und Entladen (global, siehe Kapitel 8.9)
  - Zyklenbasierte Bremse gegen zu häufige Richtungswechsel (siehe Kapitel 8.11)
  - AC-Laden/Überschussladen aktivierbar (reverse: false)
  - Entladen pro Gerät sperrbar, um z. B. das Laden zu priorisieren (dischargeAllowed: false)
  - Optionale Hub-seitige Zusatzsperre `gridReverse` als zweite, unabhängige Absicherung gegen Netzexport bei vollem Akku, wählbar zwischen automatisch, immer erlaubt oder immer gesperrt (`gridReverseMode`, siehe Kapitel 6d)
  - Benachrichtigungsfunktion aktivierbar (Signal, Whatsapp...über Callmebot), Webhook


---

## 1) Zweck

Das Script regelt die Lade-/Entladeleistung von einem oder mehreren
Zendure-Speichern automatisch so, dass der Netzbezug/-export des Haushalts
möglichst auf einen gewünschten Zielwert (in der Regel 0 W) ausgeglichen wird
(Nulldurchgangsregelung / Eigenverbrauchsoptimierung). Es liest den aktuellen
Netzwert und den Zustand aller konfigurierten Zendure-Geräte, berechnet daraus
**getrennte Sollwerte für Entladen und Laden** (siehe Kapitel 8.1/8.2) und
verteilt diese anschließend nach konfigurierbaren Regeln auf die einzelnen
Geräte.

> bei gemischten Konfigurationen können dabei auch **gleichzeitig**
manche Geräte laden und andere entladen. Das ist gewollt und im Sinne der Effizienz der Einzelgeräte. 


**Kernprinzipien**:

- **Lokal & cloud-unabhängig:** Die Netzleistung wird lokal im Netzwerk
  gemessen, die Kommunikation mit den Zendure-Geräten erfolgt per lokaler
  HTTP-API. Kein Umweg über die Zendure-Cloud – das Script funktioniert auch
  bei Internetausfall.
- **Takt:** Alle paar Sekunden wird die aktuelle Netzleistung
  gemessen sowie der Zustand aller Geräte abgefragt, daraus werden ein
  Entlade- und ein Ladeziel getrennt gedämpft nachgeführt (siehe Kapitel
  8.1/8.2) und anschließend auf die Geräte verteilt, wenn nötig.
- **Einer oder Alle:** Bei kleinem Bedarf wird nur ein
  einzelnes Gerät angesprochen (**Konzentrationsmodus**, schont die übrigen Akkus, weniger
  Schreibzugriffe), bei größerem Bedarf wird automatisch auf alle verfügbaren
  Geräte verteilt (**Verteilmodus** nach Prinzip "Wasserfüllung").
- **Leistungsfähigkeit:** drei Geräte sind besser als eins, also stellt die Regelung sicher, dass alle Geräte gleichmässig
  geladen oder entladen werden, um so lange wie möglich die volle Power 💪 des Gesamtpakets zu erhalten. 

---

## 2) Möglichkeiten und Flexibilität, Features 

Was die Regelung kann:

- **Beliebig viele Zendure-Geräte** gleichzeitig steuern (`CONFIG.devices` ist
  ein Array – ein Gerät hinzufügen heißt: einen weiteren Eintrag ergänzen, der
  Rest des Scripts passt sich automatisch an).
- **Gewichtete Verteilung nach SOC:** Geräte mit höherem Ladestand tragen beim
  Entladen mehr bei, Geräte mit mehr freiem Platz tragen beim Laden mehr bei –
  automatisch, ohne feste Prioritäten.
- **SoC Balancing, Ausgleich** zwischen mehreren Geräten im
  Konzentrationsmodus: Ein dauerhafter, ausreichend großer SOC-Vorsprung eines
  anderen Geräts führt zu einem Wechsel des aktiven Geräts.
- **Kapazitäts-Deckelung mit Nachverteilung:** Jedes Gerät ist einzeln auf sein
  `maxOutput`/`maxInputPower` begrenzt; was ein gedeckeltes Gerät nicht
  abnehmen kann, wird automatisch auf die übrigen Geräte umverteilt.
- **Cutoffs:** Gerätegrenzen der Firmware werden berücksichtigt. Geräte werden vom Entladen oder Laden 
  ausgeschlossen, wenn die Firmware das meldet
- **Laden vom Netz ist optional und pro Gerät einzeln freischaltbar**
  (`reverse: true/false`); Geräte mit `reverse:false` werden nie zum Laden
  herangezogen. Zur Laufzeit per KVS umschaltbar (Kapitel 13).
- **Entladen ist optional und pro Gerät einzeln sperrbar**
  (`dischargeAllowed: true/false`); Geräte mit `false` werden nie zum Entladen
  herangezogen, können aber weiterhin (bei `reverse:true`) laden – z. B. um
  ein Gerät gezielt fürs Laden zu reservieren. Zur Laufzeit per KVS
  umschaltbar (Kapitel 13).
- **Drei Quellen für den Netzmesswert:** lokal auf einem Shelly Pro 3EM, per
  RPC von einem entfernten Shelly Pro 3EM, oder generisch von jedem Gerät mit
  einer JSON-über-HTTP-Schnittstelle (z. B. Zendure Smart Meter 3CT).
- **Dry-Run-Modus pro Gerät:** Ein Geräteeintrag kann auf "nur lesen und
  mitrechnen, nie schreiben" gestellt werden – nützlich, um die Verteil-Logik
  mit echten Live-Daten zu testen, ohne eine reale Schreib-Aktion auszulösen.
- **Debug-Logging** ein-/ausschaltbar über `CONFIG.debug`, ohne Code
  löschen/wieder einfügen zu müssen.
- **Hub-seitiger GridReverse-Bypass:** Optional kann der Controller zusätzlich
  zur eigenen Regellogik den firmwareeigenen `gridReverse`-Schalter der
  Hubs setzen und so das Exportieren von Energie auf Hardware-Ebene sperren, sobald kein
  Gerät mehr Kapazität hat. Über `gridReverseMode` wählbar zwischen automatischer
  Steuerung und zwei fest verdrahteten Modi ("immer erlaubt"/"immer gesperrt") –
  siehe Kapitel 6d.

---

## 3) Voraussetzungen

- **Shelly-Gen2/3/4-Geräten** mit Script-Engine und ausreichendem Script-Speicher
  - Shelly 3EMPro - erfolgreich getestet
  - Shelly 3EM-63W Gen3 - erfolgreich getestet
  - Shelly 1PM Gen4 - erfolgreich getestet
  - Shelly PM1Plus - erfolgreich getestet (Vorgänger von 1PM Gen3)
  - Shelly Plus PlugS - erfolgreich getestet
  - Shelly PlugS Gen3 - **nicht** erfolgreich getestet (out of memory)
  - Shelly 1PM Gen3 - **nicht** erfolgreich getestet (out of memory)
- Einen **Smartmeter** für den aktuellen Netz-Leistungswert (siehe **Kapitel 5** für Details
  je Betriebsart).
  - Shelly 3EMPro (beste Wahl, weil der lokal ohne Netzwerkrequest ausgelesen wird , wenn der Controller zeigleich auf dem Shelly läuft)
  - Zendure D0
  - Zendure CT
  - alle **REST API** fähigen Smartmeter, **Tasmota**….  
- Ein oder mehrere **Zendure-Geräte** im selben lokalen Netz, jeweils mit
  **fester/bekannter IP-Adresse**. (Nur zenSDK fähige Geräte)
- **HEMS-Kopplung entfernen:** Alle Zendure-Geräte müssen in der Zendure-App
  **aus dem HEMS (Home Energy Management System)** entfernt werden, da sonst
  die App/Cloud parallel eigene Steuerbefehle sendet und mit diesem Script
  kollidiert.
- **Netzwerkverbindung** zwischen dem Shelly, auf dem das Script läuft, und
  allen Zendure-Geräten (gleiches LAN/WLAN, keine Firewall-Blockade auf den
  genutzten Ports).
- **Für Signal-/WhatsApp-Benachrichtigungen (optional):**
  - Ein bei [CallMeBot](https://www.callmebot.com/blog/free-api-signal-send-messages/)
    registrierter Signal- **oder** WhatsApp-Zugang mit API-Key (siehe Kapitel 8.5).
  - Internetzugang des Shelly zum Versenden der Benachrichtigung (die
    Kernregelung selbst benötigt dafür **kein** Internet – nur der optionale
    Alarmversand).

### 3.1 Shelly

Die Shelly-Devices sind unterschiedlich mit Speicher ausgestattet. Dabei ist wichtig wieviel Script- und Laufzeitspeicher existiert. Dies bekommet man mit folgendem Befehl in der Browserzeile heraus

`http://<host>/rpc/Script.GetStatus?id=<script_id>`

Der Shelly antwortet dann (id: 2 steht hier für Script Nummer 2):

`{"id":2,"running":false,"mem_free":25200,"cpu":0}`

mem_free: 25200 ist wichtig !!! Dann ist alles gut.


---

## 4) Konfiguration

Der Konfigurator: 

[Konfigurator](https://raw.githack.com/surfer1264/Zendure-Stuff/main/shelly_script/Controller/zendure-config-wizard.html)


> **Wichtig** Im laufenden Betrieb des Controllers findet KEINE Synchronisation von Einstellugnen mit dem Solarflow statt. Beim Start des Controllers werden lediglich die SOC-Limits einmalig synchroniert. Die Veränderung von Einstellungen auf dem Solarflow (Zendure App) kann den Betrieb des Controllers beeinflussen.

[Script herunterladen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/zerooutput_multi_kvs.js)

ℹ️ INFO: [Wie das mit den Scripte im Shelly funktioniert](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen#wie-das-mit-den-scripten-funktioniert)

1️⃣ Vorweg zu konfigurieren im Script ist zunächst nur der Geräteblock.

```js
{
ip: "192.168.68.XXX",         // Die IP-Adresse Eures Hubs
label: "SF2400AC",            // ein Name, frei wählbar

  minSoc: 15,                 // die erlaubte Entladegrenze (%)
  maxOutput: 2400,            // MaxPower Eures Hubs (W)

  reverse: true,              // true, wenn Euer Hub auch AC-Laden kann und darf, sonst false
  maxSoc: 100,                // die obere Ladegrenze (%)
  maxInputPower: 2400,        // maximale Ladeleistung (W)

  dischargeAllowed: true,     // true = darf entladen/exportieren, false = nur laden (Priorisierung)

  dryRun: false               // false ist Standard, true ist für Simulationszwecke
},
```

> Habt Ihr mehrere Hubs am Laufen? Block mit geschweiften Klammen und abschließendem Komma kopieren und anpassen, => Siehe **Kapitel 4b**

2️⃣ **Zweiter** wichtiger Schritt: Die Konfiguration Eures Smartmeters => **siehe Kapitel 5**

3️⃣ **Dritter** wichtiger Schritt: Konfigurieren der Schwellwerte für den Kooperationsmodus mehrerer Geräte =>  **Kapitel 7b**

⭐ Damit läuft das Script schon. Alle anderen Parameter kann man später einstellen und verstehen.

---

Alle Einstellungen befinden sich im `CONFIG`-Objekt am Anfang des Scripts.
Die folgende Tabelle bündelt sämtliche Parameter.

| Bereich | Feld | Standardwert | Beschreibung |
|---|---|---|---|
| **Geräte** (`CONFIG.devices[]`, ein Eintrag pro Zendure-Gerät) | `ip` | – (muss gesetzt werden) | IP-Adresse des Zendure-Geräts im lokalen Netz. Entspricht dem `zendure`-Parameter der Einzelgerät-Version, jetzt aber pro Geräteeintrag. |
| | `label` | – | Freier Name für Logs und Benachrichtigungen (z. B. "SF800", "SF2400"). Hat keine Auswirkung auf die Regelung selbst. |
| | `minSoc` | 15–18 % (Beispiel) | Unterhalb dieses Ladezustands wird **dieses Gerät** von der Entlade-Verteilung ausgeschlossen (Gewicht 0, siehe Kapitel 6a). Pendant zum globalen `minSoc` der Einzelgerät-Version, jetzt individuell pro Gerät einstellbar. |
| | `maxOutput` | 800 W | Maximale Entlade-/Exportleistung dieses Geräts – Kappungsgrenze in Konzentrations- und Verteilmodus. |
| | `dischargeAllowed` | `true` | Darf dieses Gerät entladen/exportieren? Geräte mit `false` erhalten in der Entlade-Gewichtung immer 0 und werden nie herangezogen (z. B. um das Laden dieses Geräts zu priorisieren). Laden (`reverse`) bleibt davon unberührt. Zur Laufzeit per KVS umschaltbar, siehe Kapitel 13. |
| | `reverse` | `false` | Darf dieses Gerät gezielt aus dem Netz geladen werden? Geräte mit `false` erhalten in der Lade-Gewichtung immer 0 und werden nie herangezogen. Zur Laufzeit per KVS umschaltbar, siehe Kapitel 13. |
| | `maxSoc` | 100 % | Obergrenze für das Laden aus dem Netz **dieses Geräts**: ab diesem SOC wird der Ladezweig für dieses Gerät gesperrt (Gewicht 0). Pendant zum globalen `maxSoc` der Einzelgerät-Version, jetzt pro Gerät. Wird zusätzlich beim Start als `socSet` an die Geräte-Firmware synchronisiert (siehe Kapitel 8.6). |
| | `maxInputPower` | z. B. 1200–2400 W | Maximale Ladeleistung vom Netz für dieses Gerät. |
| | `dryRun` | `false` | `true` = Gerät wird normal gelesen und fließt vollständig in Gewichtung/Verteilung ein, aber es wird **nie tatsächlich beschrieben**. Siehe Kapitel 4c. |
| **Netzquelle** (global) | `gridSource` | `"local"` | Betriebsart der Netzleistungsmessung: `"local"` = Script läuft direkt auf dem Shelly Pro 3EM; `"remote"` = Script läuft auf einem beliebigen anderen Shelly-Gerät und liest den Pro 3EM per RPC über das Netzwerk aus; `"http_json"` = Script liest die Netzleistung generisch per HTTP GET von einem beliebigen JSON-Smart-Meter. Details siehe Kapitel 5. |
| (**remote**)| `gridSourceIp` | – | IP-Adresse des Shelly Pro 3EM. **Nur** relevant, wenn `gridSource = "remote"`. |
| (**local/remote**)| `gridSourceEmId` | `0` | EM-Kanal-ID am Pro 3EM (in der Regel `0`). relevant, wenn `gridSource = "local" or "remote"`. |
| (**http_json**)| `gridSourceUrl` | `"http://<IP-of-your-meter>/properties/report"` | Vollständige URL des generischen JSON-Smart-Meters. **Nur** relevant, wenn `gridSource = "http_json"`. |
| (**http_json**) | `gridSourceField` | `"total_power"` | Name des JSON-Felds mit der gesamten Netzleistung in Watt. **Nur** relevant, wenn `gridSource = "http_json"`. |
|(**http_json**) | `gridSourceInvert` | `false` | `true`, falls das Vorzeichen von `gridSourceField` umgekehrt zur Erwartung des Scripts ist. Siehe Kapitel 5 zur Vorzeichenprüfung. |
| **Regelverhalten** (global) | `interval` | `4000` ms | Zykluszeit der Regelschleife. Bei mehreren Geräten steigt die tatsächliche Zyklusdauer, da alle Geräte-Anfragen sequenziell laufen (siehe Kapitel 10) – bei Bedarf großzügiger wählen. ⚠️ **Seit V2.4.4** sind `watchdog` und `httpTimeout` **keine eigenen CONFIG-Felder mehr** – `watchdog` wird beim Start automatisch als `interval × 2.5` berechnet, `httpTimeout` ist im Code fest auf `3` s verdrahtet (korrigiert – im Code steht tatsächlich `3`, nicht `5`, siehe Kapitel 8.3). Beides ist über `CONFIG` nicht mehr direkt einstellbar, siehe Kapitel 8.3. |
| | `setpoint` | `0` W | Ziel-Netzleistung, auf die geregelt wird (0 = Nullregelung; negativ = leichter Export; positiv = leichter Import erlaubt). Fließt seit V2.3.1 in **beide** getrennt berechneten Ziele ein (Entladeziel und Ladeziel, siehe Kapitel 8.1/8.2), nicht mehr in ein einzelnes kombiniertes Ziel. |
| | `hysteresis` | `12` W (seit V2.4.2, vorher `10` W) | Mindeständerung **pro Gerät** gegenüber dem zuletzt an dieses Gerät geschriebenen Wert, bevor ein neuer Schreibvorgang an dieses Gerät ausgelöst wird. Wird für jedes Gerät individuell geprüft. |
| | `dampingFactor` | `0.65` (seit V2.4.2, vorher `0.6`) | Dämpfungs-/Verstärkungsfaktor (`0 < x ≤ 1`), seit V2.3.1 gleichzeitig und unabhängig angewendet auf **zwei** getrennte Sollwerte (Entladeziel und Ladeziel), jeweils bevor diese auf die Geräte verteilt werden. Der Wert springt nicht direkt zum berechneten Ziel, sondern nähert sich ihm pro Zyklus nur um diesen Anteil der Restdifferenz an. `1.0` = keine Dämpfung. Details siehe Kapitel 8.2. |
| **Verteil-Schwellen** | `discharge.concentrateBelow` / `discharge.spreadAbove` | `600` / `800` W | Schwellen für die Umschaltung zwischen einem Gerät (Konzentration) und allen Geräten (Verteilung) beim Entladen – siehe Kapitel 7. |
| | `charge.concentrateBelow` / `charge.spreadAbove` | `600` / `800` W |  Schwellen für die Umschaltung zwischen einem Gerät (Konzentration) und allen Geräten (Verteilung) beim Laden  |
| | `concentrateHoldMinutes` | `3` min | Zeitlich gekoppelte Hysterese **nur** für den Wechsel von Verteil- auf Konzentrationsmodus (`spread`→`single`): Der Zielwert muss ununterbrochen (mit Einfrieren in der Totzone zwischen den Schwellen) für diese Zeit unter `concentrateBelow` bleiben, bevor gewechselt wird. Gilt gemeinsam für `discharge` und `charge`. Wird beim Start in Zyklen umgerechnet (`CONCENTRATE_HOLD_CYCLES = concentrateHoldMinutes × 60000 / interval`, siehe Kapitel 8.8). Der umgekehrte Wechsel (`single`→`spread`) bleibt davon unberührt und weiterhin sofort. |
| **SoC Ausgleich** | `rebalance.socMargin` | `10` Prozentpunkte | Nötiger Gewichts-Vorsprung eines anderen Geräts gegenüber dem aktuell aktiven Gerät im Konzentrationsmodus, damit ein Wechsel ausgelöst wird. **Hinweis:** Dies ist das *einzige* `rebalance`-Feld – ein `holdMinutes`-Parameter existiert im `CONFIG`-Objekt nicht. Der Wechsel erfolgt **sofort**, sobald der Vorsprung erreicht ist, siehe Kapitel 6c und 8.5. |
| **Netzladen** (global) | `reverseStartupPower` | `30` W | Mindest-Ladebedarf (aggregiert über alle `reverse:true`-Geräte, systemweit bezogen auf das seit V2.3.1 getrennt berechnete Ladeziel, siehe Kapitel 8.1/8.2), ab dem das Laden vom Netz überhaupt erst gestartet wird – Totzone gegen unnötiges Anspringen. |
| | `reverseStopPower` | `10` W | Bedarfs-/Leistungsschwelle, unterhalb derer das Laden wieder gestoppt wird (muss ≤ `reverseStartupPower` sein – wird beim Start automatisch korrigiert). |
| **GridReverse** (Hub-Schalter, siehe Kapitel 6d) | `gridReverseMode` | `"dynamic"` | Hauptschalter für die Hub-seitige `gridReverse`-Steuerung, seit 3.2.0 ein String-Enum statt eines Booleans (ersetzt das frühere `immerBypass`). `"dynamic"` (Standard) = das Script schaltet `gridReverse` zur Laufzeit aktiv zwischen `1` (erlaubt) und `2` (gesperrt) um, abhängig vom Ladezustand aller `reverse:true`-Geräte, geprüft **einmal pro Zyklus** über `updateGridReverseLock()`. `"always1"` = Feature effektiv deaktiviert, `gridReverse` wird beim Start einmalig auf `1` (erlaubt) gesetzt – zusammen mit dem SoC-Sync, siehe Kapitel 8.6 – und danach nie wieder verändert. `"always2"` = Gegenstück: `gridReverse` wird beim Start einmalig auf `2` (gesperrt) gesetzt und danach nie wieder verändert. Details siehe Kapitel 6d. |
| | `chargeResetMargin` | `5` Prozentpunkte | Nur wirksam bei `gridReverseMode: "dynamic"`. Hysterese-Abstand unterhalb `maxSoc`: Mindestens ein `reverse:true`-Gerät muss diesen Abstand unterschreiten, damit eine zuvor gesetzte `gridReverse`-Sperre (`2`) wieder auf `1` zurückgesetzt wird. Verhindert wiederholtes Umschalten bei einem SOC, der knapp um `maxSoc` pendelt. Details siehe Kapitel 6d. |
| **Entladen** (global) | `dischargeStartupPower` | `35` W | Mindest-Entladebedarf (aggregiert über alle verfügbaren Geräte, systemweit bezogen auf das seit V2.3.1 getrennt berechnete Entladeziel, siehe Kapitel 8.1/8.2), ab dem das Entladen überhaupt erst gestartet wird – Pendant zu `reverseStartupPower`, aber für die Entladerichtung. Wirkt **einmalig auf Aggregatebene** in `calculate()`, nicht pro Geräteanteil. Ersetzt das frühere pro-Geräte `minOutput`. Details und Beispiel siehe Kapitel 8.9. |
| | `dischargeStopPower` | `15` W | Leistungsschwelle **pro Gerät/Geräteanteil**, unterhalb derer dieses Gerät auf 0 W gesetzt wird (muss < `dischargeStartupPower` sein – wird beim Start automatisch korrigiert). Gilt sowohl im Konzentrations- als auch im Verteilmodus, für jedes Gerät einzeln. |
| **AC-Richtungswechsel** (global) | `directionChangeHoldCycles` | `2` Zyklen | Anzahl aufeinanderfolgender Regelzyklen, für die ein angeforderter Richtungswechsel (`acMode`, Laden↔Entladen) an einem Gerät zunächst zurückgehalten wird, bevor er tatsächlich ausgeführt wird. Während der Zurückhaltung wird das Gerät auf Standby gesetzt (`acMode 1`, 0 W) statt sofort umzuschalten. Der Zähler läuft nur so lange, wie durchgehend ein Wechsel angefordert wird – kehrt der Zielwert zwischenzeitlich auf 0 W zurück oder stimmt die angeforderte Richtung wieder mit der zuletzt tatsächlich geschriebenen Richtung überein, wird der Zähler zurückgesetzt. `0` = Feature deaktiviert. Details und Beispiel siehe Kapitel 8.11. |
| | `standbySmartModeZero` | `false` | Legt fest, welcher `smartMode`-Wert beim Schreiben von 0 W (Standby: `acMode 1`, `outputLimit 0`, `inputLimit 0`) an das Gerät übertragen wird: `true` → `smartMode 0`, `false` → `smartMode 1`. Außerhalb des Standby-Falls (aktives Laden oder Entladen) wird stets `smartMode 1` geschrieben. |
|**Timer&DEBUG** | `errorThreshold` | `5` | Anzahl aufeinanderfolgender Fehler desselben Typs (global oder pro Gerät), bevor eine Signal-/WhatsApp-Benachrichtigung ausgelöst wird. Siehe Kapitel 8.4. |
| **KVS** (Live-Override, siehe Kapitel 13) | `kvsEnabled` | `false` | Hauptschalter für das gesamte KVS-Live-Override-Feature. `false` = kein `KVS.GetMany`-Aufruf mehr pro Zyklus, kein Seeding beim Start – alle Live-Override-Parameter (`setpoint`, pro Gerät `dischargeAllowed`, `reverse`) bleiben dann fest auf den CONFIG-Werten, ein `KVS.Set` von außen hat keine Wirkung mehr. |
| | `kvsForceReseed` | `false` | Nur relevant bei `kvsEnabled: true`. `true` = bei **jedem** Skriptstart werden alle `zdmc_*`-KVS-Keys mit den aktuellen CONFIG-Werten überschrieben, bereits live per KVS gesetzte Werte gehen dabei verloren. ⚠️ Siehe Warnhinweis in Kapitel 13. |
| | `debug` | `false` | Ausführliches Logging der Schreib-Anfragen (exakte URL/Body, vollständige Fehlerantwort) sowie Zyklus-Timing-Meldungen. Für Diagnosezwecke temporär aktivieren, im Normalbetrieb `false` lassen. |
| **Signal / WhatsApp** (CallMeBot) | `signal.enabled` | `false` | Aktiviert/deaktiviert Benachrichtigungen insgesamt. |
| | `signal.typ` | `"SIGNAL"` | `"SIGNAL"` oder `"WHATSAPP"` – wählt den CallMeBot-Endpunkt/Messenger aus. Details siehe Kapitel 8.5. |
| | `signal.phone` | `"PHONE-STRING"` | Telefonnummer bzw. Phone-ID für CallMeBot (z. B. `+4917XXXXXXXX`). |
| | `signal.apiKey` | `"YOUR_API_KEY"` | API-Key von CallMeBot. |

**Minimal notwendige Anpassung vor dem ersten Start:** Für **jedes** Gerät in
`CONFIG.devices` muss mindestens `ip` gesetzt werden. Alle anderen Werte sind
optional und mit sinnvollen Standardwerten vorbelegt.

### 4a) Plausibilitätsprüfungen (CONFIG-Validierung beim Start)

Um Konfigurationsfehler zu vermeiden, werden folgende Validierungen & ggf. Korrekturen durchgeführt um Parameter in sinnvolle Wertebereich zu bringen.
Die Regel in folgender Tabelle beschreibt den gültigen Wertebereich. Wird dagegen verstoßen, werden die Parameter auf die jeweiligen Grenzen gesetzt.

⚠️ Die Validierung findet nur beim Start statt.

| Parameter | Regel | Korrektur bei Verstoß |
|---|---|---|
| `interval` | ≥ 2500 ms | auf `2500` gesetzt |
| `dampingFactor` | zwischen `0.1` und `1` | auf `0.1` bzw. `1` gesetzt |
| `concentrateBelow` (discharge/charge) | ≥ `35` | auf `35` gesetzt |
| `spreadAbove` (discharge/charge) | ≥ `50` | auf `50` gesetzt |
| `concentrateBelow` vs. `spreadAbove` | `concentrateBelow` <= `spreadAbove` | `spreadAbove = concentrateBelow + 15` |
| `reverseStartupPower` vs. `reverseStopPower` | `reverseStartupPower` > `reverseStopPower` | `reverseStartupPower = reverseStopPower + 10` |
| `dischargeStopPower` | ≥ `0` | auf `0` gesetzt |
| `dischargeStartupPower` vs. `dischargeStopPower` | `dischargeStartupPower` > `dischargeStopPower` | `dischargeStartupPower = dischargeStopPower + 10` |
| `directionChangeHoldCycles` | zwischen `0` und `20` | auf `0` bzw. `20` gesetzt |
|`setpoint` | -50 < `setpoint `< 50 | -50 = `setpoint `= 50|
|`hysterese` |  5 < `hysterese `< 50 | 5 = `hysterese `= 50|
|`socMargin` |  3 < `socMargin `< 25 | 3 = `socMargin `= 25|

**Kein eigenes Logging:** Der Validierungsblock selbst gibt keine
Korrektur-Meldungen aus – die jeweils gültigen Endwerte sind ohnehin im
Start-Banner (Kapitel 8.7) sichtbar.

**`watchdog` seit V2.4.4:** `watchdog` taucht in obiger Tabelle nicht mehr
auf, weil es kein eigenständiger, validierbarer CONFIG-Wert mehr ist –
er wird bei jedem Start bedingungslos als `interval × 2.5` neu berechnet
(kein Einstellen, kein „Verstoß“ mehr möglich). Details siehe Kapitel 8.3.

### 4b) Mehrere Solarflow-Geräte einpflegen

Ein weiteres Zendure-Gerät hinzuzufügen bedeutet **keine Code-Änderung**,
sondern nur einen weiteren Eintrag im `CONFIG.devices`-Array:

1. In `CONFIG.devices` ein neues Objekt `{ ... },` ergänzen (Komma nach dem
   vorherigen Eintrag nicht vergessen).
2. Mindestens `ip` setzen, `label` sinnvoll benennen (taucht so in Logs und
   Benachrichtigungen auf).
3. `minSoc`, `maxOutput` passend zum jeweiligen Gerätetyp
   einstellen (z. B. 800 W als optimale Momentanleistung für ein SF2400AC/2400Pro,
   siehe Empfehlung in Kapitel 7b).
4. `reverse`, `maxSoc`, `maxInputPower` nur relevant, falls dieses Gerät auch
   aus dem Netz laden darf.
5. `dryRun: false` für reale Geräte setzen (`true` nur zu Testzwecken, siehe
   Kapitel 4c).
6. Optional: `discharge`/`charge` → `concentrateBelow`/`spreadAbove` neu
   berechnen, da diese Schwellen von der Geräteanzahl `N` abhängen (Faustformel
   in Kapitel 7b: `spreadAbove = N × optimalPowerGerät`).
7. Bei vielen Geräten `interval` und `watchdog` ggf. großzügiger wählen, da
   alle Geräte-Anfragen sequenziell laufen und die Zyklusdauer linear mit der
   Geräteanzahl steigt (siehe Kapitel 10).
8. Script neu starten – der interne Zustand (aktives Gerät, Fehlerzähler,
   Glättung) beginnt dabei bei null (siehe Kapitel 10).

Die gesamte übrige Logik (Gewichtung, Verteilung, Fehlerbehandlung,
Rebalancing) passt sich automatisch an die neue Geräteanzahl an.

### 4c) Testmodus: `dryRun`

Ein Geräteeintrag mit `dryRun: true` wird normal gelesen (SOC, Ist-Leistung)
und **fließt vollständig in Gewichtung und Verteilung ein** – es wird aber
**nie tatsächlich beschrieben**. Statt eines Schreibvorgangs erscheint im Log
nur `[DRYRUN] wuerde schreiben: X W`.

**Typischer Einsatz – Split-Logik mit nur einem echten Gerät testen:**

- Einen zweiten (dritten, ...) Eintrag mit **derselben `ip`** wie das echte
  Gerät anlegen, aber `dryRun: true` und abweichenden Werten (`minSoc`,
  `maxOutput`, ...).
- `calculate()` dedupliziert die Ist-Leistung nach `ip` – ein reales Gerät
  fließt trotz mehrerer Einträge nur **einmal** in `Summe Geraete` ein. Ohne
  diese Absicherung würde dieselbe Leistung doppelt gezählt und eine
  Rückkopplungsschleife mit immer weiter steigendem Zielwert auslösen.
- Für einen sichtbaren Split zwischen echtem und Test-Eintrag müssen sich die
  Gewichte tatsächlich unterscheiden (z. B. `minSoc`), sonst gewinnt bei
  Gleichstand immer der erste Eintrag im Array.

**Ladeverhalten (`reverse`) gefahrlos testen, auch mit nur einem realen,
nicht-reverse-fähigen Gerät:**

- Echtes Gerät: `reverse: false` (bleibt dadurch in `computeChargeWeights()`
  immer mit Gewicht 0 ausgeschlossen – unabhängig vom Testaufbau).
- Zusätzlicher `dryRun`-Eintrag (gleiche `ip`): `reverse: true` mit den zu
  testenden Werten (`maxSoc`, `maxInputPower`).
- Um ohne echten Netzbezug einen Lade-Zyklus zu erzwingen, `CONFIG.setpoint`
  testweise deutlich erhöhen (z. B. auf `200`) – danach nicht vergessen,
  wieder auf den ursprünglichen Wert (i. d. R. `0`) zurückzusetzen.

**Woran man dryRun-Zeilen im Log erkennt:** Anhang
`[DRYRUN - wird nicht geschrieben]` an der `Soll`-Zeile des Geräts, gefolgt
von `[DRYRUN] wuerde schreiben: X W (Export)` bzw. `(Laden vom Netz)`.

---

## 5) Smartmeter Anbindung - Die drei Grid-Quellen im Überblick

> **Kurz gesagt:** `"local"` ist am schnellsten und zuverlässigsten, läuft
> aber zwingend auf dem Pro 3EM selbst. `"remote"` und `"http_json"` geben dir
> Freiheit, das Script auf **jedem** Shelly laufen zu lassen — der Unterschied
> liegt nur darin, *welches* Messgerät im Netz abgefragt wird. Diese
> Betriebsarten gelten identisch für die Single- und die Multi-Device-Version;
> das Script wählt intern dieselbe Auswertungsfunktion
> (`handleGenericGridResponse()`).

| | 1️⃣ `"local"` | 2️⃣ `"remote"` | 3️⃣ `"http_json"` |
|---|---|---|---|
| **Wo läuft das Script?** | zwingend **auf dem Shelly Pro 3EM** selbst | auf **jedem** Shelly Gen2/3-Gerät | auf **jedem** Shelly Gen2/3-Gerät |
| **Messquelle** | `Shelly.getComponentStatus("em:X")` – interner Gerätespeicher | HTTP RPC `/rpc/EM.GetStatus` eines Shelly Pro 3EM | HTTP GET auf eine beliebige, frei konfigurierbare JSON-URL |
| **Unterstützte Geräte** | nur der Pro 3EM, auf dem das Script selbst läuft | ausschließlich Shelly Pro 3EM (Standard-Firmware, unverändert) | **beliebige** Smart Meter mit flachem JSON über HTTP GET, z. B. Zendure Smart Meter 3CT, aber auch zukünftige/andere Fabrikate |
| **Relevante Config-Felder** | `gridSourceEmId` | `gridSourceIp`, `gridSourceEmId` | `gridSourceUrl`, `gridSourceField`, `gridSourceInvert` |
| **Feldname der Leistung** | fest `total_act_power` (Shelly-intern) | fest `total_act_power` | frei konfigurierbar über `gridSourceField` (z. B. `"total_power"` beim 3CT) |
| **Latenz** | keine – synchroner, lokaler Zugriff, kein Netzwerk-Roundtrip | ein zusätzlicher HTTP-Call pro Zyklus | ein zusätzlicher HTTP-Call pro Zyklus |
| **Netzwerk nötig?** | nein | ja, zum Pro 3EM | ja, zum jeweiligen Meter |
| **Besonderheit** | schnellste & robusteste Variante, da kein HTTP-Fehlerfall möglich | Pro 3EM bleibt unangetastet mit Standard-Firmware; Script selbst kann auf schwächerer Hardware laufen | **Vorzeichen vorher prüfen!** Nicht jeder Hersteller definiert „positiv = Bezug vom Netz" gleich – ggf. `gridSourceInvert: true` setzen |


### 5.1) Eigene/weitere Smart Meter einbinden “http_json”

`"http_json"` ist bewusst generisch gehalten, damit sich künftig auch andere
Fremd-Smart-Meter ohne Codeänderung anbinden lassen – es müssen nur drei
Werte angepasst werden:

**Generisch Konfiguration**

```js
gridSource: "http_json",
gridSourceUrl: "http://<IP-des-Messgeraets>/<passender-Pfad>",
gridSourceField: "<Feldname-mit-der-Gesamtleistung-in-Watt>",
gridSourceInvert: false, // ggf. nach Test auf true setzen
```

Voraussetzung ist lediglich, dass das Gerät auf einen einfachen HTTP GET ein
**JSON-Objekt** zurückgibt (keine Authentifizierung) und darin ein Feld mit der **gesamten** Netzleistung in Watt enthalten ist. Das Feld selbst herausfinden geht am einfachsten, indem man die URL im Browser aufruft und die Antwort durchsucht.

**Beispiel Zendure Smart Meter 3CT (flache JSON-Struktur, keine Verschachtelung):**

Befehl im Browser absetzen: `http://<IP>/properties/report` liefert

```
→ {"timestamp":...,"deviceId":"...","a_aprt_power":0,"b_aprt_power":16,
   "c_aprt_power":-14,"total_power":2}
```

Hier ist `total_power` das gesuchte Feld.

```js
gridSource: "http_json",
gridSourceUrl: "http://<IP-des-Geraets>/properties/report",
gridSourceField: "total_power",
gridSourceInvert: false   // erstmal so lassen, dann pruefen (siehe unten)
```

**Beispiel Tasmota (verschachtelte JSON-Struktur):**

Befehl im Browser absetzen: `http://<IP>/cm?cmnd=STATUS%2010` liefert

Achtung **BEISPIEL**

```
{“StatusSNS”:{“Time”:“2024-07-23T21:18:52”,“DVS7420”:{“energy”:20302.00,“power”:353.150,“Meter_number”:“123456”}}}
```

Hier ist `power` das gesuchte Feld, aber in einer geschachtelten Struktur, die in `gridSourceField` mitzugeben ist... die Namen VOR den geschweiften Klammern sind WICHTIG
Wir müssen die Felder VOR den öffnenden geschweiften Klammern heraussuchen und in der angegebenen Form in das das Feld `gridSourceField` eintragen.

Wenn obiges also die Antwort ist, dann

```js
gridSource: "http_json",
gridSourceUrl: "http://<IP-des-Geraets>/cm?cmnd=STATUS%2010",
gridSourceField: ["StatusSNS", "DVS7420", "power"],
gridSourceInvert: false   // erstmal so lassen
```

### 5.2) Vorzeichen bei `"http_json"` prüfen

Das Script erwartet durchgängig: **positiv = Import/Bezug vom Netz, negativ =
Export ins Netz**. Bei `"local"` und `"remote"` ist das durch die
Shelly-eigene `total_act_power`-Definition automatisch korrekt. Bei
`"http_json"` hängt es vom jeweiligen Hersteller ab – das muss einmalig
geprüft werden:

1. `gridSourceInvert: false` lassen und Script starten.
2. Einen größeren Verbraucher im Haus einschalten (mehr Netzbezug erwartet).
3. In der Shelly-Konsole die Zeile `Grid: ... W` beobachten.
4. Wird der Wert **positiver** → Vorzeichen passt, nichts weiter zu tun.
5. Wird der Wert **negativer** → `gridSourceInvert: true` setzen und erneut
   testen.

---

## 6) Regelverhalten

### 6a) Entladen

ℹ️ Seit V2.3.1 wird die Entladeverteilung **nach** der Ladeverteilung
berechnet (siehe 6b) und bekommt deren Ergebnis als Ausschlussliste
(`chargeExclude`) übergeben: Jedes Gerät, dem im selben Zyklus bereits eine
Ladeleistung ≠ 0 zugewiesen wurde, bekommt in der Entlade-Gewichtung
zusätzlich Gewicht 0 – so kann ein Gerät nicht im selben Zyklus gleichzeitig
laden **und** entladen sollen. Andere, nicht ladende Geräte können in
demselben Zyklus dennoch ganz normal entladen; Laden und Entladen sind seit
2.3.1 also **keine** sich systemweit gegenseitig ausschließenden Zustände
mehr, sondern werden pro Gerät entschieden.

1. Nur Geräte mit `dischargeAllowed: true` (Standard), ohne aktive,
   vom Gerät selbst gemeldete Entladesperre (`socLimit = 2`, siehe Kapitel
   8.6) **und** ohne bereits im selben Zyklus zugewiesene Ladeleistung
   (`chargeExclude`, s. o.) nehmen überhaupt teil; alle anderen bekommen
   automatisch Gewicht 0 und werden nie zum Entladen herangezogen –
   unabhängig vom SOC. Für jedes übrige, verfügbare Gerät wird
   ein **Gewicht** berechnet: `SOC − minSoc`. Ein Gerät bei oder unter
   `minSoc` bekommt ebenfalls Gewicht 0 und wird von der Verteilung
   automatisch ausgeschlossen.
2. Anhand des (getrennt berechneten, siehe Kapitel 8.1/8.2) **Entladeziel-
   Werts** wird entschieden, ob **ein einzelnes
   Gerät** (Konzentrationsmodus) oder **alle verfügbaren Geräte gemeinsam**
   (Verteilmodus) angesprochen werden – siehe Kapitel 7 für die genaue
   Schwellenlogik. Der Wechsel auf ein einzelnes Gerät ist dabei **zeitlich
   verzögert** (`concentrateHoldMinutes`), der umgekehrte Wechsel auf mehrere
   Geräte bleibt **sofort** (siehe Kapitel 8.8).
3. **Konzentrationsmodus:** Es wird das Gerät mit dem höchsten Gewicht
   gewählt ("sticky" – bleibt über mehrere Zyklen aktiv, kein Flackern).
   Reicht dessen `maxOutput` für das Ziel nicht aus, wechselt das Script
   **sofort** in den Verteilmodus, unabhängig von den konfigurierten
   Schwellen.
4. **Verteilmodus (Wasserfüllung):** Der Zielwert wird proportional zum
   Gewicht auf alle aktiven Geräte aufgeteilt. Erreicht ein Gerät dabei sein
   `maxOutput`, wird es auf diesen Wert gedeckelt und der verbleibende Rest
   auf die übrigen, noch nicht gedeckelten Geräte neu verteilt (iterativ, bis
   nichts mehr übrig ist oder niemand mehr Kapazität hat).
5. **Start/Stop-Hysterese (global):** Bevor überhaupt entladen wird, muss das
   (getrennt berechnete, siehe Kapitel 8.1/8.2) **Entladeziel**
   (`dischargeTarget`) die systemweite Schwelle `dischargeStartupPower`
   überschreiten (Anlaufschwelle gegen Flackern bei minimalem Bedarf) –
   **außer** es wird bereits entladen, dann genügt zum Weiterlaufen die
   niedrigere Schwelle `dischargeStopPower`. Diese Start-Prüfung wirkt
   **einmalig auf die Gesamtsumme**, bevor die Verteilung überhaupt beginnt.
   Zusätzlich wird **pro Gerät/Geräteanteil** geprüft: Fällt der einem Gerät
   zugewiesene Anteil unter `dischargeStopPower`, wird dieses Gerät auf 0 W
   gesetzt statt auf einen Mindestwert hochgezogen – ein Gerät läuft entweder
   mit sinnvoller Leistung oder gar nicht. Ausführliches Beispiel mit allen
   vier Start/Stop-Schwellen (Laden **und** Entladen) siehe Kapitel 8.9.
6. Reicht die addierte Kapazität aller verfügbaren Geräte nicht für das Ziel
   aus, liefert das Script einfach so viel wie möglich – der Rest bleibt
   ungedeckt, es gibt keine Fehlermeldung dafür.
7. **Nach der Verteilung:** Bevor ein berechneter Wert tatsächlich an ein
   Gerät geschrieben wird, prüft `applyOutputs()` zusätzlich die
   Richtungswechsel-Bremse (`directionChangeHoldCycles`) – weicht die
   Richtung (`acMode`) dieses Geräts von der zuletzt tatsächlich geschriebenen
   Richtung ab, wird der Schreibvorgang für die konfigurierte Anzahl Zyklen
   zurückgehalten (Standby, 0 W). Details und Beispiel siehe Kapitel 8.11.

### 6b) Laden (vom Netz)

**Achtung:** LAden vom Netz bezeichnet den Vorgang Energie über den AC-ANschluss aufzunehmen.
Grund: Ist die Übernahme von Überschüssen (negative Werte am Smartmeter), die entweder aus den Einspeisungen
einer Dachanlage oder den exportierten Überschüssen anderer PV/BKW-Anlagen entstehen.
Ein aktives AC-Laden wird (ohne negative Smartmeter-Werte) wird vom Controller **nicht** angestoßen. 

`reverse: true` in der Konfiguration aktiviert für dieses Gerät den Lademodus. Voraussetzung ist, dass
"Energie exportieren" im Solarflow auch erlaubt ist

ℹ️ Seit V2.3.1 wird das **Ladeziel** (`chargeTarget`) als eigenes,
unabhängig gedämpftes Signal berechnet – aus der Ist-Leistung **nur** der
Geräte mit `reverse: true` (`sumZenReverse`), nicht mehr aus der Ist-Leistung
aller Geräte. Das verhindert, dass reine Entlade-Geräte (`reverse: false`)
das Ladeziel verfälschen. Die Ladeverteilung läuft in `calculate()` **vor**
der Entladeverteilung; Geräte, die dabei tatsächlich eine Ladeleistung ≠ 0
zugewiesen bekommen, werden anschließend von der Entladeverteilung
ausgeschlossen (`chargeExclude`, siehe Kapitel 6a).

1. Nur Geräte mit `reverse: true` **und** ohne aktive, vom Gerät selbst
   gemeldete Ladesperre (`socLimit = 1`, siehe Kapitel 8.6) nehmen überhaupt
   teil; alle anderen bekommen automatisch Gewicht 0.
2. Das Gewicht ist gespiegelt zum Entladen: `maxSoc − SOC`. Ein Gerät bei/über
   `maxSoc` bekommt Gewicht 0.
3. Bevor überhaupt geladen wird, muss das Ladeziel die systemweite Schwelle
   `reverseStartupPower` überschreiten (Anlaufschwelle gegen Flackern bei
   minimalem Überschuss). Läuft das Laden bereits, genügt zum Weiterlaufen die
   niedrigere Schwelle `reverseStopPower`.
4. Danach gilt exakt dieselbe Logik wie beim Entladen (Konzentration vs.
   Verteilung inkl. der zeitlich gekoppelten Hysterese aus `concentrateHoldMinutes`,
   Sticky-Auswahl, Wasserfüllung, Kapazitäts-Override), nur gespiegelt und
   gedeckelt auf `maxInputPower` statt `maxOutput`. Vergleichendes Beispiel
   beider Richtungen (Laden **und** Entladen) mit allen vier Start/Stop-Werten
   siehe Kapitel 8.9. Zur abschließenden Richtungswechsel-Bremse vor dem
   eigentlichen Schreibvorgang siehe Kapitel 8.11.

### 6c) Sanfter Ausgleich (Rebalance)

- Gilt nur im **Konzentrationsmodus** (ein Gerät aktiv) – im **Verteilmodus** nicht
  relevant.
- Aktives Gerät bleibt aktiv ("sticky"), keine Neubewertung nach reinem
  Gewichtsvergleich in jedem Zyklus.
- **Sofortiger Wechsel** (ohne Verzögerung): aktives Gerät wird ungültig –
  nicht erreichbar, oder Gewicht 0 durch `minSoc`/`maxSoc`.
- **Wechsel zu einem besseren Kandidaten**, sobald: Vorsprung ≥
  `rebalance.socMargin` Prozentpunkte.
- Entladen (`state.discharge`) und Laden (`state.charge`) haben getrennte,
  unabhängige Zähler/Auswahl.

### 6d) Bypass-Verhalten

Neben der script-internen Steuerung über `minSoc`/`maxSoc`/`exportLimit`
(Kapitel 6a/6b) besitzen die Solarflow-Hubs einen zusätzlichen, **eigenen**
Schalter in der Firmware: `gridReverse`. Er erlaubt oder verbietet dem Hub
grundsätzlich, überhaupt Leistung in das Netz zu exportieren – unabhängig davon,
was das Script per `exportLimitLimit`/`acMode` gerade anfordert.

| `gridReverse` | Bedeutung |
|---:|---|
| `0` | Deaktiviert (Bedeutung laut Hersteller nicht dokumentiert, wird vom Script nie gesetzt) |
| `1` | Netzexport erlaubt |
| `2` | Netzexport verboten |

Ob und wie das Script diesen Schalter zusätzlich zur eigenen Regellogik
setzt, steuert `CONFIG.gridReverseMode` (Kapitel 4) – bis Version 3.1.x hieß
dieser Schalter `immerBypass` und war ein reiner Boolean; seit **3.2.0** ist
er ein String-Enum mit drei Werten: `"dynamic"` (Standard, entspricht dem
früheren `immerBypass: false`), `"always1"` (entspricht dem früheren
`immerBypass: true`) und **neu** `"always2"`.

**Modus `gridReverseMode: "always1"`**

- Netzexport erlaubt und erwünscht!
- Beim Start wird `gridReverse` für jedes Gerät mit `reverse: true` einmalig
  auf `1` gesetzt – zusammen mit dem regulären `minSoc`/`socSet`-Sync in
  `syncSocLimitsDevice()`, als Teil desselben HTTP-Schreibvorgangs (siehe
  Kapitel 8.6).
- Danach wird `gridReverse` **nie wieder** verändert, unabhängig vom
  Ladezustand.

**Modus `gridReverseMode: "always2"` (neu seit 3.2.0)**

- Netzexport dauerhaft verboten.
- Beim Start wird `gridReverse` für jedes Gerät mit `reverse: true` einmalig
  auf `2` gesetzt – ebenfalls als Teil des SoC-Sync-Schreibvorgangs (siehe
  Kapitel 8.6).
- Danach wird `gridReverse` **nie wieder** verändert, unabhängig vom
  Ladezustand.
- Sinnvoll, um den firmwareseitigen Export-Schalter unabhängig von der
  eigentlichen Regellogik dauerhaft hart zu sperren, z. B. aus
  regulatorischen Gründen.

**Modus `gridReverseMode: "dynamic"` (Standard)**

- Netzexport verboten, wenn ALLE Geräte die obere Ladegrenze erreicht haben
- Die Sperr-/Freigabelogik läuft über eine eigene Funktion,
  `updateGridReverseLock()`, die in `calculate()` **einmal pro Zyklus
  garantiert** aufgerufen wird – direkt nachdem feststeht, dass mindestens
  ein Gerät verfügbar ist, noch bevor Entlade-/Ladeziel berechnet werden.
  **Neu seit 3.2.0:** Vorher (bis 3.1.x) war diese Prüfung auf
  `computeChargeWeights()` (Sperren) und `distributeDischarge()` (Freigeben)
  verteilt und lief nur mit, wenn der jeweilige Pfad (Laden bzw. Entladen)
  in diesem Zyklus überhaupt ausgeführt wurde – dadurch konnte sich z. B.
  eine fällige Freigabe verzögern, wenn ein Zyklus zufällig nur entladen
  hat. Die zentrale Funktion reagiert jetzt in jedem Zyklus zuverlässig,
  unabhängig davon, ob geladen, entladen oder beides gleichzeitig passiert.
- **Sperren (`gridReverse = 2`):** sobald **kein** Gerät mit `reverse: true`
  mehr Lade-Kapazität hat – d. h. für jedes solche Gerät gilt: SOC ≥
  `maxSoc` (Gewicht 0), **oder** das Gerät meldet selbst eine Ladesperre
  (`socLimit = 1`, Kapitel 8.6), **oder** das Gerät ist im aktuellen Zyklus
  nicht erreichbar (`available = false`).
- **Freigeben (`gridReverse = 1`):** sobald mindestens eines der
  teilnehmenden Geräte seinen SOC klar unter `maxSoc − chargeResetMargin`
  gebracht hat, **und** zuvor gesperrt war.
- Beide Übergänge lösen jeweils **nur einmal pro tatsächlichem
  Zustandswechsel** einen Schreibvorgang aus (Flankenerkennung über
  `state.allMaxedLogged`) – kein wiederholtes Schreiben in jedem Zyklus,
  auch wenn die Bedingung über viele Zyklen hinweg wahr bleibt.
- Betroffen sind ausschließlich Geräte mit `reverse: true`. Geräte mit
  `reverse: false` werden von `setGridReverseAll()` grundsätzlich
  übersprungen und nie beschrieben.
- Warum so kompliziert? Der Export ist zunächst nötig um anderen Geräten ein Überschussladen zu ermöglichen. Wenn aber alle Geräte 100% erreicht haben, soll der Export unterbunden werden. Daher muss zwischen Erlauben und Verbieten umgeschaltet werden

**Hinweis zur Auslösebedingung:** Die Sperrbedingung nutzt dieselbe
Gewichtsberechnung wie die normale Ladeverteilung. Eine vorübergehende
Nichterreichbarkeit eines Geräts (z. B. HTTP-Timeout) zählt dabei technisch
genauso wie ein voller Akku – ist zufällig **zeitgleich** kein anderes
Gerät mehr aufnahmefähig, kann das kurzzeitig ebenfalls zu `gridReverse = 2`
führen. Sobald das betroffene Gerät wieder verfügbar ist und noch
Ladespielraum hat, wird die Sperre im nächsten Zyklus regulär wieder
aufgehoben.

**Diagnose:** Schlägt ein `gridReverse`-Schreibvorgang fehl, erscheint
`[Label]: gridReverse=X fehlgeschlagen` im Log; mit `debug: true`
zusätzlich die vollständige Antwort/Fehlermeldung (`DEBUG
[Label]/gridReverse - res: ... | error_code: ... | error_message: ...`),
siehe Kapitel 10.1.

**Neu seit V2.4.5:** Der zuletzt bekannte `gridReverse`-Wert des Geräts wird
zusätzlich als eigenes Feld `gridR` in die reguläre Pro-Geräte-Logzeile in
`applyOutputs()` aufgenommen – **in jedem Zyklus**, nicht mehr nur bei einem
fehlgeschlagenen Schreibvorgang:

```
SF2400: SOC 45% | socL 0 | gridR 2 | Ist 195 W | Soll 195 W | acMode 2 (Export)
```

`gridR` zeigt `1` (Export erlaubt), `2` (Export gesperrt) oder `n/a`, solange
noch kein Wert vom Gerät gelesen wurde. Damit lässt sich der Bypass-Status
jetzt fortlaufend im normalen Log verfolgen, ohne `debug: true` aktivieren zu
müssen. Das Feldkürzel für die SoC-Sperre wurde im selben Zug von `socLimit`
auf `socL` verkürzt, siehe Kapitel 8.10.

**Nicht per KVS live-überschreibbar:** `gridReverseMode` und
`chargeResetMargin` sind reine `CONFIG`-Werte (siehe Kapitel 13) – anders
als `setpoint`, `dischargeAllowed` und `reverse` gibt es dafür aktuell
keinen KVS-Key.

## 7) Lastaufteilung / Wie wirken `concentrateBelow` und `spreadAbove`

Steuern, ab wann zwischen "ein Gerät" (`Single`, Konzentration) und "alle Geräte"
(Verteilung, `spread` ) umgeschaltet wird – als **asymmetrische** Hysterese:

- `single` → `spread`: **sofort**, sobald das Ziel **über `spreadAbove`**
  steigt.
- `spread` → `single`: **nicht mehr sofort.** Das Ziel muss zusätzlich
  **ununterbrochen für `concentrateHoldMinutes` Minuten unter
  `concentrateBelow`** bleiben, bevor tatsächlich auf ein einzelnes Gerät
  gewechselt wird. Die genaue Zähl-/Einfrier-Logik dieser Haltezeit steht in
  Kapitel 8.8. Diese zeitliche Kopplung wurde ergänzt, weil eine reine
  Wert-Hysterese bei periodisch schwankenden Lasten knapp um die Schwellen
  herum (Wolken/Sonne-Wechsel, taktende Großverbraucher wie Fritteusen) sonst
  zu häufigem Modus-Flackern zwischen Konzentration und Verteilung führen
  kann.
- Zwischen den beiden Schwellen (`concentrateBelow` ... `spreadAbove`, die
  "Totzone") bleibt der zuletzt aktive Modus unverändert; die
  Haltezeit-Zählung für den `spread`→`single`-Wechsel läuft in diesem Bereich
  **weder weiter noch wird sie zurückgesetzt** (eingefroren).
- `concentrateBelow` muss ≤ `spreadAbove` sein (wird beim Start automatisch
  korrigiert).
- **Ausnahme:** Reicht das gewählte Einzelgerät (`maxOutput`/`maxInputPower`)
  nicht für das Ziel, wird **sofort** in den Verteilmodus gewechselt –
  unabhängig von Schwellen und Haltezeit.

Die Schwellenwerte `concentrateBelow`/`spreadAbove` sind weiterhin getrennt
für `discharge`/`charge` konfigurierbar; die Haltezeit
`concentrateHoldMinutes` ist dagegen ein gemeinsamer, globaler Wert für beide
Richtungen (siehe Kapitel 4).

### 7a) Mindestlast ist richtungsabhängig

Ein Gerät arbeitet allein bis zum Erreichen von (`spreadAbove`).
Der Hausbedrf wird auf die Anzahl der Geräte `N` verteilt.
Beim **Verharren nach fallendem Ziel** sinkt die
Last bis auf `concentrateBelow / N` – dieser Wert entscheidet über das
Verlassen des Modus, nicht `spreadAbove`.

**Beispiel** (3 Geräte, `maxOutput 2400 W`,
gleiches Gewicht), `concentrateBelow: 1440`, `spreadAbove: 2400`:

**Aufwärts (600 → 3000 W):**

| Ziel (W) | Modus | Gerät 1 | Gerät 2 | Gerät 3 |
|---:|:---|---:|---:|---:|
| 600–2400 | single | = Ziel | 0 | 0 |
| **2500** | **spread** | 833 | 833 | 833 |
| 2600 | spread | 867 | 867 | 867 |
| 2700 | spread | 900 | 900 | 900 |
| 2800 | spread | 933 | 933 | 933 |
| 2900 | spread | 967 | 967 | 967 |
| 3000 | spread | 1000 | 1000 | 1000 |

**Abwärts (3000 → 600 W):**

| Ziel (W) | Modus | Gerät 1 | Gerät 2 | Gerät 3 |
|---:|:---|---:|---:|---:|
| 3000–2500 | spread | Ziel/3 | Ziel/3 | Ziel/3 |
| 2400 | spread | 800 | 800 | 800 |
| 2300 | spread | 767 | 767 | 767 |
| 2000 | spread | 667 | 667 | 667 |
| **1500** | **spread** | **500** | **500** | **500** |
| **1400** | **single** | **1400** | 0 | 0 |
| 1300–600 | single | = Ziel | 0 | 0 |

- Bei 2400 W liefern beide Richtungen unterschiedliche Ergebnisse – direkter
  Beleg der Hysterese.
- Tiefster Punkt: 500 W (bei Ziel 1500 W) ≈ `concentrateBelow / N = 480 W` –
  nicht die vollen `spreadAbove / N = 800 W`.

ℹ️ Dieses Beispiel ist unabhängig von den Start/Stop-Schwellen
(`dischargeStartupPower`/`dischargeStopPower`, Kapitel 8.9) – alle gezeigten
Werte liegen weit über deren Standard-Bereich (35 W/15 W) und wären in der
Praxis in jedem Fall aktiv.

### 7b) Empfehlung für Ersteinstellung

- N = Anzahl Geräte
- `optimalPowerGerät` = z.B. 2400 W für einen SF2400Pro
- `spreadAbove` kleiner oder gleich `optimalPowerGerät`
- `concentrateBelow` ≈ 0,6 × `spreadAbove`

Kompromiss zwischen Hysterese-Puffer und Mindestlast als Startpunkt.

Beispiel: SF2400Pro
- `spreadAbove` = 2400
- `concentrateBelow` ≈ 2000

Beispiel: SF800
- `spreadAbove` = 800
- `concentrateBelow` ≈ 600

Beispiel: NICHT zm EMPFEHLEN
- `spreadAbove` = 0
- `concentrateBelow` ≈ 0  
schaltet den Konzentrationsmodus aus, es laufen immer alle Geräte in jedem Lastmodus (ineffizient)

---

## 8) Detailfunktionalität

### 8.1) Ablauf eines Regelzyklus

1. **Timer** löst alle `interval` ms (Standard 4 s) `update()` aus.
2. `update()` prüft `state.busy`:
   - Läuft ein vorheriger Zyklus noch → Zyklus wird übersprungen
     ("Vorheriger Zyklus laeuft noch").
   - Andernfalls: `lock()` setzt `state.busy = true`, erhöht `state.cycleId`
     und startet einen Watchdog-Timer (`watchdog` ms, siehe 8.3).
3. `readGridPower()` ermittelt den aktuellen Netz-Leistungswert – je nach
   `CONFIG.gridSource` lokal, per RPC (`remote`) oder generisch per HTTP-JSON
   (`http_json`), siehe Kapitel 5. Schlägt das fehl, wird ein Fehler vom Typ
   `em` gemeldet, `unlock()` aufgerufen und der Zyklus abgebrochen – **ohne**
   dass überhaupt ein Gerät gelesen wird.
4. `readAllDevices()` fragt **sequenziell** (ein Gerät nach dem anderen, nicht
   parallel) für jedes konfigurierte Gerät `/properties/report` ab: SOC, das
   geräteseitig gemeldete `socLimit` (0/1/2, siehe Kapitel 8.6), aktuelle
   Ist-Leistung (`zenPower`, aus `acMode`/`outputHomePower`/
   `gridInputPower` abgeleitet), Seriennummer. Nicht erreichbare, nicht
   parsbare oder Geräte ohne Seriennummer werden übersprungen (Fehlerzähler
   `connect`/`json`/`serial` pro Gerät), bleiben aber `available = false` und
   fließen entsprechend nicht in die Verteilung ein.
5. `calculate()` bildet **zwei getrennte** Zielgrößen (seit V2.3.1, siehe
   auch den Hinweis am Dokumentanfang und Kapitel 8.2):
   - `sumZen` = Summe der Ist-Leistung **aller verfügbaren** Geräte,
     dedupliziert nach `ip` – Basis für das **Entladeziel**.
   - `sumZenReverse` = Summe der Ist-Leistung **nur der Geräte mit
     `reverse: true`**, ebenfalls dedupliziert nach `ip` – Basis für das
     **Ladeziel**.
   - **Neu seit 3.2.0 – `excessSocLimit1`:** Zusätzlich wird für jedes Gerät
     mit gemeldeter Ladesperre (`socLimit = 1`, siehe Kapitel 8.6) und
     bereits bekanntem zuletzt geschriebenem `outputLimit` geprüft, ob die
     reale Ist-Leistung (`zenPower`) über diesem `outputLimit` liegt; ein
     solcher Überschuss wird pro betroffenem Gerät aufsummiert zu
     `excessSocLimit1`. Das fängt den Fall ab, dass ein bereits
     ladegesperrtes Gerät real mehr Leistung durchlässt, als zuletzt
     kommandiert (z. B. weil ein anderer Wechselrichter mehr einspeist als
     erwartet) – ohne diese Korrektur würde das rechnerische Ladeziel dann
     unkontrolliert verfälscht. Dieser Wert erklärt auch die
     `Ladekorrektur`-Spalte im Log, siehe Kapitel 12.2.
   - Sind gar keine Geräte verfügbar, wird der Zyklus ohne Schreibversuch
     beendet ("Kein Geraet erreichbar").
   - **Entladeziel:** `raw = round((gridPower − setpoint) + sumZen)`,
     gedämpft auf `state.smoothedOutput` → `dischargeTarget`.
   - **Ladeziel:** `rawCharge = round((gridPower − setpoint) + sumZenReverse − excessSocLimit1)`,
     unabhängig gedämpft auf `state.smoothedCharge` → `chargeTarget`.
   - **Laden zuerst:** Ist mind. ein Gerät `reverse`-fähig und ist
     `chargeTarget < 0` und entweder bereits am Laden (`sumZenReverse < 0`)
     oder Bedarf ≥ `reverseStartupPower` → `distributeCharge(chargeTarget)`
     (Kapitel 6b) liefert `chargeOutput`. Alle Geräte mit `chargeOutput ≠ 0`
     werden in `chargeExclude` vermerkt. Ist kein Gerät `reverse`-fähig oder
     die Anlauf-Totzone noch nicht erreicht → `chargeOutput` bleibt für alle
     Geräte 0 W.
   - **Entladen danach:** Ist `dischargeTarget ≥ 0` und entweder bereits am
     Entladen (`sumZen > 0`) oder Bedarf ≥ `dischargeStartupPower` →
     `distributeDischarge(dischargeTarget, chargeExclude)` (Kapitel 6a)
     liefert `dischargeOutput` – Geräte in `chargeExclude` werden dabei mit
     Gewicht 0 übersprungen. Sonst bleibt `dischargeOutput` für alle Geräte
     0 W (Anlauf-Totzone, systemweit, siehe Kapitel 8.9).
   - **Zusammenführen:** Pro Gerät gilt `output[i] = chargeOutput[i]`, falls
     das ≠ 0 ist, sonst `dischargeOutput[i]`. Da `chargeExclude` eine
     Überschneidung verhindert, kann dabei ein Teil der Geräte im selben
     Zyklus laden, während andere gleichzeitig entladen.
6. Für **jedes** Gerät wird zunächst der rohe Plan (`acMode`, `outputLimit`/
   `inputLimit`, `smartMode`) aus dem Zielwert abgeleitet. Weicht die
   angeforderte Richtung (`acMode`) dabei von der zuletzt tatsächlich
   geschriebenen Richtung dieses Geräts ab, greift die Richtungswechsel-Bremse
   (`directionChangeHoldCycles`, siehe Kapitel 8.11): Der Plan wird für die
   konfigurierte Anzahl Zyklen durch einen Standby-Plan (`acMode 1`, 0 W)
   ersetzt, bevor der eigentliche Wechsel zugelassen wird. Ein Zielwert von
   0 W setzt den Zähler dieser Bremse sofort zurück.
   `applyOutputs()` vergleicht anschließend für **jedes** Gerät den
   resultierenden Wert mit dem zuletzt geschriebenen `outputLimit`: Nur wenn
   die Änderung **unter** `hysteresis` liegt **und** sich weder `acMode` noch
   `smartMode` gegenüber dem zuletzt geschriebenen Zustand ändern, entfällt
   der Schreibvorgang für dieses Gerät. `dryRun`-Geräte werden nur geloggt
   (inkl. simuliertem Standby-Zustand), nie tatsächlich geschrieben (siehe
   4c).
7. `writeAllDevices()` schreibt die verbleibenden Geräte **sequenziell** per
   HTTP POST `/properties/write` (`acMode`, `outputLimit`/`inputLimit`,
   `smartMode`) – alle drei Werte stammen aus dem bereits in Schritt 6
   berechneten Plan, sodass Log-Vorschau und tatsächlicher Schreibvorgang
   stets denselben Stand verwenden. Erfolg/Fehlschlag wird pro Gerät im
   Fehlerzähler `write` erfasst.
8. Am Ende jedes Pfades wird `unlock()` aufgerufen: `state.busy = false`,
   Watchdog-Timer wird gelöscht.

### 8.2) Dämpfung der Lade-/Entladesignale

Seit V2.3.1 gibt es **zwei unabhängige** Glättungen – eine für das
Entladeziel, eine für das Ladeziel, beide mit demselben `dampingFactor`,
aber jeweils auf ihr eigenes Roh-Signal angewendet:

```
state.smoothedOutput = state.smoothedOutput + dampingFactor * (raw       - state.smoothedOutput)   // Entladen
state.smoothedCharge = state.smoothedCharge + dampingFactor * (rawCharge - state.smoothedCharge)    // Laden
```

- Die Dämpfung glättet das Reglerverhalten und verhindert ein Über- oder
  Unterschwingen der Regelgröße. Sie wirkt jeweils auf das **rohe**
  Entlade- bzw. Lade-Signal (`raw` aus Netzleistung + Summe **aller**
  verfügbaren Geräte, bzw. `rawCharge` aus Netzleistung + Summe **nur der
  `reverse:true`**-Geräte, seit 3.2.0 zusätzlich korrigiert um
  `excessSocLimit1`, siehe Kapitel 8.1), **bevor** das jeweilige Ziel auf die einzelnen
  Geräte verteilt wird – nicht auf den Ausgabewert eines einzelnen Geräts.
  Ein Gerätewechsel im Konzentrationsmodus oder eine Kapazitätsgrenze eines
  einzelnen Geräts verändert also nicht die Glättung selbst, sondern nur,
  wie das bereits geglättete Ziel anschließend verteilt wird.
- Weil beide Signale unabhängig voneinander geglättet werden, kann sich das
  Lade- und das Entladeziel in ihrem zeitlichen Verhalten leicht
  unterscheiden – z. B. wenn nur ein Teil der Geräte `reverse: true` gesetzt
  hat und deren Ist-Leistung entsprechend nicht (Entladen) bzw. ausschließlich
  (Laden) in die jeweilige Summe einfließt.
- Beide Zustände (`state.smoothedOutput`/`state.smoothedCharge`) werden beim
  ersten Lauf nach Script-Start direkt auf ihren jeweils ersten berechneten
  Roh-Wert gesetzt (kein Einschwingen von 0 aus nötig).
- `dampingFactor = 1.0` deaktiviert die Dämpfung faktisch für **beide**
  Signale gleichzeitig (der jeweilige Zielwert wird sofort 1:1 übernommen).

### 8.3) Watchdog / Timer

Zusammengefasst: Der Watchdog ist reine **Buchhaltung** auf Script-Ebene (“ich erlaube dem nächsten Zyklus zu starten”). Der Watchdog räumt ausschließlich den logischen Zustand des Scripts auf – nichts, was tatsächlich schon an die Firmware/das Netzwerk übergeben wurde.

⚠️ **Seit V2.4.4 geändert:** `watchdog` und `httpTimeout` sind **keine
eigenen CONFIG-Felder mehr** und lassen sich nicht mehr direkt einstellen:

- `watchdog` wird bei **jedem Start** bedingungslos aus `interval` abgeleitet:
  `CONFIG.watchdog = interval × 2.5`. Wer den Watchdog-Zeitraum ändern
  möchte, tut das also indirekt über `interval` (siehe Tabelle Kapitel 4).
- `httpTimeout` (pro einzelnem HTTP-Call an Geräte/Grid-Meter) ist im Code
  fest auf `3` Sekunden verdrahtet (Korrektur gegenüber früheren Doku-Ständen,
  die hier `5` s nannten – im aktuellen 3.2.0-Code steht `timeout: 3`) und
  taucht daher auch nicht mehr im Start-Banner auf (siehe Kapitel 8.7). Die
  Signal-/Webhook-Benachrichtigungen nutzen unabhängig davon weiterhin einen
  eigenen, ebenfalls fest verdrahteten Timeout von `8` Sekunden (ebenfalls
  korrigiert, vorher fälschlich als 15 s dokumentiert).

Bei `lock()` wird ein Timer über `watchdog` ms gestartet.
Seine Funktion: Er stellt sicher, dass das Script **auch nach einem hängenden
HTTP-Request wieder handlungsfähig ist**. Läuft der Timer ab, ohne dass
`unlock()` zuvor aufgerufen wurde – z. B. weil ein Gerät nicht antwortet und
der Callback nie feuert – wird `state.busy` zwangsweise auf `false`
zurückgesetzt, ein Fehler vom Typ `watchdog` gemeldet (global, in
`state.errors`), und der nächste reguläre Timer-Tick kann einen neuen Zyklus
starten.

Da bei mehreren Geräten **sequenziell** gelesen und geschrieben wird (siehe
8.1 und Kapitel 10), muss `watchdog` den gesamten Zyklus abdecken – Netz
lesen + alle Geräte lesen + Verteilung + alle Schreibvorgänge. Der fest
verdrahtete `httpTimeout` von 3 s (pro einzelnem HTTP-Call) ist bewusst
deutlich kürzer als der abgeleitete `watchdog` (Faktor 2.5 × `interval`),
damit jeder Einzel-Call sicher terminiert (erfolgreich oder mit Fehler),
bevor der Gesamt-Watchdog überhaupt greifen könnte – so bleibt in der Praxis
Zeit für einen sauberen, regulären Zyklusabbruch statt eines harten
Watchdog-Resets.

Zusätzliche Absicherung im Multi-Script: Jeder asynchrone Callback (Grid-Read,
Geräte-Read, `calculate()`, `applyOutputs()`, `writeDevice()`) prüft zu Beginn
`myCycle !== state.cycleId` (`debugStale()`) und bricht ab, falls der Zyklus,
zu dem der Callback gehört, inzwischen durch einen Watchdog-Reset oder einen
neuen Tick überholt wurde. Das verhindert, dass eine verspätet eintreffende
Antwort eines bereits abgebrochenen Zyklus noch Zustand eines **neueren**
Zyklus überschreibt (siehe auch die „Bekannte Einschränkung" in Kapitel 11).

**Empfehlung für `interval`**

Nicht unter 3 Sekunden gehen. Der daraus abgeleitete `watchdog`-Wert
(`interval × 2.5`) steht danach automatisch im Start-Banner:

| Anzahl Geräte | Bem. | `interval` (s) | `httpTimeout` (s, fest) | `watchdog` (ms, abgeleitet) |
|---|---|---|---|---|
|1||3000|3 (fest)|7500|
|2||3500|3 (fest)|8750|
|3|default|4000|3 (fest)|10000|
|4||4500|3 (fest)|11250|

### 8.4) Fehlerzähler & Benachrichtigung

Anders als in der Einzelgerät-Version, wo alle sechs Fehlerarten in einem
gemeinsamen Zähler-Objekt lagen, sind die Zähler hier in **global** und
**pro Gerät** aufgeteilt:

| Geltungsbereich | Typ | Ausgelöst durch |
|---|---|---|
| Global (`state.errors`) | `em` | Netzmesswert nicht verfügbar (`local`: `em:0` fehlt; `remote`: Pro 3EM nicht erreichbar/Antwort ungültig; `http_json`: Meter nicht erreichbar, Antwort nicht als JSON parsbar, oder konfiguriertes `gridSourceField` fehlt) |
| Global (`state.errors`) | `watchdog` | Zyklus durch Watchdog abgebrochen (siehe 8.3) |
| Global (`state.errors`) | `kvs` | `KVS.GetMany` fehlgeschlagen (nur relevant bei `kvsEnabled: true`, siehe Kapitel 13) |
| Pro Gerät (`ds.errors`) | `connect` | Gerät nicht erreichbar (HTTP-Fehler) |
| Pro Gerät (`ds.errors`) | `json` | Antwort des Geräts nicht als JSON parsbar |
| Pro Gerät (`ds.errors`) | `serial` | Keine Seriennummer in der Geräte-Antwort |
| Pro Gerät (`ds.errors`) | `write` | Schreibvorgang an dieses Gerät fehlgeschlagen |

Ablauf (identisch zur Einzelgerät-Version, jetzt pro Zähler-Objekt):

- Jeder Fehlschlag eines Typs erhöht dessen Zähler (`reportError`).
- Jeder Erfolg dieses Typs setzt den Zähler zurück (`reportSuccess`).
- Erreicht ein Zähler den konfigurierten `errorThreshold` (Standard: 5
  aufeinanderfolgende Fehlschläge), wird **einmalig** eine Benachrichtigung
  gesendet – bei Geräte-Fehlern inkl. `label` des betroffenen Geräts. Erst
  wenn der Fehler behoben ist, wird bei erneutem Auftreten wieder
  benachrichtigt.
- Ist eine Benachrichtigung aktiv und der Fehler behebt sich, wird automatisch
  eine „behoben"-Meldung verschickt.

Dieses Schwellwert-Verfahren verhindert Alarm-Spam bei einzelnen,
kurzzeitigen Netzwerk-Ausreißern und meldet nur anhaltende Probleme.

### 8.5) Signal-Benachrichtigung (CallMeBot) – inkl. WhatsApp

`sendSignalMessage(text)` sendet Nachrichten über die kostenlose
CallMeBot-API per HTTP GET. Die Funktion ist inaktiv, solange
`CONFIG.signal.enabled = false` gesetzt ist – die Kernregelung ist davon
vollständig unabhängig. Sonderzeichen werden über `simpleEncode()`
URL-kodiert (Leerzeichen, Umlaute, Satzzeichen etc.).

Über `CONFIG.signal.typ` lässt sich zwischen **SIGNAL**, **WHATSAPP** oder **WEBHOOK** wählen.

```js
signal: {
  enabled: true,
  typ: "SIGNAL",          // "SIGNAL" oder "WHATSAPP" oder "WEBHOOK"
  phone: "PHONE-STRING",  // Telefonnummer bzw. Phone-ID von CallMeBot
  apiKey: "YOUR_API_KEY"
  webhookUrl: "http://<IP-ADRESSE>:8123/api/webhook/<deine-webhook-id>" // only webhook
}
```

- `typ: "SIGNAL"` → Aufruf von
  `https://api.callmebot.com/signal/send.php?phone=...&apikey=...&text=...`
- `typ: "WHATSAPP"` → Aufruf von
  `https://api.callmebot.com/whatsapp.php?phone=...&text=...&apikey=...`
  (Feldreihenfolge im Query-String unterscheidet sich leicht von Signal,
  ist aber im Script bereits korrekt so implementiert.)

**Einrichtung (für beide Varianten identisch im Prinzip):** Über
[CallMeBot](https://www.callmebot.com) wird ein kostenloser API-Key für den
gewünschten Messenger angefordert:

1. Im Messenger (Signal **oder** WhatsApp) den jeweiligen CallMeBot-Kontakt
   anlegen bzw. die von CallMeBot vorgegebene Nummer speichern.
2. Die von CallMeBot vorgegebene Freigabenachricht an diesen Kontakt senden
   (für Signal z. B. *"I allow callmebot to send me messages"* – der exakte
   Text und die Kontaktnummer für WhatsApp können abweichen, siehe die
   aktuelle Anleitung auf [callmebot.com](https://www.callmebot.com), da sich
   Freigabetexte und IDs von Zeit zu Zeit ändern können).
3. Der Bot antwortet mit dem persönlichen `apikey`.
4. `phone` (Telefonnummer bzw. die von CallMeBot zurückgegebene Phone-ID) und
   `apiKey` in `CONFIG.signal` eintragen, `typ` passend auf `"SIGNAL"` oder
   `"WHATSAPP"` setzen, `enabled: true` setzen.

Weiterführende, ausführliche Anleitung inkl. Screenshots zur CallMeBot-
Einrichtung (am Beispiel eines anderen Scripts aus demselben Projekt, das
Prinzip ist identisch): [Shelly-Script-Akkudaten-auslesen – Wiki](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen)

**Welche Nachrichten verschickt das Script:**

- Einmalig beim Start (siehe 8.7): "Zendure Multi-Device-Controller gestartet
  (N Geräte)."
- Bei Erreichen von `errorThreshold` für einen Fehlertyp – global oder pro
  Gerät inkl. `label` (siehe 8.4).
- Als „behoben"-Meldung, sobald ein zuvor gemeldeter Fehler sich wieder
  erholt.

**Webhook**

WAs ist das? Ein Webhook ist eine automatisierte, ereignisgesteuerte Schnittstelle, die Daten in Echtzeit über HTTP von einer Anwendung an eine andere sendet. 

Um Webhook im HomeAssistent verarbeiten zu können, muss man sich eine Automation anlegen, damit die Nachrichten des Shelly Controller aufgefangen werden können, anbei die relevante yaml-Datei, mit der die Automation getestet wurde. Die Webhook-Id vergibt Home Assistent, oder Ihr definiert diese.

```yaml
alias: Webhook
description: ""
triggers:
  - trigger: webhook
    allowed_methods:
      - POST
      - PUT
    local_only: true
    webhook_id: "<deine-webhook-id>"
conditions: []
actions:
  - action: notify.notify
    metadata: {}
    data:
      message: "{{ trigger.json.message }}"
      title: Zendure Controller
mode: single
```



### 8.6) SoC-Grenzwerte: Start-Synchronisierung & Laufzeit-Meldung (`socLimit`)

**Einmalige Synchronisierung beim Start:** `syncSocLimitsAll()` läuft
**einmalig beim Script-Start**, bevor der reguläre Regelbetrieb (der
`interval`-Timer) startet, und schreibt für **jedes** konfigurierte Gerät
(außer `dryRun`-Einträge, die dabei nur geloggt werden) die konfigurierten
`minSoc`/`maxSoc`-Werte direkt in die Firmware-eigenen SoC-Grenzwert-
Properties des Zendure-Geräts:

- `minSoc` (Script) → `minSoc`-Property (Zendure, ×10, z. B. 15 % → `150`)
- `maxSoc` (Script) → `socSet`-Property (Zendure, ×10, z. B. 100 % →
  `1000`)

Ist zusätzlich `CONFIG.gridReverseMode` auf `"always1"` oder `"always2"`
gesetzt, wird `gridReverse` (entsprechend `1` bzw. `2`) in **demselben**
`properties/write`-Aufruf mitgeschickt (ein HTTP-Request statt zwei) – bei
`gridReverseMode: "dynamic"` (Standard) wird beim Sync **kein**
`gridReverse`-Wert mitgeschickt, da dieser Modus `gridReverse` ausschließlich
zur Laufzeit über `updateGridReverseLock()` steuert. Details siehe Kapitel 6d.

**Laufzeit-Rückmeldung über `socLimit`:** Zusätzlich liest `readDevice()` in
**jedem** Regelzyklus das vom Gerät selbst zurückgemeldete Feld
`properties.socLimit` aus `/properties/report` und speichert es in
`ds.socLimit`:

| `socLimit` | Bedeutung | Auswirkung |
|---:|---|---|
| `0` | keine Einschränkung | Laden und Entladen wie gewohnt möglich |
| `1` | Ladesperre vom Gerät gemeldet | Gerät erhält in `computeChargeWeights()` immer Gewicht 0 (Laden vom Netz gesperrt), Entladen bleibt unberührt |
| `2` | Entladesperre vom Gerät gemeldet | Gerät erhält in `computeDischargeWeights()` immer Gewicht 0 (Entladen gesperrt), Laden bleibt unberührt |

Ändert sich `socLimit` gegenüber dem vorherigen Zyklus, wird das einmalig
geloggt (`[Label]: socLimit=1 vom Geraet gemeldet - Laden vom Netz gesperrt
(Entladen weiterhin moeglich)` bzw. sinngemäß für `socLimit=2` und die
Rückkehr auf `0`). Der aktuelle Wert erscheint außerdem in jeder
Vorschau-Zeile in `applyOutputs()` (siehe Kapitel 8.10). Dieser Mechanismus
ist unabhängig von den lokal konfigurierten `minSoc`/`maxSoc`-Grenzen aus
Kapitel 4 – beide Sperren wirken parallel und additiv.

### 8.7) Startprotokoll (Banner)

Beim Scriptstart werden alle aktiven Konfigurationswerte einmalig ins Log
geschrieben – u. a. Geräteliste (Array-Index als `[devN]`, Label, IP,
Entladen-Status (`dischargeAllowed`), `minSoc`, `maxOutput`,
Lade-vom-Netz-Status inkl. `maxInputPower`/`maxSoc`, DRYRUN-Kennzeichnung),
Grid-Quelle (bei `remote` inkl. IP, bei `http_json` inkl.
URL/Feldname/Invert-Status), Intervall, Watchdog, HTTP-Timeout, Sollwert,
Hysterese, Dämpfungsfaktor, Verteil-Schwellen für Entladen und Laden,
Ausgleichs-Schwelle, Reverse-Start/Stop-Werte, Discharge-Start/Stop-Werte
(Kapitel 8.9), Richtungswechsel-Bremse (Kapitel 8.11), Fehlerschwelle,
Debug-, Signal- und KVS-Status. Der `[devN]`-Index im Banner entspricht dem
Array-Index in `CONFIG.devices` und damit dem `N` in den
per-Geräte-KVS-Keys (`zdmc_devN_...`, siehe Kapitel 13). Die Ausgabe erfolgt
zeilenweise über eine leicht zeitversetzte Timer-Kette (`printBannerLine`,
150 ms Abstand), um Truncation/Verlust einzelner Zeilen in der
Shelly-Konsole zu vermeiden.

Reihenfolge beim Start:

1. Banner wird zeilenweise ausgegeben.
2. Ist `signal.enabled` aktiv, wird eine Start-Nachricht verschickt
   ("... gestartet (N Geräte).").
3. `syncSocLimitsAll()` läuft einmalig über alle Geräte (siehe 8.6).
4. Erst danach startet der reguläre `interval`-Timer und damit der
   eigentliche Regelbetrieb.

### 8.8) Zeitlich gekoppelte Hysterese (spread → single)

Die reine Leistungs-Hysterese aus Kapitel 7 (`concentrateBelow`/`spreadAbove`)
prüft nur den *Momentanwert* des jeweiligen Ziels (Entladeziel bzw.
Ladeziel, seit V2.3.1 getrennt berechnet, siehe Kapitel 8.1/8.2). Bei
periodisch schwankenden Lasten knapp um diese Schwellen (Wolken/Sonne-Wechsel,
taktende Großverbraucher wie eine Heißluftfritteuse) reicht das allein nicht
aus – das Ziel pendelt dann ständig über und unter `concentrateBelow`, und
das Script würde ohne weitere Absicherung ebenso ständig zwischen
Konzentrations- und Verteilmodus hin- und herschalten (häufigere
Schreibvorgänge, unruhigeres Verhalten der Geräte).

Deshalb ist der Wechsel **`spread` → `single`** zusätzlich an eine Haltezeit
gekoppelt; der Wechsel **`single` → `spread`** bleibt bewusst sofort, da ein
kurzfristig steigender Bedarf möglichst schnell auf alle Geräte verteilt
werden soll.

**Zustand:** Jede Richtung führt einen eigenen Zähler:
`state.discharge.holdCycles` bzw. `state.charge.holdCycles`.


**Umrechnung Minuten → Zyklen:** Einmalig beim Start berechnet:

```
CONCENTRATE_HOLD_CYCLES = max(1, round(concentrateHoldMinutes * 60000 / interval))
```

Bei den Standardwerten (`concentrateHoldMinutes: 3`, `interval: 4000`) ergibt
das `CONCENTRATE_HOLD_CYCLES = 45` Zyklen.

**Zusammenspiel mit dem Kapazitäts-Override:** Reicht das aktuell aktive
Einzelgerät (`maxOutput`/`maxInputPower`) für das Ziel nicht mehr aus, wird
weiterhin **sofort** in den Verteilmodus gewechselt (siehe Kapitel 6a/6b) –
unabhängig von der Haltezeit-Logik. Auch dabei wird `holdCycles` auf 0
zurückgesetzt.

**Beispiel** (`concentrateBelow: 2000`, `spreadAbove: 2400`,
`concentrateHoldMinutes: 3`, `interval: 4000` → 45 Zyklen Haltezeit):

Ziel fällt von 2600 W auf 1800 W und bleibt dort für 2 Minuten (30 Zyklen),
steigt kurz auf 2100 W (Totzone – Zähler friert bei 30 ein, kein Reset),
fällt danach wieder auf 1800 W zurück: Der Zähler zählt ab hier weiter bei 30
– nach weiteren 15 Zyklen (45 insgesamt) erfolgt der Wechsel auf `"single"`.
Wäre das Ziel stattdessen kurz auf 2500 W gestiegen (über `spreadAbove`),
hätte der Zähler auf 0 zurückgesetzt und wäre komplett neu gestartet.

---

### 8.9) Start/Stop-Hysterese (Laden & Entladen)

Sowohl Laden als auch Entladen kennen je **zwei globale Schwellen** – eine
Start- und eine (niedrigere) Stop-Schwelle. Beide Schwellenpaare sind nach
demselben Prinzip aufgebaut, wirken aber auf zwei unterschiedlichen Ebenen:

| Schwelle | Wert (Standard) | Ebene |
|---|---|---|
| `dischargeStartupPower` | 35 W | **Aggregat** – einmal pro Zyklus, auf die Summe aller Geräte |
| `dischargeStopPower` | 15 W | **Pro Gerät/Geräteanteil** – jedes Mal, für jedes Gerät einzeln |
| `reverseStartupPower` | 30 W | **Aggregat** – einmal pro Zyklus, auf die Summe aller Geräte |
| `reverseStopPower` | 10 W | **Pro Gerät/Geräteanteil** – jedes Mal, für jedes Gerät einzeln |

**Die Start-Schwelle wirkt nur einmal, für das jeweilige (seit V2.3.1
getrennte, siehe Kapitel 8.1/8.2) Ziel, ganz oben in `calculate()`:**

```js
let alreadyDischarging = sumZen > 0;
if (dischargeTarget >= 0 &&
    (alreadyDischarging || dischargeTarget >= CONFIG.dischargeStartupPower)) {
  dischargeOutput = distributeDischarge(dischargeTarget, chargeExclude);
} else {
  dischargeOutput = zeroOutputs();   // Anlauf-Totzone: gar nicht erst starten
}
```

Sie prüft das **Entlade-Gesamtziel** (`dischargeTarget`), nicht den Anteil
eines einzelnen Geräts. Läuft die Entladung bereits (`sumZen > 0`, aus der
zuletzt gemessenen Ist-Leistung **aller** verfügbaren Geräte), greift die
Start-Schwelle gar nicht mehr – dann zählt nur noch die (niedrigere)
Stop-Schwelle. Die spiegelbildliche Prüfung für das Laden verwendet
`chargeTarget`/`sumZenReverse` und läuft, wie in Kapitel 6b beschrieben, im
selben Zyklus **vor** dieser Entlade-Prüfung.

**Die Stop-Schwelle wirkt dagegen wiederholt, für jedes Gerät einzeln** – im
Konzentrationsmodus direkt in `distributeDischarge()`, im Verteilmodus am
Ende von `waterFillDischarge()` (analog `waterFillCharge()` auf der
Ladeseite):

```js
if (o < CONFIG.dischargeStopPower) {
  o = 0;   // Anteil zu klein -> AUS, nicht auf einen Mindestwert angehoben
}
```

Das ersetzt das frühere pro-Gerät `minOutput`: Ein Gerät läuft entweder mit
sinnvoller Leistung oder gar nicht, nie dauerhaft mit winzigen,
ineffizienten Werten.

**Beispiel – ein Gerät, Entladen (`dischargeStartupPower: 35`,
`dischargeStopPower: 15`):**

| Zyklus | Ziel | Zustand vorher | Ergebnis | Warum |
|---:|---:|---|---:|---|
| 1 | 30 W | aus | **0 W** | unter Start-Schwelle (35 W), noch nicht aktiv → bleibt aus |
| 2 | 40 W | aus | **40 W** | ≥ Start-Schwelle (35 W) → läuft sofort mit vollem Zielwert an |
| 3 | 20 W | aktiv (40 W) | **20 W** | bereits aktiv, 20 W ≥ Stop-Schwelle (15 W) → bleibt an |
| 4 | 10 W | aktiv (20 W) | **0 W** | bereits aktiv, aber 10 W < Stop-Schwelle (15 W) → schaltet ab |
| 5 | 30 W | aus | **0 W** | wieder aus dem Stand: 30 W < Start-Schwelle (35 W) → bleibt aus |

Auffällig: Zyklus 3 (20 W) und Zyklus 5 (30 W) erhalten trotz höheren
Zielwerts unterschiedliche Ergebnisse – reiner Beleg der Start≠Stop-Hysterese
(Zyklus 3 profitiert davon, dass das Gerät bereits lief).

**Dieselbe Logik gespiegelt für Laden** (`reverseStartupPower: 30`,
`reverseStopPower: 10`) – nur mit umgekehrtem Vorzeichen und
`maxInputPower` statt `maxOutput` als Kappungsgrenze; siehe Kapitel 6b.

**Verteilmodus – ein wichtiger Randfall:** Die Stop-Schwelle wird **pro
Geräteanteil** geprüft, nicht auf die Summe. Sind mehrere Geräte gleichzeitig
aktiv (Verteilmodus) und der jeweilige Anteil jedes einzelnen Geräts liegt
unter der Stop-Schwelle, werden **alle** betroffenen Geräte auf 0 gesetzt –
auch wenn die Summe aller Anteile noch über der Start-Schwelle läge. Das ist
bewusst so (identisch zum bestehenden Verhalten von `waterFillCharge()`):
kein Sonderfall zwingt ein einzelnes Gerät zu einer Mindestleistung, wenn
sein fairer Anteil eigentlich zu klein wäre.

---

### 8.10) Richtungswechsel-Bremse (Beispiel)

**Warum überhaupt nötig:** Solarflows (ohne eigene smarte Umschaltrampe)
können bei sehr schnellen Vorzeichenwechseln des Smartmeters (z. B.
Sekundenbruchteil-Sprung von deutlichem Import auf deutlichen Export)
unnötig oft zwischen Laden und Entladen hin- und herschalten.
`directionChangeHoldCycles` bremst **nur** diesen Richtungswechsel (`acMode`
1↔2) – Leistungsänderungen **innerhalb** derselben Richtung sind davon nicht
betroffen und laufen weiterhin sofort (nur über die normale `hysteresis`
gefiltert). Ob eine solche Bremse nötig ist (oder nicht), kann nur der
Hersteller des jeweiligen Geräts beantworten. Das Script schafft hierfür
lediglich die Möglichkeit eines kontrollierten Übergangs.

**Zwei Werte pro Gerät, intern gepflegt:**

- `ds.realDirection` – die zuletzt **tatsächlich mit Leistung ≠ 0**
  geschriebene (oder bei `dryRun` simulierte) Richtung. Wird **nicht**
  aktualisiert, solange das Gerät im Standby (0 W) gehalten wird.
- `ds.reversalHoldCount` – Anzahl der Zyklen in Folge, in denen durchgehend
  ein Wechsel weg von `ds.realDirection` angefordert wurde.

**Ablauf, wenn ein Richtungswechsel ansteht (`enforceDirectionCooldown()`):**

1. Die Verteilung (Kapitel 6/8.1) berechnet wie gewohnt den rohen Zielwert
   für ein Gerät (`rawPlan`), unabhängig von der Bremse.
2. Ist der Zielwert **0 W** → `reversalHoldCount` wird zurückgesetzt, der
   Plan geht unverändert durch.
3. Stimmt die angeforderte Richtung mit `ds.realDirection` überein (oder
   existiert noch keine `realDirection`, z. B. direkt nach Scriptstart) →
   `reversalHoldCount` wird zurückgesetzt, der Plan geht unverändert durch.
4. Andernfalls (echter Richtungswechsel angefordert) wird
   `reversalHoldCount` um 1 erhöht:
   - Ist der neue Zählerstand **größer** als `directionChangeHoldCycles` →
     die Bremszeit ist abgelaufen, der rohe Plan geht unverändert durch,
     **direkt mit dem vollen aktuellen Zielwert** der neuen Richtung (kein
     schrittweises Hochfahren). `ds.realDirection` wird nach erfolgreichem
     Schreiben auf die neue Richtung aktualisiert.
   - Sonst → der Plan wird überschrieben: **Standby** (`acMode 1`, 0 W,
     `smartMode` gemäß `standbySmartModeZero`). Es erfolgt **kein**
     `acMode`-Wechsel am Gerät.

**Beispiel** (`interval: 4000` ms, `directionChangeHoldCycles: 2`):

| Zyklus | Ziel (roh) | `reversalHoldCount` danach | tatsächlich geschrieben | `realDirection` danach |
|---:|---:|---:|---:|---:|
| 1 | +500 W (Entladen) | 0 (keine `realDirection` vorhanden) | `acMode 2`, **500 W** | `2` |
| 2 | −500 W (Laden) | 1 (1 ≤ 2 → Bremse aktiv) | `acMode 1` **Standby**, **0 W** | bleibt `2` |
| 3 | −500 W (Laden) | 2 (2 ≤ 2 → Bremse weiter aktiv) | `acMode 1` **Standby**, **0 W** (kein neuer Schreibvorgang, da Wert/`acMode`/`smartMode` gegenüber Zyklus 2 unverändert) | bleibt `2` |
| 4 | −500 W (Laden) | 3 (3 > 2 → Bremse abgelaufen) | `acMode 1`, **−500 W**, sofort voller Wert | `1` |

Über zwei Zyklen (2 und 3) wird das Gerät im Standby gehalten, der eigentliche
Richtungswechsel erfolgt im dritten angeforderten Zyklus (Zyklus 4) – die
konfigurierten `directionChangeHoldCycles: 2` entsprechen also **zwei**
zurückgehaltenen Zyklen, bevor der Wechsel im übernächsten Zyklus zugelassen
wird.

**Wichtig, was die Bremse NICHT tut:** Sie sieht den eigentlichen
Sekundenbruchteil-Flip beim Smartmeter selbst nie – der liegt schneller als
die Abtastrate des Scripts. Sie verhindert stattdessen, dass das Script bei
mehreren aufeinanderfolgenden, aber echten Polls mit wechselndem Vorzeichen
jedes Mal sofort real umschaltet. Anders als eine reine Zeit-Sperre zählt sie
ausschließlich **Regelzyklen mit tatsächlich angefordertem Wechsel** – pendelt
der Zielwert zwischendurch auf 0 W zurück, beginnt die Zählung von vorn.

### 8.11) Bedeutung von `smartMode` (0 vs. 1)

Bei jedem Schreibvorgang (`/properties/write`) übermittelt das Script neben
`acMode`, `outputLimit` und `inputLimit` immer auch ein Feld `smartMode`.
Dieses Kapitel fasst zusammen, wann das Script welchen Wert setzt und was
das bewirkt. 

**Wo `smartMode` im Code gesetzt wird – `planWrite()`:**

```js
function planWrite(target, cfg, ds) {
  if (target === 0) {
    // Standby (auch Volltank): immer acMode 1
    return { acMode: 1, outputLimit: 0, inputLimit: 0,
      smartMode: CONFIG.standbySmartModeZero ? 0 : 1 };
  }

  if (target > 0) {
    return { acMode: 2, outputLimit: target, inputLimit: 0, smartMode: 1 }; // export
  }

  return { acMode: 1, outputLimit: 0, inputLimit: Math.abs(target), smartMode: 1 }; // laden
}
```

Die identische Fallunterscheidung findet sich zusätzlich in
`enforceDirectionCooldown()` (Kapitel 8.11), wenn dort anstelle des
eigentlichen Plans ein Standby-Ersatzplan zurückgegeben wird – auch dieser
synthetische 0-W-Plan setzt `smartMode` nach genau derselben Regel.

**Die Regel in Worten:**

| Situation | `acMode` | `smartMode` |
|---|---|---|
| Zielwert = 0 W (Standby, inkl. durch die Richtungswechsel-Bremse erzwungenem Standby) | `1` | `CONFIG.standbySmartModeZero ? 0 : 1` |
| Entladen/Export (Zielwert > 0 W) | `2` | immer `1` |
| Laden vom Netz (Zielwert < 0 W) | `1` | immer `1` |

Außerhalb des Standby-Falls schreibt das Script also **immer** `smartMode: 1`
– das ist im Code nicht konfigurierbar. Variabel ist ausschließlich der Wert
für den 0-W-Standby-Fall, gesteuert über den einen CONFIG-Schalter
`standbySmartModeZero` (siehe Kapitel 4):

```js
// 0W: true->smartMode 0, false->1
standbySmartModeZero: true,
```

- `standbySmartModeZero: true` → im Standby wird `smartMode: 0` geschrieben.
- `standbySmartModeZero: false` → im Standby wird ebenfalls `smartMode: 1`
  geschrieben, also derselbe Wert wie beim aktiven Laden/Entladen.

**Wirkung auf Geräteseite:** Zendure dokumentiert die genaue Bedeutung von
`smartMode` nicht offiziell öffentlich; das folgende basiert auf dem
Verhalten, das in den Testläufen mit dieser Script-Familie beobachtet wurde,
und ist daher als Erfahrungswert zu verstehen, nicht als garantierte
Herstellerspezifikation.  Beobachtet werden konnte, dass Solarflows mit `smartmode =1`nicht in den Standby gehen und weiter aktiv  sind mit geringen Leistungsabgaben (z.B. 21W). Die Nutzung von `smartmode = 0`erscheint hier als Lösungsoption.

- **`smartMode: 1`** – das Gerät übernimmt Daten in den RAM des Gerätes. 
- **`smartMode: 0`** – die Daten werden in den Flashspeicher des Gerätes geschrieben. Dies wird ausschließlich im 0-W-Standby-Fall
  verwendet (sofern `standbySmartModeZero: true` gesetzt ist). Ob und wie
  stark sich das Geräteverhalten dadurch gegenüber `smartMode: 1` bei 0 W
  unterscheidet, hängt vom jeweiligen Gerätetyp/Firmwarestand ab und wurde
  im Rahmen dieser Doku nicht abschließend untersucht.

Da `standbySmartModeZero` nur den Standby-Fall betrifft, hat der Schalter
**keinen** Einfluss auf das eigentliche Regelverhalten (Verteilung,
Hysterese, Richtungswechsel-Bremse) – er ändert ausschließlich, mit welchem
`smartMode`-Wert ein Gerät bei 0 W geparkt wird. 

> Achtung: das hochfrequente Schreiben von Daten mit `smartmode = 0` darf nicht erfolgen und kann den Flashspeicher schädigen. Wer kein ungewöhnliches Verhalten feststellt, sollte `standbySmartModeZero: false` setzen

## 9) Ablauf der Regelung (Diagramm)

```mermaid
flowchart TD
    A(["Zyklus-Start, alle CONFIG.interval ms"]) --> B{"Vorheriger Zyklus noch aktiv?"}
    B -->|"ja"| B1["Zyklus ueberspringen"]
    B -->|"nein"| C["Watchdog starten (lock)"]
    C --> D["Netzleistung lesen"]
    D --> E{"Erfolgreich?"}
    E -->|"nein"| E1["Fehler zaehlen, unlock"]
    E -->|"ja"| F["Alle Geraete sequentiell lesen: SOC, Ist-Leistung"]
    F --> G{"Mind. 1 Geraet verfuegbar?"}
    G -->|"nein"| G1["Zyklus ueberspringen, unlock"]
    G -->|"ja"| H["Summe Geraete berechnen, dedupliziert nach IP: sumZen (alle verfuegbaren) und sumZenReverse (nur reverse:true)"]
    H --> H1["updateGridReverseLock(): gridReverse fleet-weit sperren/freigeben (nur bei gridReverseMode=dynamic)"]
    H1 --> I1["Entladeziel: raw = Grid - Setpoint + sumZen, gedaempft -> dischargeTarget"]
    H1 --> I2["Ladeziel: rawCharge = Grid - Setpoint + sumZenReverse - excessSocLimit1, unabhaengig gedaempft -> chargeTarget"]

    I2 --> L1{"Mind. 1 Geraet mit reverse:true?"}
    L1 -->|"nein"| M2["chargeOutput: alle Geraete 0 W"]
    L1 -->|"ja"| L2{"chargeTarget < 0 UND (bereits am Laden ODER Bedarf ueber reverseStartupPower)?"}
    L2 -->|"nein"| M2
    L2 -->|"ja"| N["Gewicht je Geraet = maxSoc - SOC, nur reverse:true (0 bei socLimit=1)"]
    N --> P{"Modus: Hysterese ueber concentrateBelow / spreadAbove + Haltezeit (spread->single)"}
    P -->|"Konzentration"| S["Sticky-Geraet waehlen: hoechstes Gewicht, sanfter Ausgleich"]
    P -->|"Verteilung"| T["Wasserfuellung, gedeckelt an maxInputPower (< reverseStopPower wird 0)"]
    S --> W{"maxInputPower des Geraets reicht?"}
    W -->|"nein, sofort"| T
    W -->|"ja"| X["chargeOutput je Geraet (< reverseStopPower wird 0)"]
    T --> X

    X --> X1["chargeExclude: Geraete mit chargeOutput != 0 merken"]
    M2 --> X1

    I1 --> J1{"dischargeTarget >= 0 UND (bereits am Entladen ODER Bedarf ueber dischargeStartupPower)?"}
    X1 --> J1
    J1 -->|"nein"| M["dischargeOutput: alle Geraete 0 W"]
    J1 -->|"ja"| K["Gewicht je Geraet = SOC - minSoc (0 bei dischargeAllowed:false, socLimit=2 ODER Geraet in chargeExclude)"]
    K --> O{"Modus: Hysterese ueber concentrateBelow / spreadAbove + Haltezeit (spread->single)"}
    O -->|"Konzentration"| Q["Sticky-Geraet waehlen: hoechstes Gewicht, sanfter Ausgleich"]
    O -->|"Verteilung"| R["Wasserfuellung, gedeckelt an maxOutput (< dischargeStopPower wird 0)"]
    Q --> U{"maxOutput des Geraets reicht?"}
    U -->|"nein, sofort"| R
    U -->|"ja"| V["dischargeOutput je Geraet (< dischargeStopPower wird 0)"]
    R --> V

    V --> Z1["Pro Geraet: chargeOutput != 0? -> chargeOutput verwenden, sonst dischargeOutput"]
    M --> Z1

    Z1 --> CD1

    CD1{"Pro Geraet: Zielwert = 0 W?"}
    CD1 -->|"ja"| CD1z["reversalHoldCount = 0"]
    CD1z --> Y
    CD1 -->|"nein"| CD1b{"Richtung weicht von realDirection ab? (letzte tats. Nicht-Null-Richtung)"}
    CD1b -->|"nein"| CD1y["reversalHoldCount = 0"]
    CD1y --> Y
    CD1b -->|"ja"| CD2["reversalHoldCount + 1"]
    CD2 --> CD3{"reversalHoldCount > directionChangeHoldCycles?"}
    CD3 -->|"ja"| Y
    CD3 -->|"nein"| CD4["Standby erzwingen: acMode 1, 0 W (kein Umschalten)"]
    CD4 --> Y

    Y["Pro Geraet: Aenderung ggue. zuletzt EFFEKTIV geschriebenem Wert mind. CONFIG.hysteresis, ODER acMode/smartMode geaendert?"] --> Z{"dryRun?"}
    Z -->|"ja"| AA["Nur loggen (inkl. simuliertem acMode/Standby): wuerde schreiben X W"]
    Z -->|"nein"| AB["Schreiben: POST an Geraet (acMode, outputLimit/inputLimit, smartMode)"]
    AB --> AC{"Erfolgreich, code 200?"}
    AC -->|"ja"| AD["acMode, outputLimit & smartMode uebernehmen, realDirection ggf. aktualisieren, Fehlerzaehler zuruecksetzen"]
    AC -->|"nein"| AE["Fehler zaehlen, naechster Zyklus: erneuter Versuch"]

    AD --> AF["unlock, Watchdog stoppen"]
    AE --> AF
    AA --> AF
    AF --> A
```


## 10) Hinweis: Performance, Grenzen und Status-Prüfung des Shelly

**Performance & Grenzen**

- Community-Script, kein offizielles Zendure- oder Shelly-Produkt. Keine
  Garantie für Funktion oder Genauigkeit – Einsatz auf eigenes Risiko,
  insbesondere bei automatisierter Steuerung realer Ladeleistungen.
- Shelly-Scripts laufen im selben Task wie die restliche Geräte-Firmware und
  teilen sich dessen Rechenzeit – sie dürfen nicht lange blockieren. Andere
  parallel laufende Funktionen auf demselben Gerät (Energiemessung,
  Cloud-Verbindung, weitere Scripts) konkurrieren um dieselben Ressourcen.
- Begrenzter Script-Speicher (in unseren Tests ca. 25 KB gesamt pro Script,
  geräte-/firmwareabhängig) und begrenzte Aufruf-Tiefe – bei vielen Geräten
  oder eigenen Erweiterungen der Logik kann das an Grenzen stoßen (in diesem
  Script bereits durch gezielte `Timer.set(0, ...)`-Sprünge abgefangen, siehe
  Testverlauf).
- Maximal 3 Scripts gleichzeitig laufend pro Shelly-Gerät.
- Alle Geräte-Anfragen laufen bewusst sequentiell, nicht parallel – die
  Zykluszeit steigt linear mit der Anzahl der Geräte. Bei vielen Geräten
  `CONFIG.interval` und `CONFIG.watchdog` ggf. großzügiger wählen.
- Kein Echtzeitverhalten garantiert – WLAN-Aussetzer, Netzwerklatenz und
  reale Rampzeiten der Wechselrichter können zu spürbaren Verzögerungen
  führen.
- Interner Zustand (aktives Gerät, Fehlerzähler, Glättung) geht bei einem
  Geräte-Neustart verloren und beginnt bei null – keine Persistenz über einen
  Neustart hinweg.


---

## 11) Bekannte Einschränkung

Da HTTP-Aufrufe asynchron laufen, kann es grundsätzlich zu einer Race
Condition zwischen einem Watchdog-Reset und einem noch laufenden
HTTP-Callback kommen (der Callback wirkt sich ggf. auf einen bereits neu
gestarteten Zyklus aus). Im Multi-Device-Script wird dem bereits aktiv
entgegengewirkt: Jeder relevante Callback prüft `myCycle !== state.cycleId`
(`debugStale()`) und verwirft veraltete Antworten, statt sie auf einen
inzwischen neueren Zyklus anzuwenden (siehe Kapitel 8.3/8.1). Damit ist die
in der Einzelgerät-Version noch offene Einschränkung hier größtenteils
adressiert – ausgeschlossen ist eine Restunschärfe bei sehr knapp getakteten
`interval`/`watchdog`-Kombinationen dennoch nicht vollständig. Seit V2.4.4
ist `httpTimeout` fest auf 3 s verdrahtet und `watchdog` wird automatisch
als `interval × 2.5` abgeleitet (siehe 8.3) – wer hier zusätzlichen
Sicherheitsabstand möchte, kann das nur noch indirekt über eine großzügigere
Wahl von `interval` erreichen.

## 12) Logging 

Jede Zeile im Log beginnt mit einem Zeitstempel-Präfix, das vom Shelly-System selbst gesetzt wird:

```
[YYYY-MM-DD HH:MM:SS] [Script 1] <Nachricht>
```

Dieses Präfix wird im Folgenden weggelassen und nur die eigentliche Nachricht erläutert.

---

### 12.1) Start-Banner (einmalig beim Start)

Wird beim Skriptstart einmal komplett ausgegeben:

```
--------------------------------
Verion 3.2.0 (gridReverseMode: dynamic/always1/always2)
Multi-Device Controller gestartet
Geraete    : 2
  - [dev0] SF2400Pro (192.168.169.42): Entladen ja, minSoc 10%, maxOutput 2300 W, Laden vom Netz ja (maxInput 2300 W, maxSoc 100%)
  - [dev1] SF800Pro (192.168.69.231): Entladen ja, minSoc 25%, maxOutput 800 W, Laden vom Netz ja (maxInput 1000 W, maxSoc 100%)
Grid source: local
Interval   : 4000 ms
Watchdog   : 10000 ms
Setpoint   : 0 W
Hysteresis : 12 W (pro Geraet)
Damping    : 0.65
Entladen   : ein Geraet unter 600 W, verteilen ueber 1000 W
Laden      : ein Geraet unter 600 W, verteilen ueber 1000 W
Konzentrieren-Haltezeit: 3 min (45 Zyklen) - gilt fuer spread->single, discharge+charge
Ausgleich  : ab 10 Prozentpunkten Vorsprung, sofort
Reverse Start/Stop: 35 W / 15 W
Discharge Start/Stop: 35 W / 15 W
Richtungswechsel-Bremse: 2 Takt(e) (pro Geraet)
Err.Thresh : 5
Debug      : deaktiviert
Signal     : aktiviert (WEBHOOK)
KVS-Feature: deaktiviert (kein Live-Override)
gridReverse-Modus: dynamic
--------------------------------
```

Enthält die vollständige zum Startzeitpunkt aktive Konfiguration (`CONFIG`-Block). Diese Werte ändern sich während des Betriebs nicht mehr, außer bei aktivem KVS-Live-Override (`setpoint`, `dischargeAllowed`, `reverse` je Gerät).

---

### 12.2) Zyklus-Kopfzeile ("Netzsaldo"-Zeile)

Wird **einmal pro Regelzyklus** ausgegeben (Standardintervall: 4000 ms) und definiert den Beginn eines neuen Zyklus im Log.

```
Netzsaldo: -4 W | Ist-Summe: 387 W | Regelsignal: 384 W | Ladekorrektur: 0 W
```

| Feld | Herkunft im Code | Bedeutung |
|---|---|---|
| **Netzsaldo** | `state.gridPower` | Aktuell gemessene Netzleistung. Negativ = Einspeisung/Überschuss, positiv = Bezug. Da der Setpoint 0 W ist, entspricht dieser Wert direkt der Regelabweichung. |
| **Ist-Summe** | `sumZen` | Summe der tatsächlichen Ist-Leistung **aller** erreichbaren Geräte (unabhängig davon, ob sie gerade laden dürfen). |
| **Regelsignal** | `dischargeTarget` | Geglättetes (Damping-Faktor) kombiniertes Entlade-Zielsignal für alle Geräte zusammen — **vor** der Verteilung auf einzelne Geräte. |
| **Ladekorrektur** | `chargeTarget − dischargeTarget` | Differenz zwischen dem separat berechneten Lade-Zielsignal und dem Regelsignal. **0 W**, solange kein Gerät ladegesperrt ist (`socL 1`). Wird ungleich 0, wenn ein Gerät zwar ladegesperrt ist, aber mehr liefert als kommandiert — dann zeigt dieser Wert direkt die Korrekturgröße für die übrigen Geräte. |

**Wichtig:** Ein positives Regelsignal bedeutet "aktuell entladen/exportieren", ein negatives (`Regelsignal + Ladekorrektur < 0` und unterhalb der Start-Schwelle) bedeutet "aktuell laden vom Netz". Das eigentliche Ladesignal selbst wird nicht mehr separat angezeigt, ergibt sich aber aus `Regelsignal + Ladekorrektur`.

---

### 12.3) Pro-Geräte-Statuszeile

Wird **pro Gerät und Zyklus** direkt nach der Netzsaldo-Zeile ausgegeben (eingerückt mit zwei Leerzeichen):

```
  SF2400Pro: SOC 88% | socL 0 | gridR 1 | Ist 523 W | Soll 799 W | acMode 2 (Export)
```

| Feld | Bedeutung |
|---|---|
| `SOC` | Aktueller Ladezustand des Geräts in %. `n/a`, wenn das Gerät im aktuellen Zyklus nicht erreichbar war (letzter bekannter Wert wird dann für die Regelung weiterverwendet). |
| `socL` (socLimit) | `0` = uneingeschränkt, `1` = Ladesperre (Netzladung gesperrt, Entladen weiterhin möglich), `2` = Entladesperre (Entladen gesperrt, Laden weiterhin möglich). Wird direkt vom Gerät gemeldet. |
| `gridR` (gridReverse) | Aktueller Wert der `gridReverse`-Eigenschaft des Geräts. `n/a`, solange noch kein Wert vom Gerät bekannt ist. |
| `Ist` | Tatsächlich vom Gerät gemeldete aktuelle Leistung (`zenPower`), unabhängig vom kommandierten Wert. |
| `Soll` | Für dieses Gerät im aktuellen Zyklus berechneter Ziel-Leistungswert (nach Verteilung des kombinierten Regelsignals auf die Geräte). |
| `acMode` | `1` = Import/Idle, `2` = Export. Die Zahl gibt den intern geplanten Modus wieder, in Klammern die Klartext-Bezeichnung. |

**Optionale Zusätze am Zeilenende:**
- `[Cooldown haelt Standby]` — Richtungswechsel wurde durch die Richtungswechsel-Bremse blockiert, Gerät bleibt im Standby.
- `[DRYRUN - wird nicht geschrieben]` — Gerät ist im Simulationsmodus (`dryRun: true`), es wird nichts an das Gerät gesendet.

---

### 12.4) Aktionszeilen (nur bei tatsächlicher Änderung)

Diese Zeilen erscheinen **nur**, wenn tatsächlich ein Schreibvorgang an ein Gerät ausgelöst wird (nicht in jedem Zyklus):

```
SF2400Pro: Leistung gesetzt: 799 W (Export, smartMode 1)
```
Bestätigt einen erfolgreichen Schreibvorgang der Zielleistung. `smartMode 0` bedeutet Standby-Zwangsabschaltung (nur bei `standbySmartModeZero: true` relevant), `smartMode 1` ist der Normalbetrieb.

```
  SF800Pro: gridReverse=2 gesetzt
  SF800Pro: gridReverse=2 fehlgeschlagen
```
Umschaltung der `gridReverse`-Eigenschaft (Netz-Ladefreigabe des Geräts). Wird nur bei `gridReverseMode: "dynamic"` und Kapazitätsänderung ausgelöst, zentral geprüft über `updateGridReverseLock()` (siehe Kapitel 6d).

---

### 12.5) Ereigniszeilen (Zustandsänderungen)

Erscheinen nur bei tatsächlichem Übergang, nicht in jedem Zyklus:

| Meldung | Auslöser |
|---|---|
| `<Geraet>: socLimit=1 vom Geraet gemeldet - Laden vom Netz gesperrt (Entladen weiterhin moeglich)` | Übergang `socL` → 1 (i. d. R. SOC erreicht `maxSoc`) |
| `<Geraet>: socLimit=2 vom Geraet gemeldet - Entladen gesperrt (Laden weiterhin moeglich)` | Übergang `socL` → 2 (i. d. R. SOC erreicht `minSoc`) |
| `<Geraet>: socLimit wieder 0 - Laden und Entladen uneingeschraenkt moeglich` | Übergang zurück auf `socL` = 0 |
| `<Geraet>: SOC-Obergrenze erreicht (X% >= Y%) - Laden vom Netz gesperrt` | Interne Sperre durch das Script selbst (`maxSoc`-Schwelle), unabhängig vom geräteseitigen `socLimit` |
| `<Geraet>: SOC wieder unter Obergrenze (X% < Y%) - Laden bei Bedarf wieder moeglich` | Gegenstück dazu |
| `Ausgleich: bevorzugtes Geraet wechselt zu <Geraet> (Vorsprung X Prozentpunkte)` | SOC-Rebalancing zwischen den Geräten greift |
| `Ziel ueber maxOutput von <Geraet> - wechsle sofort in den Mehrere-Geraete-Modus` | Entlade-Zielwert übersteigt die Kapazität des bevorzugten Einzelgeräts → Umschaltung auf Spread-Modus |
| `Ladebedarf ueber maxInputPower von <Geraet> - wechsle sofort in den Mehrere-Geraete-Modus` | Analog für den Lademodus |
| `Richtungswechsel blockiert (X/Y Takte) fuer <Geraet>` | Die Richtungswechsel-Bremse verhindert einen sofortigen Lade-/Entlade-Wechsel |
| `Kein Geraet erreichbar - Zyklus uebersprungen` | Alle konfigurierten Geräte waren im aktuellen Zyklus nicht erreichbar; der Zyklus wird ohne Regelung beendet |

---

### 12.6) Fehlermeldungen

Einheitliches Format für alle wiederkehrenden technischen Fehler:

```
FEHLER (<Label>/<Typ>): <Meldungstext> - aufeinanderfolgende Fehler: <N>
```

| Label/Typ | Bedeutung |
|---|---|
| `<Geraet>/connect` | Gerät unter der konfigurierten IP nicht erreichbar |
| `<Geraet>/write` | Schreibvorgang (Leistung setzen) fehlgeschlagen |
| `<Messquelle>/em` | Netzmesswert (Grid) konnte nicht gelesen werden |
| `System/watchdog` | Ein Regelzyklus hat das Watchdog-Zeitlimit überschritten und wurde als hängengeblieben markiert |
| `KVS/kvs` | Live-Override-Werte konnten nicht aus dem KVS gelesen werden (nur bei `kvsEnabled: true`) |

Der Zähler `aufeinanderfolgende Fehler` läuft hoch, solange derselbe Fehlertyp beim selben Gerät/System in Folge auftritt, und wird bei erfolgreichem Zyklus wieder auf 0 zurückgesetzt. Ab `errorThreshold` (Banner: `Err.Thresh`) aufeinanderfolgenden Fehlern wird einmalig eine Signal-/Webhook-Benachrichtigung ausgelöst; bei Behebung erfolgt eine weitere Benachrichtigung ("Fehler behoben").

---

### 12.7) Sonstige Meldungen

- `Sende Webhook-Benachrichtigung...` / `Webhook-Benachrichtigung erfolgreich gesendet.` — Versand externer Benachrichtigungen (nur bei `signal.enabled: true`).
- `<Geraet>: SoC-Grenzwerte synchronisiert (minSoc X%, maxSoc Y%)` — einmalig beim Start, Übertragung der konfigurierten SOC-Grenzen an das Gerät.
- `<Geraet>: SoC-Sync uebersprungen - ...` — SOC-Grenzwert-Synchronisierung beim Start fehlgeschlagen (Gerät nicht erreichbar, Parse-Fehler oder fehlende Seriennummer).
- Zeilen mit vorangestelltem `DEBUG` erscheinen ausschließlich bei `debug: true` in der Konfiguration und sind nicht Teil des regulären Betriebs-Logs.

---

### 12.8) Wertetabellen (Kurzreferenz)

| Feld | Wert | Bedeutung |
|---|---|---|
| `socLimit` (socL) | 0 | Normalbetrieb, keine Einschränkung |
| | 1 | Ladesperre (Laden vom Netz gesperrt) |
| | 2 | Entladesperre (Entladen gesperrt) |
| `gridReverse` (gridR) | 1 | Netzexport freigegeben |
| | 2 | Netzexport gesperrt |
| `acMode` | 1 | Import/Idle |
| | 2 | Export |

---
### 12.9) Debug

**Befehle zur Statusprüfung** (im Browser aufrufen, `<IP>` durch die
Shelly-Adresse ersetzen):

| Zweck | Befehl |
|---|---|
| Laufende Scripts auflisten (IDs, Name, Status) | `http://<IP>/rpc/Script.List` |
| Speicherverbrauch eines bestimmten Scripts | `http://<IP>/rpc/Script.GetStatus?id=<ID>` |
| Geräte-Betriebszeit, RAM des Gesamtsystems | `http://<IP>/rpc/Sys.GetStatus` |

**Debugmodus aktivieren**

1️⃣ Parameter `debug: true` setzen

<img width="800" alt="image" src="https://github.com/user-attachments/assets/2ed33bde-ccd8-406f-9233-5b9ffcd7dd8d" />

**Script starten**

2️⃣ Auswerten

* zeigt alle Initalisierungsparameter
* zeigt Verteilungslogik
* zeigt Zykluszeiten
* zeigt REST-Call Aufrufe
* alle Zeilen mit "DEBUG" am Anfang werden nur mit `debug: true` ausgegeben
* Fehlersituationen und Verworfene Zyklen werden sichtbar(er)

**siehe Kapitel 12 Logging**

**Shelly Log aus der Konsole kopieren**

<img width="800" alt="image" src="https://github.com/user-attachments/assets/8a639d77-8734-448d-9171-7b406ba843a4" />


**Langzeitlog erstellen**

siehe: https://github.com/surfer1264/Zendure-Stuff/tree/main/shelly_script/Script_poller



## 13) Live-Override der Regelparameter per KVS (z. B. Home Assistant)

**KVS = Key-Value Store**

...ist gedacht für User, die Einfluss auf die Regelparameter nehmen wollen, ohne die Shelly Konfiguration im Script erneuern zu müssen, sozusagen "online" "on the fly"

[Script herunterladen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/zerooutput_multi_kvs.js)

Ein globaler Wert plus zwei Werte **pro Gerät** lassen sich **ohne Neustart
und ohne Code-Änderung** von außen überschreiben – über den eingebauten
Key-Value-Store (KVS) des Shelly. Das Script liest die passenden Keys zu
Beginn jedes Zyklus und übernimmt gültige Werte sofort in `CONFIG`; ist KVS
nicht erreichbar oder ein Key ungültig (außerhalb des Gültigkeitsbereichs),
bleibt der zuletzt gültige Wert unverändert – die Regelung läuft immer
unbeeinflusst weiter. 

**Zwei zusätzliche Steuerparameter im Script (`CONFIG`, nicht per KVS überschreibbar)**

Neben den drei live-überschreibbaren Werten unten gibt es zwei Schalter, die
das KVS-Feature selbst steuern. Diese werden **nur im Script** (`CONFIG`-Block,
siehe auch Kapitel 4) gesetzt, nicht per `KVS.Set` von außen:

| CONFIG-Parameter | Standard | Wirkung |
|---|---|---|
| `kvsEnabled` | `false` | Hauptschalter für das gesamte Feature. `false` (Standard) deaktiviert `KVS.GetMany` pro Zyklus und das Seeding beim Start komplett – alle drei Werte unten sind dann fest auf die CONFIG-Werte eingefroren, ein `KVS.Set` von außen bleibt wirkungslos. Muss explizit auf `true` gesetzt werden, wenn die Live-Overrides (z. B. via Home Assistant) genutzt werden sollen. |
| `kvsForceReseed` | `false` | Nur relevant bei `kvsEnabled: true`. Steuert das Verhalten beim **Start**: `false` (Standard) befüllt nur fehlende Keys mit den CONFIG-Werten, vorhandene (auch live gesetzte) Werte bleiben unangetastet. `true` überschreibt bei **jedem** Start **alle** Keys mit den aktuellen CONFIG-Werten – z. B. nützlich, um nach einer CONFIG-Änderung einen alten Override gezielt zurückzusetzen. Danach unbedingt wieder auf `false` stellen, siehe Warnhinweis unten. |

**Die drei live-überschreibbaren Werte:**

| KVS-Key | überschreibt | Gültigkeitsbereich |
|---|---|---|
| `zdmc_setpoint` | `CONFIG.setpoint` | -50 ...50 (W) |
| `zdmc_devN_dischargeAllowed` | `CONFIG.devices[N].dischargeAllowed` | `0` oder `1` – `N` = Array-Index des Geräts (siehe `[devN]` im Start-Banner, Kapitel 8.7). Ein Key pro Gerät, z. B. `zdmc_dev0_dischargeAllowed`, `zdmc_dev1_dischargeAllowed`, ... |
| `zdmc_devN_reverse` | `CONFIG.devices[N].reverse` | `0` oder `1` – `N` = Array-Index des Geräts (siehe `[devN]` im Start-Banner, Kapitel 8.7). Ein Key pro Gerät, z. B. `zdmc_dev0_reverse`, `zdmc_dev1_reverse`, ... |

`hysteresis` und `dampingFactor` sind reine `CONFIG`-Werte und aktuell
**nicht** per KVS überschreibbar.

> ⚠️ **Warnhinweis: Schreibvorgänge in den KVS-Speicher des Shelly**
>
> Der KVS ist **Flash-gestützt** – der interne Speicherchip des Shelly
> verträgt nur eine begrenzte Anzahl an Schreibzyklen. Das betrifft
> ausschließlich **Schreibvorgänge** (`KVS.Set`), **nicht** Lesevorgänge:
>
> - **Lesen** (`KVS.GetMany`) passiert **jeden Zyklus** (alle paar Sekunden)
>   – das belastet den Flash-Speicher **nicht**.
> - **Geschrieben** wird vom Script selbst nur **einmal beim Start**
>   (Seeding, siehe Kapitel 4/8.6): normalerweise nur für tatsächlich
>   fehlende Keys, bei `kvsForceReseed: true` dagegen bei **jedem** Neustart
>   für **alle** Keys neu.
> - Der eigentliche Verschleiß entsteht durch **externe** Schreibvorgänge,
>   z. B. aus Home Assistant. Gelegentliche, bewusste Bedienung (Klick auf
>   einen Switch/Regler) ist unkritisch – problematisch wird es erst, wenn
>   eine Automation **regelmäßig** (z. B. sekündlich per Polling oder bei
>   jedem Sensor-Update) automatisch schreibt, statt nur bei tatsächlicher
>   Nutzer-Interaktion.
>
> **Empfehlungen:**
> - `kvsForceReseed` nur kurzzeitig auf `true` setzen, einmal neu starten
>   lassen, danach **wieder auf `false`** zurückstellen – sonst schreibt
>   **jeder** künftige Neustart (Redeploy, Stromausfall, Watchdog-Reset, ...)
>   unnötig alle Keys neu.
> - Home-Assistant-Automationen so bauen, dass `KVS.Set` nur bei
>   tatsächlicher Nutzer-Interaktion feuert (siehe Beispiele unten,
>   optimistische `switch`/`number`-Entities) – nicht zyklisch/gepollt.
> - Wird das Feature gar nicht genutzt: `kvsEnabled: false` setzen (siehe
>   oben) – dann entfällt auch der lesende Aufruf pro Zyklus vollständig.
>
> Unabhängig davon gilt: Die Werte im KVS bleiben auch bei gestopptem
> Script erhalten. Ein normaler Neustart (`kvsForceReseed: false`)
> überschreibt sie **nicht** – sie bilden weiterhin die Grundlage der
> Regelung.

**Anwendungsbeispiel 1: Sollwert per curl setzen**

Ganz ohne Home Assistant testbar, direkt im LAN gegen die Shelly-eigene
RPC-API:

```bash
curl -X POST "http://<shelly-ip>/rpc/KVS.Set" \
  -H "Content-Type: application/json" \
  -d '{"key":"zdmc_setpoint","value":-50}'
```

Kontrolle, ob der Wert angekommen ist:

```bash
curl "http://<shelly-ip>/rpc/KVS.Get?key=zdmc_setpoint"
```

Spätestens im nächsten Regelzyklus wird der neue Sollwert übernommen
(sichtbar auch im Shelly-Log).

**Anwendungsbeispiel 1b: Ein Gerät gezielt vom Entladen ausschließen**

Den Array-Index `N` des gewünschten Geräts vorher im Start-Banner ablesen
(`[devN]`-Präfix vor dem Label, Kapitel 8.7). Beispiel: Gerät mit Index `1`
(z. B. "SF800") soll nicht mehr entladen, aber weiter laden dürfen:

```bash
curl -X POST "http://<shelly-ip>/rpc/KVS.Set" \
  -H "Content-Type: application/json" \
  -d '{"key":"zdmc_dev1_dischargeAllowed","value":0}'
```

Wieder freigeben:

```bash
curl -X POST "http://<shelly-ip>/rpc/KVS.Set" \
  -H "Content-Type: application/json" \
  -d '{"key":"zdmc_dev1_dischargeAllowed","value":1}'
```

**In Home Assistant** eignet sich dafür ein `rest_command` + `switch`
(Top-Level-Key `template:`) Duo – ohne separaten Helfer und ohne Automation,
da der Switch selbst den Aufruf in `turn_on`/`turn_off` auslöst:

```yaml
rest_command:
  zdmc_set_dev1_discharge_allowed:
    url: "http://<shelly-ip>/rpc/KVS.Set"
    method: POST
    content_type: "application/json"
    payload: '{"key":"zdmc_dev1_dischargeAllowed","value":{{ value }}}'

template:
  - switch:
      - name: "Zendure SF800 Entladen erlaubt"
        unique_id: zdmc_dev1_discharge_allowed
        turn_on:
          - action: rest_command.zdmc_set_dev1_discharge_allowed
            data:
              value: 1
        turn_off:
          - action: rest_command.zdmc_set_dev1_discharge_allowed
            data:
              value: 0
```

Den Switch als normale Schalter-/Button-Karte ins Dashboard legen – ein
Klick löst sofort den KVS-Aufruf aus, keine zusätzliche Automation nötig.
Für weitere Geräte das Duo duplizieren und `dev1`/`SF800` durch den
jeweiligen Index/Namen ersetzen (Key, `rest_command`-Name und Switch-Entity
konsistent halten). **Hinweis:** Da bewusst kein `state`-Template angegeben
ist, läuft der Switch optimistisch (Standardverhalten bei fehlendem
`state`) – er zeigt an, was zuletzt geklickt wurde, ohne Rückmeldung, ob
der Shelly den Wert tatsächlich übernommen hat.

**Anwendungsbeispiel 1c: Laden vom Netz (`reverse`) für ein Gerät umschalten**

Funktioniert analog zu 1b, nur mit `zdmc_devN_reverse` statt
`zdmc_devN_dischargeAllowed`. Beispiel: Gerät mit Index `1` (z. B. "SF800")
soll zusätzlich gezielt aus dem Netz laden dürfen:

```bash
curl -X POST "http://<shelly-ip>/rpc/KVS.Set" \
  -H "Content-Type: application/json" \
  -d '{"key":"zdmc_dev1_reverse","value":1}'
```

Wieder sperren:

```bash
curl -X POST "http://<shelly-ip>/rpc/KVS.Set" \
  -H "Content-Type: application/json" \
  -d '{"key":"zdmc_dev1_reverse","value":0}'
```

**In Home Assistant** dasselbe `rest_command` + `switch`-Duo wie in 1b,
nur mit eigenem Key/Namen:

```yaml
rest_command:
  zdmc_set_dev1_reverse:
    url: "http://<shelly-ip>/rpc/KVS.Set"
    method: POST
    content_type: "application/json"
    payload: '{"key":"zdmc_dev1_reverse","value":{{ value }}}'

template:
  - switch:
      - name: "Zendure SF800 Laden vom Netz erlaubt"
        unique_id: zdmc_dev1_reverse
        turn_on:
          - action: rest_command.zdmc_set_dev1_reverse
            data:
              value: 1
        turn_off:
          - action: rest_command.zdmc_set_dev1_reverse
            data:
              value: 0
```

Auch hier gilt: optimistischer Switch (kein `state`-Template), Hinweise wie
in Beispiel 1b.

**Anwendungsbeispiel 2: Home Assistant**

Wie in Beispiel 1b: kein separater Helfer und keine Automation nötig. Die
globale Regelgröße `setpoint` bekommt eine `number`-Template-Entity, die den
passenden `rest_command` direkt in ihrer eigenen `set_value`-Aktion aufruft.
Die beiden Geräte-Schalter `dischargeAllowed` und `reverse` sind boolesch
und daher über `switch`-Entities abgedeckt (Beispiel 1b/1c).

1️⃣ `rest_command` anlegen (in `configuration.yaml`, Top-Level-Key
`rest_command:`):

```yaml
rest_command:
  zdmc_set_setpoint:
    url: "http://<shelly-ip>/rpc/KVS.Set"
    method: POST
    content_type: "application/json"
    payload: '{"key":"zdmc_setpoint","value":{{ value }}}'
```

`value` ist dabei kein Zufallsname – `rest_command` reicht jedes zusätzliche
Datenfeld aus dem Aktionsaufruf 1:1 als Template-Variable in den `payload`
durch (siehe Schritt 2, `data: value: ...`).

2️⃣ `number`-Template-Entity anlegen (Top-Level-Key `template:`), mit
sinnvollen Slider-Grenzen (die eigentliche Absicherung bleibt aber die
KVS-Validierung im Script selbst, siehe Kapitel 4):

```yaml
template:
  - number:
      - name: "Zendure Setpoint"
        unique_id: zdmc_setpoint
        min: -1000
        max: 1000
        step: 10
        unit_of_measurement: "W"
        icon: mdi:transmission-tower
        set_value:
          - action: rest_command.zdmc_set_setpoint
            data:
              value: "{{ value }}"
```

Die Entity landet als normale Zahlen-/Schieberegler-Karte im Dashboard, ganz
ohne `input_number`-Helfer und ohne `automation:`-Block. **Hinweis:** Da
bewusst kein `state`-Template angegeben ist, läuft die Entity im
optimistischen Modus (Standardverhalten bei fehlendem `state`) – der
angezeigte Wert ist der zuletzt eingestellte, ohne Rückmeldung, ob der
Shelly ihn tatsächlich übernommen hat, und ohne Vorbelegung (`initial`)
direkt nach einem HA-Neustart, bis einmal am Regler gezogen wurde. Der
zuletzt per KVS gesetzte Wert im Shelly bleibt davon unberührt.

**KVS Store im Shelly**

![alt text](image.png)