<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Zendure Lastaufteilung — SF2400 Pro + SF1200</h1>
<p><strong>Wann startet und stoppt ein Hub?</strong>
Entladelogik für zwei parallele Speicher mit getrennten Fuse-Groups.
Parameter: <code>DISCHARGE_OPTIMAL_DIVISOR = 3</code>, <code>DISCHARGE_START_FACTOR = 2</code>. (siehe <code>const.py</code>)

- um so größer <code>DISCHARGE_OPTIMAL_DIVISOR = 3</code>, um so schneller werden die Hubs zusammengeschaltet (Standard im Original => 4)
- um so größer <code>DISCHARGE_START_FACTOR = 2</code>, um so später ein Hub wird abgeschaltet (Standard im Original => 1,5)


<hr>
<h2>1. Die Beispiel Konstellation</h2>
Ich habe mit Claude die verschiedenen Szenarien rechnen lassen.
<p>Zwei Geräte, jedes in einer eigenen Fuse-Group. Die Fuse-Group ist die elektrische Obergrenze (Sicherung/Verkabelung); sie deckelt die nutzbare Leistung <em>unterhalb</em> dessen, was die Hardware könnte.</p>

Gerät | Hardware-Max | Fuse-Group | Akku-Kapazität | pwr_max (effektiv)
-- | -- | -- | -- | --
SF2400 Pro | 2400 W | 1200 W | 2,4 kWh | 1200 W
SF1200 | 800 W | 800 W | 2,88 kWh | 800 W

Aus den Fuse-Grouo Werten werden zwei Schwellwerte abgeleitet, 

```python
# Schwellen werden aus pwr_max abgeleitet (vorsichtige Deckelung)
dstart   = min(discharge_start,   pwr_max // 10) , Abschaltschwelle
doptimal = min(discharge_optimal, pwr_max // DIV), Grundlage für den Start eines zweiten Hubs 

```


<blockquote>
<p><strong>Faustregel für diese Konstellation:</strong> Unter rund 480 W Gesamtlast (Anteil je &lt; 240 W) wird ein Gerät stillgelegt und das andere trägt allein — das ist gewollt und effizient. Ab ~540 W laufen beide stabil parallel.</p>
<p>Der frühere Pendel-Effekt entsteht nur, wenn die Stopp-Schwelle fälschlich aus dem <strong>Hardware-Limit</strong> (2400 W → 480 W Schwelle) statt aus der <strong>Fuse-Group</strong> (1200 W → 240 W Schwelle) berechnet wird. Genau das behebt die vorsichtige <code>pwr_max</code>-Deckelung in <code>manager.py</code>.</p>
</blockquote>
<hr>
<p><em>Quelle: Entladelogik <code>manager.py / power_discharge</code>. Alle Werte aus exakter Nachrechnung der Verteilschleife. Die Aufteilung folgt dem Gewicht <code>pwr_max × SoC</code>; reale SoC-Werte können die Anteile leicht verschieben, ändern aber nichts an der Start/Stopp-Logik.</em></p></body></html><!--EndFragment-->
</body>
</html>


## 2. Die zwei Schwellen, die alles steuern

Der Regler prüft pro Takt nur **ein** Gerät auf Abschaltung: das mit dem **niedrigsten Ladestand** (im Code `i == 0`). Für dieses Gerät gelten zwei abgeleitete Größen — vorsichtig auf `pwr_max` gedeckelt:

```python
# Schwellen werden aus pwr_max abgeleitet (vorsichtige Deckelung)
dstart   = min(discharge_start,   pwr_max // 10)
doptimal = min(discharge_optimal, pwr_max // DIV)

# Abschalt-Schwelle und Akkumulator
Schwelle = dstart * FACTOR
wenn Anteil < Schwelle:   pwr_low += (Schwelle - Anteil)
wenn pwr_low > doptimal:  Gerät -> 0 W   (Stopp)
```

Mit `DIV = 3` und `FACTOR = 2` ergeben sich die Schwellen je nachdem, welches Gerät gerade das schwächste ist:

| Geprüftes Gerät | `dstart` | **Stopp-Schwelle** | `doptimal` |
|---|---|---|---|
| **SF2400 Pro** schwächer | min(240, 120) = 120 | **240 W** | min(800, 400) = 400 |
| **SF1200** schwächer | min(80, 80) = 80 | **160 W** | min(266, 266) = 266 |

> **Kernregel:** Bekommt das schwächste Gerät *mehr* als seine Stopp-Schwelle zugeteilt, läuft es stabil. Bekommt es dauerhaft *weniger*, füllt sich der Zähler `pwr_low`, bis das Gerät abgeschaltet und seine Last auf das andere verlagert wird.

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
