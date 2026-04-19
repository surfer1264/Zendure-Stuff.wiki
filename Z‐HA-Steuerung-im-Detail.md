Die Dokumentation basiert auf Z-HA 1.2.5
Der Kern der Regelung befindet sich in `Manager.py`

Der Begriff **Setpoint** beschreibt immer: "Wie viel Leistung wird insgesamt noch gebraucht" – unabhängig davon was die Hubs bereits leisten.

# Überblick:

<img width="900" alt="image" src="https://github.com/user-attachments/assets/7d54a46b-3052-4c4d-9175-cf88a7bfb026" />

Beispiel: Hub mit maximaler Ausgangsleistung von 800W

**Erster Hub startet** – `manager.py:549` – sobald der Setpoint `> 50 W` (`POWER_START`) liegt. Der Hub wird mit exakt diesem Setpoint angesteuert, begrenzt durch sein `discharge_limit (800W)`. Abgeleitet wird `discharge_optimal (200w)` mit festem Divisor von `4`

**Zweiter Hub startet** – `manager.py:549,571,574` – zwei Bedingungen sind relevant: 1️⃣ der Setpoint übersteigt `discharge_optimal × 2 (400 W`), (2️⃣  wenn der SOC-Abstand zwischen den Hubs mindestens 3 Prozentpunkte beträgt startet auch Hub2 und Hub1 wird abgeschaltet, siehe nächster Punkt). Gestartet wird mit `POWER_START = 50 W`.

**Hub wird abgeschaltet** – `manager.py:566-568` – nur der Hub mit dem niedrigsten SOC (i=0) wird überwacht. Liegt seine zugewiesene Leistung unter `discharge_start × 1.5 (120W)`, akkumuliert `pwr_low` mit jedem Update. Erreicht `pwr_low` den Wert von `discharge_optimal (200W)`, wird dieser Hub auf 0 gesetzt.

# Lastverteilung nach SoC

<img width="900" alt="image" src="https://github.com/user-attachments/assets/b106b6fe-fec7-4ba5-bfec-1523fd9a45e3" />

**Lastverteilung** – `manager.py:555` – proportional zu `pwr_max × SOC`. Hubs mit höherem SOC bekommen mehr Last, da sie mehr Energie zur Verfügung haben. Die Sortierung läuft aufsteigend nach SOC, sodass der schwächste Hub zuerst verarbeitet und sein `pwr_low` geprüft wird.

# Hysterese

<img width="900" alt="image" src="https://github.com/user-attachments/assets/9274edc2-5a3f-4090-be09-b218dcfe99f4" />


**Hysterese/Deadzone** – es gibt keine explizite Deadzone, aber drei Mechanismen wirken zusammen als Schwingschutz: der P1-Stddev-Filter ignoriert kleine Schwankungen, die Zeitsperre (`TIMEZERO = 4 s`, `TIMEFAST = 2,2 s`) erzwingt eine Mindestpause zwischen Eingriffen, und `pwr_low` verhindert sofortiges Abschalten bei kurzen Leistungsdellen. Der stärkste Schutz gegen Pendeln ist die `charge_time`-Sperre beim Wechsel von Entladen auf Laden – dort greift eine Sperre von bis zu 60 Sekunden.

# Zwei Konfigurationen im Vergleich

Schematische Darstellung

- **Konfiguration A** entspricht der aktuellen Standardkonfiguration (1.2.5), Das jeweilige Leistungslimit wird zur Laufzeit vom jeweiligen Hub ermittelt, die vorliegende Darstellung verwendet 800W als Beispielwert (klassisches BKW)
- **Konfiguration B** basiert auf einer Anpassung von Z-HA `manager.py` gemäß [Effizienzanpassung](https://github.com/surfer1264/Zendure-SF2400Pro/wiki/Z‐HA-Effizienz)


<img width="900" alt="image" src="https://github.com/user-attachments/assets/96758849-21c5-4529-94ed-a35eb266bac5" />


