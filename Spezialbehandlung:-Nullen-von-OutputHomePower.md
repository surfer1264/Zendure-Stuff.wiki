**Output Home Power** wird auch nicht sauber genullt

Im Vergleich zu den beiden Akkusensoren lässt sich hier nicht ganz easy anhand von `pack state` der Null-Zustand ableiten, denn auch im Standby produzieren die Panels weiter und schieben im Zweifel Energie ins Haus.

Wann kann OutputHomePower NULL werden?
* wenn der Hub im Standby ist oder nur den Akku lädt (also `packstate` in [0,1]) 

und
* wenn die `Differenz` aus `solar_input_power` und `output_pack_power` kleiner ist als der geringste Einspeisewert des Hubs. Beim SF1200 sind das 30W

dann
* kann es keine **Output Home Power** geben, also NULL.

## Lösungsvariante 1

der Template-Sensor sieht so aus:
```
  - name: "SF Output Home Power Filtered"
    unique_id: sf_output_home_power_filtered
    unit_of_measurement: "W"
    device_class: power
    state_class: measurement
    state: >-
      {% set pack_state = states('sensor.solarflow_pack_state') | string %}
      {% set output_home = states('sensor.solarflow_output_home_power') | float(default=0)  %}
      {% set output_pack = states('sensor.sf_output_pack_power_filtered_2') | float(default=0) %}
      {% set solar_input = states('sensor.solarflow_sf_solar_input_power') | float(default=0) %}
      {% set surplus = solar_input - output_pack %}
      {% if pack_state in ['0', '1'] and surplus < 15 %}
        0
      {% else %}
        {{ output_home  }}
      {% endif %}
```

**Achtung:** Der Sensor nutzt den bereits abgeleiteten Template-Sensor für output_pack_power (heißt bei mir sensor.sf_output_pack_power_filtered_2, heißt bei Euch bestimmt anders!!)

**Achtung:** Achtet auf die Namensgebung Eurer Sensoren (nicht einfach nur kopieren hier!!!)
 

Die Sensordefinition einfach der `template.yaml` hinzufügen, wie bereits [hier](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-für-Zendure) beschrieben.

Das funktioniert schon sehr zuverlässig, aber
`solar_input power` wird viel öfters aktualisiert, als `output pack power`, so dass der Rechenwert der Differenz schneller kleiner 15W ist als der reale Wert und somit **Output Home Power** etwas zu oft (und auch nur kurz) versehentlich genullt wird. Das ist eher ein Zeitproblem.

Ich musste also sicherstellen, dass die Differenz tatsächlich für einen Zeitraum x besteht (z.B. 10 Sekunden)

Das lässt sich nur bedingt einfach im Template Sensor abbilden. Aber es gibt eine Lösung.

## Lösungsvariante 2

**Erstens:**

einen Template Sensor `Solarflow Surplus Power` bauen, der nur die Differenz abbildet, diesen in der `template.yaml` anlegen.

```
  - name: "Solarflow Surplus Power"
    unique_id: solarflow_surplus_power
    unit_of_measurement: "W"
    state: >-
      {% set solar_input = states('sensor.solarflow_sf_solar_input_power') | float(default=0) %}
      {% set output_pack = states('sensor.sf_output_pack_power_filtered_2') | float(default=0) %}
      {{ solar_input - output_pack }}
```

Hier wird also nur die Differenz zwischen Solar_Input und output_pack gebildet


**Zweitens:**

einen Schalter(Boolean) anlegen: `sf surplus low`

Den Boolean brauchen wir gleich in folgender Automatisierung.


**Drittens:**

eine Automatisierung anlegen, den Code in die `automatisierungs.yaml` kopieren.

```
- alias: "Setze sf_surplus_low, **wenn 10s unter 15W**"
  triggers:
  - trigger: numeric_state
    entity_id: sensor.solarflow_surplus_power
    below: 15
    for:
      hours: 0
      minutes: 0
      seconds: 10
  actions:
    - action: input_boolean.turn_on
      target:
        entity_id: input_boolean.sf_surplus_low
  mode: single
- alias: "Setze sf_surplus_low zurück, wenn über 15W"
  triggers:
  - trigger: numeric_state
    entity_id: sensor.solarflow_surplus_power
    above: 15
  actions:
    - action: input_boolean.turn_off
      target:
        entity_id: input_boolean.sf_surplus_low
  mode: single
```

Wenn die Differenz über 10 Sekunden unter (hier 15W) liegt, dann wir der Boolean aus Schritt2 ON (wahr). Wenn die Differenz wieder größer ist als 15, dann wird der Boolean wieder auf OFF (falsch) gesetzt.

Und diesen Zustand nutzen wir nun in unserem Template für unseren neuen **Output Home Power Filtered** - Sensor im Schritt 4

**Viertens:**

den neuen abgeleiteten Sensor für `Output Home Power` bauen, in der `template.yaml`

```
  - name: "SF Output Home Power Filtered"
    unique_id: sf_output_home_power_filtered
    unit_of_measurement: "W"
    device_class: power
    state_class: measurement
    state: >-
      {% set pack_state = states('sensor.solarflow_pack_state') | string %}
      {% set output_home = states('sensor.solarflow_output_home_power') | float(default=0)  %}
      {% set surplus_low = states('input_boolean.sf_surplus_low') == 'on' | float(default=0) %}
      {% if surplus_low and pack_state in ['0', '1'] %}
        0
      {% else %}
        {{ output_home  }}
      {% endif %}
```

## Fazit

Wenn der Hub im Modus Standby (0) oder Akku_Laden (1) ist und sich die Differenz zwischen Solar_Input und Output_pack für mindesetsn 10 Sekunden unter 15W bewegt, DANN kann `Output Home Power` auf NULL gesetzt werden. 

Mit zwei Parametern kann man jetzt etwas spielen:
* der Differenzgrenze (hier 15 W) 
* der Zeitgrenze (hier 10 Sekunden)

Muss man das alles machen?

Auf keinen Fall. 😀

Dies ist für die Enthusiasten, die unbedingt ein sauberes Dashboard wollen (aber Lösungsvariante 1 ist da schon sehr nah dran.)

