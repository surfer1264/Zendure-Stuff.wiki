# SF2400Pro
WORK IN PROGRESS

## Battery Pack Data Properties provided by SF2400Pro Integration

Friendly name (German) |Attribute | Example Value | Data Type | Description|
|-- |-- | -- | -- | -- |
Ladezustand | ladezustand_soc | 19% | int | Battery charge level
Status |state | Laden  | int | 0: Standby, 1: Charging, 2: Discharging
Leistung | leistung| 34W | int | Battery pack power (charge/discharge direction depends on state)
Höchste Zelltemperatur | hochste_zelltemperatur | 21,0 C | int | Maximum battery temperature (maxTemp)
Gesamtspannung | gesamtspannung | 50,10V | int | Total voltage
Höchste Zellspannung | hochste_zellspannung | 3,25V | int | Maximum cell voltage, stored in units of 0.01V. The conversion formula to actual voltage: maxVol / 100.0 (Unit: V)
Niedrigste Zellspannung | niedrigste_zellspannung | 3,24V | int | Minimum cell voltage, stored in units of 0.01V. The conversion formula to actual voltage: minVol / 100.0 (Unit: V)
BMS Firmware | bms_firmware | unbekannt | ? | Software Version BMS
? | packtype | 500 | ? |unbekannt
Strom | strom | -0,10A | ? | charge or discharge current


## Read Only attributes provided by SF2400 integration

|Friendly Name (German)|Example Value|Attribute|Description|
|---|---|---|---|
|?|accouplingstate|57344|
|AC Status|ac_status|1| 0: Stopped, 1: Grid-connected operation, 2: Charging operation
|AC GridoffPower| aggrgridoffpower| 0,00 kwh | kumulierte Energie an der offGrid Steckdose
|AI State| aistate | 0 | unbekannt
|Akku entladen|0,09 kWh|akku_entladen|amount discharged energy|
|Akku geladen| 0,02 kWh|akku_geladen|amount charged energy|
|Ausgangsleistung| ausgangsleistung| 110W| output power to home electricity|
|batcaltime|batcaltime|0| unbekannt
|Batterieanzahl|batterieanzahl|1|Anzahl der am Hub angeschlossenen Batterien, incl. der internen
|Batterie Ausgangsleistung| 0 W|batterieausgangsleistung|battery pack input power (discharging)|
|Batterie Eingangsleistung| 58 W|batterieeingangsleistung|power to battery pack (charging)|
|Batterieheizung| Aus|batterieheizung|0: Aus, 1: Ein|
|Batterieladezustand| 23 %|batterieladezustand_soc|average battery pack charge level|
|Batterieleistung|batterieleistung|31W|battery power (negative=charge, or positive=discharge)
|Batteriespannung|batteriespannung|50V|voltage level|
|Batteriestatus|batteriestatus|Entladen|1:Laden (Charge), 2:Entladen (Discharge), 0:Ruhezustand (Standby) |
|bindstate|bindstate|0|unbekannt|
|Bypass| Aus|bypass|"0": "Aus", "1": "An"|
|Solar-Energie erzeugt| 0,07 kWh|aggr_solar_total|amount of produced solar energy|
|Home Einspeisung total| 165 kwh|aggr_output_home_total|amount of energy provided to home|
|blueOta| 1|blue_ota|?|
|Energieplan | keiner| auto_model|"0": "Keiner", "6": "Akkuprioritätsmodus", "7": "Terminmodus", "8": "Intelligenter Abgleichmodus", "9": "Smart-CT-Modus", "10": "Strompreis"|
|Hardware Version| not provided|masterhaer_version|?|
|Hauptschalter| Ein|master_switch|?|
|HEMS-Status| Aus|hems_state|?, SF1200 is not supported by HEMS |
|Hub-Status| Output stoppen und ausschalten|hub_state|What happens if lower loading limit is reached; 1: Output stoppen und Abschalten (Stop and switch off; 0:  Output stoppen und in Standby gehen (Stop and Standby|
|inputMode| 0|input_mode|?|
|Master Firmware| v2.0.48|master_soft_version|Master Firmware Hub1200|
|Netzeingangsleistung| 0 W| grid_power |?|
|Online| Aus|wifi_state|1: Ein/On, 0:Aus/Off|
|smartMode| 0|smart_mode|?|
|smartPower| 0|smart_power|?|
|SOC Status| 0|soc_status|0: No, 1: Calibrating, should be 0 in SF1200, there is no calibration mode|
|socLimit| 0|soc_limit|0: Normal state, 1: Charge limit reached, 2: Discharge limit reached; always 0 in SF1200|
|Solar| 128 W|solar_input_power|total solar input power|
|solarPower1| 23 W|solar_power1|solar line 1 input power|
|solarPower2| 105 W|solar_power2|solar line 2 input power|
|switchCount| 5|switch_count| a sensor which detects a change between charging, discharging and idle. |
|Verbindungsstatus| Verbunden|connection_status|"0": "Unbekannt", "1": "Kalibrierung", "2": "HEMS", "3": "Keine Sicherungsgruppe", "10": "Verbunden (Cloud)", "11": "Verbunden (Local)", "12": "Verbunden (zenSDK)"|
|Verbleibende Entladezeit| 999 Std.|remain_out_time|remaining discharge time (unit: minutes)|
|Verbleibende Ladezeit| 999 Std.|remain_input_time|remaining charge time (unit: minutes)|
|Verfügbare Energie| 0,6 kWh|available_kwh|available capacity of batterie-stack|
|Wechselrichtereingang| 700 W|inverse_max_power|maximum output power limit|
|Wechselrichtermarke| 3|pv_brand|"1": "Hoymiles", "2": "Enphase", "3": "APsystems", "4": "Anker", "5": "Deye", "6": "BossWerk", "7": "TSun", "8": "Sonstige"|

# Device Data Properties - Read/Write

|Friendly Name (German)|Example Value|Attribut|Description|
|---|---|---|---|
|AC-Betriebsmodus | AC-Ausgangsmodus |ac_mode| AC-Ausgangsmodus / AC Eingangsmodus (SF1200 only AC-Ausgang is relevant)|
|Ausgangslimit |660 | output_limit | maximum output of Hub to home|
Bestätigungston | on |buzzer_switch | buzzer activated on/off
Bypass-Modus | Automatisch | pass_mode | Automatisch, Immer An, Immer Aus |
Bypass-Modus zurücksetzen | Aus | auto_recover | AN/on, Aus/off: after switching off Bypass (pass_mode), this switch defines if the "automatic" Bypass mode should be reactivated next day |
Eingangslimit | 0 | input_limit | ? |
Geräte-Sicherungsgruppe | Sicherungsgruppe max. 800 W | fuse_group | "unused": "Nicht verwendet, Gerät hat keine Sicherungsgruppe",           "owncircuit": "Gerät hat einen eigenen Stromkreis oder eine eigene Phase", "group800": "Sicherungsgruppe max. 800 W", "group1200": "Sicherungsgruppe max. 1200 W", "group2000": "Sicherungsgruppe max. 2000 W", "group2400": "Sicherungsgruppe max. 2400 W", "group3600": "Sicherungsgruppe max. 3600 W", a fuse group selection is **necessary**, if you would like to use the smart control function  |
|Reset Verbindung | | mqtt_reset |?|
SoC Maximum | 100 | soc_set | upper loading  limit |
SoC Minimum | 16 | min_soc | lower loading limit |
Verbindungsart |Cloud | connection |Cloud / Lokal|


