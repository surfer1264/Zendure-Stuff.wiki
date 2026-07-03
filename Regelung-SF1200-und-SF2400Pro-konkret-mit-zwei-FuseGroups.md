# Zendure Lastaufteilung — SF2400 Pro + SF1200

**Wann startet und stoppt ein Hub?**
Wie funktioniert die Entladelogik für zwei parallele Speicher mit getrennten Fuse-Groups. Anhand des folgenden Beispiels zeige ich die Funktionsweise mit praktischen Zahlen.

Zwei Parameter spielen eine Rolle, die im Ursprung nicht konfigurierrbar sind, ich aber durch einen [Fix konfigurierbar](https://github.com/surfer1264/Zendure-Stuff/wiki/Z‐HA-Entlade-Effizienz-steigern) gemacht habe (über die **const.py**). Mit diesen Parametern werden Schwellwerte zum Zusammenschalten oder Abschalten von Hubs ermittelt. IM Originalcode sind diese Parameter fixe Werte im Code,

Das folgende Beispiel rechnet mit:

Parameter: `DISCHARGE_OPTIMAL_DIVISOR = 3` (**DIV**), `DISCHARGE_START_FACTOR = 2` (**FACTOR**). siehe `const.py`

- um so kleiner**DIV** <code>DISCHARGE_OPTIMAL_DIVISOR = 3</code>, um so später werden die Hubs zusammengeschaltet (Standard im **Original => 4**)
- um so größer **FACTOR** <code>DISCHARGE_START_FACTOR = 2</code>, um so schneller/früher wird ein Hub abgeschaltet (Standard im **Original => 1,5**)

Beide Parameter bestimmen im welchen Lastbereich Hubs allein oder zusammen laufen und haben damit Einfluss auf die Effizienz

---

## 1. Die Beispiel-Konstellation
Zwei Geräte, jedes in einer eigenen Fuse-Group. Die Fuse-Group ist die elektrische Obergrenze (Sicherung/Verkabelung); sie deckelt die nutzbare Leistung *unterhalb* dessen, was die Hardware könnte.

| Gerät | Hardware-Max | Fuse-Group | Kapazität | `pwr_max` (effektiv) |
|---|---|---|---|---|
| **SF2400 Pro** | 2400 W | 1200 W | 2,4 kWh | **1200 W** |
| **SF1200** | 800 W | 800 W | 2,88 kWh | **800 W** |

Beide Geräte sitzen in getrennten Fuse-Groups mit je einem Gerät. Die max. verfügbare Leistung **pwr_max** wird abgeleitet aus HW und FuseGroup (auch das ist ein kleiner Fix, den ich vorgenommen habe, die FuseGroup spielte vorher keine Rolle):

```
pwr_max = min(Fuse-Group, Hardware-Limit)
```

Beim SF2400 Pro also **pwr_max=1200 W statt 2400 W**.

Beim SF1200 bleiben **800 W**.

---

## 2. Die zwei Schwellen, die alles steuern

```python
# Schwellen werden aus pwr_max abgeleitet 
dstart   =   pwr_max // 10
doptimal =   pwr_max // DIV
```

Mit `DIV = 3` und `FACTOR = 2` ergeben sich folgende Schwellen:

| Gerät |`pwr_max` | `dstart` | **Stopp-Schwelle** <br>(Nutzung von FACTOR) | `doptimal`<br>(Nutzung von DIV) |
|---|---|---|---|---|
| **SF2400 Pro** | 1200W| 120W | 240 W| min(800, 400) = 400 |
| **SF1200** | 800W|80W | 160 W | min(266, 266) = 266 |


### Wann startet der zweite Hub?

Beide Hubs werden zusammengeschaltet, wenn das **doppelte** von **doptimal** vom schwächsten Gerät erreicht ist: Hier also **266W * 2 =532 W**.

### Wann stoppt der zweite Hub?

```python
# Abschalt-Schwelle und Akkumulator
Schwelle = dstart * FACTOR
wenn Anteil < Schwelle:   pwr_low += (Schwelle - Anteil)
wenn pwr_low > doptimal:  Gerät -> 0 W   (Stopp)
```


- Wenn der SF1200 das schwächste Gerät (niedrigste SoC) ist, gilt die Abschaltschwelle: 160W
- Wenn der SF2400 das schwächste Gerät (niedrigste SoC) ist, gilt die Abschaltschwelle: 240W

Der Stopp erfolgt über einen speziellen `pwr_low`-Mechanismus. Der Hub wird nicht exakt bei Unterschreiten der Schwelle abgeschaltet, sondern die Differenzwerte zu Schwelle werden aufkumuliert bis `doptimal` erreicht ist. Ein zu schnelles und versehentliches Abschalten wird damit unterbunden.

---

## 3. Start & Stopp — der Lebenszyklus

```
   ┌──────────────┐   Last>50W   ┌───────────────────┐
   │  Hub startet │─────────────▶│  Stabilitätstest  │
   └──────────────┘              │ Anteil ≥ Schwelle?│
          ▲                      └─────────┬─────────┘
          │                       ja │     │ nein
          │              bleibt an ◀──┘     ▼
          │                        ┌──────────────────┐
          │                        │  pwr_low wächst  │
          │                        │ (Anteil zu klein)│
          │                        └────────┬─────────┘
          │                                 ▼
          │                        ┌──────────────────┐
          │                        │ pwr_low>doptimal │
          │                        │  Hub stoppt →0 W │
          │                        └────────┬─────────┘
          │        Idle-Neustart mit 50 W   │
          └─────────────────────────────────┘
   (Zyklus wiederholt sich, falls Last weiterhin zu niedrig → Pendeln ohne Korrektur)
```

**Start** — Ein Hub wird zugeschaltet, sobald die **Gesamtanforderung** über `POWER_START = 50 W` liegt und Bedarf für ein zweites Gerät besteht (`setpoint − discharge_optimal × 2 > 0`). Ein zuvor gestopptes Gerät wird vom Idle-Handler mit 50 W wieder angeworfen.

**Stopp** — Das schwächste Gerät wird auf 0 W gesetzt, wenn sein `pwr_low`-Zähler den Wert `doptimal` übersteigt — also nachdem sein zugeteilter Anteil über mehrere Takte unter der Stopp-Schwelle lag.

---

## 4. Szenario A — SF2400 Pro ist schwächer (40 % / 60 %)

Der SF2400 Pro hat den niedrigeren Ladestand und ist damit das geprüfte Gerät (`i == 0`).
**Stopp-Schwelle = 240 W.** Bei nahezu gleichem SoC-Gewicht teilt sich die Last fast hälftig.

### A · 200 W — ein Hub stoppt

Anteil SF2400 Pro (100 W) < Schwelle 240 W → `pwr_low` läuft hoch → **Abschaltung in Takt 3**.

| Takt | SF2400 Pro | SF1200 | `pwr_low` |
|---|---|---|---|
| 1 | 100 | 100 | 140 |
| 2 | 100 | 100 | 280 |
| **3** | **0** | **200** | 420 |
| 4–∞ | 0 | 200 | steigt weiter |

→ **SF1200 trägt 200 W allein.**

### A · 540 W — stabil

Anteil SF2400 Pro (270 W) > Schwelle 240 W → `pwr_low` bleibt 0 → **beide laufen parallel**.

| Takt | SF2400 Pro | SF1200 | `pwr_low` |
|---|---|---|---|
| 1–∞ | 270 | 270 | 0 |

### A · 700 W — stabil

Anteil SF2400 Pro (350 W) > Schwelle 240 W → stabil.

| Takt | SF2400 Pro | SF1200 | `pwr_low` |
|---|---|---|---|
| 1–∞ | 350 | 350 | 0 |

---

## 5. Szenario B — SF1200 ist schwächer (60 % / 40 %)

Jetzt ist der SF1200 das geprüfte Gerät, mit niedrigerer **Stopp-Schwelle = 160 W**.
Weil der SF2400 Pro mehr Gewicht (`pwr_max × SoC`) hat, bekommt er den größeren Anteil.

### B · 200 W — ein Hub stoppt

Anteil SF1200 (61 W) < Schwelle 160 W → `pwr_low` läuft hoch → **Abschaltung in Takt 3**.

| Takt | SF2400 Pro | SF1200 | `pwr_low` |
|---|---|---|---|
| 1 | 139 | 61 | 99 |
| 2 | 139 | 61 | 198 |
| **3** | **200** | **0** | 297 |
| 4–∞ | 200 | 0 | steigt weiter |

→ **SF2400 Pro trägt 200 W allein.**

### B · 540 W — stabil

Anteil SF1200 (166 W) > Schwelle 160 W → stabil.

| Takt | SF2400 Pro | SF1200 | `pwr_low` |
|---|---|---|---|
| 1–∞ | 374 | 166 | 0 |

### B · 700 W — stabil

Anteil SF1200 (215 W) > Schwelle 160 W → stabil.

| Takt | SF2400 Pro | SF1200 | `pwr_low` |
|---|---|---|---|
| 1–∞ | 485 | 215 | 0 |

---

## 6. Entscheidungsmatrix — wer läuft, wer stoppt

| Last | SoC-Lage | Schwächstes Gerät | Anteil vs. Schwelle | SF2400 Pro | SF1200 |
|---|---|---|---|---|---|
| 200 W | 2400Pro 40 / 1200 60 | SF2400 Pro | 100 < 240 | **STOPP → 0 W** | 200 W |
| 540 W | 2400Pro 40 / 1200 60 | SF2400 Pro | 270 ≥ 240 | 270 W | 270 W |
| 700 W | 2400Pro 40 / 1200 60 | SF2400 Pro | 350 ≥ 240 | 350 W | 350 W |
| 200 W | 2400Pro 60 / 1200 40 | SF1200 | 61 < 160 | 200 W | **STOPP → 0 W** |
| 540 W | 2400Pro 60 / 1200 40 | SF1200 | 166 ≥ 160 | 374 W | 166 W |
| 700 W | 2400Pro 60 / 1200 40 | SF1200 | 215 ≥ 160 | 485 W | 215 W |

> **Faustregel für diese Konstellation:** Unter rund 480 W Gesamtlast (Anteil je < 240 W) wird ein Gerät stillgelegt und das andere trägt allein — das ist gewollt und effizient. Ab ~540 W laufen beide stabil parallel.
>


---

*Quelle: Entladelogik `manager.py / power_discharge`. Alle Werte aus exakter Nachrechnung der Verteilschleife. Die Aufteilung folgt dem Gewicht `pwr_max × SoC`; reale SoC-Werte können die Anteile leicht verschieben, ändern aber nichts an der Start/Stopp-Logik.*
