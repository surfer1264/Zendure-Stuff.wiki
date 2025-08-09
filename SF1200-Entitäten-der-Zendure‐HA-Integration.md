[HUBNAME]: ist die Bezeichung Eures Hubs in der HA-Integration

|Entitität|Beispiel Wert|Entity Name|Beschreibung|
|---|---|---|---|
|Akku entladen|0,09 kWh|sensor.[HUBNAME]_aggr_discharge_total|
|Akku geladen| 0,02 kWh|sensor.[HUBNAME]_aggr_charge_total|
|Batterie| 23 %|sensor.[HUBNAME]_electric_level|
|Batterie Ausgangsleistung| 0 W|sensor.[HUBNAME]_pack_input_power|
|Batterie Eingangsleistung| 58 W|sensor.[HUBNAME]_output_pack_power|
|Batterieanzahl| 2|sensor.[HUBNAME]_pack_num|
|blueOta| 1|sensor.[HUBNAME]_blue_ota|
|Bypass| Aus|binary_sensor.[HUBNAME]_pass|
|Connection Status| Verbunden|sensor.[HUBNAME]_connection_status|
|gridPower| 0|sensor.[HUBNAME]_grid_power|nicht benutzt|
|Hardware Version| not provided|sensor.[HUBNAME]_masterhaer_version|
|Hauptschalter| Ein|binary_sensor.[HUBNAME]_master_switch|
|Heizung| Aus|binary_sensor.[HUBNAME]_heat_state|
|hemsState| Aus|binary_sensor.[HUBNAME]_hems_state|
|Hub-Status| Output stoppen und ausschalten|sensor.[HUBNAME]_hub_state|
|HubStatus| Laden|sensor.[HUBNAME]_pack_state|
|Hyper Energy Programm| Kein|sensor.[HUBNAME]_auto_model|
|inputMode| 0|sensor.[HUBNAME]_input_mode|
|inverseMaxPower| 700 W|sensor.[HUBNAME]_inverse_max_power|
|Master Firmware| v2.0.48|sensor.[HUBNAME]_master_soft_version|
|Online| Aus|binary_sensor.[HUBNAME]_wifi_state|
|outputHomePower| 9 W|sensor.[HUBNAME]_output_home_power|
|pvBrand| 3|sensor.[HUBNAME]_pv_brand||
|smartMode| 0|sensor.[HUBNAME]_smart_mode||
|smartPower| 0|sensor.[HUBNAME]_smart_power||
|SOC Status| Unbekannt|sensor.[HUBNAME]_soc_status||
|socLimit| Unbekannt|sensor.[HUBNAME]_soc_status||
|Solar| 128 W|sensor.[HUBNAME]_solar_input_power||
|Solar-Energie erzeugt| 0,07 kWh|sensor.[HUBNAME]_aggr_solar_total||
|solarPower1| 23 W|sensor.[HUBNAME]_solar_power1||
|solarPower1Cycle| 23|sensor.[HUBNAME]_solar_power1_cycle||
|solarPower2| 105 W|sensor.[HUBNAME]_solar_power2||
|solarPower2Cycle| 103|sensor.[HUBNAME]_solar_power2_cycle||
|switchCount| 5|sensor.[HUBNAME]_switch_count||
|Verbleibende Entladezeit| 999 Std.|sensor.[HUBNAME]_remain_out_time||
|Verbleibende Ladezeit| 999 Std.|sensor.[HUBNAME]_remain_input_time||
|Verfügbare Energie| 0,6 kWh|sensor.[HUBNAME]_available_kwh||