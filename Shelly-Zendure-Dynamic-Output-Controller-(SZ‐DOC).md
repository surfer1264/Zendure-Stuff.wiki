# Shelly Zendure Dynamic Output Controller

Steuerskript für einen Shelly Pro 3PM zur lokalen, cloud-unabhängigen Regelung
der Ausgabeleistung eines Zendure SolarFlow-Systems (getestet mit SolarFlow 800,
2 Batteriepacks und  Zendure Solarflow 2400Pro).

---

## 1) Zweck

Das Skript regelt die Ausgabeleistung der Zendure-Batterie so, dass **möglichst
wenig Energie vom bzw. ins öffentliche Netz fließt** (Nulldurchgangsregelung /
Eigenverbrauchsoptimierung), wahlweise auch auf einen frei wählbaren Sollwert.

Kernprinzipien:

- **Lokal & cloud-unabhängig:** Die Netzleistung wird direkt vom Shelly Pro 3PM
  gemessen, die Kommunikation mit der Zendure erfolgt per lokaler HTTP-API.
  Kein Umweg über die Zendure-Cloud – das Skript funktioniert auch bei
  Internetausfall.
- **Flexibler Einsatzort:** Über die Betriebsart `gridSource` kann das
  Skript entweder direkt auf einem Shelly Pro 3EM laufen (`"local"`) oder
  auf einem beliebigen anderen Shelly-Gerät im gleichen Netzwerk laufen
  und die Netzleistung per RPC von einem Pro 3EM abrufen (`"remote"`).
- **Reaktive Regelung:** Alle paar Sekunden wird die aktuelle Netzleistung
  gemessen und die Solarflow-Ausgabeleistung entsprechend nachgeführt.
- **Ausfallerkennung:** Fehlerhafte Messwerte, nicht erreichbare Geräte oder
  fehlgeschlagene Schreibvorgänge werden erkannt, gezählt und optional per
  Signal-Nachricht gemeldet.

Hintergrund: Entstanden nach einem größeren Ausfall der Zendure-Cloud
(09.07.2026), um die Regelung unabhängig von externen Diensten zu machen.

**KuDo**s an meinen besten Freund: **Daniel** für Umsetzung und Idee. Ich habe nur noch ein paar Sachen nachgeschärft, Konfigurationen ergänzt und das bekannte Nachrichtenmodul eingehangen.


---

## 2) Konfiguration

Alle Einstellungen befinden sich im `CONFIG`-Objekt am Anfang des Skripts.

| Parameter | Standardwert | Beschreibung |
|---|---|---|
| `zendure` | – (muss gesetzt werden) | IP-Adresse des Zendure-Geräts im lokalen Netz |
| `gridSource` | `"local"` | Betriebsart der Netzleistungsmessung: `"local"` = Skript läuft direkt auf dem Shelly Pro 3EM; <br>`"remote"` = Skript läuft auf einem beliebigen anderen Shelly-Gerät und liest den Pro 3EM per RPC über das Netzwerk aus |
| `gridSourceIp` | – | IP-Adresse des Shelly Pro 3EM. Nur relevant/benötigt, wenn `gridSource = "remote"` |
| `gridSourceEmId` | `0` | EM-Kanal-ID am Pro 3EM, die ausgelesen wird (in der Regel `0`) |
| `interval` | `3000` ms | Zykluszeit der Regelschleife |
| `watchdog` | `5000` ms | Maximale Zeit für einen vollständigen Regelzyklus, bevor er zwangsweise zurückgesetzt wird |
| `minSoc` | `10` % | Unterhalb dieses Ladezustands wird keine Ausgabe mehr angefordert (Ausgabe = 0 W) |
| `minOutput` | `50` W | Mindest-Ausgabewert, sobald überhaupt Bedarf besteht (verhindert ineffiziente Kleinstwerte) |
| `maxOutput` | `800` W | Maximale Ausgabeleistung |
| `setpoint` | `0` W | Ziel-Netzleistung, auf die geregelt wird (0 = Nullregelung; negativ = leichter Export; positiv = leichter Import erlaubt) |
| `hysteresis` | `5` W | Mindeständerung gegenüber dem letzten Wert, bevor ein neuer Schreibvorgang an die Zendure gesendet wird |
| `errorThreshold` | `3` | Anzahl aufeinanderfolgender Fehler desselben Typs, bevor eine Signal-Benachrichtigung ausgelöst wird |
| `signal.enabled` | `false` | Aktiviert/deaktiviert Signal-Benachrichtigungen |
| `signal.phone` | `"PHONE-STRING"` | Telefonnummer für CallMeBot (z. B. `+4917XXXXXXXX`) |
| `signal.apiKey` | `"YOUR_API_KEY"` | API-Key von CallMeBot |

**Minimal notwendige Anpassung vor dem ersten Start:** `CONFIG.zendure` auf die
IP-Adresse des Solarflow setzen. Alle anderen Werte sind optional und mit
sinnvollen Standardwerten vorbelegt.

---

## 3) Voraussetzung

### Allgemein (beide Betriebsarten)

- **Zendure-Gerät:** Im lokalen Netzwerk erreichbar, mit fester/bekannter
  IP-Adresse. Die lokale HTTP-API muss aktiv sein (`/properties/report`,
  `/properties/write`).
- **HEMS-Kopplung entfernen:** Die Zendure muss in der Zendure-App **aus dem
  HEMS (Home Energy Management System)** entfernt werden, da sonst die
  App/Cloud parallel eigene Steuerbefehle sendet und mit diesem Skript
  kollidiert.
- **Netzwerkverbindung** zwischen dem Shelly, auf dem das Skript läuft, und
  der Zendure (gleiches LAN/WLAN, keine Firewall-Blockade auf den genutzten
  Ports).
- **Shelly-Skript-Umgebung:** Unterstützung für `Shelly.call("HTTP.GET"/"HTTP.Request")`,
  `Timer.set/clear` (sowie im lokalen Modus zusätzlich `Shelly.getComponentStatus`).
  Standard auf Shelly-Gen2/3-Geräten mit aktivierter Skript-Engine.
- **Für Signal-Benachrichtigungen (optional):**
  - Ein bei [CallMeBot](https://www.callmebot.com/blog/free-api-signal-send-messages/)
    registrierter Signal-Account mit API-Key.
  - Internetzugang des Shelly zum Versenden der Benachrichtigung (die
    Kernregelung selbst benötigt dafür **kein** Internet – nur der optionale
    Alarmversand).

### Zusätzlich bei `gridSource = "local"`

- Das Skript muss **direkt auf einem Shelly Pro 3EM** installiert sein, mit
  aktiviertem Energiemess-Kanal `em:0` (misst die Netzleistung am
  Hausanschluss).

### Zusätzlich bei `gridSource = "remote"`

- Ein Shelly Pro 3EM mit aktivem Energiemess-Kanal `em:0` muss **im
  Netzwerk erreichbar** sein (feste/bekannte IP-Adresse), auf dem die
  Skript-lose Standard-Firmware läuft und dessen RPC-API
  (`/rpc/EM.GetStatus`) erreichbar ist.
- Das Skript selbst kann dann auf **jedem beliebigen Shelly Gen2/3-Gerät
  mit Skript-Unterstützung** laufen (z. B. Shelly Plus, Shelly Pro, egal
  ob mit eigener Leistungsmessung oder nicht) – es benötigt lediglich
  Netzwerkzugriff auf den Pro 3EM.
- Etwas höhere Latenz pro Regelzyklus durch den zusätzlichen HTTP-Call;
  `CONFIG.watchdog` bei Bedarf großzügiger einstellen.

---
### Allgemein (beide Betriebsarten)

- **Zendure-Gerät:** Im lokalen Netzwerk erreichbar, mit fester/bekannter
  IP-Adresse. Die lokale HTTP-API muss aktiv sein (`/properties/report`,
  `/properties/write`).
- **HEMS-Kopplung entfernen:** Die Zendure muss in der Zendure-App **aus dem
  HEMS (Home Energy Management System)** entfernt werden, da sonst die
  App/Cloud parallel eigene Steuerbefehle sendet und mit diesem Skript
  kollidiert.
- **Netzwerkverbindung** zwischen dem Shelly, auf dem das Skript läuft, und
  der Zendure (gleiches LAN/WLAN, keine Firewall-Blockade auf den genutzten
  Ports).
- **Shelly-Skript-Umgebung:** Unterstützung für `Shelly.call("HTTP.GET"/"HTTP.Request")`,
  `Timer.set/clear` (sowie im lokalen Modus zusätzlich `Shelly.getComponentStatus`).
  Standard auf Shelly-Gen2/3-Geräten mit aktivierter Skript-Engine.
- **Für Signal-Benachrichtigungen (optional):**
  - Ein bei [CallMeBot](https://www.callmebot.com/blog/free-api-signal-send-messages/)
    registrierter Signal-Account mit API-Key.
  - Internetzugang des Shelly zum Versenden der Benachrichtigung (die
    Kernregelung selbst benötigt dafür **kein** Internet – nur der optionale
    Alarmversand).

### Zusätzlich bei `gridSource = "local"`

- Das Skript muss **direkt auf einem Shelly Pro 3EM** installiert sein, mit
  aktiviertem Energiemess-Kanal `em:0` (misst die Netzleistung am
  Hausanschluss).

### Zusätzlich bei `gridSource = "remote"`

- Ein Shelly Pro 3EM mit aktivem Energiemess-Kanal `em:0` muss **im
  Netzwerk erreichbar** sein (feste/bekannte IP-Adresse), auf dem die
  Skript-lose Standard-Firmware läuft und dessen RPC-API
  (`/rpc/EM.GetStatus`) erreichbar ist.
- Das Skript selbst kann dann auf **jedem beliebigen Shelly Gen2/3-Gerät
  mit Skript-Unterstützung** laufen (z. B. Shelly Plus, Shelly Pro, egal
  ob mit eigener Leistungsmessung oder nicht) – es benötigt lediglich
  Netzwerkzugriff auf den Pro 3EM.
- Etwas höhere Latenz pro Regelzyklus durch den zusätzlichen HTTP-Call;
  `CONFIG.watchdog` bei Bedarf großzügiger einstellen.

---

## 4) Detailfunktionalität

### 4.1 Ablauf eines Regelzyklus

1. **Timer** löst alle `interval` ms (Standard 3 s) `update()` aus.
2. `update()` prüft `state.busy`:
   - Falls ein vorheriger Zyklus noch läuft → Zyklus wird übersprungen
     (`"Previous cycle still running"`).
   - Andernfalls: `lock()` setzt `state.busy = true` und startet einen
     Watchdog-Timer (`watchdog` ms).
3. `readGridPower()` liest den aktuellen Netz-Leistungswert vom lokalen
   EM-Kanal (`em:0`).
   - Fehlt der Messwert, wird ein Fehler vom Typ `em` gemeldet, der Zyklus
     abgebrochen und `unlock()` aufgerufen – **ohne** dass `readZendure()`
     überhaupt aufgerufen wird (spart einen unnötigen HTTP-Call).
4. `readZendure()` fragt per HTTP GET `/properties/report` den aktuellen
   Zendure-Status ab (Ladezustand, aktuelle Ausgabeleistung, Seriennummer).
   - Nicht erreichbar → Fehlertyp `connect`.
   - Antwort nicht parsbar → Fehlertyp `json`.
   - Keine Seriennummer in der Antwort → Fehlertyp `serial`.
5. `calculate()` ermittelt die neue Ausgabeleistung:
   - Nur aktiv, wenn `soc > minSoc` (strikt größer).
   - `output = (gridPower - setpoint) + zenOutput`, gerundet.
   - Begrenzung: `0 ≤ output ≤ maxOutput`.
   - Liegt der Wert zwischen 1 W und `minOutput`, wird er auf `minOutput`
     angehoben.
6. **Hysterese-Prüfung:** Weicht der neue Wert um weniger als `hysteresis`
   vom zuletzt gesetzten Wert ab, wird **kein** neuer Schreibvorgang
   ausgelöst (Zyklus endet mit `unlock()`).
7. Bei relevanter Änderung: `writeZendure()` sendet den neuen Grenzwert per
   HTTP POST `/properties/write` an die Zendure.
   - Erfolgreich → Fehlertyp `write` wird zurückgesetzt.
   - Fehlgeschlagen → Fehlertyp `write` wird hochgezählt.
8. Am Ende jedes Pfades wird `unlock()` aufgerufen, was `state.busy = false`
   setzt und den Watchdog-Timer löscht.

### 4.2 Watchdog

Bei `lock()` wird ein Timer über `watchdog` ms (Standard 5 s) gestartet.
Läuft er ab, ohne dass `unlock()` zuvor aufgerufen wurde (z. B. weil ein
HTTP-Call hängt), wird `state.busy` zwangsweise zurückgesetzt und ein Fehler
vom Typ `watchdog` gemeldet. So bleibt das Skript auch nach einem hängenden
Request handlungsfähig und startet im nächsten Zyklus neu.

### 4.3 Fehlerzähler & Benachrichtigung

Für sechs unabhängige Fehlerarten wird jeweils ein Zähler geführt:

| Typ | Ausgelöst durch |
|---|---|
| `em` | Lokaler Energiemesswert (`em:0`) nicht verfügbar |
| `connect` | Zendure nicht erreichbar (HTTP-Fehler) |
| `json` | Antwort der Zendure nicht als JSON parsbar |
| `serial` | Keine Seriennummer in der Zendure-Antwort |
| `write` | Schreibvorgang an die Zendure fehlgeschlagen |
| `watchdog` | Zyklus durch Watchdog abgebrochen |

Ablauf:

- Jeder Fehlschlag eines Typs erhöht dessen Zähler (`reportError`).
- Jeder Erfolg dieses Typs setzt den Zähler zurück (`reportSuccess`).
- Erreicht ein Zähler den konfigurierten `errorThreshold` (Standard: 3
  aufeinanderfolgende Fehlschläge), wird **einmalig** eine Signal-Nachricht
  gesendet – erst wenn der Fehler behoben ist, wird bei erneutem Auftreten
  wieder benachrichtigt.
- Ist eine Benachrichtigung aktiv und der Fehler behebt sich, wird
  automatisch eine „behoben"-Meldung per Signal verschickt.

Dieses Schwellwert-Verfahren verhindert Alarm-Spam bei einzelnen,
kurzzeitigen Netzwerk-Ausreißern und meldet nur anhaltende Probleme.

### 4.4 Signal-Benachrichtigung (CallMeBot)

`sendSignalMessage(text)` sendet Nachrichten über die kostenlose
CallMeBot-Signal-API per HTTP GET. Sonderzeichen werden über `simpleEncode()`
URL-kodiert (Leerzeichen, Umlaute, Satzzeichen etc.). Die Funktion ist
inaktiv, solange `CONFIG.signal.enabled = false` gesetzt ist – die
Kernregelung ist davon vollständig unabhängig.

### 4.5 Startprotokoll

Beim Skriptstart werden alle aktiven Konfigurationswerte einmalig ins Log
geschrieben (Intervall, Watchdog, SOC-Grenze, Min/Max-Ausgabe, Sollwert,
Hysterese, Fehlerschwelle, Signal-Status) – nützlich zur Kontrolle nach
Anpassungen oder einem Neustart.

---

## Bekannte Einschränkung

Da HTTP-Aufrufe asynchron laufen, kann es in seltenen Fällen zu einer
Race Condition zwischen einem Watchdog-Reset und einem noch laufenden
HTTP-Callback kommen (der Callback ruft `unlock()` ggf. auf einen bereits
neu gestarteten Zyklus auf). Dies ist bisher nicht gesondert behandelt.
