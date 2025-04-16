Bypass ist gesetzt, wenn `electriclevel `== 100% und der Status des Hubs im Standby steht (`packstate `== ß) 
Dr folgende Sensor bildet das exakt ab und kann damit in Automatisierungen verwendet werden:

Der Sensor ist 1 (Bypass aktiv) oder 0 (Bypass nicht aktiv)

```
  - name: "SF Bypass"
    unique_id: sf_bypass
    device_class: enum
    state: >-
      {% set electriclevel = states('sensor.solarflow_electric_level') | int(0) %}
      {% set pack_state = states('sensor.solarflow_pack_state') | string %}
      {% if electriclevel == 100 and pack_state == '0' %}
        1
      {% else %}
        0
      {% endif %}
```