# Virtueller P1-Sensor mit integriertem Sollwert (Home Assistant)

## Überblick

Dieser virtuelle Sensor dient als **Regelgröße (P1-Sensor)** für eine Regelung,
die **keinen eigenen Sollwert** unterstützt.

Der Sollwert wird direkt im Sensor berücksichtigt.  
Die Regelung „denkt“, sie regelt auf **0 W**, tatsächlich wird jedoch a**uf einen**
**beliebigen Sollwert optimiert**.

**Grundidee:**

Regelgröße = Istleistung − Sollwert

---

## Eigenschaften

- Dynamischer Sollwert über `input_number`
- Totzone (Hysterese) zur Schwingungsunterdrückung
- Sprungdetektion für schnelle Reaktion
- Glättung zur Beruhigung des Regelverhaltens
- Geeignet für Energie-, PV- und Leistungsregelungen

---

## Funktionsprinzip

1. Istleistung wird gemessen (Shelly Pro 3EM)
2. Sollwert wird aus `input_number.regler_sollwert` gelesen. Diese input_number ist als Helfer anzulegen in HA.
3. Differenz `Ist − Soll` wird berechnet
4. Filterlogik bestimmt den ausgegebenen Wert
5. Die Regelung arbeitet immer auf **0 W**

---

## Sensorwert-Interpretation

| Sensorwert | Bedeutung |
|-----------|-----------|
| `0 W` | Sollwert erreicht |
| `< 0 W` | Leistung zu niedrig |
| `> 0 W` | Leistung zu hoch |

---

## YAML-Definition

```yaml
trigger:
  - platform: state
    entity_id: sensor.shellypro3em_power_actual_total
    for:
      seconds: 3

sensor:
  - name: "P1-Sensor Virtuell"
    unique_id: shellypro3em_p1_virtual_power
    unit_of_measurement: "W"
    device_class: power
    state_class: measurement
    state: >
      {% set soll = states('input_number.regler_sollwert') | float(0) %}

      {% if trigger.from_state is none or trigger.to_state is none %}
        0
      {% else %}
        {% set null_hyst = 10 %}
        {% set sprung = 30 %}
        {% set alpha = 0.2 %}

        {% set ist = trigger.to_state.state | float(0) %}
        {% set neu = ist - soll %}
        {% set alt = this.state | float(0) %}
        {% set diff = neu - alt %}

        {% if -null_hyst < neu < null_hyst %}
          0
        {% elif diff | abs >= sprung %}
          {{ neu | round(1) }}
        {% else %}
          {{ (alt + alpha * diff) | round(1) }}
        {% endif %}
      {% endif %}
