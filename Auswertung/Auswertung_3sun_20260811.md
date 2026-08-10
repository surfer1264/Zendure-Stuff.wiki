# Analyse: shelly_debug-2-4-0.log

Datenbasis: `shelly_debug-2-4-0.log`, 30.408 Zeilen, vollständig geparst (9.130 Regelzyklen, 18.260 Geräte-Statuszeilen, 2.982 Schreibvorgänge, 1 Ausgleichs-Event, 35 Banner-/Setup-Zeilen – Summe deckt alle Zeilen der Datei ab).

Zeitraum: **2026-08-10 00:49:51 – 10:58:54 Uhr** (Dauer: 10 h 9 min 3 s).

---

## 1) Grundinformationen und Konfiguration der Anlage

**Wichtiger Hinweis zur Datenlage:** Das Konfigurations-Banner erscheint in der gesamten Log-Datei nur **ein einziges Mal** – ganz am Ende, ausgelöst durch einen Script-Neustart um **10:58:31 Uhr**. Es ist damit nachweislich nur für die letzten ca. 23 Sekunden / 4 Zyklen des Logs (10:58:31–10:58:54 Uhr) gültig. Für den weit überwiegenden Teil des Logs (00:49:51–10:58:22 Uhr, ≈ 10 h 8 min, 9.126 Zyklen) liegt **kein** Banner vor; die dort tatsächlich aktive Konfiguration lässt sich aus dieser Datei nicht direkt verifizieren. Die gemessene Taktung (siehe Punkt 8) ist über den gesamten Zeitraum hinweg mit den unten genannten Werten konsistent, das ist aber eine Beobachtung und kein Beleg für unveränderte Konfiguration vor 10:58:31 Uhr.

**Script-Banner (wörtlich aus dem Log, gültig ab 10:58:31 Uhr):**

| Parameter | Wert |
|---|---|
| Version | 2.4.0 (Bypass) |
| Geräte | 2 |
| dev0 | SF2400 Schuppen (192.168.0.117): Entladen ja, minSoc 10 %, maxOutput 2400 W, Laden vom Netz **nein** |
| dev1 | SF2400 Carport (192.168.0.126): Entladen ja, minSoc 10 %, maxOutput 2400 W, Laden vom Netz **nein** |
| Grid source | local |
| Interval | 4000 ms |
| Watchdog | 10000 ms |
| HTTP-Timeout | 5 s pro Anfrage |
| Setpoint | 0 W |
| Hysterese | 10 W pro Gerät |
| Damping | 0,6 |
| Entladen (Verteil-Logik) | 1 Gerät unter 600 W, verteilen über 800 W |
| Laden (Verteil-Logik) | 1 Gerät unter 600 W, verteilen über 800 W |
| Konzentrieren-Haltezeit | 3 min (45 Zyklen), gilt für spread→single |
| Ausgleich (SoC-Balancing) | ab 10 Prozentpunkten Vorsprung, sofort |
| Reverse Start/Stop | 30 W / 10 W (ohne praktische Wirkung, s.u.) |
| Discharge Start/Stop | 35 W / 15 W |
| Richtungswechsel-Bremse | 2 Takte pro Gerät |
| Err.Thresh | 5 |
| Debug | deaktiviert |
| Signal | aktiviert (WHATSAPP) |
| KVS-Feature | deaktiviert (kein Live-Override, kein Seeding) |

Da **Debug deaktiviert** war, fehlen im gesamten Log sämtliche `DEBUG …`-Zeilen (u. a. Zyklusstart/-ende, Cooldown-Blockaden, KVS-Details). Die Auswertung in den folgenden Abschnitten stützt sich deshalb, wo nötig, auf direkt beobachtbare Datenfelder statt auf interne Debug-Meldungen; das jeweilige Vorgehen ist an der entsprechenden Stelle vermerkt.

Beide Geräte sind laut Banner **nicht** netzladefähig ("Laden vom Netz nein"); dies wirkt sich auf mehrere spätere Abschnitte aus (5, 12, 13).

---

## 2) Grafik: Regelabweichung (ohne Target für Laden/Entladen)

Regelgröße ist die gemessene Netzleistung ("Grid"); der Sollwert (Setpoint) beträgt laut Banner 0 W. Die Regelabweichung entspricht damit direkt dem geloggten Grid-Wert (positiv = Netzbezug, negativ = Netzeinspeisung). Die Werte "Ziel Entladen"/"Ziel Laden" sind bewusst **nicht** dargestellt.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2705d02a-a922-4433-973c-0618526db70f" />

Das grün hinterlegte Band (±10 W) markiert die konfigurierte Hysterese als Referenzband (siehe 2.1).

---

## 2.1) Statistik Regelgüte-Reporting

**Kennzahlen-Legende:**
- **Median**: mittlerer Wert der Regelabweichung (robust gegen Ausreißer).
- **MAD** (Median Absolute Deviation): Median der absoluten Abweichungen vom Median – robustes Streuungsmaß.
- **IQR** (Interquartilsabstand): Q3 − Q1, Spanne der mittleren 50 % der Werte.
- **Toleranzband-Anteil**: Anteil der Zyklen, deren Regelabweichung betragsmäßig innerhalb der genannten Bandbreite liegt.
- **Sättigungsanteil**: Anteil der Zyklen, in denen mindestens ein Gerät als "kapazitätsgesättigt" eingestuft wurde. Definition (aus geloggten Feldern, nicht angenommen): `socLimit ≠ 0` (Gerät meldet SoC-seitige Lade-/Entladesperre) **oder** Ist-Leistung ≥ konfiguriertes maxOutput (2400 W).

| Kennzahl | Alle Zyklen (n=9.130) | Ohne kapazitätsgesättigte Zyklen (n=9.130) |
|---|---|---|
| Median | −0,05 W | −0,05 W |
| MAD | 7,07 W | 7,07 W |
| Q1 / Q3 | −6,28 W / 7,99 W | −6,28 W / 7,99 W |
| IQR | 14,26 W | 14,26 W |
| Anteil innerhalb ±10 W (Hysterese) | 62,73 % | 62,73 % |
| Anteil innerhalb ±35 W (Discharge-Start-Schwelle) | 83,77 % | 83,77 % |

**Sättigungsanteil (separate Kennzahl): 0,00 % (0 von 9.130 Zyklen).**
`socLimit` steht in **allen** 18.260 Geräte-Statuszeilen durchgehend auf 0; die höchste beobachtete Ist-Leistung liegt bei 1.721 W (Schuppen) bzw. 1.577 W (Carport) und damit deutlich unter dem konfigurierten maxOutput von 2.400 W. Da keine gesättigten Zyklen auftraten, sind beide Spalten der obigen Tabelle identisch.

Ergänzend (nicht nach Toleranzband, sondern als Verteilungsmaß): mittlere absolute Abweichung 35,9 W; 90.-Perzentil der absoluten Abweichung 89,6 W; 95.-Perzentil 205,9 W. Die Verteilung ist also im Kern eng um 0 W konzentriert, mit einer Minderheit an Zyklen mit größeren Ausschlägen (z. B. bei Lastsprüngen/Umschaltvorgängen, sichtbar als Spitzen in der Grafik zu 2).

---

## 2.2) Grafik: SOLL/IST-Vergleich des Regeltargets je Gerät

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/4dc317f0-e14d-495c-859b-d1fb5fca0c8c" />


Die Soll-Kurve (grau) liegt über weite Strecken direkt unter der Ist-Kurve – die Geräte folgen der Vorgabe eng. Deutlich erkennbar sind Phasen, in denen ein Gerät auf 0 W steht, während das andere die volle Last trägt (Einzelbetrieb, s. Punkt 5).

---

## 3) Grafik: Regelgröße je Gerät

Regelgröße = gemessene Ist-Leistung je Gerät (unabhängig vom Zielwert), beide Geräte im direkten Vergleich.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/899686fc-b346-48e3-9be7-e21c55973a96" />

Erkennbar: Carport (rot) trägt die Last überwiegend zwischen 00:49 und ca. 06:00 Uhr, danach übernimmt Schuppen (blau) den Großteil der Last bis ca. 10:00 Uhr; dies deckt sich mit dem Ausgleichs-Event um 06:03:19 Uhr (Punkt 6/10). Mehrfache kurze Überlappungen beider Kurven markieren Verteilbetrieb (beide Geräte gleichzeitig aktiv).

---

## 4) Grafik: SoC-Verlauf je Gerät

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/b7b6b7a1-8f3a-408d-90fc-ff465db5060e" />

| Gerät | Start-SoC (00:49:51) | End-SoC (10:58:54) | Minimum | Maximum |
|---|---|---|---|---|
| SF2400 Carport | 75 % | 70 % | 52 % | 75 % |
| SF2400 Schuppen | 67 % | 77 % | 54 % | 77 % |

Beide Geräte zeigen ein Minimum im Bereich 06:00–08:00 Uhr, danach steigt der SoC wieder an. Da "Laden vom Netz" für beide Geräte deaktiviert ist, kann dieser Anstieg nicht durch den Controller selbst verursacht sein (dieser kann laut Konfiguration nur entladen); er kann somit ausschließlich aus einer geräteseitigen, vom Controller unabhängigen Ladequelle (z. B. angeschlossene PV) stammen. Dies ist eine direkte Beobachtung aus den SoC-Werten, keine Vermutung über die Ursache im Detail.

---

## 5) Häufigkeit von Modus-Wechseln (spread ↔ concentrate)

**Methodik:** Da Debug deaktiviert war, wird der interne Modus ("single"/"spread") nirgends im Log ausgegeben. Die Auswertung erfolgt daher datengetrieben über die Anzahl gleichzeitig aktiver Geräte je Zyklus (Soll ≠ 0 W), nicht über eine Rekonstruktion des internen, im Log nicht sichtbaren Zustandsautomaten:

| Zustand | Anzahl Zyklen | Anteil |
|---|---|---|
| Einzelbetrieb (1 Gerät aktiv, "concentrate"-artig) | 6.774 | 74,20 % |
| Verteilbetrieb (2 Geräte gleichzeitig aktiv, "spread"-artig) | 2.356 | 25,80 % |
| Kein Gerät aktiv | 0 | 0,00 % |

**Wechsel Einzelbetrieb → Verteilbetrieb: 16 mal**
**Wechsel Verteilbetrieb → Einzelbetrieb: 16 mal**

(In keinem der 9.130 Zyklen waren beide Geräte gleichzeitig inaktiv – die Anlage war durchgehend im Betrieb.)

---

## 6) Lastbereiche je Hub (Median, Standardabweichung)

| Gerät | Median Ist (alle Zyklen) | Std (alle Zyklen) | Aktive Zyklen (Ist > 0 W) | Median Ist (nur aktiv) | Std (nur aktiv) | Min/Max (nur aktiv) |
|---|---|---|---|---|---|---|
| SF2400 Carport | 335 W | 288,6 W | 6.149 (67,35 %) | 409 W | 230,5 W | 144 W / 1.577 W |
| SF2400 Schuppen | 288 W | 307,4 W | 5.338 (58,47 %) | 381 W | 270,5 W | 138 W / 1.721 W |

---

## 7) Skips in den Intervallen

**Definition:** Ein Skip tritt auf, wenn der 4000-ms-Timer feuert, während der vorherige Zyklus noch läuft (`state.busy`); in diesem Fall bricht der Code ohne jede Log-Ausgabe ab. Skips sind daher **nicht** direkt im Text sichtbar, sondern nur indirekt über Zeitlücken zwischen aufeinanderfolgenden Zyklen erkennbar.

**Vorgehen:** Abstand zwischen aufeinanderfolgenden Zyklus-Zeitstempeln berechnet (9.129 Lücken). Verteilung:

| Lücke | Häufigkeit |
|---|---|
| 1 s | 1 |
| 2 s | 20 |
| 3 s | 537 |
| 4 s (nominal) | 8.012 |
| 5 s | 532 |
| 6 s | 22 |
| 7 s | 2 |
| 8 s | 2 |
| 21 s | 1 (Script-Neustart, s. Punkt 10) |

99,5 % aller Lücken liegen im Bereich 3–5 s um den nominalen 4-s-Takt – dies ist Sekunden-Rundungs-Jitter der Zeitstempel, kein Skip. Bei 24 der 26 auffälligen Lücken (6–8 s) folgt unmittelbar eine kompensierende Kurzlücke (1–3 s), sodass die Summe zweier benachbarter Lücken exakt zwei nominale Intervalle (≈ 8 s) ergibt – auch hier wurde **kein** Zyklus ausgelassen, nur die Sekunden-Rundung zwischen zwei Zeilen verschoben.

Zwei Lücken sind **nicht** durch eine solche Kompensation erklärbar und entsprechen damit je einem tatsächlich ausgelassenen Zyklus:
- 01:25:07 Uhr (Zyklus-Index 528): isolierte 8-s-Lücke ohne Kompensation.
- 10:07:48–10:07:54 Uhr (Zyklus-Index 8368/8369): zwei aufeinanderfolgende 6-s-Lücken (zusammen 12 s statt der erwarteten 8 s für 2 Intervalle).

**Gesamtschätzung (Soll-Takt-Methode, über die tatsächliche Gesamtdauer je Segment vor/nach dem Neustart, Intervall = 4.000 ms):** ≈ **2,5 ausgelassene Takte**, entsprechend einem Anteil von **≈ 0,03 %** aller planmäßigen Takte. Das deckt sich mit den beiden oben identifizierten Einzel-Ereignissen.

Die 21-s-Lücke um 10:58:31–10:58:43 Uhr wird **nicht** als Busy-Skip gezählt, sondern separat dem Script-Neustart zugeordnet (s. Punkt 10).

## 7.1) Anzahl Schreibvorgänge im Zeitraum

**Gesamt: 2.982 Schreibvorgänge** ("Leistung gesetzt")

| Gerät | Schreibvorgänge |
|---|---|
| SF2400 Carport | 1.655 |
| SF2400 Schuppen | 1.327 |

| Modus | Anzahl |
|---|---|
| Export | 2.965 |
| Idle (Standby) | 17 |

---

## 8) Durchschnittliche Intervalllänge

Basierend auf 9.129 Zeitabständen zwischen aufeinanderfolgenden Zyklen:

| Kennzahl | Alle Lücken | Ohne Neustart-Ausreißer (21 s) |
|---|---|---|
| Median | 4,0 s | 4,0 s |
| Standardabweichung | 0,417 s | 0,377 s |
| 90.-Perzentil | 4,0 s | 4,0 s |
| Mittelwert | 4,003 s | 4,001 s |
| Maximum | 21,0 s | 8,0 s |

Der Median entspricht exakt dem konfigurierten Intervall von 4.000 ms.

---

## 9) Gibt es Fehler im Log?

**Nein.** Es wurden **0** Vorkommen von `FEHLER`, `fehlgeschlagen`, `nicht erreichbar` oder `Timeout` gefunden (geprüft über alle 30.408 Zeilen). Auch die Meldung "Kein Geraet erreichbar - Zyklus uebersprungen" kommt 0-mal vor. Es gab im gesamten Beobachtungszeitraum keine gemeldeten Verbindungs-, Parse-, Watchdog- oder Schreibfehler.

---

## 10) Besonderheiten

- **Konfigurations-Banner nur einmalig sichtbar**, ganz am Ende des Logs (s. Punkt 1) – ausgelöst durch einen einzigen Script-Neustart um 10:58:31 Uhr ("Verion 2.4.0 (Bypass)", "Zendure Multi-Device Controller gestartet"). Zwischen dem letzten Zyklus vor dem Neustart (10:58:22 Uhr) und dem ersten danach (10:58:43 Uhr) liegt eine Lücke von 21 s, die durch Banner-Ausgabe, Signal-Versand und SoC-Grenzwert-Synchronisation erklärt wird (alle diese Schritte sind einzeln im Log protokolliert).
- **"Ziel Laden" ist häufig negativ, wird aber nie umgesetzt:** In 4.327 von 9.130 Zyklen (47,4 %) berechnet der Controller einen negativen "Ziel Laden"-Wert (rechnerischer Netzlade-Bedarf). Da beide Geräte laut Banner "Laden vom Netz nein" sind, wird dieser Wert nie in einen Schreibbefehl umgesetzt – kein einziger Schreibvorgang trägt den Modus "Laden vom Netz" (0 von 2.982).
- **`socLimit` ist in allen 18.260 Geräte-Statuszeilen konstant 0** – zu keinem Zeitpunkt wurde eine SoC-seitige Lade- oder Entladesperre vom Gerät gemeldet.
- **`smartMode` ist in allen 2.982 Schreibvorgängen konstant 1** (s. Punkt 11).
- **Nur ein einziges Ausgleichs-Event** (SoC-Balancing) im gesamten Zeitraum: 06:03:19 Uhr, Wechsel des bevorzugten Geräts zu "SF2400 Schuppen" (Vorsprung 10 Prozentpunkte).
- **Keine Cooldown-Auslösung** (s. Punkt 13) und **keine echten Richtungswechsel** (s. Punkt 12) – beides hängt mit der deaktivierten Netzladefunktion zusammen.
- **Intervalltreue nahezu perfekt:** Median-Takt exakt 4,0 s, geschätzter Skip-Anteil ≈ 0,03 % (s. Punkt 7).
- **Keine Fehlermeldungen** im gesamten Log (s. Punkt 9).

---

## 11) Häufigkeit smartMode = 0

**smartMode = 0 wurde im gesamten Log kein einziges Mal verwendet (0 von 2.982 Schreibvorgängen).** Alle Schreibvorgänge – auch die 17 Idle/Standby-Befehle – erfolgten mit smartMode = 1.

**⚠️ Achtung (allgemeiner Hinweis, unabhängig vom Befund):** Sollte smartMode = 0 künftig aktiviert werden, kann dies – je nach Geräteverhalten – zu häufigeren Schreibzugriffen auf den Flash-Speicher des Wechselrichters führen. Vor einer dauerhaften Aktivierung sollte dies berücksichtigt werden, da häufige Flash-Schreibvorgänge die Lebensdauer des Speichers beeinträchtigen können.

---

## 12) Häufigkeit echter Richtungswechsel

**0 mal.** Ein "echter" Richtungswechsel (Export ↔ Laden vom Netz) ist in dieser Konfiguration nicht möglich, da beide Geräte laut Banner "Laden vom Netz nein" sind. Obwohl der Controller rechnerisch in 4.327 von 9.130 Zyklen (47,4 %) einen Netzlade-Bedarf ermittelt (negatives "Ziel Laden"), wurde dieser nie in einen Schreibbefehl umgesetzt (0 Schreibvorgänge im Modus "Laden vom Netz").

Als verwandte, aber andersartige Kennzahl (Ein-/Aus-Umschaltung Export ↔ Idle, kein Richtungswechsel im engeren Sinn): 

| Gerät | Export↔Idle-Umschaltungen (aus Schreibvorgängen) |
|---|---|
| SF2400 Carport | 18 |
| SF2400 Schuppen | 16 |

---

## 13) Cooldown-Phasen

**0 mal ausgelöst.** Die Meldung "[Cooldown haelt Standby]" (Richtungswechsel-Bremse, 2 Takte pro Gerät lt. Banner) kommt im gesamten Log kein einziges Mal vor. Das ist konsistent mit Punkt 12: Die Bremse greift nur bei einer Anforderung eines echten Richtungswechsels, der in dieser Konfiguration (kein Netzladen möglich) nie auftritt.

---

## 14) Fazit

- Der Regelbetrieb lief über den gesamten protokollierten Zeitraum (10 h 9 min) **fehlerfrei** (0 Fehlermeldungen) und mit **nahezu perfekter Taktung** (Median 4,0 s, geschätzter Skip-Anteil ≈ 0,03 %, entsprechend rund 2 auffälligen Einzelereignissen).
- Die Regelabweichung liegt im Median bei −0,05 W und damit sehr nahe am Sollwert 0 W; 62,7 % aller Zyklen liegen innerhalb der konfigurierten Hysterese von ±10 W, 83,8 % innerhalb von ±35 W. Größere Ausreißer (bis zu ±2 kW) treten vor allem bei Lastsprüngen und Umschaltvorgängen auf.
- Es gab **keine kapazitätsgesättigten Zyklen** (0,00 %) – die Anlage bewegte sich mit maximal 1.721 W je Gerät deutlich unterhalb der konfigurierten 2.400-W-Grenze.
- Die Lastverteilung zeigt einen klaren zeitlichen Wechsel des führenden Geräts: Carport dominiert die erste Hälfte des Beobachtungszeitraums, Schuppen übernimmt nach dem einzigen Ausgleichs-Event (06:03 Uhr) die Führung. Verteilbetrieb (beide Geräte gleichzeitig aktiv) trat in rund einem Viertel der Zyklen auf (25,8 %), mit je 16 Wechseln in beide Richtungen.
- Funktionen, die auf Netzladen (reverse) angewiesen sind – echte Richtungswechsel und die Richtungswechsel-Bremse (Cooldown) – kamen konfigurationsbedingt (Laden vom Netz deaktiviert) im gesamten Log nicht zum Tragen (jeweils 0 Vorkommen), obwohl der Controller rechnerisch in fast der Hälfte der Zyklen einen Netzlade-Bedarf ermittelt hätte.
- smartMode = 0 wurde nicht verwendet; alle Schreibvorgänge erfolgten mit smartMode = 1.
- Eine vollständige Konfigurationsprüfung ist nur für die letzten ~23 Sekunden des Logs (nach dem Neustart um 10:58:31 Uhr) direkt belegt; für den weit überwiegenden Teil des Zeitraums liegt kein Banner vor, auch wenn das beobachtete Verhalten (Taktung, Schwellenwerte) durchgehend konsistent zu diesen Werten ist.

---

*Hinweis: Diese Auswertung bezieht sich ausschließlich auf die Datei `shelly_debug-2-4-0.log`. Es wurde kein Vergleich mit anderen Testläufen oder Nutzern vorgenommen.*