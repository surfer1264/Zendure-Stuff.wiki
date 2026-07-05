# Funktionsweise

Z-HA orchestriert das Zusammenspiel mehrerer Hub mit einer Logik. Herausforderung dabei 

- unterschiedliche Output-Limits (800W bis 2400W)
- unterschiedliche und vor allem ungleiche Akkukonfigurationen 

# Herausforderung

...ein effizienter Betrieb 

- um so höher die Lasten um so effizienter arbeiten die Hubs
- ein Hub mit 400 W ist effizienter als zwei mit 200 W
- es ist zu vermeiden, dass Hubs im niedrigen Lastbereich zusammenarbeiten

# Z-HA
In Z-HA ist das 

- Zuschalten weiterer Hubs fest in der Logik von `manager.py` fest verdrahtet
- Abschalten eines Hubs fest in der Logik von `manager.py` fest verdrahtet

# Status Quo

Basis für alle Aktionen ist das **discharge_limit** der Hubs (die maximal eingestellte Ausgangsleistung)

Nehmen wir als Beispiel: 2 Hubs mit 800W (discharge_limit) Ausgangsleistung.

ZHA definiert zwei Schwellwerte:
- `device.discharge_optimal = device.discharge_limit // 4` (200W)
- `device.discharge_start = device.discharge_limit // 10` (80W)

Wie werden die Schwellwerte benutzt?
- Das Zuschalten eines weiteren Hubs erfolgt beim doppelten `device.discharge_optimal` (400W)
- Das Abschalten eines Hubs erfolgt nach `discharge_start * 1.5` (120W)

Konkret bedeutet das:
- Bis 400W agiert ein Hub allein
. Ab 410W wird der zweite Hub aktiviert, jeder Hub liefert dann 205W (bei gleicher Akkukonstellation und gleichem SoC-Level)
- Sinkt die Leistung unter 120 W wird nach einer spezifischen Verzögerungslogik ein Hub auf NULL gesetzt.
 

Herausforderung:
- Das Zuschalten erfolgt zu früh, zwei Hubs arbeiten bereits in der Range ab 200W
- Das Abschalten erfolgt zu spät, es kann lange dauern, wenn einer der Hubs um den Abschalt-Schwellwert (hier 120W pendelt)
- Die Hubs arbeiten zu lange im ineffizienten Bereich

# Lösungsansatz anhand eines Beispiels
Wir verändern die relevanten Faktoren der Logik.

Nehmen wir wieder als Beispiel: 2 Hubs mit 800W (discharge_limit) Ausgangsleistung.

- `device.discharge_optimal = device.discharge_limit // 2` **Wir ändern die Zuschaltkonstante von 4 auf 2 => (Schwellwert verdoppelt auf 400W)**
- `device.discharge_start = device.discharge_limit // 10` (80W) unverändert

Wie werden die Schwellwerte benutzt?
- Das Zuschalten eines weiteren Hubs erfolgt beim doppelten `device.discharge_optimal` (800W)
- Das Abschalten eines Hubs erfolgt nach `discharge_start * 3.5` **Wir verändern die Abschaltkonstante von 1.5 auf 3.5 => (280W)  es wird früher abgeschaltet**

Konkret bedeutet das:
- Bis 800W agiert ein Hub allein
. Bei Anforderung von  810W wird der zweite Hub aktiviert, jeder Hub liefert dann 405W (bei gleicher Akkukonstellation und gleichem SoC-Level
- Sinkt die Leistung unter 280 W wird nach einer spezifischen Verzögerungslogik ein Hub auf NULL gesetzt.

Für verschiedene Konstellationen der Faktoren ergeben sich folgende Schwellwerte ( hier basierend auf einer Ausgangsleistung von 800 W):

Zuschalt-Konstante|Abschalt-Konstante|Abschaltschwellwert|Einschaltschwellwert|Sinnvoll?|
---|---|---|---|---|
4|1,5|120 W|400 W|DEFAULT|
3|2,5|200 W|534 W|✓|
2|3,5|280 W|800 W|✓|
1|4,5|360 W|1600 W|✓|

# Nutzen

- Hubs werden länger in einem optimalen Lastbereich allein betrieben
- Zuschaltung weiterer Hubs erfolgt später
- Abschalt-Schwellwert wird erhöht, das gemeinsame Betreiben von Hubs in niedrigen Lastbereichen kann verhindert werden. 
- Konfigurierbarkeit herstellen über `const.py`

# Anpassung an Z-HA, Umsetzung

Wer 
- den Zuschaltmoment auf der Leistungsskala nach oben verschieben will 
- den Abschaltmoment beschleunigen will 
kann folgende Änderungen vornehmen

## const.py

Ergänze
```
    ## Teiler für Effizienten Betrieb (4 niedrig: frühe Aufteilung; 1 hoch: sehr späte Aufteilung)
    DISCHARGE_OPTIMAL_DIVISOR = 3    # Teiler für discharge_optimal (sinnvolle Werte sind 2..4, 2.5 geht auch)
    ## DISCHARGE_START_FACTOR = 2.5     # Faktor für pwr_low Abschaltschwellwert
    DISCHARGE_START_FACTOR: float = 5.5 - DISCHARGE_OPTIMAL_DIVISOR  # automatisch gekoppelt 
```


## manager.py

Ersetze Zeile 594 (hier auskommentiert dargestellt, ## self.pwr_low ....) mit Folgezeile
```
            # make sure we have devices in optimal working range
            if len(self.discharge) > 1 and i == 0 and d.state != DeviceState.SOCFULL:
                ## self.pwr_low = 0 if (delta := d.discharge_start * 1.5 - pwr) <= 0 else self.pwr_low + int(delta)
                self.pwr_low = 0 if (delta := d.discharge_start * SmartMode.DISCHARGE_START_FACTOR - pwr) <= 0 else self.pwr_low + int(delta)
                pwr = 0 if self.pwr_low > d.discharge_optimal else pwr
```

Ersetze Zeile 118 (hier auskommentiert dargestellt, # device.discharge_optimal.....) mit Folgezeile
```
                # create the device and mqtt server
                device = init(self.hass, deviceId, prodModel, dev)
                device.discharge_start = device.discharge_limit // 10
                # device.discharge_optimal = device.discharge_limit // 4
                device.discharge_optimal = device.discharge_limit // SmartMode.DISCHARGE_OPTIMAL_DIVISOR
```

# Restart HA

Use at your own risk


# Fix for 1.4.0

https://github.com/surfer1264/Zendure-Stuff/commit/a592413b128ecfd2722ffdc32ae94014cd6bb73d


