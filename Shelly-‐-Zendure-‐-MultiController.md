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
- **Sanfter, verzögerter Ausgleich** zwischen mehreren Geräten im Konzentrationsmodus: Ein dauerhafter, ausreichend großer SOC-Vorsprung eines anderen Geräts führt nach einer konfigurierbaren Wartezeit zu einem Wechsel des aktiven Geräts – kurze Schwankungen lösen keinen Wechsel aus.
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
| **Sanfter Ausgleich** | `rebalance.socMargin` | Nötiger SOC-Vorsprung in Prozentpunkten für einen Gerätewechsel |
| | `rebalance.holdMinutes` | Wie lange dieser Vorsprung anhalten muss |
| **Netzladen (global)** | `reverseStartupPower` | Ab welchem Bedarf (W) das Laden vom Netz überhaupt startet |
| | `reverseStopPower` | Unterhalb welches Werts (W) das Laden wieder stoppt |
| **Fehlerbehandlung** | `errorThreshold` | Aufeinanderfolgende Fehlschläge bis zur Benachrichtigung |
| | `debug` | Ausführliches Logging der Schreib-Anfragen ein/aus |
| **Signal** | `signal.enabled` / `signal.phone` / `signal.apiKey` | Benachrichtigungen über CallMeBot |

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

## 6. Wie wirken `concentrateBelow` und `spreadAbove`

Diese beiden Werte (getrennt konfigurierbar für `discharge` und `charge`) steuern, **ab wann sich die Anzahl der gleichzeitig angesprochenen Geräte ändert** – mit einer bewussten Hysterese, damit das System nicht bei jedem Zyklus zwischen "ein Gerät" und "alle Geräte" hin- und herspringt:

- Ist der aktuelle Modus **"ein Gerät" (single)**, wird erst auf "alle Geräte" (spread) umgeschaltet, wenn der Zielwert **über `spreadAbove`** steigt.
- Ist der aktuelle Modus **"alle Geräte" (spread)**, wird erst auf "ein Gerät" (single) zurückgeschaltet, wenn der Zielwert **unter `concentrateBelow`** fällt.
- **Im Bereich zwischen den beiden Werten** ändert sich nichts – welcher Modus gerade aktiv ist, bleibt es, unabhängig davon, ob der Zielwert leicht steigt oder fällt.

Beispiel mit den Standardwerten (`concentrateBelow: 400`, `spreadAbove: 600`): Bei einem Zielwert, der zwischen 400 W und 600 W hin- und herpendelt, bleibt der Modus stabil so, wie er zuletzt war – erst ein Sprung über 600 W erzwingt "alle Geräte", erst ein Rückgang unter 400 W erzwingt wieder "ein Gerät".

`concentrateBelow` muss dabei immer kleiner oder gleich `spreadAbove` sein; das Script prüft das beim Start automatisch und korrigiert `spreadAbove` notfalls nach oben, damit die Hysterese nicht invertiert ist und dadurch bei jedem Zyklus flackert.

**Wichtige Ausnahme:** Unabhängig von diesen Schwellen wechselt das Script **sofort** in den Verteilmodus, wenn das im Konzentrationsmodus gewählte einzelne Gerät den Zielwert allein gar nicht liefern kann (Ziel über dessen `maxOutput`/`maxInputPower`) – reale Kapazitätsgrenzen haben immer Vorrang vor der Hysterese-Logik.
