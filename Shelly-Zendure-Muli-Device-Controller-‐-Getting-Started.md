# Getting Started – in 10 Minuten startklar

Diese Kurzanleitung deckt nur das ab, was für einen **funktionierenden ersten
Lauf** nötig ist. Alles Weitere (mehrere Geräte, Signal-/WhatsApp-Meldungen, 
KVS-Live-Override, Debug, Feinabstimmung) ist bewusst ausgeklammert und wird
in der [[Gesamtdokumentation]([https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-‐-Zendure-‐-MultiController](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-%E2%80%90-Zendure-%E2%80%90-MultiController))
verlinkt.

---

## Checkliste, bevor du anfängst (~1 Min)

- [ ] Shelly Gen2/3/4 mit Script-Engine vorhanden ([[Kapitel 3](https://claude.ai/chat/Shelly-_-Zendure-_-MultiController.md#3-voraussetzungen)](./Shelly-_-Zendure-_-MultiController.md#3-voraussetzungen))
- [ ] Zendure-Gerät(e) im selben LAN, feste IP-Adresse bekannt
- [ ] **Wichtig:** Zendure-Gerät(e) in der Zendure-App aus dem **HEMS**
      (Home Energy Management System) entfernt – sonst sendet die Cloud
      parallel eigene Steuerbefehle und kollidiert mit dem Script
- [ ] Ein Smartmeter für den aktuellen Netz-Leistungswert vorhanden (ein
      Shelly Pro 3EM lokal auf demselben Gerät ist der einfachste Fall)

---

## Schritt 1 – Script installieren (~2 Min)

1. [[Script herunterladen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zerooutput_multi.js)](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zerooutput_multi.js)
2. Im Shelly Web-UI: **Scripts → Add Script**
3. Code einfügen, **Save**
4. Noch **nicht** starten – erst nach Schritt 2.

---

## Schritt 2 – Minimalkonfiguration (~5 Min)

Nur diese drei Stellen im `CONFIG`-Block anpassen, alles andere hat
sinnvolle Standardwerte.

### 2a) Geräteblock

Vollständiger Geräteeintrag (ein Feld pro Zeile, Kommentar dahinter) – pro
Zendure-Gerät ein solcher Block in `CONFIG.devices[]`:

```js
{
  ip: "192.168.x.x",           // IP-Adresse des Zendure-Geräts im lokalen Netz
  label: "SF2400",             // Name für Logs/Meldungen, frei wählbar

  minSoc: 15,                  // untere Entladegrenze (%) - darunter wird nicht entladen
  maxOutput: 2400,             // maximale Entlade-/Exportleistung dieses Geräts (W)
  minOutput: 35,               // Mindest-Ausgabewert, sobald ein Anteil zugewiesen wird (W)
  dischargeAllowed: true,      // darf dieses Gerät entladen/exportieren?

  reverse: true,               // darf dieses Gerät gezielt aus dem Netz laden?
  maxSoc: 100,                 // obere Ladegrenze (%) - ab hier wird nicht mehr geladen
  maxInputPower: 2400,         // maximale Ladeleistung vom Netz für dieses Gerät (W)

  dryRun: false                // true = nur lesen/simulieren, nie tatsächlich schreiben
}
```

Für den ersten Lauf reicht es, `ip` korrekt zu setzen – die übrigen Werte
oben sind bereits sinnvolle, geräte-typische Startwerte. Mehrere Geräte:
Block kopieren, mit Komma trennen ([[Kapitel 4b](https://claude.ai/chat/Shelly-_-Zendure-_-MultiController.md#4b-mehrere-solarflow-ger%C3%A4te-einpflegen)](./Shelly-_-Zendure-_-MultiController.md#4b-mehrere-solarflow-geräte-einpflegen)).

### 2b) Smartmeter

`gridSource` passend wählen:

- **`"local"`** (Standard) – das Script läuft direkt auf einem **Shelly Pro
  3EM**, keine Änderung nötig.
- **Anderer Smartmeter oder Script läuft auf einem anderen Shelly?** Dann
  reicht `"local"` **nicht** – bitte im Detail in [Kapitel 5 der
  Gesamtdokumentation](./Shelly-_-Zendure-_-MultiController.md#5-smartmeter-anbindung---die-drei-grid-quellen-im-überblick)
  nachschauen (`"remote"` für einen entfernten Pro 3EM, `"http_json"` für
  generische JSON-Smartmeter wie das Zendure Smart Meter 3CT).

### 2c) Schwellwerte

`discharge`/`charge` → `concentrateBelow`/`spreadAbove` nach Faustformel
([[Kapitel 7b](https://claude.ai/chat/Shelly-_-Zendure-_-MultiController.md#7b-empfehlung-f%C3%BCr-ersteinstellung)](./Shelly-_-Zendure-_-MultiController.md#7b-empfehlung-für-ersteinstellung)):

- `spreadAbove` ≈ Nennleistung eines Geräts (z. B. 800 W für ein SF800, 2400
  W für ein SF2400)
- `concentrateBelow` ≈ 0,6 × `spreadAbove`

---

## Schritt 3 – Starten & prüfen (~2 Min)

1. Script **Start** + **„Run on startup"** aktivieren
2. Log öffnen, Start-Banner prüfen ([[Kapitel 8.7](https://claude.ai/chat/Shelly-_-Zendure-_-MultiController.md#87-startprotokoll-banner)](./Shelly-_-Zendure-_-MultiController.md#87-startprotokoll-banner)) –
   zeigt alle aktiven Werte auf einen Blick
3. Läuft die Zeile `Grid: ... | Kombiniertes Ziel (gedaempft): ...`
   regelmäßig durch? ✅ Fertig.

---

## Danach optional vertiefen

- Mehrere Geräte einpflegen – [[Kapitel 4b](https://claude.ai/chat/Shelly-_-Zendure-_-MultiController.md#4b-mehrere-solarflow-ger%C3%A4te-einpflegen)](./Shelly-_-Zendure-_-MultiController.md#4b-mehrere-solarflow-geräte-einpflegen)
- Testmodus `dryRun` – [[Kapitel 4c](https://claude.ai/chat/Shelly-_-Zendure-_-MultiController.md#4c-testmodus-dryrun)](./Shelly-_-Zendure-_-MultiController.md#4c-testmodus-dryrun)
- Signal-/WhatsApp-Benachrichtigung – [[Kapitel 8.5](https://claude.ai/chat/Shelly-_-Zendure-_-MultiController.md#85-signal-benachrichtigung-callmebot--inkl-whatsapp)](./Shelly-_-Zendure-_-MultiController.md#85-signal-benachrichtigung-callmebot--inkl-whatsapp)
- Live-Override der Regelparameter per KVS (z. B. Home Assistant) – [[Kapitel 13](https://claude.ai/chat/Shelly-_-Zendure-_-MultiController.md#13-live-override-der-regelparameter-per-kvs-z-b-home-assistant)](./Shelly-_-Zendure-_-MultiController.md#13-live-override-der-regelparameter-per-kvs-z-b-home-assistant)
