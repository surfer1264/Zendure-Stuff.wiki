# Wie regelt Zendure-HA, wie erfolgt die Lastverteilung

Am folgenden konkreten Beispiel wird dies erläutert:

**Eine Anlage:** Zwei Hyper-Speicher, beide auf 1200 Watt begrenzt (Fuse-Group 1200). Gleiche Speicherausstattung.

**Die Ladestände unterscheiden sich leicht:** Speicher A ist zu 65 % voll, Speicher B zu 70 %.

## Die drei Grundprinzipien

Das System versucht ständig, den Verbrauch des Hauses zu decken, ohne Energie aus dem Netz zu ziehen. Dabei folgt es einfachen Prinzipien:

**Erstens — der vollere Speicher trägt mehr Last.** Weil Speicher B (70 %) etwas voller ist als Speicher A (65 %), bekommt B immer einen etwas größeren Anteil der Last. Das System gleicht so die Ladestände langsam an.

**Zweitens — sehr kleine Anteile lohnen sich nicht.** Fällt der Anteil des schwächeren Speichers dauerhaft unter **180 Watt**, wird dieser Speicher abgeschaltet, und der andere übernimmt die gesamte Last allein. Das Zuschalten eines zweiten Hubs erfolgt erst bei einer Gesamtlast von **600W**.

**Drittens - Akkukapazitäten werden gleichmäßig abgebaut.** Die Differenz zwischen zwei Systemen soll nicht mehr als 3% betragen. Im Niedriglastbereich wechselt die Entladung zwischen den Hubs hin und her. So soll eine gleichmäßige Entladung in effizienten Lastbereichen sichergestellt werden.

Das System prüft immer nur den Speicher mit dem **niedrigeren** Ladestand.

## Grundlagen (am konkreten Beispiel eines Hyper)

ZHA definiert zwei Schwellwerte:
- `device.discharge_optimal = device.discharge_limit // 4` (300W)
- `device.discharge_start = device.discharge_limit // 10` (120W)

Wie werden die Schwellwerte benutzt?
- Das Zuschalten eines weiteren Hubs erfolgt **beim doppelten** `device.discharge_optimal` (600W)
- Das Abschalten eines Hubs erfolgt **beim 1,5-fachen** von `device.discharge_start` (180W)

Konkret bedeutet das Z.B. für einen 1200W Hyper:
- Bis 600W agiert ein Hub allein
. Ab 610W wird der zweite Hub aktiviert, jeder Hub liefert dann 305W (bei gleicher Akkukonstellation und gleichem SoC-Level)
- Sinkt die Leistung unter 180W, wird nach einer spezifischen Verzögerungslogik ein Hub auf NULL gesetzt.


## Zuschalten

Damit ein zweiter Speicher zugeschaltet wird, muss der Gesamtverbrauch in diesem Szenario **über 600 Watt** steigen. Solange das Haus nur 150 oder 300 Watt braucht, bleibt Speicher A also ruhig ausgeschaltet und Speicher B trägt die Last. Es gibt kein nervöses Hin- und Herschalten. Ab 600W findet ein Zuschalten und eine Aufteilung statt.


## Abschalten

Annahme: Beide Hubs laufen (aus einer Hochlastphase kommend). Was passiert in den folgenden 4 Lastszenarien:

| Gesamtverbrauch | Speicher A (65 %) | Speicher B (70 %) | Ergebnis |
|---|---|---|---|
| 150 W | schaltet ab | 150 W | B trägt allein |
| 300 W | schaltet ab | 300 W | B trägt allein |
| 600 W | 288 W | 312 W | beide laufen |
| 1200 W | 577 W | 623 W | beide laufen |

Die Abschaltgrenze liegt bei etwa **180 Watt eines Hubs**: Darunter wird ein Speicher nach einem spezifischen Prozedere stillgelegt. Das System schaltet nicht sofort ab, sondern erst, wenn der Anteil über mehrere Messtakte unter der Schwelle bleibt. Je weiter darunter, desto schneller erfolgt die Abschaltung.

## SoC Level Angleichung

(Nur wenn ein Hub allein läuft weil geringe Last….)

Fällt Speicher B unter 62% wird auf Speicher A umgeschaltet. Speicher A trägt die Last.

## Abschaltlogik

Die Abschaltlogik orientiert sich **nicht** an einem festen Watt-Schwellwert, sondern ist eine **Zeit-integrierte Hysterese**: Je weiter die zugeteilte Leistung unterhalb der Abschaltschwelle (hier 180W) liegt, desto schneller läuft der Zähler `pwr_low` voll. `pwr_low` ist quasi ein **Abschaltbudget**.
Kumulatives Limit: Sobald `pwr_low` über `discharge_optimal = 960 W` steigt, wird `pwr`in diesem Zyklus auf 0 gesetzt. Das Gerät wird abgeschaltet.

Das Gerät mit dem niedrigsten SoC unter den aktiven Entladegeräten wird abgeschaltet, wenn seine zugeteilte Entladeleistung über mehrere Zyklen hinweg dauerhaft unter der Abschaltschwelle (hier 180W) bleibt – und zwar umso schneller, je weiter sie darunter liegt (weil das Abschaltbudget `pwr_low` schnell wächst). Bei dem exakten _Abschaltwert_  oder mehr passiert nie etwas (Reset in jeden Zyklus). Um so näher die Entladeleistung am Abschaltschwellwert liegt, um so länger dauert auch das Abschalten (weil das Abschaltbudget `pwr_low` sehr langsam wächst).

## Komplexität der Regelung

Das obige Szenario soll das Grundprinzip nur verdeutlichen und ist das einfachste Szenario. In der Realität sind die Setups viel komplexer und werden von zHA berücksichtigt.

Alle **Mischbetriebe** sind möglich, z.B
* Legacy-Devices (SF1200) und zenSDK-Devices (SF2400Pro)
* PV-ladefähige Hubs (SF800Pro) und reine AC-ladefähige Hubs (SF2400AC+)
* 3 Hubs parallel
* Hubstapel mit unterschiedl. Akkukonfigurationen


Die Zuschalt- und Abschaltschwellwerte werden bestimmt von den Hardwaregrenzen der Hubs und werden im Mischbetrieb der Hubs von Z-HA berücksichtigt.

Neben der **Rest-SoC-Kapazität** spielt auch die **Leistungsfähigkeit** in der Lastzuteilung eine Rolle:
* der stärkere Hub trägt eine grössere Last, ein Hyper mit 1200W erhält mehr Leistung zugewiesen, als ein SF800 Pro bei gleicher Akkukapazizät
* der Hub mit der höheren Restkapazität erhält eine höhere Lastzuteilung, der Hub mit 80% SoC erhält mehr Leistung zugewiesen, als ein Hub mit 40% Restkapazität.


## Zu- und Abschaltschwellen

Die Tabelle zeigt (nur) Vertreter der jeweiligen Leistungsklassen

|Hub|pwr_max|Zuschaltschwelle <br>discharge_optimal|Abschaltschwelle<br>discharge_start|
|---|---|---|---|
|SF1200|800W|400W|120W|
|Hyper|1200W|600W|180W|
|SF2400|2400W|1200W|360W|

## Beispiele

* [Leistungsverteilung in Live mit HA](https://github.com/surfer1264/Zendure-Stuff/wiki/Leistungsverteilung-mit-Z‐HA)
* [z-HA eine komplexes Beispiel](https://github.com/surfer1264/Zendure-Stuff/wiki/Lastverteilung-z‐HA-ein-komplexes-Beispiel)

**Möglichkeiten zur Verbesserung eines effizienteren Betriebes:**

[Steigerung der Effizienz?](https://github.com/surfer1264/Zendure-Stuff/wiki/Z%E2%80%90HA-Entlade-Effizienz-steigern)


## Disclaimer
*Dokumentation basiert auf Codeanalysen (Revers)*

*Hinweise: Unter Berücksichtigung der Ladestrategien, - möglichkeiten und diversen Lastprofile können in der Praxis trotzdem unterschiedliche Ladezustände auftreten.*

**Beispiele**: 
* PV Hubs werden immer zuerst vollgeladen, bevor verbleibender Überschuss in die reinen AC Hubs überführt wird.
* PV Hubs mit Panels Westausrichtung vs. PV Hubs mit Panels Ostausrichtung werden nicht gleichmäßig geladen.
* SF1200 (max 800 W) vs. sF2400 (max. 2400 W), in Hochlastphasen wird der SF2400Pro deutlich schneller entladen.

**D.h. externe Einflüsse (Wetter), Panel-Ausrichtung, Anlagenaufbau, Lastverhalten, kurzfristige Last-/Ladespitzen: Alles hat Einfluss. Nicht unterschätzen!**
