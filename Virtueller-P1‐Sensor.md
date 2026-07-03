# Virtueller P1-Sensor mit integriertem Sollwert (Home Assistant)

## Problem
1️⃣ Mit Nutzung der Z-HA Integration kann kein Sollwert vorgegeben werden. Z-HA optimiert grundsätzlich auf NULL.

Es gibt Gründe hiervon abzuweichen und das flexibler zu gestalten. Die Lösung ist einen Template-Sensor zu definieren, als Ableitung des **echten P1-Sensors**, der in Z-HA hinterlegt wird.

2️⃣ Der P1 Sensor kann starken Schwankungen unterliegen und die Regelung "herausfordern".

**Lösung:** Statt des echten P1 wird ein virtueller P1 beim Z-HA hinterlegt.

Dieser (neue) virtuelle Sensor dient also als neue **Regelgröße (P1-Sensor)** für eine Regelung, die 
- keinen eigenen Sollwert wie Z-HA unterstützt.
- und den Original-Sensor stark glättet.


## Überblick

Der Sollwert wird direkt im (virtuellen) Sensor berücksichtigt.  Der Sollwert wird als externe Helfer-Entität definiert und eingebunden. Der Sollwert kann damit flexibel von  außen angepasst werden.

Die Regelung „denkt“, sie regelt auf **0 W**, tatsächlich wird jedoch **auf einen beliebigen Sollwert optimiert**.

Gleichzeitig glättet der Sensor den Original-P1 und führt eine anpassbaren Hysterese ein.

**3 in 1 Lösung**

* Sollwertanpassung
* Hystereseanoassung
* Glättung

**Grundidee:**

Regelgröße = Istleistung − Sollwert


![](https://forum.zendure.com/assets/files/2025-12-21/1766309224-489986-image.png)


---

## Eigenschaften

- **Dynamischer Sollwert** . (Helfer: `input_number.regler_sollwert`)
- **Hysterese** zur Schwingungsunterdrückung (Helfer: `input_number.regler_hysterese`)
- **Sprungdetektion** für schnelle Reaktion bei großen Änderungen
- **Glättung** zur Beruhigung des Regelverhaltens bei kleinen Änderungen
- Geeignet für Energie-, PV- und Leistungsregelungen

---

## Funktionsprinzip

1. Istleistung wird gemessen (Shelly Pro 3EM)
2. Sollwert wird aus `input_number.regler_sollwert` gelesen.
3. Differenz `Ist − Soll` wird berechnet
4. Filterlogik (siehe Grafik unten) bestimmt den Wert des virtuellen Sensors
5. Eine Hysterese unterdrückt Rauschen `input_number.regler_hysterese`
6. Die Regelung arbeitet immer auf **virtuelle 0 W**

---

## Vorteile

Vorteile dieses Ansatzes

✔ **Regelung in Z-HA mit konfigurierbarem Sollwert nutzbar**

✔ Ruhiges Regelverhalten

✔ Schutz vor Messrauschen

✔ Anpassbar über wenige Parameter im virtuellen Sensor

---

## Umsetzung und YAML-Definition

Bei der Übernahme der Definition **achtet auf die Sensornamen**, die ggf. im Script zu korrigieren sind, benutzt wird aktuell:
- `sensor.shellypro3em_power_actual_total` (steht für den P1-Sensor/hier Shelly3EMPro), ersetzt hier den Powersensor Eures Smartmeters.
- `input_number.regler_sollwert` (steht für die Helfer-Entität, die vorher exakt so anzulegen und mit einem Wert zu initialisieren ist )
- `input_number.regler_hysterese` (steht für die Helfer-Entität, die vorher exakt so anzulegen und mit einem Wert zu initialisieren ist )
- Die Helfer dienen dazu dem Sollwert und die Hysterese von außen einstellbar zu machen.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/7ee60dc2-8cf2-4088-a2d3-89e19d8fca48" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/e9fc0eb6-ec49-4757-8857-439cbab8001f" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/344a67f6-aed2-40a8-acd7-3134058be26a" />

Helfer legt man an über Einstellungen => Dienste/Geräte => Helfer 
<img width="600" alt="image" src="https://github.com/user-attachments/assets/8d5f7a42-a835-4d81-a21d-cc38264ca2d4" />



Die folgende yaml-Definition wird 
- entweder direkt in die `configuration.yaml` aufgenommen hinter den Bereich `template:` 
- oder als `template.yaml` abgelegt und mit einem template-include-Statement in die `configuration.yaml` integriert. `template: !include_dir_merge_list templates/` (Ich nutze diesen Weg)

[Download P1_Sensor_externer_Sollwert.yaml](https://github.com/surfer1264/Zendure-Stuff/blob/main/yaml/P1_Sensor_externer_Sollwert)

```yaml

- trigger:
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
        {# --- Sollwert --- #}
        {% set soll = states('input_number.regler_sollwert') | float(0) %}
        {% set null_hyst = states('input_number.regler_hysterese') | float(0) %} {# ±15 W Totzone #}

        {% if trigger.from_state is none or trigger.to_state is none %}
          0
        {% else %}
          {# --- Parameter --- #}
          {% set sprung = 30 %}          {# Sprungschwelle #}
          {% set alpha = 0.2 %}          {# Glättung #}

          {# --- Werte --- #}
          {% set ist = trigger.to_state.state | float(0) %}
          {% set neu = ist - soll %}
          {% set alt = this.state | float(0) %}
          {% set diff = neu - alt %}

          {# --- Logik --- #}
          {% if -null_hyst < neu < null_hyst %}
            0
            
          {% elif diff | abs >= sprung %}
            {{ neu | round(1) }}

          {% else %}
            {{ (alt + alpha * diff) | round(1) }}

          {% endif %}
        {% endif %}
```

---
### Logikbescheibung

:one: _Initialisierung_

Wenn kein vorheriger Trigger existiert, liefert der Sensor 0 W.

:two: _Totzone (Hysterese)_

−10 W < Abweichung < +10 W → 0 W

kleine Abweichungen um den Sollwert innerhalb der Hysterese liefert => 0 W

Verhindert Schwingen der Regelung bei kleinen Abweichungen.

:three: _3. Sprungdetektion (große Änderung)_

Bei großen Änderungen (≥ 30 W) wird der aktuelle Wert des P1 (abzüglich Sollwert) direkt übernommen, um träge Reaktionen zu vermeiden.

:four: _Glättung (bei kleinen Änderungen)_

Bei kleinen Änderungen (kleiner 30W) erfolgt eine lineare Glättung und Annährung an den Sollwert:

neuer Wert = alter Wert + α · (neuer − alter)


---

## 📊 Funktionsgrafik

### Logischer Ablauf

```mermaid
flowchart TD
    A[Istleistung<br>Sensor Shelly Pro 3EM] --> B
    S[Sollwert<br>input_number] --> B
    B[Regelabweichung<br>Ist − Soll] --> C{Hysterese ±10 W<br>um Sollwert}
    C -->|Ja| Z[Ausgabe = 0 W]
    C -->|Nein| D{Sprung ≥ 30 W}
    D -->|Ja| E[Direkte Ausgabe]
    D -->|Nein| F[Glättung<br>alpha = 0.2]
    F --> G[virtueller Sensorwert]
    E --> G
    Z --> G
