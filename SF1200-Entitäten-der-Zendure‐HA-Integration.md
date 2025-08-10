[HUBNAME]: is the name of your HUB1200 in the Zendure-HA integration

## Battery Pack Data Properties provided by SF1200

Friendly name (German) |Attribute | Example Value | Data Type | Description|
|-- |-- | -- | -- | -- |
Ladezustand | socLevel | 19% | int | Battery charge level
Gesundheitszustand | soh | 99,6% |int | State of Health
Status |state | Laden  | int | 0: Standby, 1: Charging, 2: Discharging
Leistung | power | 34W | int | Battery pack power (charge/discharge)
Höchste Zelltemperatur | maxTemp | 21,0 C | int | Maximum battery temperature (maxTemp) is stored as one-tenth of the Kelvin temperature. The conversion formula to Celsius (°C) is: float maxTemp_Celsius = (maxTemp - 2731) / 10.0; // Unit: °C
Gesamtspannung | totalVol | 49V | int | Total voltage
Höchste Zellspannung | maxVol | 3,25V | int | Maximum cell voltage, stored in units of 0.01V. The conversion formula to actual voltage: maxVol / 100.0 (Unit: V)
Niedrigste Zellspannung | minVol | 3,24V | int | Minimum cell voltage, stored in units of 0.01V. The conversion formula to actual voltage: minVol / 100.0 (Unit: V)
BMS Firmware | softVersion | v2.0.31 | int | Software version BMS


## Read Only

|Friendly Name (German)|Example Value|Entity Name|Description|
|---|---|---|---|
|Akku entladen|0,09 kWh|sensor.[HUBNAME]_aggr_discharge_total|daily amount discharging energy|
|Akku geladen| 0,02 kWh|sensor.[HUBNAME]_aggr_charge_total|daily amount charging energy|
|Batterie| 23 %|sensor.[HUBNAME]_electric_level|Average battery pack charge level|
|Batterie Ausgangsleistung| 0 W|sensor.[HUBNAME]_pack_input_power|Battery pack input power (discharging)|
|Batterie Eingangsleistung| 58 W|sensor.[HUBNAME]_output_pack_power|Output power to battery pack (charging)|
|Batterieanzahl| 2|sensor.[HUBNAME]_pack_num|Number of battery packs|
|blueOta| 1|sensor.[HUBNAME]_blue_ota||
|Bypass| Aus|binary_sensor.[HUBNAME]_pass|"0": "Aus", "1": "An", "2": "Automatisch An"|
|Connection Status| Verbunden|sensor.[HUBNAME]_connection_status|"0": "Unbekannt", "1": "Verbunden", "2": "HEMS", "3": "Keine Sicherungsgruppe"|
|gridPower| 0|sensor.[HUBNAME]_grid_power|?|
|Hardware Version| not provided|sensor.[HUBNAME]_masterhaer_version|not used|
|Hauptschalter| Ein|binary_sensor.[HUBNAME]_master_switch|
|Heizung| Aus|binary_sensor.[HUBNAME]_heat_state|0: Aus, 1: Ein|
|hemsState| Aus|binary_sensor.[HUBNAME]_hems_state|?, SF1200 is Not Supported by hems |
|Hub-Status| Output stoppen und ausschalten|sensor.[HUBNAME]_hub_state|Verhalten des Hubs, wenn Entladegrenze erreicht; 1: Output stoppen und Abschalten; 0:  Output stoppen und in Standby gehen|
|HubStatus| Laden|sensor.[HUBNAME]_pack_state|1:Laden, 2:Entladen, 0:Ruhezustand|
|Hyper Energy Programm| Kein|sensor.[HUBNAME]_auto_model|"0": "Kein", "6": "Batterieprioritätsmodus", "7": "Zeitliche Leistungsregelung", "8": "Smart Leistungsregelung", "9": "Smart CT Leistungsregelung", "10": "Strompreis", **sollte für SF1200 immer "0" sein**|
|inputMode| 0|sensor.[HUBNAME]_input_mode|
|inverseMaxPower| 700 W|sensor.[HUBNAME]_inverse_max_power|Maximum output power limit|
|Master Firmware| v2.0.48|sensor.[HUBNAME]_master_soft_version|Master Firmware Hub1200
|Online| Aus|binary_sensor.[HUBNAME]_wifi_state|1: Ein, 0:Aus|
|outputHomePower| 9 W|sensor.[HUBNAME]_output_home_power|Output power to home electricity|
|pvBrand| 3|sensor.[HUBNAME]_pv_brand|"1": "Hoymiles", "2": "Enphase", "3": "APsystems", "4": "Anker", "5": "Deye", "6": "BossWerk", "7": "TSun", "8": "Sonstige"|
|smartMode| 0|sensor.[HUBNAME]_smart_mode|?|
|smartPower| 0|sensor.[HUBNAME]_smart_power|?|
|SOC Status| 0|sensor.[HUBNAME]_soc_status|0: No, 1: Calibrating, should be 0 in SF1200|
|socLimit| Unbekannt|sensor.[HUBNAME]_soc_limit|0: Normal state, 1: Charge limit reached, 2: Discharge limit reached|
|Solar| 128 W|sensor.[HUBNAME]_solar_input_power|Total solar input power|
|Solar-Energie erzeugt| 0,07 kWh|sensor.[HUBNAME]_aggr_solar_total|daily amount Solar energy|
|solarPower1| 23 W|sensor.[HUBNAME]_solar_power1|Solar line 1 input power|
|solarPower1Cycle| 23|sensor.[HUBNAME]_solar_power1_cycle|?|
|solarPower2| 105 W|sensor.[HUBNAME]_solar_power2|Solar line 2 input power|
|solarPower2Cycle| 103|sensor.[HUBNAME]_solar_power2_cycle|?|
|switchCount| 5|sensor.[HUBNAME]_switch_count|?|
|Verbleibende Entladezeit| 999 Std.|sensor.[HUBNAME]_remain_out_time|Remaining discharge time (unit: minutes)|
|Verbleibende Ladezeit| 999 Std.|sensor.[HUBNAME]_remain_input_time|Remaining charge time (unit: minutes)|
|Verfügbare Energie| 0,6 kWh|sensor.[HUBNAME]_available_kwh|available capacity of battery|

# Device Data Properties - Read/Write

|Friendly Name (German)|Example Value|Attribut|Description|
|---|---|---|---|
|AC-Betriebsmodus | AC-Ausgangsmodus |ac_mode| AC-Ausgangsmodus / AC Eingangsmodus (SF1200 only AC-Ausgang is releant)|
|Ausgangslimit |660 | output_limit | Maximum Output of Hub
Bestätigungston | on |buzzer_switch | buzzer activated On/off
Bypass-Modus | Automatisch | pass_mode | Automatisch, Immer An, Immer Aus |
Bypass-Modus zurücksetzen | Aus | auto_recover | ? |
Eingangslimit | 0 | input_limit | ? |
Geräte-Sicherungsgruppe | Sicherungsgruppe max. 800 W | fuse_group | "unused": "Nicht verwendet, Gerät hat keine Sicherungsgruppe",           "owncircuit": "Gerät hat einen eigenen Stromkreis oder eine eigene Phase",           "group800": "Sicherungsgruppe max. 800 W",
          "group1200": "Sicherungsgruppe max. 1200 W",           "group2000": "Sicherungsgruppe max. 2000 W",           "group2400": "Sicherungsgruppe max. 2400 W",           "group3600": "Sicherungsgruppe max. 3600 W" |
Reset Verbindung | | mqtt_reset |?|
SoC Maximum | 100 | soc_set | 
SoC Minimum | 16 | min_soc |
Verbindungsart |Cloud | connection |Cloud / Lokal|


