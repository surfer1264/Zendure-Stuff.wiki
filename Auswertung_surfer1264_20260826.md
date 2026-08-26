# Analyse Multi-Device-Controller

**Analysierter Log:** `shelly_debug.log`, 27.103 Zeilen
**Zeitraum:** 26.08.2026, 12:05:08 Uhr (Start/Banner) bis 21:05:38 Uhr – Regelbetrieb 12:05:21 bis 21:05:38 (9 h 00 min)
**Geloggte Regelzyklen:** 8.015
**Geräte:** SF2400 (dev0) und SF800 (dev1)
**Skript-Version:** 4.2.2

---

## Fazit

Der Controller lief 9 Stunden stabil und regelte eng: Der Median der Regelabweichung liegt bei **−3 W**, **65,5 %** aller Zyklen liegen innerhalb des Toleranzbandes ±12 W, **93,8 %** innerhalb ±50 W. Nur **1,2 %** der Zyklen waren kapazitätsgesättigt (Bedarf über 1.600 W = Summe der maximalen Ausgangsleistung beider Geräte); rechnet man diese heraus, steigen die Bandanteile auf 66,3 % (±12 W) bzw. 95,0 % (±50 W).

Es wurde ausschließlich **entladen** – kein einziger Schreibvorgang „Laden vom Netz". Beide Hubs luden über PV von 49 % / 56 % auf bis zu 72 % SoC und gaben abends wieder ab (Ende: 61 % / 57 %). `socLimit` blieb durchgehend **0**, `gridRevers` durchgehend **1**; bei `gridReverseMode: dynamic` fand deshalb **keine** Umschaltung statt (Voraussetzung wäre socLimit 1 an allen Geräten gewesen).

Die Last verteilt sich ungleich: SF800 war in 67,2 % der Zyklen aktiv (Median 204 W), SF2400 in 42,2 % (Median 148 W). Der Sparmodus griff sehr häufig und sparte in **40,5 %** der Zyklen das Geräte-Polling ein; Schreibvorgänge machen nur **18,4 %** aller Geräte-Zugriffe aus (2.159 Schreib- zu 9.544 Lesevorgängen). `smartMode 0` wurde **nie** verwendet – für die Flash-Belastung der Geräte die günstigste Konstellation.

Auffällige Ausreißer sind ausschließlich kurze Lastsprünge (Einzelspitzen bis ±1,5 kW, Median-Dauer 3 Zyklen). An Fehlern traten auf: eine Netzwerkstörung um 15:14–15:15 Uhr (beide Geräte, 4 Zyklen ohne Gerätekontakt, 5 Watchdog-Timeouts, 60 s Lücke) sowie mehrere kurze Aussetzer von SF2400 um 19:16–19:19 Uhr; dazu 2 fehlgeschlagene Schreibvorgänge. Insgesamt 3,40 % der theoretisch möglichen 4-s-Intervalle wurden ausgelassen.

---

## 1) Grundinformationen und Konfiguration

Werte aus dem Start-Banner (12:05:08–12:05:12 Uhr):

| Parameter | Wert |
|---|---|
| Version | 4.2.2 |
| Geräte | 2 |
| dev0 | SF2400 (192.168.178.143): Entladen ja, minSoc 18 %, maxOutput 800 W, Laden vom Netz ja (maxInput 800 W, maxSoc 100 %) |
| dev1 | SF800 (192.168.178.150): Entladen ja, minSoc 18 %, maxOutput 800 W, Laden vom Netz ja (maxInput 800 W, maxSoc 100 %) |
| Grid source | local |
| Intervall | 4.000 ms |
| Watchdog | 10.000 ms |
| Setpoint | 0 W |
| Hysterese | 12 W (pro Gerät) |
| Damping | 0,65 |
| Entladen | ein Gerät unter 500 W, verteilen über 790 W |
| Laden | ein Gerät unter 500 W, verteilen über 790 W |
| Konzentrieren-Haltezeit | 2 min (30 Zyklen), gilt für spread→single |
| Ausgleich (SoC-Balancing) | ab 5 Prozentpunkten Vorsprung, sofort |
| Reverse Start/Stop | 35 W / 15 W |
| Discharge Start/Stop | 35 W / 15 W |
| Richtungswechsel-Bremse | 2 Takte (pro Gerät) |
| Err.Thresh | 5 |
| Debug | deaktiviert |
| Signal | aktiviert (WEBHOOK) |
| KVS-Feature | deaktiviert (kein Live-Override) |
| gridReverse-Modus | dynamic |
| Sparmodus | aktiviert (ab 4 gleichen Zyklen, max. 11 Zyklen aussetzen / 44 s) |

Beim Start wurden die SoC-Grenzwerte beider Geräte einmalig synchronisiert (minSoc 18 %, maxSoc 100 %).

---

## 2) Regelabweichung

Die Grafik zeigt die Regelabweichung (= Netzsaldo gegenüber dem Setpoint 0 W) über alle 8.015 Zyklen – ohne Ziellinien für Laden und Entladen. Untere Grafik: gleicher Verlauf, y-Achse auf ±150 W gezoomt.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c3a4f8b8-9a8a-46dc-86c9-930804dd91f5" />


Spanne insgesamt: −1.458 W bis +1.592 W. Die großen Ausschläge sind kurze Einzelspitzen bei Lastsprüngen (54 Ereignisse über 100 W, Median-Dauer 3 Zyklen ≈ 12 s).



---

## 2.1) Regelgüte-Reporting

| Kennzahl | Alle Zyklen (n = 8.015) | Ohne gesättigte Zyklen (n = 7.916) |
|---|---|---|
| Median Regelabweichung | −3 W | −3 W |
| Anteil im Toleranzband ±12 W | 65,5 % | 66,3 % |
| Anteil im Toleranzband ±25 W | 84,7 % | 85,7 % |
| Anteil im Toleranzband ±50 W | 93,8 % | 95,0 % |
| Anteil im Toleranzband ±100 W | 97,0 % | 98,1 % |

| Separate Kennzahl | Wert |
|---|---|
| Sättigungsanteil | 1,2 % (99 von 8.015 Zyklen) |

**Legende / Erklärung der Kennzahlen**

- **Regelabweichung:** Netzsaldo minus Setpoint (Setpoint = 0 W). Positiv = Bezug aus dem Netz, negativ = Einspeisung ins Netz.
- **Median Regelabweichung:** Mittlerer Wert aller Zyklen; die Hälfte der Zyklen liegt darüber, die Hälfte darunter. Robust gegen kurze Ausreißer.
- **Anteil im Toleranzband ±X W:** Prozentsatz der Zyklen, in denen der Betrag der Regelabweichung höchstens X W beträgt. ±12 W entspricht der eingestellten Hysterese.
- **Kapazitätsgesättigter Zyklus:** Zyklus, in dem das Regelsignal die verfügbare Gerätekapazität übersteigt (hier: Bedarf > 1.600 W = 2 × maxOutput 800 W). Beide Geräte standen in allen 99 Fällen auf Soll 800 W – eine Abweichung war technisch unvermeidbar.
- **Sättigungsanteil:** Anteil dieser Zyklen an allen Zyklen. Auf der Ladeseite trat keine Sättigung auf (0 Zyklen).

---

## 2.2) SOLL/IST-Vergleich des Regeltargets je Gerät

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/87c7af20-67b9-4db5-9dd7-d742c317033b" />


**Bedeutung von SOLL und IST:** SOLL ist die vom Controller berechnete und an das Gerät geschriebene Zielleistung (Regeltarget). IST ist die vom Gerät zurückgemeldete tatsächliche Leistung.

**Grundsätzliche Gründe für Abweichungen:** Das Gerät folgt dem Zielwert nur mit eigener Regeldynamik und begrenzt ihn durch Hardwaregrenzen (maxOutput 800 W, interne PV-/Wechselrichterlogik). Zusätzlich schreibt der Controller einen neuen Wert erst ab 12 W Änderung (Hysterese) und setzt im Sparmodus das Geräte-Polling aus, sodass IST-Werte kurzzeitig unverändert stehen bleiben.

Beobachtet: SF2400 lag in 93,1 % der Zyklen innerhalb ±12 W um den SOLL-Wert, SF800 in 82,4 %.

---

## 3) Regelgröße je Gerät

IST-Leistung beider Geräte über den gesamten Log-Zeitraum (positiv = Entladen/Export):

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/06951466-c074-4b56-9664-c891a7818f6f" />


---

## 4) SoC-Verlauf je Gerät

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/50772ff3-6ccb-4892-a81c-f5a146226751" />


| Gerät | Start | Minimum | Maximum | Ende |
|---|---|---|---|---|
| SF2400 | 49 % | 47 % | 72 % | 61 % |
| SF800 | 56 % | 55 % | 72 % | 57 % |

Beide Geräte luden bis ca. 17:30–18:30 Uhr über PV auf 72 % und entluden anschließend. Der maxSoc-Wert (100 %) wurde nicht erreicht.

---

## 5) Häufigkeit der Moduswechsel spread ↔ concentrate

Der Modus wird im Log nicht direkt ausgegeben; er wurde aus der Soll-Verteilung je Zyklus abgeleitet (beide Geräte mit Soll ≠ 0 = spread, ein Gerät = concentrate/single).

| Wechsel | Anzahl |
|---|---|
| spread → concentrate | 23 |
| concentrate → spread | 22 |
| **Summe** | **45** |

Verteilung der Zyklen: 7.204 Zyklen concentrate (single), 797 Zyklen spread, 7 Zyklen ohne Aktivität. Erster Wechsel 12:13:25 Uhr, letzter Wechsel 20:01:35 Uhr. Ein Sofort-Wechsel wegen Überschreitung von maxOutput („Ziel ueber maxOutput") trat nicht auf.

---

## 6) Lastbereiche je Hub

IST-Leistung, jeweils über alle Zyklen und über die aktiven Zyklen (IST > 0):

| Gerät | Median (alle) | Median (aktiv) | Min (aktiv) | Max | Anteil aktiver Zyklen |
|---|---|---|---|---|---|
| SF2400 | 0 W | 148 W | 24 W | 801 W | 42,2 % |
| SF800 | 164 W | 204 W | 42 W | 800 W | 67,2 % |

SF800 ist das dominierende Gerät: es arbeitet deutlich häufiger und im höheren Lastband. SF2400 stand in 4.635 Zyklen auf 0 W, SF800 in 2.625 Zyklen.

---

## 7) Skips in den Intervallen

Grundlage sind die Zeitstempel der Netzsaldo-Zeilen (Grid-Zeilen). Abstände unterhalb des Intervalls (4 s) wurden dem 1-Intervall-Cluster zugeordnet.

| Cluster (Vielfache von 4 s) | Anzahl Abstände | Anteil |
|---|---|---|
| 1 Intervall (regulär) | 7.752 | 96,73 % |
| 2 Intervalle (1 Intervall ausgelassen) | 260 | 3,24 % |
| 9 Intervalle (8 ausgelassen) | 1 | 0,01 % |
| 15 Intervalle (14 ausgelassen) | 1 | 0,01 % |

**Ausgelassene Intervalle insgesamt: 282** von 8.297 theoretisch möglichen Intervallen = **3,40 %**.

Die beiden großen Lücken:

- 12:06:51 → 12:07:28 Uhr (37 s, 8 Intervalle) – ohne zugehörigen Fehlereintrag im Log.
- 15:14:46 → 15:15:46 Uhr (60 s, 14 Intervalle) – zeitgleich mit der Netzwerkstörung (5 Watchdog-Timeouts, beide Geräte nicht erreichbar).

---

## 7.1) Schreibvorgänge im Vergleich zu allen Zugriffen

| Vorgang | Anzahl | Anteil |
|---|---|---|
| Schreibvorgänge erfolgreich (`Leistung gesetzt`) | 2.157 | – |
| Schreibvorgänge fehlgeschlagen | 2 | – |
| **Schreibvorgänge gesamt** | **2.159** | **18,4 %** |
| Lesevorgänge (HTTP-GET je Gerät, 2 pro gepolltem Zyklus) | 9.544 | 81,6 % |
| **Summe aller Geräte-Zugriffe** | **11.703** | 100 % |

Aufteilung der Schreibvorgänge: SF800 1.557, SF2400 600. Rund 240 Schreibvorgänge pro Stunde. Der Netzzähler wird lokal ausgelesen (kein HTTP-Zugriff) und ist deshalb nicht enthalten. In 3.243 Zyklen (40,5 %) entfiel das Geräte-Polling durch den Sparmodus, was die Lesevorgänge entsprechend reduziert hat.

---

## 8) Intervalllänge

| Kennwert | Wert |
|---|---|
| Median | 4,0 s |
| Mittelwert | 4,05 s |
| 90 %-Perzentil | 5,0 s |
| Maximum | 60 s |

Die Zeitstempel im Log haben nur Sekundenauflösung, daher streuen die gemessenen Abstände zwischen 3 und 5 s um den konfigurierten Wert von 4.000 ms.

---

## 9) Fehler im Log

Insgesamt 27 Fehlereinträge:

| Fehlertyp | Anzahl |
|---|---|
| `SFxxx/connect` – Gerät nicht erreichbar | 20 |
| `System/watchdog` – Zyklus hängengeblieben (ca. 10.007 ms) | 5 |
| `SFxxx/write` – Schreibvorgang fehlgeschlagen | 2 |
| Meldung „Kein Geraet erreichbar – Zyklus uebersprungen" | 4 |

Zeitliche Verteilung:

- **12:21:38** SF800/write (Einzelfall), **13:44:45** SF2400/write (Einzelfall).
- **15:14:53–15:15:46** Netzwerkstörung: beide Geräte je 5× bzw. 4× nicht erreichbar, 5 Watchdog-Timeouts, 4 Zyklen komplett übersprungen.
- **16:14:05** SF800/connect (Einzelfall).
- **19:16:48–19:19:08** SF2400/connect, 8 Fehler in drei kurzen Serien (max. 3 in Folge).
- **20:52:26** SF2400/connect (Einzelfall).

Die Benachrichtigungsschwelle (5 Fehler in Folge) wurde einmal erreicht (SF2400/connect um 15:15:41). Alle Fehler waren vorübergehend, der Regelbetrieb lief danach weiter.

---

## 10) Besonderheiten

- **Kein Netzladen:** Im gesamten Zeitraum gab es keinen Schreibvorgang „Laden vom Netz". Es traten nur 4 negative Soll-Werte auf (−91, −199, −80, −70 W), alle bei SF2400 und alle durch die Richtungswechsel-Bremse abgefangen.
- **Sparmodus sehr aktiv:** 499 Aktivierungen, 330 vorzeitige Beendigungen; 40,5 % der Zyklen ohne Geräte-Polling. Während dieser Zyklen sind die geloggten SoC-/IST-Werte unverändert (Stand des letzten Pollings).
- **SoC-Ausgleich:** 6 Wechsel des bevorzugten Geräts (14:36:10, 15:48:04, 17:28:19, 19:25:16, 20:19:27, 21:02:18 Uhr), jeweils bei 5 Prozentpunkten Vorsprung.
- **Ungleiche Auslastung:** SF800 übernahm 72 % aller Schreibvorgänge und war deutlich häufiger aktiv als SF2400.
- **socLimit durchgehend 0:** Weder Lade- noch Entladesperre trat auf (16.025 Gerätezeilen, alle socL 0).
- **Log-Lücke 12:06:51–12:07:28 Uhr** (37 s) ohne zugehörigen Fehler- oder Watchdog-Eintrag.
- **Ladekorrektur** war in allen Zyklen 0 W.

---

## 11) Verwendung von smartMode = 0

**smartMode 0 wurde 0-mal verwendet.** Alle 2.157 Schreibvorgänge erfolgten mit `smartMode 1` (Konfiguration `standbySmartModeZero: false`, im Banner als Standby-Verhalten hinterlegt).

> **Achtung – Flash-Schreiben:** `smartMode 0` schreibt Werte dauerhaft in den Flash-Speicher der Geräte. Bei einem 4-s-Intervall und rund 240 Schreibvorgängen pro Stunde würde dies den Flash stark belasten und die Lebensdauer verkürzen. Die aktuelle Einstellung (`smartMode 1`) ist daher die richtige Wahl und sollte beibehalten werden.

---

## 12) Echte Richtungswechsel

**0 echte Richtungswechsel.** Ein echter Richtungswechsel liegt vor, wenn ein Gerät von Entladen (Export) auf Laden vom Netz wechselt oder umgekehrt. Da im gesamten Log kein Ladevorgang vom Netz geschrieben wurde, gab es weder bei SF2400 (582 Export-Schreibvorgänge) noch bei SF800 (1.539 Export-Schreibvorgänge) einen Richtungswechsel. Die 36 Idle-Schreibvorgänge (Leistung 0 W) sind Standby, kein Richtungswechsel.

---

## 13) Cooldown-Phasen

Die Richtungswechsel-Bremse (2 Takte) griff in **4 Einzelzyklen**, alle bei SF2400:

| Zeit | Gerät | Soll | Kennzeichnung |
|---|---|---|---|
| 12:40:17 | SF2400 | −91 W | [Cooldown haelt Standby] |
| 14:02:11 | SF2400 | −199 W | [Cooldown haelt Standby] |
| 17:05:57 | SF2400 | −80 W | [Cooldown haelt Standby] |
| 17:06:27 | SF2400 | −70 W | [Cooldown haelt Standby] |

Es handelt sich jeweils um einzelne Zyklen, nicht um längere Phasen. In allen vier Fällen verhinderte die Bremse den Start eines Ladevorgangs.

---

## 14) gridRevers-Einstellung und Umschaltungen

**Konfiguration:** `gridReverse-Modus: dynamic` (laut Banner, 12:05:12 Uhr).

**Beobachtung:** `gridR` stand in allen 16.025 Gerätezeilen bei beiden Geräten konstant auf **1** (Netzexport erlaubt). Es gab **keine einzige Umschaltung** – im Log findet sich kein Eintrag „gridReverse=… gesetzt".

**Grund:** Im dynamischen Modus schaltet der Controller erst auf `gridReverse 2`, wenn alle Geräte `socLimit 1` (Ladesperre) melden. `socLimit` blieb durchgehend 0 und der höchste erreichte SoC lag bei 72 % (maxSoc 100 %), sodass die Umschaltbedingung nie erfüllt war.

Damit entfällt die Angabe von Umschaltzeitpunkten und zugehörigen SoC-Werten.
