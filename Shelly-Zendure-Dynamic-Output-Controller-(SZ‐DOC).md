# Zendure Dynamic Output Controller

Steuerskript zur lokalen, **cloud-unabhängigen** Regelung der Ausgabeleistung
eines Zendure SolarFlow-Systems (getestet mit SolarFlow 800, 2 Batteriepacks und SF2400Pro).

Das Skript kann die Netzleistung auf drei Arten ermitteln: **direkt auf einem
Shelly Pro 3EM** laufend (lokale Messung), **auf einem beliebigen anderen
Shelly-Gerät**, das die Netzleistung per Netzwerk von einem Shelly Pro 3EM
abruft, oder **generisch von jedem anderen Smart Meter**, das seine
Messwerte per HTTP als JSON bereitstellt (z. B. dem Zendure Smart Meter 3CT).

Das Script supportet alle Solarflow-Geräte mit zenSDK-Schnittstelle (SF800 und Neuer).

Das Script ist als **Alternative** zu HomeAssistent oder ähnlichem gedacht.

---
**In Kürze**
* **Install & Run**: nur IP Adresse des Hubs eingeben und das Script läuft (alles andere ist voreingestellt)
* Konfigurierbar ist aber (Klammerwerte sind Defaults):
  * Sollwert (0W)
  * Hysterese (10W)
  * Dämpfung (0,6)
  * Taktung (3 Sek)
  * Minimale Leistung (35W)
  * maximale Leistung (800W)
  * Minimale Soc-Einstellung (15%) als doppelter Boden zur Firmware
  * AC-Laden/Überschussladen aktivierbar (reverse: false)
  * Ladeleistung (1200W)
  * Maximale SoC-Einstellung (100%) als Abfangpunkt für das Laden
  * Benachrichtigungsfunktion aktivierbar (Signal, Whatsapp...über Callmebot) (signal_enabled: false)

---

## 1) Zweck

Das Skript regelt die Ausgabeleistung der Zendure-Batterie so, dass **möglichst
wenig Energie vom bzw. ins öffentliche Netz fließt** (Nulldurchgangsregelung /
Eigenverbrauchsoptimierung), wahlweise auch auf einen frei wählbaren Sollwert.
Optional kann die Batterie bei Bedarf auch **aktiv aus dem Netz geladen**
werden (bidirektionale Regelung).

Kernprinzipien:

- **Lokal & cloud-unabhängig:** Die Netzleistung wird lokal im Netzwerk
  gemessen (siehe Betriebsarten unten), die Kommunikation mit der Zendure
  erfolgt per lokaler HTTP-API. Kein Umweg über die Zendure-Cloud – das
  Skript funktioniert auch bei Internetausfall.
- **Flexibler Einsatzort:** Über die Betriebsart `gridSource` kann das
  Skript entweder direkt auf einem Shelly Pro 3EM laufen (`"local"`),
  auf einem beliebigen anderen Shelly-Gerät im gleichen Netzwerk laufen
  und die Netzleistung per RPC von einem Pro 3EM abrufen (`"remote"`),
  oder die Netzleistung generisch von **jedem** Smart Meter mit einer
  JSON-über-HTTP-Schnittstelle beziehen (`"http_json"`, z. B. Zendure
  Smart Meter 3CT). Details und Besonderheiten der drei Varianten siehe
  Abschnitt 2a.
- **Bidirektional (optional):** Neben dem normalen Export/Entladen kann
  die Zendure über `CONFIG.reverse` bei Bedarf auch gezielt aus dem Netz
  geladen werden – sinnvoll z. B. wenn ein weiterer Wechselrichter im
  Hausnetz einspeist und ein rechnerisches Defizit entsteht.
- **Reaktive Regelung:** Alle paar Sekunden wird die aktuelle Netzleistung
  gemessen und die Batterie-Leistung (Entladen oder Laden) entsprechend
  gedämpft nachgeführt.
- **Ausfallerkennung:** Fehlerhafte Messwerte, nicht erreichbare Geräte oder
  fehlgeschlagene Schreibvorgänge werden erkannt, gezählt und optional per
  Signal-Nachricht gemeldet.

Hintergrund: Entstanden nach einem größeren Ausfall der Zendure-Cloud
(09.07.2026), um die Regelung unabhängig von externen Diensten zu machen.

---

## 2) Konfiguration


[Download Script](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zerooutput.js) und Copy/Paste in die Script Engine vom Shelly.

Alle Einstellungen befinden sich im `CONFIG`-Objekt am Anfang des Skripts.

| Parameter | Standardwert | Beschreibung |
|---|---|---|
| `zendure` | – (muss gesetzt werden) | IP-Adresse des Zendure-Geräts im lokalen Netz |
| `gridSource` | `"local"` | Betriebsart der Netzleistungsmessung: `"local"` = Skript läuft direkt auf dem Shelly Pro 3EM; `"remote"` = Skript läuft auf einem beliebigen anderen Shelly-Gerät und liest den Pro 3EM per RPC über das Netzwerk aus; `"http_json"` = Skript liest die Netzleistung generisch per HTTP GET von einem beliebigen JSON-Smart-Meter (z. B. Zendure Smart Meter 3CT) |
| `gridSourceIp` | – | IP-Adresse des Shelly Pro 3EM. **Nur** relevant/benötigt, wenn `gridSource = "remote"` |
| `gridSourceEmId` | `0` | EM-Kanal-ID am Pro 3EM, die ausgelesen wird (in der Regel `0`). **Nur** relevant, wenn `gridSource = "remote"` |
| `gridSourceUrl` | `"http://<IP-of-your-meter>/properties/report"` | Vollständige URL des generischen JSON-Smart-Meters, inkl. Pfad. **Nur** relevant, wenn `gridSource = "http_json"`. Beispiel Zendure Smart Meter 3CT: `http://192.168.178.150/properties/report` |
| `gridSourceField` | `"total_power"` | Name des JSON-Felds in der Antwort von `gridSourceUrl`, das die gesamte Netzleistung in Watt enthält. **Nur** relevant, wenn `gridSource = "http_json"` |
| `gridSourceInvert` | `false` | `true`, falls das Vorzeichen von `gridSourceField` umgekehrt zur Erwartung des Skripts ist (positiv = Bezug vom Netz). Siehe Abschnitt 2a zur Vorzeichenprüfung. **Nur** relevant, wenn `gridSource = "http_json"` |
| `interval` | `3000` ms | Zykluszeit der Regelschleife |
| `watchdog` | `5000` ms | Maximale Zeit für einen vollständigen Regelzyklus, bevor er zwangsweise zurückgesetzt wird |
| `minSoc` | `15` % | Unterhalb dieses Ladezustands wird keine Ausgabe mehr angefordert (Ausgabe = 0 W) |
| `minOutput` | `35` W | Mindest-Ausgabewert, sobald überhaupt Bedarf besteht (verhindert ineffiziente Kleinstwerte) |
| `maxOutput` | `800` W | Maximale Ausgabeleistung |
| `setpoint` | `0` W | Ziel-Netzleistung, auf die geregelt wird (0 = Nullregelung; negativ = leichter Export; positiv = leichter Import erlaubt) |
| `hysteresis` | `10` W | Mindeständerung gegenüber dem letzten Wert, bevor ein neuer Schreibvorgang an die Zendure gesendet wird |
| `dampingFactor` | `0.6` | Dämpfungs-/Verstärkungsfaktor der Regelung (`0 < x ≤ 1`). Der Ausgabewert springt nicht direkt zum berechneten Zielwert, sondern nähert sich ihm pro Zyklus nur um diesen Anteil der Restdifferenz an. `1.0` = keine Dämpfung (Sofortsprung), kleinere Werte = sanftere, trägere Regelung. Die SOC-Sicherheitsabschaltung umgeht diese Dämpfung immer. |
| `reverse` | `false` | Aktiviert das Laden der Zendure **aus dem Netz**, sobald der berechnete Zielwert negativ wird (rechnerisches Defizit). Sinnvoll nur, wenn ein weiterer Wechselrichter im Hausnetz einspeist. `false` = wie im Ursprungsverhalten nur Export möglich |
| `maxInputPower` | `1200` W | Maximale Leistung, die beim Laden aus dem Netz gezogen werden darf. Nur relevant, wenn `reverse = true` |
| `reverseStartupPower` | `30` W | Mindest-Ladeleistung, ab der das Laden aus dem Netz überhaupt erst gestartet wird (Totzone gegen unnötiges Anspringen). Nur relevant, wenn `reverse = true` |
| `reverseStopPower` | `10` W | Ladeleistung, unterhalb derer das Laden wieder gestoppt wird (muss ≤ `reverseStartupPower` sein – wird beim Skriptstart sonst automatisch korrigiert). Nur relevant, wenn `reverse = true` |
| `maxSoc` | `100` % | Obergrenze für das Laden aus dem Netz: Ab diesem Ladezustand wird der Ladezweig sofort und ungedämpft gesperrt (Spiegelbild zu `minSoc` auf der Entlade-Seite). Eigenständige, skriptseitige Absicherung – unabhängig von der (nicht einsehbaren) Firmware-eigenen Überladeschutz-Logik der Zendure. Nur relevant, wenn `reverse = true` |
| `errorThreshold` | `5` | Anzahl aufeinanderfolgender Fehler desselben Typs, bevor eine Signal-Benachrichtigung ausgelöst wird |
| `signal.enabled` | `false` | Aktiviert/deaktiviert Signal-Benachrichtigungen |
| `signal.phone` | `"PHONE-STRING"` | Telefonnummer für CallMeBot (z. B. `+4917XXXXXXXX`) |
| `signal.apiKey` | `"YOUR_API_KEY"` | API-Key von CallMeBot |

**Minimal notwendige Anpassung vor dem ersten Start:** `CONFIG.zendure` auf die
IP-Adresse der Zendure setzen. Alle anderen Werte sind optional und mit
sinnvollen Standardwerten vorbelegt.

---

## 2a) Die drei Grid-Quellen im Überblick

> **Kurz gesagt:** `"local"` ist am schnellsten und zuverlässigsten, läuft
> aber zwingend auf dem Pro 3EM selbst. `"remote"` und `"http_json"` geben
> dir Freiheit, das Skript auf **jedem** Shelly laufen zu lassen — der
> Unterschied liegt nur darin, *welches* Messgerät im Netz abgefragt wird.

| | `"local"` | `"remote"` | `"http_json"` |
|---|---|---|---|
| **Wo läuft das Skript?** | zwingend **auf dem Shelly Pro 3EM** selbst | auf **jedem** Shelly Gen2/3-Gerät | auf **jedem** Shelly Gen2/3-Gerät |
| **Messquelle** | `Shelly.getComponentStatus("em:X")` – interner Gerätespeicher | HTTP RPC `/rpc/EM.GetStatus` eines Shelly Pro 3EM | HTTP GET auf eine beliebige, frei konfigurierbare JSON-URL |
| **Unterstützte Geräte** | nur der Pro 3EM, auf dem das Skript selbst läuft | ausschließlich Shelly Pro 3EM (Standard-Firmware, unverändert) | **beliebige** Smart Meter mit flachem JSON über HTTP GET, z. B. Zendure Smart Meter 3CT, aber auch zukünftige/andere Fabrikate |
| **Relevante Config-Felder** | `gridSourceEmId` | `gridSourceIp`, `gridSourceEmId` | `gridSourceUrl`, `gridSourceField`, `gridSourceInvert` |
| **Feldname der Leistung** | fest `total_act_power` (Shelly-intern) | fest `total_act_power` | frei konfigurierbar über `gridSourceField` (z. B. `"total_power"` beim 3CT) |
| **Latenz** | keine – synchroner, lokaler Zugriff, kein Netzwerk-Roundtrip | ein zusätzlicher HTTP-Call pro Zyklus | ein zusätzlicher HTTP-Call pro Zyklus |
| **Netzwerk nötig?** | nein | ja, zum Pro 3EM | ja, zum jeweiligen Meter |
| **Besonderheit** | schnellste & robusteste Variante, da kein HTTP-Fehlerfall möglich | Pro 3EM bleibt unangetastet mit Standard-Firmware; Skript selbst kann auf schwächerer Hardware laufen | **Vorzeichen vorher prüfen!** Nicht jeder Hersteller definiert „positiv = Bezug vom Netz" gleich – ggf. `gridSourceInvert: true` setzen (siehe unten) |

### Vorzeichen bei `"http_json"` prüfen

Das Skript erwartet durchgängig: **positiv = Import/Bezug vom Netz,
negativ = Export ins Netz**. Bei `"local"` und `"remote"` ist das durch die
Shelly-eigene `total_act_power`-Definition automatisch korrekt. Bei
`"http_json"` hängt es vom jeweiligen Hersteller ab – das muss einmalig
geprüft werden:

1. `gridSourceInvert: false` lassen und Skript starten.
2. Einen größeren Verbraucher im Haus einschalten (mehr Netzbezug erwartet).
3. In der Shelly-Konsole die Zeile `Grid: ... W` beobachten.
4. Wird der Wert **positiver** → Vorzeichen passt, nichts weiter zu tun.
5. Wird der Wert **negativer** → `gridSourceInvert: true` setzen und erneut testen.

### Eigene/weitere Smart Meter einbinden

`"http_json"` ist bewusst generisch gehalten, damit sich künftig auch andere
Fremd-Smart-Meter ohne Codeänderung anbinden lassen – es müssen nur drei
Werte angepasst werden:

```js
gridSource: "http_json",
gridSourceUrl: "http://<IP-des-Messgeraets>/<passender-Pfad>",
gridSourceField: "<Feldname-mit-der-Gesamtleistung-in-Watt>",
gridSourceInvert: false, // ggf. nach Test auf true setzen
```

Voraussetzung ist lediglich, dass das Gerät auf einen einfachen HTTP GET ein
**flaches JSON-Objekt** zurückgibt (keine Authentifizierung, keine
verschachtelten Arrays) und darin ein Feld mit der **gesamten** Netzleistung
in Watt enthalten ist. Das Feld selbst herausfinden geht am einfachsten,
indem man die URL im Browser aufruft und die Antwort durchsucht.

**Beispiel Zendure Smart Meter 3CT:**

```
http://<IP>/properties/report
→ {"timestamp":...,"deviceId":"...","a_aprt_power":0,"b_aprt_power":16,
   "c_aprt_power":-14,"total_power":2}
```

Hier ist `total_power` das gesuchte Feld (die Werte `a_aprt_power` /
`b_aprt_power` / `c_aprt_power` sind die Scheinleistungen der drei
Einzelphasen und für dieses Skript nicht relevant).

---

## 3) Voraussetzung

### Allgemein (alle Betriebsarten)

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

### bei `gridSource = "local"`

- Das Skript muss **direkt auf einem Shelly Pro 3EM** installiert sein, mit
  aktiviertem Energiemess-Kanal `em:0` (misst die Netzleistung am
  Hausanschluss).

### bei `gridSource = "remote"`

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

### bei `gridSource = "http_json"`

- Ein Smart Meter (z. B. **Zendure Smart Meter 3CT**), das im lokalen Netz
  erreichbar ist (feste/bekannte IP-Adresse) und seine Messwerte über einen
  einfachen HTTP-GET-Endpunkt als **flaches JSON-Objekt ohne
  Authentifizierung** liefert.
- Der genaue Feldname mit der Gesamtleistung (`gridSourceField`) muss vorab
  bekannt sein bzw. durch Aufruf der URL im Browser ermittelt werden –
  siehe Beispiel in Abschnitt 2a.
- Das **Vorzeichen** der gelieferten Leistung sollte einmalig geprüft und
  bei Bedarf über `gridSourceInvert: true` korrigiert werden (siehe
  Abschnitt 2a).
- Wie bei `"remote"` kann das Skript selbst auf **jedem beliebigen Shelly
  Gen2/3-Gerät** mit Skript-Unterstützung laufen; es benötigt lediglich
  Netzwerkzugriff auf das Messgerät.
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
3. `readGridPower()` ermittelt den aktuellen Netz-Leistungswert, abhängig
   von `CONFIG.gridSource`:
   - **`"local"`:** Liest direkt `Shelly.getComponentStatus("em:<gridSourceEmId>")` –
     synchron, kein Netzwerk-Roundtrip.
   - **`"remote"`:** HTTP GET auf `http://<gridSourceIp>/rpc/EM.GetStatus?id=<gridSourceEmId>`
     – die Standard-RPC-API, die jeder Shelly Pro 3EM auch für andere
     Geräte im Netz bereitstellt. Der zurückgelieferte `total_act_power`-Wert
     wird identisch zum lokalen Modus weiterverarbeitet.
   - **`"http_json"`:** HTTP GET auf die frei konfigurierbare `gridSourceUrl`
     (z. B. `/properties/report` beim Zendure Smart Meter 3CT). Aus der
     JSON-Antwort wird das ebenfalls frei konfigurierbare Feld
     `gridSourceField` ausgelesen (z. B. `total_power`) und bei Bedarf per
     `gridSourceInvert` im Vorzeichen umgedreht, bevor es identisch zu den
     anderen beiden Modi weiterverarbeitet wird. `"remote"` und
     `"http_json"` teilen sich intern dieselbe Auswertungslogik
     (`handleGenericGridResponse()`) – der einzige Unterschied ist die
     abgefragte URL und der erwartete Feldname.
   - In allen drei Fällen wird bei Fehlschlag (kein Messwert, Gerät nicht
     erreichbar, Antwort nicht parsbar, Feld fehlt) ein Fehler vom Typ `em`
     gemeldet, der Zyklus abgebrochen und `unlock()` aufgerufen – **ohne**
     dass `readZendure()` überhaupt aufgerufen wird (spart einen
     unnötigen HTTP-Call).
4. `readZendure()` fragt per HTTP GET `/properties/report` den aktuellen
   Zendure-Status ab (Ladezustand, aktuelle Ausgabeleistung, Seriennummer).
   - Nicht erreichbar → Fehlertyp `connect`.
   - Antwort nicht parsbar → Fehlertyp `json`.
   - Keine Seriennummer in der Antwort → Fehlertyp `serial`.
5. `calculate()` ermittelt die neue Leistung (positiv = Export/Entladen,
   negativ = Laden vom Netz):
   - Roher, vorzeichenbehafteter Zielwert:
     `raw = (gridPower - setpoint) + zenPower`, gerundet. `zenPower` ist
     dabei die aktuell tatsächlich fließende Zendure-Leistung (positiv
     beim Entladen, negativ beim Laden – abgeleitet aus `acMode` der
     Zendure-Antwort).
   - **`raw ≥ 0` (Exportbedarf):** Ist `soc ≤ minSoc`, wird die Ausgabe
     **sofort und ungedämpft** auf 0 W gesetzt (Sicherheitsabschaltung).
     Andernfalls wird der Zielwert auf `maxOutput` begrenzt.
   - **`raw < 0` (rechnerisches Defizit):** Ist `reverse = false`, wird
     der Zielwert auf 0 gezwungen (keine Lade-Fähigkeit). Ist
     `reverse = true` und `soc ≥ maxSoc`, wird der Zielwert **sofort und
     ungedämpft** auf 0 W gesetzt (SOC-Obergrenze erreicht, siehe 4.2b).
     Andernfalls greift die Start-/Stop-Totzone
     (`reverseStartupPower`/`reverseStopPower`, siehe 4.2b) und der Wert
     wird auf `-maxInputPower` begrenzt.
   - **Dämpfung/Gain:** Der tatsächliche Ausgabewert folgt diesem Zielwert
     nicht sofort, sondern wird schrittweise angenähert (siehe 4.2a) –
     außer bei der SOC-Sicherheitsabschaltung, die immer sofort wirkt.
   - Liegt der gedämpfte Wert (positiv) zwischen 1 W und `minOutput`,
     wird er auf `minOutput` angehoben. Liegt er (negativ) betragsmäßig
     unter `reverseStopPower`, wird er auf 0 zurückgesetzt.
6. **Hysterese-Prüfung:** Weicht der neue (bereits gedämpfte) Wert um
   weniger als `hysteresis` vom zuletzt geschriebenen Wert ab, wird
   **kein** neuer Schreibvorgang ausgelöst (Zyklus endet mit `unlock()`).
7. Bei relevanter Änderung: `writeZendure()` sendet den neuen Wert per
   HTTP POST `/properties/write` an die Zendure. Je nach Vorzeichen wird
   `acMode` gesetzt (`2` = Export/Entladen mit `outputLimit`, `1` = Laden
   mit `inputLimit`), zusammen mit `smartMode: 1`.
   - Erfolgreich → Fehlertyp `write` wird zurückgesetzt.
   - Fehlgeschlagen → Fehlertyp `write` wird hochgezählt.
8. Am Ende jedes Pfades wird `unlock()` aufgerufen, was `state.busy = false`
   setzt und den Watchdog-Timer löscht.

### 4.2a Dämpfung / Verstärkungsfaktor (`dampingFactor`)

Um abrupte Sprünge der Ausgabeleistung bei schwankender Last zu vermeiden,
wird der berechnete Zielwert nicht direkt übernommen, sondern über eine
exponentielle Glättung angenähert:

```
smoothedOutput = smoothedOutput + dampingFactor * (target - smoothedOutput)
```

- Bei jedem Zyklus wird nur der Anteil `dampingFactor` der verbleibenden
  Differenz zwischen aktuellem Wert und neuem Zielwert ausgeglichen.
- Beispiel bei `dampingFactor = 0.3` und einem Sprung des Zielwerts von
  0 W auf 500 W: 150 W → 255 W → 328 W → 380 W → ... (asymptotische
  Annäherung über mehrere Zyklen statt eines einzelnen Sprungs).
- Die Glättung wirkt auf den **gesamten vorzeichenbehafteten Wertebereich**
  (positiv = Export, negativ = Laden) – ein Wechsel zwischen Entladen und
  Laden verläuft dadurch ebenso sanft wie eine reine Leistungsänderung
  innerhalb einer Richtung.
- `dampingFactor = 1.0` deaktiviert die Dämpfung faktisch (Zielwert wird
  wie im Ursprungsverhalten sofort 1:1 übernommen).
- Der interne Glättungszustand (`state.smoothedOutput`) wird beim ersten
  Lauf nach Skriptstart direkt auf den ersten berechneten Zielwert gesetzt
  (kein Einschwingen von 0 aus nötig).

**Sicherheitsausnahme:** Die SOC-Abschaltung (`soc ≤ minSoc`) umgeht die
Dämpfung bewusst und schaltet die Ausgabe **sofort** auf 0 W – eine „sanfte
Landung" würde die Batterie bei niedrigem Ladezustand unnötig weiter
belasten. Gleichzeitig wird der Glättungszustand auf 0 zurückgesetzt, damit
bei Erholung des SOC kein Sprung von einem alten, hohen Zwischenwert
erfolgt, sondern die Regelung wieder sanft bei 0 W beginnt. Diese Ausnahme
gilt nur für den Export-Fall – das Laden vom Netz ist von `minSoc` nicht
betroffen.

**Zusammenspiel mit der Hysterese:** Die Dämpfung glättet den Zielwert
selbst über die Zeit, die Hysterese (4.4) verhindert zusätzlich unnötige
Schreibvorgänge bei sehr kleinen Änderungen des bereits geglätteten Werts –
beide Mechanismen ergänzen sich und wirken auf unterschiedlichen Ebenen.

### 4.2b Laden vom Netz (`reverse`)

Ist `CONFIG.reverse = true` aktiviert, kann die Zendure bei einem
rechnerischen Leistungsdefizit (`raw < 0`) gezielt aus dem Netz geladen
werden, statt den Zielwert auf 0 zu zwingen. Das Verhalten orientiert sich
am `REVERSE`-Mechanismus des ursprünglichen `Shelly-tos-Controller`-Skripts:

- **SOC-Obergrenze (`maxSoc`):** Ist der Ladezustand bereits `≥ maxSoc`
  (Standard 100 %), wird der Ladezweig **sofort und ungedämpft** gesperrt
  (`target = 0`) – exaktes Spiegelbild der `minSoc`-Sicherheitsabschaltung
  auf der Entlade-Seite. Diese Prüfung greift **vor** den nachfolgenden
  Leistungs-Totzonen und ist eine eigenständige, skriptseitige Absicherung.
  Sie ersetzt nicht, ergänzt aber die (aus Skriptsicht nicht einsehbare)
  Firmware-eigene Überladeschutz-Logik der Zendure (`socSet`/`socLimit`
  im `/properties/report`).
  - Beim erstmaligen Erreichen der Grenze wird **einmalig** eine
    Konsolenmeldung ausgegeben (`"SOC-Obergrenze erreicht ... - Laden vom
    Netz gesperrt"`), keine Signal-Benachrichtigung – das gilt nicht als
    Fehlerzustand, sondern als normales, erwartetes Verhalten.
  - Fällt der SOC wieder unter `maxSoc`, wird ebenfalls einmalig eine
    Gegenmeldung ausgegeben, und das Laden ist bei Bedarf wieder möglich.
  - Ein internes Flag (`state.maxSocLogged`) verhindert wiederholtes
    Loggen bei jedem Zyklus, solange der Zustand unverändert bleibt.
- **Start-Totzone:** Lädt die Zendure aktuell noch nicht (`zenPower ≥ 0`)
  und liegt das Defizit betragsmäßig unterhalb von `reverseStartupPower`,
  wird der Zielwert auf 0 gehalten – ein minimales, kurzfristiges Defizit
  löst also noch kein Laden aus.
- **Obergrenze (Leistung):** Der Zielwert wird auf maximal `-maxInputPower`
  begrenzt.
- **Stop-Totzone (nach der Dämpfung):** Sinkt der bereits geglättete
  Ladewert betragsmäßig unter `reverseStopPower`, wird er auf 0
  zurückgesetzt – verhindert ein Verharren bei vernachlässigbar kleiner
  Ladeleistung.
- `reverseStopPower` muss `≤ reverseStartupPower` sein; das Skript
  korrigiert eine falsche Konfiguration beim Start automatisch und
  protokolliert dies.
- Ist `reverse = false` (Standard), wird jedes negative Ziel schlicht auf
  0 gezwungen – identisch zum Verhalten vor dieser Erweiterung.
- Die SOC-Sicherheitsabschaltung `minSoc` betrifft weiterhin **nur** den
  Export-Fall; `maxSoc` ist das entsprechende Gegenstück für den
  Lade-Fall.

### 4.3 Watchdog

Bei `lock()` wird ein Timer über `watchdog` ms (Standard 5 s) gestartet.
Läuft er ab, ohne dass `unlock()` zuvor aufgerufen wurde (z. B. weil ein
HTTP-Call hängt), wird `state.busy` zwangsweise zurückgesetzt und ein Fehler
vom Typ `watchdog` gemeldet. So bleibt das Skript auch nach einem hängenden
Request handlungsfähig und startet im nächsten Zyklus neu.

### 4.4 Fehlerzähler & Benachrichtigung

Für sechs unabhängige Fehlerarten wird jeweils ein Zähler geführt:

| Typ | Ausgelöst durch |
|---|---|
| `em` | Netzleistungswert nicht verfügbar (`local`: `em:0` fehlt; `remote`: Pro 3EM nicht erreichbar/Antwort ungültig; `http_json`: Meter nicht erreichbar, Antwort nicht als JSON parsbar, oder konfiguriertes `gridSourceField` fehlt in der Antwort) |
| `connect` | Zendure nicht erreichbar (HTTP-Fehler) |
| `json` | Antwort der Zendure nicht als JSON parsbar |
| `serial` | Keine Seriennummer in der Zendure-Antwort |
| `write` | Schreibvorgang an die Zendure fehlgeschlagen |
| `watchdog` | Zyklus durch Watchdog abgebrochen |

Ablauf:

- Jeder Fehlschlag eines Typs erhöht dessen Zähler (`reportError`).
- Jeder Erfolg dieses Typs setzt den Zähler zurück (`reportSuccess`).
- Erreicht ein Zähler den konfigurierten `errorThreshold` (Standard: 5
  aufeinanderfolgende Fehlschläge), wird **einmalig** eine Signal-Nachricht
  gesendet – erst wenn der Fehler behoben ist, wird bei erneutem Auftreten
  wieder benachrichtigt.
- Ist eine Benachrichtigung aktiv und der Fehler behebt sich, wird
  automatisch eine „behoben"-Meldung per Signal verschickt.

Dieses Schwellwert-Verfahren verhindert Alarm-Spam bei einzelnen,
kurzzeitigen Netzwerk-Ausreißern und meldet nur anhaltende Probleme.

### 4.5 Signal-Benachrichtigung (CallMeBot)

`sendSignalMessage(text)` sendet Nachrichten über die kostenlose
CallMeBot-Signal-API per HTTP GET. Sonderzeichen werden über `simpleEncode()`
URL-kodiert (Leerzeichen, Umlaute, Satzzeichen etc.). Die Funktion ist
inaktiv, solange `CONFIG.signal.enabled = false` gesetzt ist – die
Kernregelung ist davon vollständig unabhängig.

Details zu CallmeBot in diesem Beitrag hier: https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen

### 4.6 Startprotokoll

Beim Skriptstart werden alle aktiven Konfigurationswerte einmalig ins Log
geschrieben (Grid-Quelle – bei `"remote"` inkl. IP, bei `"http_json"` inkl.
URL, Feldname und Invert-Status –, Intervall, Watchdog, SOC-Grenzen (`minSoc`/
`maxSoc`), Min/Max-Ausgabe, Sollwert, Hysterese, Dämpfungsfaktor,
Reverse-Status inkl. Grenzwerten, Fehlerschwelle, Signal-Status) – nützlich
zur Kontrolle nach Anpassungen oder einem Neustart. Die Ausgabe erfolgt
zeilenweise über eine leicht zeitversetzte Timer-Kette, um
Truncation/Verlust einzelner Zeilen in der Shelly-Konsole zu vermeiden.

---

## Bekannte Einschränkung

Da HTTP-Aufrufe asynchron laufen, kann es in seltenen Fällen zu einer
Race Condition zwischen einem Watchdog-Reset und einem noch laufenden
HTTP-Callback kommen (der Callback ruft `unlock()` ggf. auf einen bereits
neu gestarteten Zyklus auf). Dies ist bisher nicht gesondert behandelt.

## grafische Aufbereitung

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart TD
    A["Timer: alle CONFIG.interval ms"] --> B{"state.busy?"}
    B -->|ja| B1["Zyklus laeuft noch -> skip"]
    B -->|nein| C["lock(): busy=true, Watchdog-Timer starten"]

    C --> D["readGridPower()"]

    subgraph GRID ["Netzleistung lesen"]
        D --> D1{"CONFIG.gridSource"}
        D1 -->|local| D2["Shelly.getComponentStatus(em)"]
        D1 -->|remote| D3["HTTP RPC EM.GetStatus"]
        D1 -->|http_json| D4["HTTP GET generisches JSON"]
        D2 --> D5{"erfolgreich?"}
        D3 --> D5
        D4 --> D5
        D5 -->|nein| D6["reportError(em) -> unlock() -> Ende"]
        D5 -->|ja| D7["state.gridPower setzen, reportSuccess(em)"]
    end

    D7 --> E["readZendure(): HTTP GET /properties/report"]
    E --> E1{"HTTP ok?"}
    E1 -->|nein| E2["reportError(connect) -> unlock() -> Ende"]
    E1 -->|ja| E3{"JSON parsebar?"}
    E3 -->|nein| E4["reportError(json) -> unlock() -> Ende"]
    E3 -->|ja| E5{"Seriennummer vorhanden?"}
    E5 -->|nein| E6["reportError(serial) -> unlock() -> Ende"]
    E5 -->|ja| E7["soc + zenPower aus acMode ermitteln"]
    E7 --> F["calculate()"]

    subgraph CALC ["Sollwert berechnen"]
        F --> F1["raw = (gridPower - setpoint) + zenPower"]
        F1 --> F2{"raw >= 0 ?"}
        F2 -->|"ja (Export/Entladen)"| F3{"soc <= minSoc ?"}
        F3 -->|ja| F4["target=0, immediate=true (SAFETY)"]
        F3 -->|nein| F5["target=raw, auf maxOutput begrenzen"]
        F2 -->|"nein (Laden vom Netz)"| F6{"CONFIG.reverse aktiv?"}
        F6 -->|nein| F7["target=0"]
        F6 -->|ja| F8{"soc >= maxSoc ?"}
        F8 -->|ja| F9["target=0, immediate=true (SAFETY)"]
        F8 -->|nein| F10["target=raw, Deadband reverseStartupPower, auf maxInputPower begrenzen"]
    end

    F4 --> G["Damping anwenden"]
    F5 --> G
    F7 --> G
    F9 --> G
    F10 --> G
    G --> G1{"immediate?"}
    G1 -->|ja| G2["smoothedOutput = target (sofort)"]
    G1 -->|nein| G3["smoothedOutput += dampingFactor * (target - smoothedOutput)"]
    G2 --> H["output = round(smoothedOutput)"]
    G3 --> H
    H --> H1{"output >= 0 ?"}
    H1 -->|ja| H2["minOutput-Floor anwenden"]
    H1 -->|nein| H3{"reverse aktiv?"}
    H3 -->|nein| H4["output = 0"]
    H3 -->|ja| H5["reverseStopPower-Grenze anwenden"]

    H2 --> I{"Aenderung >= hysteresis ?"}
    H4 --> I
    H5 --> I
    I -->|nein| I1["unlock() -> kein Schreiben"]
    I -->|ja| J["writeZendure(output)"]

    subgraph WRITE ["An Zendure schreiben"]
        J --> J1{"output >= 0 ?"}
        J1 -->|ja| J2["acMode=2 (discharge), outputLimit=output"]
        J1 -->|nein| J3["acMode=1 (charge), inputLimit=abs(output)"]
        J2 --> K["HTTP POST /properties/write"]
        J3 --> K
        K --> K1{"erfolgreich?"}
        K1 -->|ja| K2["reportSuccess(write)"]
        K1 -->|nein| K3["reportError(write)"]
    end

    K2 --> L["unlock(): busy=false"]
    K3 --> L
```