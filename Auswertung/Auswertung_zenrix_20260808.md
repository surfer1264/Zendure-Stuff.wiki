# Analyse: Zendure Dynamic Output Controller – Log-Session vom 08.08.2026

**Analysierte Datei:** `zerooutput_multi_kvs_2_3_2_log.csv`
**Skript-Version laut Log:** `2.3.2 KVS (Fix#69)`
**Log-Zeitraum:** 2026-08-08 10:46:59 bis 2026-08-08 22:03:08 Uhr (Zeitstempel-Auflösung: 1 Sekunde)
**Anzahl ausgewerteter Regelzyklen (Grid-Zeilen):** 7.486
**Anzahl Rohzeilen im CSV (ohne Header):** 32.162

Hinweis zur Methodik: Da `CONFIG.debug = false` war, protokolliert das Skript Modus-Wechsel (spread/single), Cooldown-Blockaden im Detail nur teilweise selbst. Wo nötig, wurden diese Zustände deterministisch aus den geloggten Werten (Ziel Entladen/Laden, Summe Geräte, SoC, socLimit) exakt nach der im Quellcode hinterlegten Logik rekonstruiert (`updateMode()`, `pickStickyDevice()`, `computeDischarge-/ChargeWeights()`). Die Simulation wurde anhand des einzigen real geloggten „Ausgleich"-Ereignisses erfolgreich validiert (exakte Übereinstimmung von Zeitpunkt, Gerät und Vorsprung, siehe Punkt 5). Es wurden keine Vergleiche mit anderen/früheren Testläufen vorgenommen.

---

## 1. Grundinformationen und Konfiguration der Anlage

### 1.1 Geräte

| dev | Label | IP | minSoc | maxOutput | Laden vom Netz | maxInputPower | maxSoc | dischargeAllowed |
|---|---|---|---|---|---|---|---|---|
| 0 | ZSF800P1 | 192.168.178.14 | 50 % | 800 W | ja | 1000 W | 100 % | ja |
| 1 | ZSF800P2 | 192.168.178.15 | 50 % | 800 W | ja | 1000 W | 100 %* | ja |
| 2 | ZSF2400P1 | 192.168.178.13 | 50 % | 2400 W | ja | 3200 W | 100 % | ja |

\* **Abweichung:** Während der zweiten Session (11:16–15:46 Uhr) stand `maxSoc` von ZSF800P2 auf **80 %** statt 100 %. In Session 1 und Session 3 war es 100 %. Siehe Punkt 10.

### 1.2 Sonstige Konfiguration (aus dem Start-Banner, in allen 3 Sessions identisch)

| Parameter | Wert |
|---|---|
| Grid-Quelle | lokal (`gridSource: local`) |
| Intervall | 4000 ms |
| Watchdog | 10000 ms |
| HTTP-Timeout | 5 s pro Anfrage |
| Setpoint | 0 W |
| Hysterese | 10 W pro Gerät |
| Damping-Faktor | 0,6 |
| Entladen – concentrateBelow / spreadAbove | 600 W / 800 W |
| Laden – concentrateBelow / spreadAbove | 600 W / 800 W |
| Konzentrieren-Haltezeit | 3 min = 45 Zyklen |
| Ausgleich (Rebalance-Marge) | ab 10 Prozentpunkten Vorsprung |
| Reverse Start/Stop | 30 W / 10 W |
| Discharge Start/Stop | 35 W / 15 W |
| Richtungswechsel-Bremse | 2 Takte pro Gerät |
| Error-Threshold | 5 |
| Debug | deaktiviert |
| Signal-Benachrichtigung | aktiviert (WEBHOOK) |
| KVS-Feature | deaktiviert (kein Live-Override, kein Seeding) – Setpoint/dischargeAllowed/reverse blieben über die gesamte Session fest auf den CONFIG-Werten |

### 1.3 Sessions / Neustarts

Das Log beginnt bereits mit 2 Zyklen eines vorangegangenen, im Log nicht mehr enthaltenen Laufs, bevor der erste Start-Banner erscheint. Danach folgen 3 vollständige Neustarts mit Banner „Zendure Multi-Device Controller gestartet":

| Session | Start (Banner) | Erster/letzter Zyklus | Zyklen | Dauer |
|---|---|---|---|---|
| Fragment (vor 1. Banner) | – | 10:46:59 – 10:47:03 | 2 | 4 s |
| 1 | 10:47:17 | 10:47:30 – 11:15:10 | 415 | ca. 27,7 min |
| 2 | 11:16:00 | 11:16:16 – 15:45:52 | 3.381 | ca. 269,6 min (4 h 30 min) |
| 3 | 15:46:22 | 15:46:38 – 22:03:06 | 3.688 | ca. 376,5 min (6 h 16 min), **enthält eine unprotokollierte Lücke von 1 h 43 min 24 s** (20:19:42 → 22:03:06) ohne neuen Start-Banner |

---

## 2. Grafik: Regelabweichung

<img width="1000" alt="chart_regelabweichung_only" src="https://github.com/user-attachments/assets/7d588fdd-7c5e-43b9-aec5-87b530704f64" />

<img width="1000" alt="chart1_regelabweichung" src="https://github.com/user-attachments/assets/f02bc0d8-180f-41b2-bfa4-55bbf932ff5e" />

Dargestellt sind die rohe Grid-Messung (grau) sowie die geglätteten Regelziele „Ziel Entladen" (rot) und „Ziel Laden" (blau), die pro Zyklus aus `gridPower – Setpoint + Summe Geräte` per Damping-Faktor 0,6 berechnet werden. Im stationären Betrieb pendelt die Grid-Rohmessung eng um 0 W. Auffällig ist der rot hinterlegte Bereich 20:04–20:19 Uhr, in dem die Rohmessung extrem oszilliert (siehe Punkt 10) und dadurch das geglättete Ziel kurzzeitig auf über 10.000 W steigt. Der orange hinterlegte Bereich markiert die unprotokollierte Lücke.

**Statistik der Regelabweichung (n = 7.486 Zyklen)**


| Kennzahl | Warum robust | Wert (alle Zyklen) | Wert (ohne 107 Sättigungs-Zyklen) |
|---|---|---|---|
| **Median \|Regelabweichung\|** | unempfindlich gegen Ausreißer per Definition | 7,49 W | 7,33 W |
| **MAD** (Median Absolute Deviation, statt Std.-Abw.) | robustes Streuungsmaß | 5,62 W | 5,47 W |
| **IQR** (Q3−Q1) | robustes Streuungsmaß | 19,08 W (Q1=3,15 / Q3=22,23) | 17,52 W (Q1=3,08 / Q3=20,60) |
| **10 %-getrimmter Mittelwert** | Mittelwert-artig, aber Extreme kappen | 22,07 W | 18,76 W |
| **Anteil innerhalb Toleranzband** (z. B. ≤10/25/50 W) | von Natur aus begrenzt, ausreißerunempfindlich | 58,67 % / 76,26 % / 81,50 % | 59,48 % / 77,33 % / 82,64 % |


- **107 von 7.486 Zyklen (1,43 %)** waren kapazitätsgesättigt (61× Entladen, 46× Laden) – dort kann *kein* Regelalgorithmus die Abweichung schließen, unabhängig von dessen Qualität.
- Diese Zyklen gehören **nicht in eine Bewertung der Regelgüte**, sondern in eine separate Kennzahl zur **Anlagendimensionierung** ("wie oft reicht die installierte Leistung nicht aus").



## 3. Grafik: Regelgröße je Gerät


<img width="1000" alt="chart2_regelgroesse_je_geraet" src="https://github.com/user-attachments/assets/9ed14d69-19e9-4b87-8928-98003b6772ef" />

Zeigt die tatsächlich befohlene Soll-Leistung je Gerät (positiv = Export/Entladen, negativ = Laden vom Netz). Im Gegensatz zum internen, ungeklemmten Regelziel (Punkt 2) ist die Soll-Leistung je Gerät durch `maxOutput`/`maxInputPower` hart begrenzt – auch während der ?Störung? um 20:04–20:19 Uhr bleibt ZSF2400P1 (blau) korrekt bei maximal 2400 W gedeckelt.

## 4. Grafik: SoC-Verlauf je Gerät

<img width="1000" alt="chart3_soc_verlauf" src="https://github.com/user-attachments/assets/1f9cd814-6690-4124-bf8d-6112e3cd8a40" />


Deutlich sichtbar: ZSF800P2 (grün) plateaut zwischen ca. 12:45 und 15:46 Uhr bei ca. 79–80 % (Folge des reduzierten `maxSoc` = 80 % in Session 2, siehe Punkt 10). ZSF2400P1 (blau) zeigt zwischen ca. 19:30 und 20:05 Uhr einen schnellen Abfall von ca. 93 % auf 54 % infolge anhaltend hoher Entladeleistung. 

(Was ist hier passiert? Alle drei Geräte laufen auf Anschlag !)

---

## 5. Häufigkeit der Modus-Wechsel (spread ↔ concentrate/single)

Rekonstruiert durch exakte Nachbildung von `updateMode()` je Zyklus, in dem der jeweilige Lade-/Entlade-Zweig ausgelöst wurde (Entladen: 5.873 von 7.486 Zyklen; Laden: 2.744 von 7.486 Zyklen).

| Richtung | single → spread | spread → single | Endzustand am Logende |
|---|---|---|---|
| Entladen (discharge) | 13 | 12 | spread (letzter Wechsel 19:34:42, kein Rückwechsel mehr vor Logende) |
| Laden (charge) | 1 | 1 | single (abgeschlossener Ausflug 15:57:55 → 16:16:11) |

Erzwungene sofortige Umschaltungen (Ziel überschreitet die Kapazität des Einzelgeräts, `"wechsle sofort in den Mehrere-Geraete-Modus"`): **0** – deckt sich mit der direkten Log-Suche (0 Treffer).

**Innerhalb** des single-Modus fand zusätzlich **1** Sticky-Geräte-Wechsel („Ausgleich") statt:

- 13:08:01 Uhr: bevorzugtes Entlade-Gerät wechselt von ZSF800P2 zu ZSF2400P1 (Vorsprung 10 Prozentpunkte).

Dieses Ereignis stimmt exakt (Zeitpunkt, Gerät, Vorsprung) mit der einzigen real im Log vorhandenen „Ausgleich"-Zeile überein.

---

## 6. Lastbereiche je Hub (Ist-Leistung, Median/Std.-Abw.)

Basis: alle geloggten „Ist"-Werte je Gerät, getrennt nach Entladen (Ist > 0) und Laden (Ist < 0).

| Gerät | Anteil Entladen | Median Entladen | Std.-Abw. Entladen | Min–Max Entladen | Anteil Laden | Median Laden | Std.-Abw. Laden | Min–Max Laden | Anteil Idle |
|---|---|---|---|---|---|---|---|---|---|
| ZSF2400P1 | 30,65 % | 425 W | 541,8 W | 22–2402 W | 0,00 % | – | – | – | 69,35 % |
| ZSF800P1 | 55,61 % | 429 W | 196,8 W | 106–800 W | 32,32 % | −342 W | 171,7 W | −752 bis −14 W | 12,07 % |
| ZSF800P2 | 45,22 % | 799 W | 245,7 W | 131–800 W | 2,22 % | −83 W | 17,7 W | −187 bis −14 W | 52,56 % |

Beobachtung: ZSF2400P1 wurde in dieser Session **nie** zum Laden vom Netz genutzt (0 negative Ist-Werte), obwohl `reverse: ja` konfiguriert war. ZSF800P2 arbeitet beim Entladen fast durchgängig nahe seiner Obergrenze von 800 W (Median 799 W, ZSF800P2 (grün) plateaut zwischen ca. 12:45 und 15:46 Uhr wegen Bypass: Check), während ZSF800P1 im Entladen breiter streut (Std.-Abw. 196,8 W) und mit Abstand am häufigsten und am stärksten zum Laden herangezogen wurde.

---

## 7. Skips in den Intervallen

Nominal-Intervall laut CONFIG: 4.000 ms. Ausgewertet wurden 7.481 Zeitabstände zwischen aufeinanderfolgenden Regelzyklen (Lücken > 60 s wurden als Session-Unterbrechung behandelt und hier ausgeklammert, siehe Punkt 10).

| Ist-Abstand | Anzahl | Anteil |
|---|---|---|
| 2 s | 11 | 0,15 % |
| 3 s | 962 | 12,86 % |
| 4 s | 4.374 | 58,47 % |
| 5 s | 1.024 | 13,69 % |
| 6 s | 43 | 0,57 % |
| 7 s | 246 | 3,29 % |
| 8 s | 683 | 9,13 % |
| 9 s | 131 | 1,75 % |
| 10 s | 3 | 0,04 % |
| 11 s | 1 | 0,01 % |
| 12 s | 3 | 0,04 % |

Abstände von 3–5 s werden als normale Zyklen (inkl. Sekunden-Rundung) gewertet, ab 6 s als mindestens ein übersprungener Zyklus (`skips = round(gap/4s) − 1`):

- **Intervalle mit mindestens einem Skip: 1.110 von 7.481 (14,84 %)**
- **Geschätzte Gesamtzahl übersprungener Einzelzyklen: 1.114** (entspricht ca. 12,96 % der rechnerisch fälligen Zyklen)

Die Skips verteilen sich über die gesamte Log-Dauer und häufen sich nicht auf einen bestimmten Zeitraum; die überwiegende Mehrheit betrifft genau einen übersprungenen Zyklus (8 s-Abstand). Da im gesamten Log keine FEHLER-Zeilen auftreten, sind diese Skips ausschließlich auf das im Code vorgesehene `state.busy`-Verhalten zurückzuführen (die Zykluslaufzeit inkl. HTTP-Schreibvorgängen überschreitet gelegentlich das 4-s-Intervall, wodurch der nächste Timer-Tick kommentarlos übersprungen wird).

## 8. Intervalllänge-Statistik

Berechnet über dieselben 7.481 Zeitabstände (inkl. der Skip-Fälle, da diese Teil der realen Zyklusdauer-Verteilung sind):

| Kennzahl | Wert |
|---|---|
| Median | 4,00 s |
| Mittelwert | 4,57 s |
| Standardabweichung | 1,49 s |
| 90. Perzentil | 8,00 s |

90% der intervalle sind kleiner 8sec

=> Empfehlung doch die 4500ms ausprobieren

---

## 9. Gibt es Fehler im Log?

**Nein.** Über die gesamte Session (alle 32.162 Zeilen) tritt **keine einzige** `FEHLER (...)`-Zeile auf – weder für `connect`, `json`, `serial`, `write`, `em` noch `kvs`. Auch **keine** `Watchdog-Timeout`-Meldung wurde protokolliert. Alle 2.112 Schreibvorgänge auf die Geräte wurden laut Log erfolgreich quittiert (`res.code === 200`).

---

## 10. Besonderheiten

1. **maxSoc-Absenkung ZSF800P2 in Session 2:** Zwischen 11:16 und 15:46 Uhr stand `maxSoc` für ZSF800P2 auf 80 % statt 100 %. Passend dazu meldete das Gerät um 11:42:55 Uhr `socLimit=1` (Laden vom Netz gesperrt) und die Freigabe erfolgte erst um 15:46:45 Uhr, kurz nach dem dritten Neustart (bei dem `maxSoc` wieder auf 100 % stand).

2. **Fehlende Geräte-Statuszeilen:** In 20 von insgesamt 22.458 erwarteten Geräte-Meldungen (3 Geräte × 7.486 Zyklen) fehlt die Statuszeile eines einzelnen Geräts im jeweiligen Zyklus: ZSF2400P1 in 15 Zyklen, ZSF800P2 in 3 Zyklen, ZSF800P1 in 2 Zyklen (insgesamt 0,09 % aller Geräte-Meldungen). Eine Ursache ist aus dem Log nicht ableitbar.

3. **socLimit-Ereignisse (geräteseitig gemeldet):** Insgesamt 4× `socLimit=1` (Laden gesperrt) und 4× Freigabe (`socLimit wieder 0`):
   - ZSF800P2: gesperrt 11:42:55 → frei 15:46:45
   - ZSF2400P1: gesperrt 14:34:51 → frei 15:58:10
   - ZSF800P1: gesperrt 15:42:54 → frei 16:33:16
   - ZSF2400P1: gesperrt 16:11:41 → frei 18:15:46 (zweite Sperrphase desselben Geräts)

4. **SOC-Obergrenze erreicht (skriptseitig geloggt):** ZSF2400P1 um 14:34:48 Uhr (100 % ≥ 100 %) und ZSF800P1 um 15:42:49 Uhr (100 % ≥ 100 %).

5. **Unprotokollierte Lücke:** Zwischen 20:19:42 und 22:03:06 Uhr (1 h 43 min 24 s) fehlen sämtliche Log-Einträge, **ohne** dass ein neuer Start-Banner erscheint. Es ist daher unklar, ob das Skript in dieser Zeit weiterlief (und nur nicht protokollierte) oder gestoppt war.

6. **Auffällige Messwert-Oszillation 20:04–20:19 Uhr (unmittelbar vor der Lücke):** In diesem ca. 15-minütigen Fenster schwankt die rohe Grid-Messung extrem und wiederholt zwischen −3.160 W und +6.562 W (Einzelwerte, keine Ausreißer-Bereinigung). Das geglättete Regelziel „Ziel Entladen" erreichte dabei kurzzeitig 10.467 W – mehr als das Doppelte der kombinierten `maxOutput` aller drei Geräte (800 + 800 + 2.400 = 4.000 W). Die tatsächlich an die Geräte geschriebenen Soll-Werte blieben davon unberührt korrekt gedeckelt (siehe Grafik in Punkt 3). Da die Grid-Quelle lokal ausgelesen wird (`Shelly.getComponentStatus`), löst ein anomaler, aber technisch gültiger Messwert keinen FEHLER-Eintrag aus. Die zeitliche Nähe dieses Ereignisses zur anschließenden Log-Lücke (Punkt 5) wird hier lediglich als Beobachtung festgehalten.

7. **ZSF2400P1 lud nie vom Netz:** Trotz `reverse: ja` wurde dieses Gerät in der gesamten Session ausschließlich zum Entladen (bzw. Idle) genutzt, nie zum Laden (0 negative Ist-Werte, siehe Punkt 6).

---

## 11. Wie oft wird smartMode = 0 verwendet?

**In keinem einzigen der 2.112 protokollierten Schreibvorgänge wurde smartMode = 0 gesetzt** (2.112 von 2.112 Schreibvorgängen mit smartMode = 1). Auch im Standby (Soll = 0 W) wurde durchgehend smartMode = 1 geschrieben.

⚠️ **Achtung (Flash-Verschleiß):** Das CONFIG-Flag `standbySmartModeZero` steuert, ob im Standby smartMode = 0 statt 1 gesetzt wird. Der Wert dieses Flags wird im Start-Banner nicht ausgegeben und ist daher aus dem Log nicht direkt ablesbar; das durchgängig beobachtete Verhalten (smartMode stets 1) ist jedoch konsistent mit `standbySmartModeZero: false`. Sollte dieses Flag künftig auf `true` gesetzt werden, würde bei jedem Standby-Zyklus (in dieser Session z. B. bei ZSF2400P1 in 69,3 % aller Zyklen, siehe Punkt 6) smartMode = 0 geschrieben – Zendure-Geräte persistieren solche Modus-Wechsel typischerweise im internen Flash-Speicher. Bei einem 4-Sekunden-Regelintervall und häufigen Standby-Phasen kann dies zu einer erheblichen Anzahl an Flash-Schreibvorgängen und entsprechendem Verschleiß über die Lebensdauer führen. Empfehlung: `standbySmartModeZero` nur aktivieren, wenn dafür ein konkreter Grund besteht, und die Schreibhäufigkeit im Auge behalten.

---

## 12. Wie oft findet echter Richtungswechsel statt?

Ausgewertet aus den `Leistung gesetzt`-Zeilen (Wechsel zwischen tatsächlich geschriebenem „Export" und „Laden vom Netz"; Idle-Zyklen unterbrechen die Zählung nicht, da die reale Richtung laut Code bis zum nächsten Nicht-Null-Schreibvorgang „gehalten" wird):

| Gerät | Anzahl echter Richtungswechsel |
|---|---|
| ZSF2400P1 | 0 |
| ZSF800P1 | 14 |
| ZSF800P2 | 6 |
| **Gesamt** | **20** |

Zum Vergleich: Insgesamt wurden 2.112 Schreibvorgänge protokolliert (1.534 Export, 523 Laden vom Netz, 55 Idle), von denen also nur 20 tatsächlich einen Richtungswechsel gegenüber dem vorherigen Nicht-Null-Zustand des jeweiligen Geräts darstellten.

---

## 13. Gibt es Cooldown-Phasen?

Ja. Erkannt am Flag `[Cooldown haelt Standby]`, das bei aktiver Richtungswechsel-Bremse (`directionChangeHoldCycles = 2`) in der Geräte-Statuszeile erscheint:

| Gerät | Cooldown-Episoden | Betroffene Einzelzyklen |
|---|---|---|
| ZSF2400P1 | 1 | 1 |
| ZSF800P1 | 13 | 25 |
| ZSF800P2 | 5 | 10 |
| **Gesamt** | **19** | **36** |

Die meisten Episoden dauern genau 2 Zyklen (≈ 8 s) – passend zur konfigurierten Bremse von 2 Takten. Zwei Episoden (ZSF2400P1 15:58:11, ZSF800P1 15:02:32) umfassten nur 1 Zyklus.

---

## 14. Fazit

- Die Anlage (3 Zendure-Geräte, kombiniert 4.000 W Entlade- und 5.200 W Ladeleistung) lief über die protokollierte Session (3 Neustarts, insgesamt ca. 9 h 33 min aktive Zykluszeit ohne die unprotokollierte Lücke) **ohne einen einzigen protokollierten Fehler** (HTTP-Verbindung, JSON-Parsing, Watchdog).
- Die Regelung selbst arbeitete im stationären Betrieb eng um den Setpoint 0 W; der Median der Ist-Regelabweichung lag im niedrigen einstelligen bis niedrigen zweistelligen Watt-Bereich.
- Moduswechsel zwischen Einzel- und Mehrgeräte-Betrieb fanden für das Entladen 25-mal (13× spread, 12× single), für das Laden 2-mal statt; die Konzentrieren-Haltezeit (3 min/45 Zyklen) und die Rebalance-Schwelle (10 Prozentpunkte) griffen dabei genau einmal sichtbar (Ausgleich-Ereignis 13:08:01 Uhr), was die Korrektheit der Rekonstruktion bestätigt.
- Ca. 14,8 % der Regelintervalle wiesen mindestens einen übersprungenen Zyklus auf (meist genau einen), ohne dass dies zu Fehlermeldungen führte – die mediane Intervalllänge blieb dennoch exakt bei den vorgesehenen 4 s.
- smartMode = 0 kam in dieser Session nicht zum Einsatz; das aktuelle Verhalten ist damit unkritisch bezüglich Flash-Verschleiß, sollte bei künftiger Aktivierung von `standbySmartModeZero` aber beobachtet werden.
- Echte Richtungswechsel (20 über alle Geräte) und Cooldown-Blockaden (19 Episoden) traten deutlich seltener auf als die reinen Schreibvorgänge (2.112) – die Richtungswechsel-Bremse wirkte wie konfiguriert.
- Zwei Auffälligkeiten verdienen weitere Beobachtung: die konfigurierte `maxSoc`-Absenkung von ZSF800P2 auf 80 % während Session 2, sowie die extreme Messwert-Oszillation um 20:04–20:19 Uhr unmittelbar vor der unprotokollierten 1 h 43 min-Lücke am Ende der Session (siehe Punkt 10 und Zusatzabschnitt unten).

---

## Zusatzanalyse: Negativer Grid-Bereich – signifikante Einspeisung oder nur Regelungsüberschwinger?

**Umfang:** In 4.335 von 7.486 Zyklen (57,91 %) war der rohe Grid-Messwert negativ (Median der negativen Werte: −8,51 W; Mittelwert: −89,45 W; Std.-Abw.: 203,59 W; stärkster Einzelwert: −3.160,01 W).

Betragsverteilung der negativen Werte (Perzentile):

| Perzentil | Betrag |
|---|---|
| 50 % | 8,51 W |
| 75 % | 50,88 W |
| 90 % | 364,21 W |
| 95 % | 431,64 W |
| 99 % | 774,27 W |
| 99,9 % | 2.029,87 W |
| 100 % (Max) | 3.160,01 W |

**Zusammenhängende negative Episoden:** 1.036 (Session- und Lücken-Grenzen wurden nicht überbrückt). Davon dauerten 32 Episoden ≥ 60 s und 4 Episoden ≥ 300 s (5 min):

| Start | Ende | Dauer | Min. Grid | Median Grid |
|---|---|---|---|---|
| 13:34:45 | 13:53:41 | 1.136 s (18,9 min) | −1.928,9 W | −380,2 W |
| 15:34:40 | 15:45:52 | 672 s (11,2 min) | −778,1 W | −457,3 W |
| 14:11:53 | 14:20:12 | 499 s (8,3 min) | −2.027,2 W | −366,4 W |
| 13:22:57 | 13:30:52 | 475 s (7,9 min) | −111,5 W | −82,5 W |

**Einordnung:** Die vier langen Episoden zeigen einen glatten, gleichmäßig verlaufenden Grid-Wert über viele Minuten (z. B. 13:34–13:53 Uhr: durchgehend zwischen ca. −350 W und −430 W, mit ebenso gleichmäßig mitlaufendem „Ziel Laden" zwischen ca. −170 W und −270 W). Dieses Verhalten entspricht **keinem** kurzfristigen Regelungsüberschwinger, sondern einer über Minuten anhaltenden, signifikanten Netzeinspeisung.

Getrennt davon zu betrachten ist das in Punkt 10 beschriebene Oszillations-Fenster 20:04–20:19 Uhr: Dort wechselt der Grid-Wert innerhalb weniger Sekunden wiederholt zwischen stark negativ (bis −3.160 W) und stark positiv (bis +6.562 W). Wegen des schnellen Vorzeichenwechsels bilden diese Werte **keine** lange zusammenhängende negative Episode (die längste Einzelepisode in diesem Fenster liegt bei wenigen Sekunden), sondern erscheinen als eine Serie kurzer, extremer Ausschläge in beide Richtungen. Dieses Muster unterscheidet sich damit deutlich von den vier oben genannten „echten" Einspeise-Episoden.

**Ergebnis:** Es gab sowohl signifikante, mehrminütige Netzeinspeisungen (insbesondere 13:34–13:53 Uhr) als auch – separat davon – eine kurze, extreme bidirektionale Messwert-Oszillation kurz vor der Log-Lücke, die eher einem Störungsmuster als einer regulären Einspeisung ähnelt. Die übrigen, deutlich kürzeren negativen Episoden (Median-Dauer der Gesamtheit: 4 s) liegen dagegen im Bereich normaler Regelungsüberschwinger.

## Soll/Ist-Analyse für das Fenster 13:34:45–13:53:41 Uhr

Im betrachteten Fenster (258 Zyklen) waren alle drei Geräte im **Entladen/Export** (acMode 2), mit Ausnahme von ZSF800P1, das ab 13:35:09 Uhr auf **Laden vom Netz** (acMode 1) wechselte und dort bis Fensterende blieb.

**Ja, es gibt einen deutlichen Unterschied – und zwar nur bei einem Gerät:**

| Gerät | Verhalten Soll vs. Ist im Fenster |
|---|---|
| **ZSF2400P1** | Ist folgt Soll eng (nach dem anfänglichen Sprung 13:34:45–13:34:53 innerhalb weniger Watt). Median-Abweichung über die ganze Session bei Export: **0 W** |
| **ZSF800P1** | Ist folgt Soll ebenfalls eng, inkl. sauberem Übergang Export→Laden ab 13:35:09 (kurzer 2-Zyklen-Lag, danach deckungsgleich). Median-Abweichung Session: **−1 W** |
| **ZSF800P2** | **Ist bleibt fast durchgehend bei 799–800 W (= maxOutput) hängen**, obwohl Soll von anfangs 444 W in wenigen Zyklen auf 220–320 W absinkt und dort für den Rest des Fensters bleibt. Die Abweichung liegt meist zwischen **480 und 580 W**, erst am Fensterende (13:53:45–13:54:44) fällt Ist abrupt auf 0. |

Das ist im Chart unten gut sichtbar: Bei ZSF2400P1 und ZSF800P1 liegen blaue (Soll) und rote (Ist) Linie praktisch übereinander. Bei ZSF800P2 klafft die rote Linie im gesamten orange markierten Fenster oberhalb der blauen – das Gerät liefert durchgehend rund 500–580 W mehr, als der Regler kommandiert.

> Grund: der ZSF800P2 befindet sich im Bypass (soclimit:2)
> Der Hub wird samit unregelbar und wicht daher vom SOLL ab Dies führt zu Expot von Energie

**Bestätigt durch die Schreib-Logs:** Die HTTP-Schreibvorgänge an ZSF800P2 wurden im Fenster mehrfach erfolgreich quittiert (z. B. 13:35:11 → 301 W, 13:36:05 → 276 W, 13:37:27 → 266 W, 13:42:39 → 299 W, 13:50:31 → 276 W …), das Gerät meldete in seinem `/properties/report` trotzdem weiterhin ~799–800 W tatsächliche Ausgangsleistung. Es handelt sich also nicht um einen fehlenden Schreibbefehl, sondern um eine **Diskrepanz zwischen bestätigtem Soll-Schreibvorgang und tatsächlich gemeldeter Ist-Leistung**.


<img width="1000" alt="soll_ist_vergleich_1334_1353" src="https://github.com/user-attachments/assets/352b3e5e-7101-4cae-9411-33076f850614" />


**Zu klärende Frage:**

Warum wird der Überschuss z.B. nicht von ZSF2400P1 und oder ZSF800P1 aufgenommen, die noch nicht Ihre Ladegrenze erreicht haben?

**Antwort1** Der Hub befindet sich im Bypass (der ist ungeregelt). Der Hub folgt den SOLL-Befehlen nicht mehr.

**Antwort2** Im Bypass ist SocStatustatus: 1 (für Laden gesperrt),

Für die Entlade-Zielberechnung (Ziel Entladen = Grid + Summe Geräte) zählt ZSF800P2s reale 800 W voll mit – der Regler „sieht" also korrekt, dass insgesamt viel Leistung anliegt. Für die Lade-Zielberechnung (Ziel Laden = Grid + netzladefähig) wird ZSF800P2 dagegen komplett herausgerechnet, so als würde es gar nichts liefern.
