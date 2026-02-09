## Voraussetzung

- HACS Paket: [custom:button-card](https://github.com/custom-cards/button-card)
- Z-HA Integration mit allen Sensoren der Zendure Systeme und Akkus

## Design

**Laden mit pulsierendem Ladeeefekt (in grün) und Pfeil nach unten**

<img height="222" alt="image" src="https://github.com/user-attachments/assets/1d8c4059-5aa4-4edb-a914-d9903ab7e2ea" />


- 5 Sektoren farblich von rot nach grün
- Rahmen entspricht Ladezustand (von rot nach grün)
- Lade-/Entladeleistung, Soc-Level als Wert
- Status: "Standby", Ladepfeil Ab, Entladepfeil Auf, "n/a" im obersten Segemnt
- pulsierender Rahmen um den Akkukörper (rot: Entladen; grün: Laden, orange: Heizen)
- dynamische Pulsieren, das sich der aktuellen Leistung anpasst
- Zellspannung (min) und Temperatur
- Temperatur-Textfarbe: Rot ab 50°C oder unter 0°C, Orange ab 35°C
- Verwendung der Standardsensoren eines Akkus
- Heizung wird durch oranges Pulsieren und ein Icon im oberen Segment signalisiert.
- nicht verfügbarer Akku wird ausgegraut

**Akku wird gerade beheizt (pulsierend orange mit Feuer Icon)**

<img width="542" height="219" alt="image" src="https://github.com/user-attachments/assets/9c6bb43b-e59a-4617-be43-6378ff865a2a" />


## Custom-Batterie-Card

- Manuelle Card hinzufügen zum Dashboard
- Code einfügen
- **Sensornamen austauschen/anpassen (Zeile 3 bis 11)**
- Labelnamen vergeben
- Fertig
- für mehrere Akkus nebeneinander ist die Querstapel-Card zu benutzen (und dort werden die manuellen Cards hinzugefügt)

Es werden nur die Standardsensoren der Z-HA Integration verwendet

- sensor.AKKU_soc_level (SOC-Level)
- sensor.AKKU_state (Status Akku: 1=Laden, 2=Entladen, 0= Standby)
- sensor.AKKU_power (Lade- oder Entladepower)
- sensor.AKKU_min_vol (kleinste Zellspannung)
- sensor.AKKU_max_vol (größte Zellspannung)
- sensor.AKKU_max_temp (Temperatur des Akkus)
- binary_sensor.[HUB]_heat_state (on: Heizung an, off: Heizung aus)
- label_name: AB2000 (Dein Name)
- max_power: 600 (Lade/Entladeleistung, hierüber wird die Geschwindigkeit des Pulsierens gesteuert, in 4 Stufen,

## Code

https://github.com/surfer1264/Zendure-Stuff/blob/main/Battery_Card/custom-button-card


```
# Konfiguration Start
  soc_sensor: sensor.AKKUSN_soc_level
  state_sensor: sensor.AKKUSN_state
  power_sensor: sensor.AKKUSN_power
  min_vol_sensor: sensor.AKKUSN_min_vol
  max_vol_sensor: sensor.AKKUSN_max_vol
  temp_sensor: sensor.AKKUSN_max_temp
  heat_sensor: binary_sensor.HUBNAME_heat_state
  label_name: AB1000S
  max_power: 600
  battery_width: 65
  power_inside_battery: true
  font_size_header: 16px
  font_size_power: 14px
  font_size_cells: 12px
  cells_display_type: temp
# Konfiguration Ende```
