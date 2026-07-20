# Zendure Multi-Device Controller – Dokumentation

## 1. Zweck

Das Script regelt die Lade-/Entladeleistung von einem oder mehreren Zendure-Speichern automatisch so, dass der Netzbezug/-export des Haushalts möglichst auf einen gewünschten Zielwert (in der Regel 0 W) ausgeglichen wird. Es liest den aktuellen Netzwert und den Zustand aller konfigurierten Zendure-Geräte, berechnet daraus einen gemeinsamen Leistungs-Sollwert und verteilt diesen anschließend nach konfigurierbaren Regeln auf die einzelnen Geräte. Es läuft direkt als Shelly-Script auf einem Shelly Gen2/3-Gerät und benötigt keine zusätzliche Infrastruktur (Server, Cloud, App) außer dem Shelly selbst und den Zendure-Geräten im lokalen Netz.

## 2. Möglichkeiten und Flexibilität

Was die Regelung kann:

- **Beliebig viele Zendure-Geräte** gleichzeitig steuern (`CONFIG.devices` ist ein Array – ein Gerät hinzufügen heißt: einen weiteren Eintrag ergänzen, der Rest des Scripts passt sich automatisch an).
- **Gewichtete Verteilung nach SOC:** Geräte mit höherem Ladestand tragen beim Entladen mehr bei, Geräte mit mehr freiem Platz tragen beim Laden mehr bei – automatisch, ohne feste Prioritäten.
- **Zwei Betriebsarten je nach Zielgröße:** Bei kleinem Bedarf wird nur ein einzelnes Gerät angesprochen (schont die übrigen Akkus, weniger Schreibzugriffe), bei größerem Bedarf wird automatisch auf alle verfügbaren Geräte verteilt ("Wasserfüllung").
- **Kapazitäts-Deckelung mit Nachverteilung:** Jedes Gerät ist einzeln auf sein `maxOutput`/`maxInputPower` begrenzt; was ein gedeckeltes Gerät nicht abnehmen kann, wird automatisch auf die übrigen Geräte umverteilt.
- **Sicherheits-Cutoffs:** Geräte unterhalb `minSoc` werden vom Entladen ausgeschlossen, Geräte bei/über `maxSoc` vom Laden – ganz ohne Sonderfall-Code, das ergibt sich automatisch aus der Gewichtsberechnung.
- **Laden vom Netz ist optional und pro Gerät einzeln freischaltbar** (`reverse: true/false`); Geräte mit `reverse:false` werden nie zum Laden herangezogen.
- **Sanfter Ausgleich** zwischen mehreren Geräten im Konzentrationsmodus: Ein ausreichend großer SOC-Vorsprung eines anderen Geräts löst sofort einen Wechsel des aktiven Geräts aus – ohne Wartezeit, dafür einfach und vorhersehbar.
- **Drei Quellen für den Netzmesswert:** lokal auf einem Shelly Pro 3EM, per RPC von einem entfernten Shelly Pro 3EM, oder generisch von jedem Gerät mit einer flachen JSON-über-HTTP-Schnittstelle (z. B. Zendure Smart Meter 3CT).
- **Dry-Run-Modus pro Gerät:** Ein Geräteeintrag kann auf "nur lesen und mitrechnen, nie schreiben" gestellt werden – nützlich, um die Verteil-Logik mit echten Live-Daten zu testen, ohne eine reale Schreib-Aktion auszulösen.
- **Automatische Fehlererkennung und -erholung** pro Gerät und global (Verbindung, Antwortformat, Seriennummer, Schreibvorgang, Netzmesswert, Watchdog), inklusive optionaler Signal-Benachrichtigung nach mehreren aufeinanderfolgenden Fehlschlägen.
- **Debug-Logging** ein-/ausschaltbar über `CONFIG.debug`, ohne Code löschen/wieder einfügen zu müssen.

## 3. Voraussetzungen

- Ein Shelly-Gerät der Generation 2 oder 3 mit Script-Unterstützung (z. B. Shelly Pro 3EM), mit ausreichend freiem Script-Speicher für die Anzahl der konfigurierten Geräte.
- Ein oder mehrere Zendure-Geräte im selben lokalen Netz, jeweils mit fester/bekannter IP-Adresse und erreichbarer HTTP-API (`/properties/report`, `/properties/write`).
- **Alle Zendure-Geräte müssen aus dem Zendure-HEMS in der App entfernt sein**, damit sie nicht gleichzeitig von zwei Steuerungen (App und Script) angesprochen werden.
- Eine Quelle für den aktuellen Netz-Leistungswert: entweder das Script läuft direkt auf einem Shelly Pro 3EM ("local"), oder es kann einen entfernten Shelly Pro 3EM ("remote") oder ein beliebiges JSON-über-HTTP-fähiges Messgerät ("http_json") erreichen.
- Optional, nur für Benachrichtigungen: ein CallMeBot-Zugang für Signal (Telefonnummer + API-Key).

## 4. Konfiguration

Die grundlegenden Einstellungen pro Gerät sind sehr genau erklärt:
https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Zendure-Dynamic-Output-Controller-(SZ‐DOC)

Alle Einstellungen befinden sich im `CONFIG`-Objekt am Anfang des Scripts.

| Bereich | Feld | Bedeutung |
|---|---|---|
| **Geräte** (`CONFIG.devices[]`, ein Eintrag pro Zendure) | `ip` | IP-Adresse des Zendure-Geräts |
| | `label` | Name für Logs/Meldungen |
| | `minSoc` | Keine Entladung unterhalb dieses SOC (%) |
| | `maxOutput` | Maximale Entlade-/Exportleistung (W) |
| | `minOutput` | Werte darunter werden nicht geschrieben (W) |
| | `reverse` | Darf dieses Gerät vom Netz laden? (true/false) |
| | `maxSoc` | Keine Netzladung ab/über diesem SOC (%) |
| | `maxInputPower` | Maximale Ladeleistung vom Netz (W) |
| | `dryRun` | true = nur lesen/mitrechnen, nie schreiben |
| **Netzquelle** | `gridSource` | `"local"` / `"remote"` / `"http_json"` |
| | `gridSourceIp` / `gridSourceEmId` | Nur bei `"remote"` |
| | `gridSourceUrl` / `gridSourceField` / `gridSourceInvert` | Nur bei `"http_json"` |
| **Regelverhalten** | `interval` | Zykluszeit in ms |
| | `watchdog` | Timeout für einen kompletten Zyklus in ms |
| | `setpoint` | Ziel-Netzleistung in W (0 = ausgleichen) |
| | `hysteresis` | Mindeständerung pro Gerät, bevor neu geschrieben wird (W) |
| | `dampingFactor` | Dämpfung des kombinierten Sollwerts (0–1) |
| **Verteil-Schwellen** | `discharge.concentrateBelow` / `discharge.spreadAbove` | Schwellen für Entladen (siehe Abschnitt 6) |
| | `charge.concentrateBelow` / `charge.spreadAbove` | Schwellen für Laden (siehe Abschnitt 6) |
| **Sanfter Ausgleich** | `rebalance.socMargin` | Nötiger SOC-Vorsprung in Prozentpunkten für einen sofortigen Gerätewechsel |
| **Netzladen (global)** | `reverseStartupPower` | Ab welchem Bedarf (W) das Laden vom Netz überhaupt startet |
| | `reverseStopPower` | Unterhalb welches Werts (W) das Laden wieder stoppt |
| **Fehlerbehandlung** | `errorThreshold` | Aufeinanderfolgende Fehlschläge bis zur Benachrichtigung |
| | `debug` | Ausführliches Logging der Schreib-Anfragen ein/aus |
| **Signal** | `signal.enabled` / `typ` / `signal.phone` / `signal.apiKey` | Benachrichtigungen über CallMeBot, `typ` SIGNAL oder WHATSAPP|

### 4a. Testmodus: `dryRun`

Ein Geräteeintrag mit `dryRun: true` wird normal gelesen (SOC, Ist-Leistung) und **fließt vollständig in Gewichtung und Verteilung ein** – es wird aber **nie tatsächlich beschrieben**. Statt eines Schreibvorgangs erscheint im Log nur `[DRYRUN] wuerde schreiben: X W`.

**Typischer Einsatz – Split-Logik mit nur einem echten Gerät testen:**
- Einen zweiten (dritten, ...) Eintrag mit **derselben `ip`** wie das echte Gerät anlegen, aber `dryRun: true` und abweichenden Werten (`minSoc`, `maxOutput`, ...).
- `calculate()` dedupliziert die Ist-Leistung nach `ip` – ein reales Gerät fließt trotz mehrerer Einträge nur **einmal** in `Summe Geraete` ein. Ohne diese Absicherung würde dieselbe Leistung doppelt gezählt und eine Rückkopplungsschleife mit immer weiter steigendem Zielwert auslösen.
- Für einen sichtbaren Split zwischen echtem und Test-Eintrag müssen sich die Gewichte tatsächlich unterscheiden (z. B. `minSoc`), sonst gewinnt bei Gleichstand immer der erste Eintrag im Array.

**Ladeverhalten (`reverse`) gefahrlos testen, auch mit nur einem realen, nicht-reverse-fähigen Gerät:**
- Echtes Gerät: `reverse: false` (bleibt dadurch in `computeChargeWeights()` immer mit Gewicht 0 ausgeschlossen – unabhängig vom Testaufbau).
- Zusätzlicher `dryRun`-Eintrag (gleiche `ip`): `reverse: true` mit den zu testenden Werten (`maxSoc`, `maxInputPower`).
- Um ohne echten Netzbezug einen Lade-Zyklus zu erzwingen, `CONFIG.setpoint` testweise deutlich erhöhen (z. B. auf `200`) – danach nicht vergessen, wieder auf den ursprünglichen Wert (i. d. R. `0`) zurückzusetzen.

**Woran man dryRun-Zeilen im Log erkennt:** Anhang `[DRYRUN - wird nicht geschrieben]` an der `Soll`-Zeile des Geräts, gefolgt von `[DRYRUN] wuerde schreiben: X W (Export)` bzw. `(Laden vom Netz)`.

## 5. Regelverhalten

### 5a. Entladen

1. Für jedes verfügbare Gerät wird ein **Gewicht** berechnet: `SOC − minSoc`. Ein Gerät bei oder unter `minSoc` bekommt Gewicht 0 und wird von der Verteilung automatisch ausgeschlossen.
2. Anhand des kombinierten Ziel-Werts wird entschieden, ob **ein einzelnes Gerät** (Konzentrationsmodus) oder **alle verfügbaren Geräte gemeinsam** (Verteilmodus) angesprochen werden – siehe Abschnitt 6 für die genaue Schwellenlogik.
3. **Konzentrationsmodus:** Es wird das Gerät mit dem höchsten Gewicht gewählt ("sticky" – bleibt über mehrere Zyklen aktiv, kein Flackern). Reicht dessen `maxOutput` für das Ziel nicht aus, wechselt das Script **sofort** in den Verteilmodus, unabhängig von den konfigurierten Schwellen.
4. **Verteilmodus (Wasserfüllung):** Der Zielwert wird proportional zum Gewicht auf alle aktiven Geräte aufgeteilt. Erreicht ein Gerät dabei sein `maxOutput`, wird es auf diesen Wert gedeckelt und der verbleibende Rest auf die übrigen, noch nicht gedeckelten Geräte neu verteilt (iterativ, bis nichts mehr übrig ist oder niemand mehr Kapazität hat).
5. Ein berechneter Anteil unterhalb von `minOutput` wird auf `minOutput` angehoben (bei sehr ungleichen Gewichten kann die tatsächlich gelieferte Summe dadurch etwas über dem Ziel liegen).
6. Reicht die addierte Kapazität aller verfügbaren Geräte nicht für das Ziel aus, liefert das Script einfach so viel wie möglich – der Rest bleibt ungedeckt, es gibt keine Fehlermeldung dafür.

### 5b. Laden (vom Netz)

1. Nur Geräte mit `reverse: true` nehmen überhaupt teil; alle anderen bekommen automatisch Gewicht 0.
2. Das Gewicht ist gespiegelt zum Entladen: `maxSoc − SOC`. Ein Gerät bei/über `maxSoc` bekommt Gewicht 0.
3. Bevor überhaupt geladen wird, muss der Bedarf die systemweite Schwelle `reverseStartupPower` überschreiten (Anlaufschwelle gegen Flackern bei minimalem Überschuss). Läuft das Laden bereits, genügt zum Weiterlaufen die niedrigere Schwelle `reverseStopPower`.
4. Danach gilt exakt dieselbe Logik wie beim Entladen (Konzentration vs. Verteilung, Sticky-Auswahl, Wasserfüllung, Kapazitäts-Override), nur gespiegelt und gedeckelt auf `maxInputPower` statt `maxOutput`.

### 5c. Ausgleich (Rebalance)

- Gilt nur im Konzentrationsmodus (ein Gerät aktiv) – im Verteilmodus nicht relevant.
- Aktives Gerät bleibt aktiv ("sticky"), keine Neubewertung nach reinem Gewichtsvergleich in jedem Zyklus.
- **Sofortiger Wechsel**, in allen Fällen, ohne Verzögerung oder Wartezeit:
  - aktives Gerät wird ungültig – nicht erreichbar, oder Gewicht 0 durch `minSoc`/`maxSoc`,
  - oder ein anderes Gerät hat einen Vorsprung ≥ `rebalance.socMargin` Prozentpunkte.
- Kein Haltezeit-Mechanismus mehr: Ein einzelner Zyklus mit ausreichendem Vorsprung genügt für den Wechsel. Das kann bei Werten, die wiederholt knapp um die Marge herum schwanken, zu häufigerem Wechseln führen – bewusst in Kauf genommen zugunsten geringerer Komplexität.
- Entladen (`state.discharge`) und Laden (`state.charge`) haben getrennte, unabhängige Auswahl.

## 6. Wie wirken `concentrateBelow` und `spreadAbove`

Steuern (getrennt für `discharge`/`charge`), ab wann zwischen "ein Gerät" (Konzentration) und "alle Geräte" (Verteilung) umgeschaltet wird – als Hysterese mit zwei Schwellen gegen Modus-Flackern:

- `single` → `spread`: Ziel steigt **über `spreadAbove`**.
- `spread` → `single`: Ziel fällt **unter `concentrateBelow`**.
- Dazwischen bleibt der zuletzt aktive Modus unverändert.
- `concentrateBelow` muss ≤ `spreadAbove` sein (wird beim Start automatisch korrigiert).
- **Ausnahme:** Reicht das gewählte Einzelgerät (`maxOutput`/`maxInputPower`) nicht für das Ziel, wird sofort in den Verteilmodus gewechselt – unabhängig von den Schwellen.

### 6a. Mindestlast ist richtungsabhängig

Häufige Fehlannahme: `spreadAbove ≥ N × Mindestlast` garantiere diese Mindestlast pro Gerät im Verteilmodus. Das stimmt nur beim **Einstieg von oben** (`spreadAbove / N`). Beim **Verharren nach fallendem Ziel** sinkt die Last bis auf `concentrateBelow / N` – dieser Wert entscheidet über das Verlassen des Modus, nicht `spreadAbove`.

**Beispiel** (3 Geräte, `maxOutput 2400 W`, `minOutput 35 W`, gleiches Gewicht), `concentrateBelow: 1440`, `spreadAbove: 2400`:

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

- Bei 2400 W liefern beide Richtungen unterschiedliche Ergebnisse – direkter Beleg der Hysterese.
- Tiefster Punkt: 500 W (bei Ziel 1500 W) ≈ `concentrateBelow / N = 480 W` – nicht die vollen `spreadAbove / N = 800 W`.

### 6b. Empfehlung

```
spreadAbove = N x optimalPowerGerät

concentrateBelow ≈ 0,6 × spreadAbove

```
* N = Anzahl Geräte
* optimalPowerGerät = z.B.800W für einen 2400AC/2400Pro






Kompromiss zwischen Hysterese-Puffer und Mindestlast als Startpunkt.

## 7. Ablauf der Regelung (Diagramm)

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
    G -->|"ja"| H["Summe Geraete berechnen, dedupliziert nach IP"]
    H --> I["Kombiniertes Ziel: raw = Grid - Setpoint + Summe, gedaempft"]
    I --> J{"Ziel >= 0?"}

    J -->|"ja: Entladen"| K["Gewicht je Geraet = SOC - minSoc"]
    J -->|"nein: evtl. Laden"| L1{"Mind. 1 Geraet mit reverse:true?"}
    L1 -->|"nein"| M["Alle Geraete: 0 W"]
    L1 -->|"ja"| L2{"Bereits am Laden ODER Bedarf ueber reverseStartupPower?"}
    L2 -->|"nein"| M
    L2 -->|"ja"| N["Gewicht je Geraet = maxSoc - SOC, nur reverse:true"]

    K --> O{"Modus: Hysterese ueber concentrateBelow / spreadAbove"}
    N --> P{"Modus: Hysterese ueber concentrateBelow / spreadAbove"}

    O -->|"Konzentration"| Q["Sticky-Geraet waehlen: hoechstes Gewicht, Ausgleich bei Vorsprung"]
    O -->|"Verteilung"| R["Wasserfuellung, gedeckelt an maxOutput"]
    P -->|"Konzentration"| S["Sticky-Geraet waehlen: hoechstes Gewicht, Ausgleich bei Vorsprung"]
    P -->|"Verteilung"| T["Wasserfuellung, gedeckelt an maxInputPower (< reverseStopPower wird 0)"]

    Q --> U{"maxOutput des Geraets reicht?"}
    U -->|"nein, sofort"| R
    U -->|"ja"| V["Sollwerte je Geraet"]
    R --> V

    S --> W{"maxInputPower des Geraets reicht?"}
    W -->|"nein, sofort"| T
    W -->|"ja"| X["Sollwerte je Geraet (< reverseStopPower wird 0)"]
    T --> X

    V --> Y
    X --> Y
    M --> Y

    Y["Pro Geraet: Aenderung mind. CONFIG.hysteresis?"] --> Z{"dryRun?"}
    Z -->|"ja"| AA["Nur loggen: wuerde schreiben X W"]
    Z -->|"nein"| AB["Schreiben: POST an Geraet"]
    AB --> AC{"Erfolgreich, code 200?"}
    AC -->|"ja"| AD["outputLimit uebernehmen, Fehlerzaehler zuruecksetzen"]
    AC -->|"nein"| AE["Fehler zaehlen, naechster Zyklus: erneuter Versuch"]

    AD --> AF["unlock, Watchdog stoppen"]
    AE --> AF
    AA --> AF
    AF --> A
```

## 8. Hinweis: Performance, Grenzen und Status-Prüfung des Shelly

**Performance & Grenzen**

- Community-Script, kein offizielles Zendure- oder Shelly-Produkt. Keine Garantie für Funktion oder Genauigkeit – Einsatz auf eigenes Risiko, insbesondere bei automatisierter Steuerung realer Ladeleistungen.
- Shelly-Scripts laufen im selben Task wie die restliche Geräte-Firmware und teilen sich dessen Rechenzeit – sie dürfen nicht lange blockieren. Andere parallel laufende Funktionen auf demselben Gerät (Energiemessung, Cloud-Verbindung, weitere Scripts) konkurrieren um dieselben Ressourcen.
- Begrenzter Script-Speicher (in unseren Tests ca. 25 KB gesamt pro Script, geräte-/firmwareabhängig) und begrenzte Aufruf-Tiefe – bei vielen Geräten oder eigenen Erweiterungen der Logik kann das an Grenzen stoßen (in diesem Script bereits durch gezielte `Timer.set(0, ...)`-Sprünge abgefangen, siehe Testverlauf).
- Maximal 3 Scripts gleichzeitig laufend pro Shelly-Gerät.
- Ohne Gegenmaßnahme können sich bei anhaltend langsamen/hängenden Anfragen Zyklen überlappen (der Watchdog gibt einen Zyklus intern auf, dessen Netzwerk-Anfrage aber noch offen bleibt) - unter anderem sichtbar als `Uncaught Error: Too many calls in progress`. Das Script erkennt solche verspäteten Antworten anhand einer internen Zyklus-ID und verwirft sie, statt mit veralteten Werten weiterzurechnen oder doppelt zu schreiben.
- Alle Geräte-Anfragen laufen bewusst sequentiell, nicht parallel – die Zykluszeit steigt linear mit der Anzahl der Geräte. Bei vielen Geräten `CONFIG.interval` und `CONFIG.watchdog` ggf. großzügiger wählen.
- Kein Echtzeitverhalten garantiert – WLAN-Aussetzer, Netzwerklatenz und reale Rampzeiten der Wechselrichter können zu spürbaren Verzögerungen führen.
- Interner Zustand (aktives Gerät, Fehlerzähler, Glättung) geht bei einem Geräte-Neustart verloren und beginnt bei null – keine Persistenz über einen Neustart hinweg.

**Befehle zur Statusprüfung** (im Browser aufrufen, `<IP>` durch die Shelly-Adresse ersetzen):

| Zweck | Befehl |
|---|---|
| Laufende Scripts auflisten (IDs, Name, Status) | `http://<IP>/rpc/Script.List` |
| Speicherverbrauch eines bestimmten Scripts | `http://<IP>/rpc/Script.GetStatus?id=<ID>` |
| Geräte-Betriebszeit, RAM des Gesamtsystems | `http://<IP>/rpc/Sys.GetStatus` |

