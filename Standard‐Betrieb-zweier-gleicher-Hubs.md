# Wie sich zwei Hyper-Speicher die Last beim Entladen teilen

Beispiel:

**Eine Anlage:** Zwei Hyper-Speicher, beide auf 1200 Watt begrenzt (Fuse-Group 1200). 

**Die Ladestände unterscheiden sich leicht:** Speicher A ist zu 65 % voll, Speicher B zu 70 %.

## Die drei Grundregeln

Das System versucht ständig, den Stromverbrauch des Hauses zu decken, ohne Strom aus dem Netz zu ziehen. Dabei folgt es einfachen Prinzipien:

**Erstens — der vollere Speicher trägt mehr.** Weil Speicher B (70 %) etwas voller ist als Speicher A (65 %), bekommt B immer einen etwas größeren Anteil der Last. Das System gleicht so die Ladestände langsam an.

**Zweitens — sehr kleine Anteile lohnen sich nicht.** Fällt der Anteil des schwächeren Speichers dauerhaft unter etwa **180 Watt**, wird dieser Speicher abgeschaltet, und der andere übernimmt die gesamte Last allein.

**Drittens - Akkukapazitäten werden gleichmäßig abgebaut.** Die Differenz zwischen zwei Systemen soll nicht mehr als 3% betragen. Im Niedriglastbereich wechselt die Entladung zwischen den Hubs hin und her. So soll eine gleichmäßige Entladung in effizienten Lastbereichen sichergestellt werden.


Das System prüft immer nur den Speicher mit dem **niedrigeren** Ladestand.

## Übersicht Abschalten

Annahme: Beide Hubs laufen. Was passiert in folgende 4 Lastszenarien:

| Gesamtverbrauch | Speicher A (65 %) | Speicher B (70 %) | Ergebnis |
|---|---|---|---|
| 150 W | schaltet ab | 150 W | B trägt allein |
| 300 W | schaltet ab | 300 W | B trägt allein |
| 600 W | 288 W | 312 W | beide laufen |
| 1200 W | 577 W | 623 W | beide laufen |

Die Abschaltgrenze liegt bei etwa **180 Watt eines Hubs**: Darunter wird ein Speicher nach einem spezifischen Prozedere stillgelegt. 

## Übersicht Zuschalten

Damit ein zweiter Speicher zugeschaltet wird, muss der Gesamtverbrauch in diesem Szenario **über 600 Watt** steigen. Solange das Haus nur 150 oder 300 Watt braucht, bleibt Speicher A also ruhig ausgeschaltet und Speicher B trägt die Last. Es gibt kein nervöses Hin- und Herschalten. Ab 600W findet ein Zuschalten und eine Aufteilung statt.

Fällt Speicher B unter 62% wird auf Speicher A umgeschaltet. Speicher A trägt die Last.

## Komplexität der Regelung

Das obige Szenario soll das Grundprinzip nur verdeutlichen und ist das einfachste Szenario. In der Realität sind die Setups viel komplexer und werden von zHA jedoch berücksichtigt.

Alle Mischbetriebe sind möglich:
* Legacy-Devices (SF1200) und zenSDK-Devices (SF2400Pro)
* PV-ladefähige HUbs (SF800Pro) und reine AC-ladefähige Hubs (SF2400AC+)
* 2 Hubs parallel
* 3 Hubs parallel
* Hubstapel mit unterschiedl. Akkukonfigurationen



Die Zuschalt- und Abschaltschwellwerte werden bestimmt von den Hardwaregrenzen der Hubs und werden im Mischbetrieb der Hubs von Z-HA auch berücksichtigt.

Neben der Rest-SoC-Kapazität spielt auch die Leistungsfähigkeit in der Lastzuteilung eine Rolle:
* der stärkere Hub trägt eine grössere Last
* der Hub mit der höheren Restkapazität erhält eine höhere Lastzuteilung

## Zu- und Abschaltschwellen

Die Tabelle zeigt (nur) Vertreter der jeweiligen Leistungsklassen

|Hub|pwr_max|Zuschaltschwelle|Abschaltschwelle|
|---|---|---|---|
|SF1200|800W|400W|120W|
|Hyper|1200W|600W|180W|
|SF2400|2400W|1200W|360W|


## Ein komplexeres Beispiel

**ein Hyper und zwei SF800Pro**

<ol>
<li><strong>idle-Start</strong> (Zeile 607): sortiert nach SoC <strong>absteigend</strong> (<code>reverse=True</code>) → das Gerät mit dem <strong>höchsten</strong> SoC wird zuerst zugeschaltet.</li>
<li><strong>discharge-Verteilung</strong> (Zeile 580): sortiert nach SoC <strong>aufsteigend</strong> → das schwächste Gerät ist <code>i==0</code> (relevant für die Hysterese).</li>
</ol>
<p>Bei <strong>gleichem SoC</strong> ist die Reihenfolge durch den stabilen Sort nicht eindeutig festgelegt — sie hängt von der Einfüge-Reihenfolge in die Listen ab. Das ist ein wichtiger Vorbehalt. Lass mich die vollständige dynamische Zuschaltung simulieren, ausgehend von einem Gerät.Jetzt habe ich alles. Lass mich noch die Leistungsaufteilung (nicht nur die Zuschaltung) für einen typischen Fall zeigen, damit das Bild vollständig ist.Hier ist die vollständige Analyse für deine Konstellation (1× Hyper 1200 W, 2× SF800 Pro je 800 W, gleicher SoC, DIV=4).</p>
<h2>Geräteparameter</h2>

Gerät | pwr_max | discharge_optimal (÷4) | discharge_start
-- | -- | -- | --
Hyper | 1200 | 300 | 120
SF800a | 800 | 200 | 80
SF800b | 800 | 200 | 80


<p>Der Hyper trägt also immer 3/7 der Last, jeder SF800 je 2/7. Die maximale Gesamtentladeleistung ist <strong>2800 W</strong> (Summe aller <code>pwr_max</code>).</p>
<h2>Zusammengefasst</h2>
<ul>
<li><strong>2. Gerät zu</strong> bei ~400–600 W Gesamtlast, <strong>3. Gerät zu</strong> bei ~800–1000 W — die genaue Schwelle hängt bei gleichem SoC von der (nicht deterministischen) Startreihenfolge ab.</li>
<li><strong>Aufteilung</strong> immer im Verhältnis 3:2:2 (Hyper:SF800:SF800), solange alle laufen und gleichen SoC haben.</li>
<li><strong>Maximal 2800 W</strong> zusammen.</li>
</ul>
