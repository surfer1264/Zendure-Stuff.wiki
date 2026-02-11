# Gauge Card Pro

…mausert sich zu einem eleganten und vielfältigen Anzeigeinstrument 

- UI konfigurierbar
- aber flexibel mit Templateprogrammierung erweiterbar.

Anbei zwei Beispiele:


|Beschreibung|Bild|
|---|---|
|minVol und maxVol mit weißem Zeiger in der Analogskala, <br> Markierung 3,2V in der Skala <br>links oben Icon Temperatur mit Wert <br> rechts oben SoC-Level <br> Anzeige minVol als Text <br> Anzeige Leistung<br>Bezeichnung   |<img width="277" alt="image" src="https://github.com/user-attachments/assets/84b03bbe-8ee5-439d-a4a0-7eff3ec3a6c8" />|
|obere Skala: P1 Sensor mit rotem Marker für Nullpunkt <br>untere Skala Batterieein /ausgangsleistung mit rotem Marker für Nullpunkt <br> Batterieleistung als Dezimalwert <br> P1 Sensorwert als Dezimalwert <br> links oben Batterie-Status: grün Laden, rot: Entladen <br> rechts oben SoCLevel  |<img width="400" alt="image" src="https://github.com/user-attachments/assets/69ba3d62-62af-470e-a89a-080c08888349" />|

### Voraussetzung

HACS-Paket: Gute Card Pro


### Beispiel1

- Verwendet nur Entitäten der Z-HA Integration
- Icon links oben als Template ausgeführt 
= Batterieleistung (mittlere Zeile) als Template ausgeführt



```
type: custom:gauge-card-pro
segments:
  - pos: 2.6
    color: red
  - pos: 3.1
    color: rgb(255, 255, 0)
  - pos: 3.2
    color: var(--green-color)
needle: true
gradient: true
gradient_resolution: medium
entity: sensor.co4hlmema111111_max_vol
entity2: sensor.co4hlmema111111_min_vol
max: 3.65
min: 2.6
titles:
  primary: AB2000
inner:
  min: 2.6
  max: 3.65
  mode: on_main
grid_options:
  columns: 6
  rows: auto
primary_value_text_tap_action:
  action: more-info
secondary_value_text_tap_action:
  action: more-info
round: full
setpoint:
  type: number
  value: 3.2
  label: true
  color: white
icon_right_tap_action:
  action: more-info
icons:
  right:
    type: battery
    value: sensor.co4hlmema111111_soc_level
    hide_label: false
  left:
    type: template
    value: |2
          {{
            { 
              "icon": "mdi:thermometer-alert",
              "color": "orange",
              "label":(states('sensor.co4hlmema111111_max_temp') | int ) | string + " °C"
            }
          }}
value_texts:
  primary: "Leistung: {{ states('sensor.co4hlmema111111_power') | round(0) }} W"

```



### Beispiel2

```

```