**Output Home Power** wird auch nicht sauber genullt

Im Vergleich zu den beiden Akkusensoren lässt sich hier nicht ganz easy anhand von Pack_State der Null-Zustand ableiten, denn auch im Standby produzieren die Panels weiter und schieben im Zweifel Energie ins Haus.

Wann kann OutputHomePower NULL werden?
* wenn der Hub im Standby ist oder nur den Akku lädt (also pack_state in [0,1]) 

und
* wenn die Differenz aus solar_input_power und output_pack_power kleiner ist als der geringste Einspeisewert des Hubs. Beim SF1200 sind das 30W

dann
* kann es keine **Output Home Power** geben.

der template Sensor sieht dann so aus:
´´´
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
´´´




- name: "SF Output Home Power Filtered" => abgeleitet von "SF Output Home Power"
