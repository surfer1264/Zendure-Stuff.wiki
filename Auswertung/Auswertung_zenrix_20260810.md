# Analyse-Report: Zendure Multi-Device Controller (zerooutput_multi_kvs)

**Analysierte Log-Datei:** `zerooutput_multi_kvs_2_4_0_log2.csv`  
**Controller-Version laut Log:** 2.4.0 (Bypass) (Start-Banner um 2026-08-10T10:55:13 Uhr)  
**Messzeitraum (erster bis letzter Zyklus im Log):** 2026-08-10 10:54:54 bis 2026-08-10 19:47:25 Uhr (0 days 08:52:31)  
**Hinweis zum Messzeitraum:** Die ersten drei Zyklen im Log (10:54:54, 10:54:59, 10:55:04 Uhr) liegen **vor** dem im Log sichtbaren Start-Banner (10:55:13–10:55:21 Uhr). Für diese drei Zyklen liegt keine im Log bestätigte Konfiguration vor, da der Banner-Block erst danach ausgegeben wird. Alle Konfigurationsangaben in diesem Report beziehen sich auf den ab 10:55:21 Uhr aktiven Regelbetrieb.

---

## 1) Grundinformationen und Konfiguration der Anlage

### Geräte

| Geräte-Label | IP-Adresse | Entladen erlaubt | minSoc | maxOutput | Laden vom Netz | maxInputPower | maxSoc |
|---|---|---|---|---|---|---|---|
| ZSF800P1 | 192.168.178.14 | ja | 69% | 800 W | ja | 1000 W | 100% |
| ZSF800P2 | 192.168.178.15 | ja | 69% | 800 W | ja | 1000 W | 100% |
| ZSF2400P1 | 192.168.178.13 | ja | 43% | 2400 W | ja | 3200 W | 100% |

### Regelparameter (aus dem Start-Banner)

| Parameter | Wert |
|---|---|
| Grid-Quelle | local |
| Regel-Intervall | 4500 ms |
| Watchdog-Timeout | 11250 ms |
| HTTP-Timeout | 5 s |
| Setpoint | -5 W |
| Hysterese (pro Gerät) | 12 W |
| Damping-Faktor | 0.6 |
| Entladen: concentrate unter / spread über | 600 W / 800 W |
| Laden: concentrate unter / spread über | 600 W / 800 W |
| Konzentrieren-Haltezeit | 3 min (40 Zyklen) |
| SoC-Ausgleich (Rebalance-Marge) | 10 Prozentpunkte |
| Reverse Start/Stop-Leistung | 30 W / 10 W |
| Discharge Start/Stop-Leistung | 35 W / 15 W |
| Richtungswechsel-Bremse (directionChangeHoldCycles) | 2 Takt(e) pro Gerät |
| Fehlerschwelle für Benachrichtigung | 5 |
| Debug-Modus | deaktiviert |
| Signal/Benachrichtigung | aktiviert (WEBHOOK) |
| KVS-Feature (Live-Override) | DEAKTIVIERT (kein Live-Override, kein Seeding) |
| immerBypass | siehe Abschnitt 14 |

**Regelgesetz (aus dem Quellcode nachvollzogen):** Der Controller bildet die Regelabweichung `e = Grid-Leistung − Setpoint` und addiert dazu die aktuell gemessene Summe der Gerätleistungen (`Summe Geräte`). Dieses Rohsignal wird über den Damping-Faktor (0.6) exponentiell geglättet und ergibt je Zyklus die Zielwerte „Ziel Entladen“ bzw. „Ziel Laden“. Ein positiver Wert für die Regelabweichung entspricht damit einem Bezug aus dem Netz (Import), ein negativer Wert einer Einspeisung/einem Überschuss.

---

## 2) Regelabweichung (ohne Zielwert-Linien für Laden/Entladen)

Regelabweichung definiert als `Grid-Leistung − Setpoint` (Setpoint = -5 W), entsprechend exakt dem im Quellcode verwendeten Fehlerterm `e` der Regelschleife.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/1e34c1d5-737b-43ef-9929-8437622b71d3" />

---

## 2.1) Statistik Regelgüte-Reporting

**Legende der Kennzahlen:**

- **Median:** mittlerer Wert der Regelabweichung; robust gegenüber einzelnen Ausreißern.
- **MAD (Median Absolute Deviation):** Median der absoluten Abweichungen vom Median; robustes Streuungsmaß.
- **IQR (Interquartilsabstand):** Differenz zwischen 75%- und 25%-Perzentil; Breite des mittleren Wertebereichs.
- **Toleranzband-Anteil:** Anteil der Zyklen, deren Regelabweichung betragsmäßig innerhalb der jeweiligen Bandbreite liegt (±12 W = konfigurierte Hysterese; ±25 W und ±50 W als zusätzliche Referenzbänder).
- **Sättigungsanteil:** Anteil der Zyklen, die als *kapazitätsgesättigt* eingestuft wurden (siehe Definition unten). Diese Zyklen werden in der Spalte „ohne Sättigung“ separat ausgewiesen, da eine Regelabweichung in diesen Zyklen nicht durch die Regelgüte, sondern durch physische Leistungsgrenzen der Geräte bzw. eine aktive Ladesperre verursacht ist.

**Definition „kapazitätsgesättigter Zyklus“ (aus den Daten abgeleitet, nicht angenommen):** Ein Zyklus gilt als kapazitätsgesättigt, wenn (a) mindestens ein Gerät exakt mit seinem konfigurierten Limit angesteuert wird (Soll = maxOutput bzw. Soll = −maxInputPower), oder (b) der Zyklus in das im Log dokumentierte gridReverse=2-Sperrfenster (siehe Abschnitt 14) fällt und gleichzeitig ein Ladebedarf (Ziel Laden < 0) bestand.

**Sättigungsanteil (eigene Kennzahl):** 355 von 7044 Zyklen = **5,04%**

| Kennzahl | Alle Zyklen | Ohne kapazitätsgesättigte Zyklen |
|---|---|---|
| Median | 0,62 W | 0,49 W |
| MAD | 6,92 W | 6,63 W |
| IQR | 13,87 W | 13,39 W |
| Anteil innerhalb ±12 W (Hysterese) | 64,92% | 66,57% |
| Anteil innerhalb ±25 W | 77,36% | 78,71% |
| Anteil innerhalb ±50 W | 85,85% | 86,25% |

---

## 2.2) SOLL/IST-Vergleich des Regeltargets je Gerät

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/29cac42f-9450-4738-9713-cd47bdb476df" />


---

## 3) Regelgröße je Gerät

Regelgröße = gemessene Ist-Leistung je Gerät (positiv = Entladen/Export, negativ = Laden vom Netz).

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/6a411caa-a03b-41e4-99dd-9018bb9c8fbe" />


---

## 4) SoC-Verlauf je Gerät

<img width="1000"  alt="image" src="https://github.com/user-attachments/assets/28335657-4329-4e6c-af97-de0a4f648e91" />


---

## 5) Häufigkeit von Moduswechseln (spread ↔ concentrate)

**Hinweis zur Methodik:** Die interne Zustandsvariable `state.discharge.mode` / `state.charge.mode` wird in dieser Log-Version nicht als Text protokolliert. Der Moduswechsel wurde daher aus der Anzahl gleichzeitig aktiver Geräte je Richtung abgeleitet (1 aktives Gerät = *concentrate*, ≥2 aktive Geräte = *spread*), was dem tatsächlichen Verhalten von `distributeDischarge()`/`distributeCharge()` im Quellcode entspricht. Dies ist eine aus den geloggten Soll-Werten rekonstruierte Kennzahl, keine direkt geloggte interne Variable.

| Richtung | concentrate→spread | spread→concentrate | aktive Zyklen | Anteil concentrate | Anteil spread |
|---|---|---|---|---|---|
| Entladen | 10 | 10 | 5780 | 74,5% | 25,5% |
| Laden | 0 | 0 | 1238 | 100,0% | 0,0% |

Für die Laderichtung wurde im gesamten Log kein Wechsel in den spread-Modus festgestellt (durchgehend concentrate/single-Betrieb beim Laden).

---

## 6) Lastbereiche je Hub (Median, Standardabweichung)

Basis: gemessene Ist-Leistung je Zyklus, in dem das jeweilige Gerät aktiv war (Ist ≠ 0), getrennt nach Entladen (Ist > 0) und Laden (Ist < 0).

| Gerät | Aktiv-Anteil (alle Zyklen) | Entladen: n / Median / Std / Min–Max | Laden: n / Median / Std / Min–Max |
|---|---|---|---|
| ZSF800P1 | 20,8% | 1466 / 195,5 W / 275,4 W / 126–800 W | 1 / 34,0 W / n/v W / 34–34 W |
| ZSF800P2 | 26,7% | 1880 / 351,0 W / 247,6 W / 102–800 W | keine Aktivität |
| ZSF2400P1 | 89,4% | 5228 / 529,0 W / 255,5 W / 27–1697 W | 1060 / 300,0 W / 220,5 W / 22–806 W |

---

## 7) Skips in den Intervallen

**Methodik:** Für jeden Übergang zwischen zwei aufeinanderfolgenden Zyklen wurde der Zeitabstand `dt` mit dem konfigurierten Intervall (4.5 s) verglichen. `k = round(dt / Intervall)`, mindestens 1. Damit werden Abstände unterhalb bzw. nahe dem Intervall (Rundungsartefakte durch sekundengenaue Zeitstempel) automatisch dem regulären 1-Zyklus-Cluster zugeordnet (k=1, kein Skip). Ausgelassene Intervalle je Übergang = k−1; dies entspricht Zyklen, die von `update()` wegen `state.busy` (vorheriger Zyklus inkl. HTTP-Aufrufen noch nicht abgeschlossen) ausgelassen wurden.

| Kennzahl | Wert |
|---|---|
| Analysierte Zyklen | 7044 |
| Analysierte Übergänge | 7043 |
| Geschätzte ausgelassene Intervalle (gesamt) | 62 |
| Anteil ausgelassener Intervalle an allen (ausgeführten+ausgelassenen) Intervallen | 0,87% |
| Übergänge mit mindestens 1 Skip | 59 von 7043 (0,84%) |
| Maximal aufeinanderfolgend ausgelassene Intervalle | 4 |
| Verteilung der Skip-Größen | 1 Intervall(e) ausgelassen: 58x, 4 Intervall(e) ausgelassen: 1x |

---

## 7.1) Anzahl Schreibvorgänge im gemessenen Zeitraum

| Kennzahl | Wert |
|---|---|
| Leistungs-Schreibvorgänge gesamt ("Leistung gesetzt") | 1869 |
| davon ZSF2400P1 | 1378 |
| davon ZSF800P1 | 184 |
| davon ZSF800P2 | 307 |
| davon Zustand „Export“ | 1433 |
| davon Zustand „Idle“ | 73 |
| davon Zustand „Laden vom Netz“ | 363 |
| gridReverse-Schreibvorgänge | 6 |
| **Schreibvorgänge insgesamt** | **1875** |

---

## 8) Durchschnittliche Intervalllänge

Basis: rohe, sekundengenaue Zeitabstände zwischen aufeinanderfolgenden Zyklen (Grid-Zeilen), ohne Skip-Bereinigung.

| Kennzahl | Wert |
|---|---|
| Konfiguriertes Intervall | 4.5 s |
| Median | 5.0 s |
| Standardabweichung | 0.69 s |
| 90%-Perzentil | 5.0 s |
| Minimum | 2.0 s |
| Maximum | 23.0 s |

---

## 9) Fehler im Log

Im gesamten Log wurden **2 Fehlerereignisse** protokolliert:

| Zeitpunkt | Gerät | Fehlertyp | Meldung | Fehleranzahl in Folge |
|---|---|---|---|---|
| 2026-08-10T11:53:16 | ZSF800P2 | connect | Geraet nicht erreichbar | 1 |
| 2026-08-10T14:12:59 | ZSF800P2 | connect | Geraet nicht erreichbar | 1 |

Die konfigurierte Fehlerschwelle für eine Benachrichtigung liegt bei 5 aufeinanderfolgenden Fehlern; in beiden Fällen blieb es bei jeweils 1 Fehler, es wurde also keine Fehler-Benachrichtigung ausgelöst.

---

## 10) Besonderheiten

Folgende auffällige, direkt aus dem Log belegbare Ereignisse wurden festgestellt:

- **Lückenhafte Geräte-Statuszeilen:** In 9 von 7044 Zyklen (0,13%) fehlt die Statuszeile eines Geräts (überwiegend ZSF2400P1), obwohl die zugehörige Grid-Zeile vorhanden ist – eine Protokollierungslücke im Log, keine erkennbare Regelstörung, da in den Folgezyklen die Daten wieder vollständig sind.
- **Zeitliche Lücke vor dem Neustart-Banner:** Die ersten drei Zyklen (10:54:54–10:55:04 Uhr) stammen aus einer Phase vor dem sichtbaren Start-Banner (10:55:13 Uhr) und sind konfigurationsseitig nicht bestätigt (siehe Hinweis oben).
- **SoC-Ausgleich zwischen Geräten (Rebalance):** 2 Ereignisse protokolliert:
  - 2026-08-10T17:26:35 Uhr: bevorzugtes Gerät wechselt zu ZSF2400P1 (Vorsprung 20 Prozentpunkte)
  - 2026-08-10T18:58:18 Uhr: bevorzugtes Gerät wechselt zu ZSF800P2 (Vorsprung 10 Prozentpunkte)
- **SOC-Obergrenze erreicht/wieder frei (ZSF2400P1):**
  - 2026-08-10T15:59:12 Uhr: ZSF2400P1: SOC-Obergrenze erreicht (100% >= 100%) - Laden vom Netz gesperrt
  - 2026-08-10T17:10:32 Uhr: ZSF2400P1: SOC wieder unter Obergrenze (90% < 100%) - Laden bei Bedarf wieder moeglich
- **Größte beobachtete Regelabweichungen:** Es traten mehrere kurzzeitige Abweichungsspitzen über ±1,500 W auf (u.a. gegen 17:06, 17:36–17:45 und 19:25–19:29 Uhr), die jeweils innerhalb weniger Folgezyklen wieder in den Toleranzbereich zurückgeführt wurden.
- **Kapazitätssättigung:** 5,04% aller Zyklen waren kapazitätsgesättigt (siehe Definition in Abschnitt 2.1); hauptsächlich im Zusammenhang mit dem gridReverse-Sperrfenster (Abschnitt 14).

---

## 11) Nutzung von smartMode = 0

**⚠️ Achtung (Flash-Schreibzyklen):** `smartMode = 0` bedeutet, dass Zielwerte direkt in den persistenten Flash-Speicher des Geräts geschrieben werden, während `smartMode = 1` flashschonend arbeitet. Häufige Schreibvorgänge mit `smartMode = 0` können die Lebensdauer des Flash-Speichers verkürzen.

Im analysierten Zeitraum wurde `smartMode = 0` bei **0 von 1869 Schreibvorgängen** verwendet (0,0%). `smartMode = 1` wurde bei 1869 Schreibvorgängen (100,0%) verwendet. In diesem Log wurde `smartMode = 0` somit **nicht** eingesetzt; die Konfiguration `standbySmartModeZero` wirkte sich im beobachteten Zeitraum nicht auf reale Schreibvorgänge aus.

---

## 12) Echte Richtungswechsel

**Methodik:** Aus der Sequenz der tatsächlichen Schreibvorgänge ("Leistung gesetzt") je Gerät wurde die Vorzeichenfolge der geschriebenen Leistung betrachtet; Idle-Schreibvorgänge (0 W) wurden dabei übersprungen (analog zur Funktion `updateRealDirection()` im Quellcode, die `realDirection` nur bei einer tatsächlichen Leistungsvorgabe ≠ 0 aktualisiert). Ein echter Richtungswechsel liegt vor, wenn zwei aufeinanderfolgende Nicht-Idle-Schreibvorgänge unterschiedliches Vorzeichen haben (Wechsel Entladen↔Laden).

| Gerät | Echte Richtungswechsel |
|---|---|
| ZSF800P1 | 0 |
| ZSF800P2 | 0 |
| ZSF2400P1 | 40 |

Alle protokollierten echten Richtungswechsel entfallen auf ZSF2400P1 (einziges Gerät mit signifikanter Ladeaktivität, siehe Abschnitt 6). ZSF800P1 und ZSF800P2 wechselten im gesamten Zeitraum nicht real die Richtung (ZSF800P1 hatte lediglich einen einzelnen Lade-Datenpunkt, siehe Abschnitt 6).

---

## 13) Cooldown-Phasen

Ja, es gibt Cooldown-Phasen. Die Richtungswechsel-Bremse (`directionChangeHoldCycles = 2`) hält das jeweilige Gerät bei einem erkannten Richtungswechsel für bis zu 2 Takte im Standby (Markierung `[Cooldown haelt Standby]` in der Geräte-Statuszeile).

Im Log wurde diese Markierung insgesamt **82 mal** protokolliert:

| Gerät | Anzahl Zyklen mit Cooldown-Flag |
|---|---|
| ZSF800P1 | 0 |
| ZSF800P2 | 0 |
| ZSF2400P1 | 82 |

Auch hier betrifft die Cooldown-Aktivierung ausschließlich ZSF2400P1, konsistent mit den unter Punkt 12 protokollierten Richtungswechseln bei diesem Gerät.

---

## 14) immerBypass / gridReverse-Umschaltungen

**immerBypass-Einstellung:** Im Start-Banner dieser Log-Version (2.4.0) wird der Wert von `immerBypass` nicht als eigene Zeile ausgegeben. Aus dem beobachteten Verhalten lässt sich der Wert jedoch eindeutig bestimmen: Im Quellcode wird `setGridReverseAll()` (und damit ein `gridReverse=2`/`gridReverse=1`-Schreibvorgang) ausschließlich im Zweig `if (!CONFIG.immerBypass)` aufgerufen. Da im Log genau solche `gridReverse=2`/`gridReverse=1`-Schreibvorgänge protokolliert sind (siehe unten), folgt daraus zwingend: **`immerBypass = false`**.

**Umschaltzeitpunkte und SoC-Level:**

| Zeitpunkt | Gerät | gridReverse | SoC des Geräts zu diesem Zeitpunkt |
|---|---|---|---|
| 15:59:13 Uhr | ZSF800P1 | 2 | 100% |
| 15:59:14 Uhr | ZSF800P2 | 2 | 100% |
| 15:59:14 Uhr | ZSF2400P1 | 2 | 100% |
| 17:10:33 Uhr | ZSF800P1 | 1 | 99% |
| 17:10:34 Uhr | ZSF800P2 | 1 | 99% |
| 17:10:35 Uhr | ZSF2400P1 | 1 | 90% |

**Ablauf (aus Log-Ereignissen und Quellcode rekonstruiert):**

1. **13:56:02 Uhr:** ZSF800P2 meldet `socLimit=1` ("Laden vom Netz gesperrt, Entladen weiterhin möglich") bei SoC 100%.
2. **15:10:30 Uhr:** ZSF800P1 meldet `socLimit=1` (dieselbe Bedeutung) bei SoC 100%.
3. **15:59:12 Uhr:** ZSF2400P1 erreicht die konfigurierte SOC-Obergrenze (100% ≥ 100%) – "Laden vom Netz gesperrt". Zu diesem Zeitpunkt lag `Ziel Laden` deutlich im Bereich um −430 W, `computeChargeWeights()` lief also aktiv und wertete die Geräte aus.
4. **15:59:13–15:59:14 Uhr:** Da nun alle drei Geräte für das Laden inaktiv sind (`allMaxed = true`: ZSF800P1/P2 über `socLimit=1`, ZSF2400P1 über die erreichte SOC-Obergrenze), setzt der Controller für **alle drei Geräte** `gridReverse=2` (Laden vom Netz vollständig gesperrt).
5. **15:59:16 Uhr:** ZSF2400P1 meldet zusätzlich `socLimit=1` vom Gerät selbst (redundant zur bereits erfolgten Sperre).
6. **16:08:11 Uhr:** ZSF2400P1 meldet `socLimit wieder 0` (SoC zu diesem Zeitpunkt: **98%**, nicht 90%). Dies ist ein reines Geräte-/BMS-Ereignis und hebt nur die individuelle Gerätesperre auf — **es bewirkt für sich genommen noch keine Freigabe** des globalen gridReverse-Blocks. Grund: Die `allMaxed`/`clearlyBelow`-Prüfung sitzt im Quellcode ausschließlich innerhalb von `distributeCharge()` und wird nur aufgerufen, wenn der Regler überhaupt einen Ladebedarf verfolgt (`chargeTarget < 0` und Betrag ≥ 30 W `reverseStartupPower`, siehe Zeile 902/903). 
7. **16:08:12–17:10:31 Uhr (830 Zyklen):** `Ziel Laden` bleibt in diesem gesamten Fenster durchgehend ≥ +248 W (nie negativ genug für einen Ladeversuch). Die SOC-Obergrenzen-/clearlyBelow-Prüfung wird in dieser Zeit **kein einziges Mal** ausgeführt. ZSF2400P1 entlädt in dieser Zeit unbeobachtet von 98% auf 90% SoC.
8. **17:10:32 Uhr:** Erstmals seit 16:08 Uhr ermittelt der Regler wieder einen Ladebedarf (`Ziel Laden = −62 W`, über der Startschwelle). `computeChargeWeights()` läuft dadurch erneut und stellt fest: ZSF2400P1 SoC = 90%, damit klar unter `maxSoc − chargeResetMargin` (100% − 5% = 95%) – `clearlyBelow` wird wahr. Im selben Zyklus erscheinen deshalb gleichzeitig die Meldung „SOC wieder unter Obergrenze (90% < 100%)“ und die Auslösung der globalen Freigabe.
9. **17:10:33–17:10:35 Uhr:** Der Controller setzt daraufhin für **alle drei Geräte** `gridReverse=1` (Laden vom Netz wieder freigegeben) — auch für ZSF800P1/P2, obwohl deren individuelle `socLimit`-Gerätesperre zu diesem Zeitpunkt noch aktiv ist (`setGridReverseAll()` schreibt unbedingt auf alle reverse-fähigen Geräte, unabhängig vom individuellen `socLimit`-Status).
10. **17:41:06 Uhr / 17:43:39 Uhr:** ZSF800P1 bzw. ZSF800P2 melden `socLimit wieder 0` ("Laden und Entladen uneingeschränkt möglich") – erst ab hier sind auch diese beiden Geräte für den internen Lade-Algorithmus (`computeChargeWeights`) wieder tatsächlich verfügbar, unabhängig vom bereits seit 17:10 Uhr freigegebenen `gridReverse`.

**Energieverteilung zwischen Sperren und Freigabe (Export/Entladen vs. Laden):**

Im Sperrfenster (15:59:14–17:10:35 Uhr, 950 Zyklen) galt die Sperre ausschließlich für das **Laden vom Netz**. Das Entladen/Exportieren war davon unberührt und lief regulär weiter:

- In 99,5% der Zyklen im Sperrfenster fand eine Entladung statt (Summe Geräte > 0 W).
- In keinem Zyklus des Sperrfensters kam es zu einer tatsächlichen Ladung (Summe Geräte < 0 W in 0,0% der Zyklen).
- In 4,6% der Zyklen im Sperrfenster (44 von 950) hätte der Regelalgorithmus rechnerisch einen Ladebedarf ermittelt (Ziel Laden < 0 W), dieser konnte jedoch wegen der aktiven Sperre nicht umgesetzt werden – diese Zyklen sind Teil der in Abschnitt 2.1 ausgewiesenen kapazitätsgesättigten Zyklen.

---

## Fazit

Der Controller regelte über einen Zeitraum von rund 0 days 08:52:31 in 7044 Zyklen die Netzleistung auf den konfigurierten Setpoint von -5 W. Die Regelabweichung lag im Median bei 0,62 W (ohne kapazitätsgesättigte Zyklen: 0,49 W), rund 66,57% aller nicht-gesättigten Zyklen lagen innerhalb der konfigurierten Hysterese von ±12 W.

Die Lastverteilung zwischen den drei Geräten war klar durch die Gerätekonfiguration (minSoc, maxOutput) geprägt: ZSF2400P1 war mit 89,4% Aktiv-Anteil das mit Abstand am häufigsten genutzte Gerät und trug sowohl beim Entladen als auch beim Laden den Hauptanteil, während ZSF800P1 (20,8%) und ZSF800P2 (26,7%) überwiegend nur bei höherem Leistungsbedarf (spread-Modus, 25,5% der aktiven Entlade-Zyklen) hinzugeschaltet wurden. Das Laden vom Netz erfolgte im gesamten Zeitraum ausschließlich im concentrate/single-Modus.

Die technische Zuverlässigkeit des Regelbetriebs war hoch: nur 0,87% der Intervalle wurden ausgelassen, es traten lediglich 2 vorübergehende Verbindungsfehler auf (jeweils nur 1 Fehler in Folge, keine Benachrichtigungsschwelle erreicht), und `smartMode = 0` (mit potenziellem Flash-Verschleiß) kam im gesamten Zeitraum nicht zum Einsatz. Cooldown-Phasen und echte Richtungswechsel traten ausschließlich bei ZSF2400P1 auf, dem einzigen Gerät mit nennenswerter bidirektionaler Nutzung.

Mit `immerBypass = false` griff der Controller im Beobachtungszeitraum einmal aktiv in die Ladefreigabe ein: Von 15:59 Uhr bis 17:10 Uhr (rund 71 Minuten) war das Laden vom Netz für alle drei Geräte gesperrt, nachdem diese nahezu vollständig geladen waren (SoC 100/100/100%). Die Freigabe wurde jedoch nicht kontinuierlich überwacht: Die zugrundeliegende Prüfung (`computeChargeWeights()`) läuft im Quellcode nur, wenn der Regler tatsächlich einen Ladebedarf verfolgt. Da zwischen 16:08 und 17:10 Uhr durchgehend Entlade-/Exportbedarf bestand, wurde die Bedingung erst beim nächsten Ladeversuch um 17:10:32 Uhr neu bewertet – zu diesem Zeitpunkt war ZSF2400P1 durch normales Entladen bereits auf 90% SoC gefallen, klar unter der Reset-Marge von 95%, was die Freigabe für alle drei Geräte im selben Zyklus auslöste. Das Entladen/Exportieren war von der Sperre nicht betroffen und lief während des gesamten Sperrfensters nahezu durchgehend weiter.