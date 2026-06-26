# Gauge Card Pro

…mausert sich zu einem eleganten und vielfältigen Anzeigeinstrument 

- UI konfigurierbar
- aber flexibel mit **Templateprogrammierung** erweiterbar.


Während die UI Konfiguration ganz easy ist, ist die Nutzung und Einbindung von Templates vielleicht gewöhnungsbedürftig, macht aber die große Flexibilität aus.

Anbei zwei Beispiele:


|Beschreibung|Bild|
|---|---|
|**Beispiel1**<br> - minVol und maxVol mit weißem Zeiger in der Analogskala von 2,6 bis 3,6V mit Farbübergang, <br> - Markierung 3,2V in der Skala <br>- links oben Icon Temperatur mit Wert (Template)<br>- rechts oben SoC-Level <br>- Anzeige minVol als Text <br>- Anzeige Leistung ( Template) <br>- Bezeichnung   |<img width="250" alt="image" src="https://github.com/user-attachments/assets/84b03bbe-8ee5-439d-a4a0-7eff3ec3a6c8" />|
|**Beispiel2**<br>- obere Skala: P1 Sensor mit rotem Marker für Nullpunkt <br>- untere Skala Batterieein-/ausgangsleistung mit rotem Marker für Nullpunkt <br> - Batterieleistung als Dezimalwert <br>- P1 Sensorwert als Dezimalwert <br>- links oben Batterie-Status: grün Laden, rot: Entladen (Template), orange: Heizen <br>- rechts oben SoCLevel  |<img width="400" alt="image" src="https://github.com/user-attachments/assets/69ba3d62-62af-470e-a89a-080c08888349" />|

### Voraussetzung

HACS-Paket: [Gauge Card Pro](https://github.com/benjamin-dcs/gauge-card-pro/blob/main/README.md)

## Nutzung

- Code zu Beispielen kopieren 
- Sensornamen anpassen!!
- Gauge Card Pro zu einem Dashboard hinzufügen 
- in den Code Editor wechseln
- angepassten Code hinzufügen 
- testen, anpassen

### Beispiel1

- Verwendet nur Entitäten der Z-HA Integration
- Icon links oben als Template ausgeführt 
- Batterieleistung (mittlere Zeile) als Template ausgeführt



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

- Ladezustandsicon links oben, farblich abhängig vom Status selbst, Transfer des numerischen Status in einen Stringwert, Ausführung als Template
- verwendet nur Sensoren der Z-HA Integration und den P1 Sensor

```

type: custom:gauge-card-pro
needle: true
segments:
  - pos: -500
    color: green
  - pos: 0
    color: blue
  - pos: 4000
    color: red
gradient: true
titles:
  secondary: Akku Laden/Entladen
  primary_font_size: 14x
  secondary_font_size: 10px
  primary: Smartmeter
max: 4000
hide_background: false
entity2: sensor.solarherwegh_bat_in_out
inner:
  mode: needle
  segments:
    - pos: -650
      color: green
    - pos: 0
      color: white
    - pos: 650
      color: red
  gradient: true
  max: 650
  min: -650
  gradient_resolution: 100
  setpoint:
    type: number
    value: 0
grid_options:
  columns: 12
  rows: auto
secondary_value_text_tap_action:
  action: more-info
primary_value_text_tap_action:
  action: more-info
entity: sensor.shellypro3em_power_actual_total
min: -500
setpoint:
  type: number
  value: 0
gradient_resolution: auto
icon_right_tap_action:
  action: more-info
icons:
  right:
    type: battery
    value: sensor.solarherwegh_electric_level
    hide_label: false
  left:
    type: template
    value: >
      {% set s = states('sensor.solarherwegh_pack_state') | int %}

      {% set is_heating = is_state('binary_sensor.solarherwegh_heat_state',
      'on') %}


      {% if is_heating %}
        {# Wenn geheizt wird, überschreiben wir alles andere #}
        {{ {"label": "Heizen", "icon": "mdi:fire", "color": "orange"} | tojson }}
      {% else %}
        {# Normaler Batterie-Status, wenn NICHT geheizt wird #}
        {% set status = {1: 'Laden', 2: 'Entladen', 0: 'Standby'} %}
        {% set icons = {1: 'mdi:battery-plus', 2: 'mdi:battery-minus', 0: 'mdi:battery'} %}
        
        {{ {
          "label": status.get(s, 'Unbekannt'),
          "icon": icons.get(s, 'mdi:help'),
          "color": ("green" if s == 1 else ("red" if s == 2 else "grey"))
        } | tojson }}
      {% endif %}

```