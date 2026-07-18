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
- Das Zuschalten eines weiteren Hubs erfolgt **beim doppelten** `device.discharge_optimal` (400W)
- Das Abschalten eines Hubs erfolgt **beim 1,5-fachen** von `device.discharge_start` (120W)

Konkret bedeutet das für einen 800W Solarflow:
- Bis 400W agiert ein Hub allein
. Ab 410W wird der zweite Hub aktiviert, jeder Hub liefert dann 205W (bei gleicher Akkukonstellation und gleichem SoC-Level)
- Sinkt die Leistung unter 120 W wird nach einer spezifischen Verzögerungslogik ein Hub auf NULL gesetzt.
 

Herausforderung:
- Das Zuschalten erfolgt zu früh, zwei Hubs arbeiten bereits in der Range ab 200W
- Das Abschalten erfolgt zu spät, es kann lange dauern, wenn einer der Hubs um den Abschalt-Schwellwert (hier 120W) pendelt
- Die Hubs arbeiten zu lange im ineffizienten Bereich



# Anpassung an Z-HA, Umsetzung

Wer 
- den Zuschaltmoment auf der Leistungsskala nach oben verschieben will 
- den Abschaltmoment beschleunigen will 
kann folgende Änderungen vornehmen


Kern der Änderung ist das Auslagern der Konstanten in die Const.py

Die Zahlen ( Divisoren: `4` und `10` ) sind hier die einflussnehmenden Größen und den beiden folgenden Werten:


`device.discharge_optimal = device.discharge_limit // 4`

`device.discharge_start = device.discharge_limit // 10`


- https://github.com/Zendure/Zendure-HA/pull/1470/changes

## const.py

Ergänze am Ende
```python
# DIVISOR used in manager.py and device.py     
# make sure we have devices in optimal working range start or stop a second device for charge or dischage    
DISCHARGE_OPTIMAL_DIVISOR = 2.8    # Divisor for discharge_optimal (default 4)    
DISCHARGE_START_DIVISOR = 7        # Divisor for discharge_start  (default 10)    
CHARGE_OPTIMAL_DIVISOR = 2.8         # Divisor for charge_optimal (default 4)    
CHARGE_START_DIVISOR = 7          # Divisor for charge_start  (default 10)
# %-Punkte SoC-Differenz, ab der ein Idle-Gerät bevorzugt dem aktiven Gerät mit ungünstigerem SoC vorgezogen wird
SOC_BALANCE_MARGIN = 4              # %-Punkte SoC-Differenz (Default 3)
```

**Erklärung:**
* `DISCHARGE_OPTIMAL_DIVISOR = 2.8` um so kleiner, um so später erfolgt die Zuschaltung weiterer Geräte
* `DISCHARGE_START_DIVISOR = 7` um so kleiner, um so früher erfolgt die Abschaltung weiterer Geräte (der Abschaltschwellwert wird nach oben geschoben)

ACHTUNG: die beiden Schwellwerte korrelieren, man kann sich bei FEHL-Einstellungen schnell ein Pendeln (EIN/AUS) einhandeln!!!

* `SOC_BALANCE_MARGIN = 5` hiermit wird definiert, wie groß der Abstand zw. zwei Stapeln sein darf, bevor eine Umschaltung erfolgt

**TAKE CARE**

Die Default-Werte sind wie angegeben (4 und 10). 

Für mich funktioniert gut (2.8 / 7) (in einem Setup mit einem SF1200 und einem SF2400Pro)

Auch gut funktioniert ( 2.5 / 6) (in einen Setup mit 3 SF2400AC)

**Testen** !

## device.py

* FROM = Alter Code
* TO: hiermit ersetzen (Zeilennummern sind ungefähr Angaben)

change 
**FROM**
```
        """Set the device limits."""
        try:
            self.charge_limit = charge
            self.charge_optimal = charge // 4
            self.charge_start = charge // 10
            self.limitInput.update_range(0, abs(charge))

            self.discharge_limit = discharge
            self.discharge_optimal = discharge // 4
            self.discharge_start = discharge // 10
            self.limitOutput.update_range(0, discharge)
```

**TO** (190..198)
```python
        """Set the device limits."""
        try:
            self.charge_limit = charge
            self.charge_optimal = int(charge // SmartMode.CHARGE_OPTIMAL_DIVISOR)
            self.charge_start = int(charge // SmartMode.CHARGE_START_DIVISOR)
            self.limitInput.update_range(0, abs(charge))

            self.discharge_limit = discharge
            self.discharge_optimal = int(discharge // SmartMode.DISCHARGE_OPTIMAL_DIVISOR)
            self.discharge_start = int(discharge // SmartMode.DISCHARGE_START_DIVISOR)
            self.limitOutput.update_range(0, discharge)            
```

## manager.py

* FROM = Alter Code
* TO: hiermit ersetzen (Zeilennummern sind ungefähr Angaben)


Change
FROM
```
                # create the device and mqtt server
                device = init(self.hass, deviceId, dev.get("deviceName", prodModel), dev)
                device.discharge_start = device.discharge_limit // 10
                device.discharge_optimal = device.discharge_limit // 4
                Api.devices[deviceId] = device
```

TO (127..133)
```python
                # create the device and mqtt server
                device = init(self.hass, deviceId, dev.get("deviceName", prodModel), dev)
                device.discharge_start = device.discharge_limit // SmartMode.DISCHARGE_START_DIVISOR
                device.discharge_optimal = device.discharge_limit // SmartMode.DISCHARGE_OPTIMAL_DIVISOR
                device.charge_start = device.charge_limit // SmartMode.CHARGE_START_DIVISOR      # NEU
                device.charge_optimal = device.charge_limit // SmartMode.CHARGE_OPTIMAL_DIVISOR  # NEU
                Api.devices[deviceId] = device
```

CHANGE
FROM
```
            # make sure we have devices in optimal working range
            if len(self.discharge) > 1 and i == 0 and d.state != DeviceState.SOCFULL:
                self.pwr_low = 0 if (delta := d.discharge_start * 1.5 - pwr) <= 0 else self.pwr_low + int(delta)
                pwr = 0 if self.pwr_low > d.discharge_optimal else pwr

            setpoint -= await d.power_discharge(pwr)
            dev_start += 1 if pwr != 0 and d.electricLevel.asInt + 3 < self.idle_lvlmax else 0
```


TO (626..635)
```python 
            # make sure we have devices in optimal working range
            if len(self.discharge) > 1 and i == 0 and d.state != DeviceState.SOCFULL:
                # cautious fuse-group cap: thresholds never exceed what pwr_max (the active
                # fuse-group limit) would imply; unchanged when pwr_max == hardware limit
                dstart = min(d.discharge_start, d.pwr_max // SmartMode.DISCHARGE_START_DIVISOR) if d.pwr_max > 0 else d.discharge_start
                doptimal = min(d.discharge_optimal, int(d.pwr_max // SmartMode.DISCHARGE_OPTIMAL_DIVISOR)) if d.pwr_max > 0 else d.discharge_optimal
                self.pwr_low = 0 if (delta := dstart * 1.5 - pwr) <= 0 else self.pwr_low + int(delta)
                pwr = 0 if self.pwr_low > doptimal else pwr
            setpoint -= await d.power_discharge(pwr)
            dev_start += 1 if pwr != 0 and d.electricLevel.asInt + SmartMode.SOC_BALANCE_MARGIN < self.idle_lvlmax else 0
```

FROM
```
            # make sure we have devices in optimal working range
            if len(self.charge) > 1 and i == 0:
                self.pwr_low = 0 if (delta := d.charge_start * 1.5 - pwr) >= 0 else self.pwr_low + int(-delta)
                pwr = 0 if self.pwr_low < d.charge_optimal else pwr

            setpoint -= await d.power_charge(pwr)
            dev_start += -1 if pwr != 0 and d.electricLevel.asInt > self.idle_lvlmin + 3 else 0
```

ALSO TO (560..566)
```python
            # make sure we have devices in optimal working range
            if len(self.charge) > 1 and i == 0:
                self.pwr_low = 0 if (delta := d.charge_start * 1.5 - pwr) >= 0 else self.pwr_low + int(-delta)
                pwr = 0 if self.pwr_low > abs(d.charge_optimal) else pwr

            setpoint -= await d.power_charge(pwr)
            dev_start += -1 if pwr != 0 and d.electricLevel.asInt > self.idle_lvlmin + SmartMode.SOC_BALANCE_MARGIN else 0
```


# Restart HA

Use at your own risk



