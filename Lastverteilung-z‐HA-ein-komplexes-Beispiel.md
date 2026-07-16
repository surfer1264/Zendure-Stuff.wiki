# Lastverteilung bei drei Speichern: Hyper + zwei SF800

**Beispiel-Anlage:** Ein Hyper (bis 1200 Watt) und zwei SF800 (je bis 800 Watt). Alle drei Speicher haben denselben Ladestand. (keine Betrachtung der individuellen Kapazitäten (zur Vereinfachung)

**Maximale Gesamtleistung:** 1200 + 800 + 800 = **2800 Watt**.

---

## Regeln

Das System deckt den Verbrauch des Hauses und zieht dabei möglichst keine Energie aus dem Netz. Es folgt drei einfachen Grundsätzen:

**1. Nicht mehr Speicher als nötig.** Bei geringem Verbrauch läuft nur ein Speicher. Erst wenn die Last steigt, kommen weitere dazu. Das verhindert Effizienzverluste, die entstehen, wenn ein Speicher nur eine winzige Leistung liefern müsste.

**2. Der Hyper trägt am meisten.** Weil der Hyper mehr Leistung kann (1200 gegen 800 Watt), bekommt er einen größeren Anteil. Bei gleichem Ladestand verteilt sich die Last im Verhältnis **Hyper : SF800 : SF800 = 3 : 2 : 2**.

**3. Zwei getrennte Schwellen verhindern Flackern.** Ein Speicher wird bei niedriger Last abgeschaltet — aber erst bei deutlich höherer Last wieder zugeschaltet. Diese Lücke sorgt dafür, dass kein Speicher nervös ein- und ausschaltet.

---

## Wann kommt ein Speicher dazu? (Zuschalten)

Ein weiterer Speicher wird zugeschaltet, sobald der Verbrauch eine bestimmte Grenze überschreitet. Diese Grenze hängt davon ab, welche Speicher gerade schon laufen.

Bei gleichem Ladestand ist nicht fest vorgegeben, welcher Speicher zuerst startet. Deshalb gibt es zwei mögliche Reihenfolgen. In der Praxis liegen die Zuschalt-Grenzen damit in diesen Bereichen:

| Übergang | Zuschalt-Grenze |
|---|---|
| Erster Speicher läuft → **zweiter** kommt dazu | bei Verbrauch über **400–600 W** |
| Zwei Speicher laufen → **dritter** kommt dazu | bei Verbrauch über **800–1000 W** |

Die genaue Grenze innerhalb dieser Spannen richtet sich danach, ob der Hyper oder ein SF800 die Reihe anführt: Startet der Hyper zuerst, liegen die Grenzen am oberen Rand (600 W und 1000 W); startet ein SF800 zuerst, am unteren Rand (400 W und 800 W).

---

## Wann fällt ein Speicher weg? (Abschalten)

Ein Speicher wird abgeschaltet, wenn sein zugeteilter Anteil dauerhaft zu klein wird — dann übernimmt ein anderer seine Last. Die Abschalt-Grenze ist je nach Speichertyp unterschiedlich:

| Speichertyp | Abschalt-Schwelle (eigener Anteil) |
|---|---|
| Hyper | unter **180 W** |
| SF800 | unter **120 W** |

Das System schaltet nicht sofort ab, sondern erst, wenn der Anteil über mehrere Messtakte unter der Schwelle bleibt. Je weiter darunter, desto schneller erfolgt die Abschaltung.

---

## Die Leistungsaufteilung, wenn alle drei laufen

Bei gleichem Ladestand gilt immer das Verhältnis 3 : 2 : 2. Der Hyper bekommt 3/7 der Last, jeder SF800 je 2/7 (bei gleichem SoC Level der drei Stapel, SoC Level bewusst hier ausgeblendet)

| Gesamtverbrauch | Hyper | SF800 (jeder) |
|---|---|---|
| 600 W | 258 W | 171 W |
| 900 W | 386 W | 257 W |
| 1200 W | 515 W | 342 W |
| 1800 W | 772 W | 514 W |
| 2400 W | 1029 W | 685 W |
| 2800 W (Maximum) | 1200 W | 800 W |

---

## Die Betriebsbereiche im Überblick

| Verbrauchsbereich | Was passiert |
|---|---|
| sehr niedrig (unter ~400 W) | Nur ein Speicher arbeitet. |
| mittel (ca. 400–1000 W) | Ein zweiter Speicher kommt dazu, beide teilen sich die Last. |
| hoch (über ~1000 W) | Alle drei Speicher laufen gemeinsam. |
| Maximum | 2800 Watt aus allen dreien zusammen. |

---

## In einem Satz

Bei wenig Verbrauch arbeitet nur ein Speicher; mit steigender Last kommen der zweite und dritte hinzu, wobei der leistungsstärkere Hyper stets etwa die Hälfte mehr trägt als jeder einzelne SF800.

---

*Hinweis zur Genauigkeit: Diese Werte gelten für gleiche Ladestände und ohne Solarerzeugung. In der Praxis sind die Ladestände selten exakt gleich — schon kleine Unterschiede legen fest, welcher Speicher zuerst startet, und gleichen sich im Betrieb von selbst wieder an. Die grundsätzlichen Bereiche (wenig Verbrauch = ein Speicher, viel Verbrauch = alle drei) bleiben davon unberührt.*
