# Effizienzbetrachtung der Hubs - ein Ansatz

Die **zentrale Frage** ist:

Wieviel der eingefangenen Solar PV-Energie landet in meinem Haushalt (AC-Energie).

**Systemwirkungsgrad** = ac / pv

- ac = Einspeiseenergie (Wh) - bei mir eine Shelly-Actor, der direkt die Energie am WR-Ausgang misst 
- pv = PV-Energie der Module - ein Wert aus der Z-HA Integration, die der Hub liefert

Da man den Akku mit berücksichtigen muss:

Systemwirkungsgrad = ac / (pv + entladen - laden)

- laden = Lade-Energie - ein Wert aus der Z-HA Integration, die der Hub liefert
- entladen = Entlade-Energie - ein Wert aus der Z-HA Integration, die der Hub liefert

Diese Methode funktioniert zur Tag- und Nachtzeit.

Es werden Energiewerte benutzt (Wh), keine Powerwerte (W). Letzteres sind nur Momentanwerte und lassen keine zeitliche Betrachtung zu.


<img width="588" alt="image" src="https://github.com/user-attachments/assets/012d46c3-21b2-445f-873c-9cd3b1ae299e" />



# Umsetzung

Für die Umsetzung braucht man diverse Entitäten:

- 1️⃣ Wir benötigen eine zeitliche Abgrenzung der Energiewerte (Stunde, Tag, Monat....). Home Assistent bietet hierfür sogenannte **Verbrauchssensoren** (utility-meter) an, die diese Abgrenzung ermöglichen.

- 2️⃣  Auf Basis dieser Verbrauchssensoren lassen sich die Wirkungsgrade berechnen. Hierfür verwenden wir klassische Template-Sensoren.

- 3️⃣ Für die Darstellung in entsprechenden Diagrammen benötigt man weitere Sensoren, die die jeweiligen Stunden, Tageswerte als **finale Werte** aufnehmen. Das sind ebenfalls Template-Sensoren auf Triggerbasis.


## Verbrauchssensoren

[utility.yaml](https://github.com/surfer1264/Zendure-Stuff/blob/main/archiv/ha/effizienz/utility.yaml)

- Die Datei `utility.yaml` im Konfigurationsverzeichnis anlegen.
- Einen Eintrag in der `configuration.yaml` erstellen mit  `utility_meter: !include utility.yaml`

Ein Beispieleintrag in der utiliy.yaml

Ein Stunden-Verbrauchs-Sensor
```
sf_akku_laden_hourly:
  unique_id: sf_akku_laden_hourly
  source: sensor.solarherwegh_aggr_charge_total #Sensorname ändern
  name: Hourly Charging Energy
  cycle: hourly
```

Die utility.yaml enthält die Energie-Verbrauchssensoren für 

- Akku laden (DC; Zendure
- Akku Entladen (DC, Zendure)
- PV Input (DC, Zendure)
- Output Home (DC, Zendure)
- Einspeisung Home (AC, Shelly)

je
- Stunde
- Tag 
- Monat

**Wichtig:** Hier müssen definitiv die Sensornamen Eurer Konfiguration entsprechend angepasst werden!! Die Stelle ist oben gekennzeichnet mit `#Sensorname ändern`

**Wichtig:** Die Verbrauchssensoren werden an den Zeitgrenzen zurückgesetzt auf Null, automatisch. Das ist das Wesen dieser Verbrauchssensoren.

## Wirkungsgrad-Entitäten

Aus den Verbrauchssensoren werden die Wirkungsgrad-Sensoren errechnet/abgeleitet. (Template Sensoren)

[template.yaml](https://github.com/surfer1264/Zendure-Stuff/blob/main/archiv/ha/effizienz/template.yaml)

- Die Datei `template.yaml` im Konfigurationsverzeichnis anlegen.
- Einen Eintrag in der `configuration.yaml` erstellen mit  `template: !include template.yaml`

Ein Beispieleintrag in der template.yaml

_**Systemwirkungsgrad Stunde**_, Anpassungen sind eigentlich nicht erforderlich, da dieser Sensor sich ausschließlich auf die zuvor definierten Verbrauchssensoren bezieht. Trotzdem bitte die Namensgebung kontrollieren. (Manchmal ist mir die Vergabe der Sensornamen ein Rätsel)

```
    - name: "Solarflow PV→AC Systemwirkungsgrad Hour"
      unique_id: sf_pv_ac_system_wirkungsgrad_hourly
      unit_of_measurement: "%"
      state: >
        {% set laden = states('sensor.hourly_charging_energy')|float(0)|round(2) %}
        {% set entladen = states('sensor.hourly_discharging_energy')|float(0)|round(2) %}  
        {% set pv = states('sensor.hourly_solarpower_energy')|float(0)|round(2) %}
        {% set ac = states('sensor.hourly_ac_power_home_energy')|float(0)|round(2) %}
        {% set input = (pv + entladen - laden)|float(0) %}
        {% if (input > 0) %}
          {{ (ac / input * 100) | round(1) }}
        {% else %}
          0
        {% endif %}
```

Angelegt werden hier zwei Sensoren:

- AC/DC Wirkungsgrad (AC Eingang / DC-Ausgang), beinhaltet die WR-Effiziemz
- AC/PV Systemwirkungsgrad 

für jeweils 
- Stunde
- Tag
- Monat

**Wichtig:** Da die Verbrauchssensoren an den Zeitgrenzen (Stunde, Tag, Monat) zurückgesetzt werden, starten auch die Wirkungsgradsensoren wieder bei NULL nach dem Start einer Stunde, Tages, Monats.

## Darstellungs-Entitäten (Verlaufsgrafiken)

Durch das Zurücksetzen der Wirkungsgrad-Sensoren muss man VOR dem Reset die Werte "retten".

In der obigen template.yaml sind daher vier weitere Sensoren enthalten, die

- den ac-Einspeiswert 
- den Systemwirkungsgrad

an den jeweiligen Zeitgrenzen (Stunde, Tag) speichern.

Anpassungen sind eigentlich nicht erforderlich, da dieser Sensor sich ausschließlich auf die zuvor definierten Wirkungsgradsensoren bezieht. Trotzdem bitte die Namensgebung kontrollieren. (Manchmal ist mir die Vergabe der Sensornamen ein Rätsel)


Beispiel:

```
# Sensoren für Scatter Chart Diagramme
- trigger:
  - platform: time_pattern
    minutes: 59
  sensor:
    - name: "Solarflow Stundendaten"
      unique_id: sf_pv_ac_system_wirkungsgrad_hourly_scatter
      unit_of_measurement: "%"
      state_class: measurement
      state: >
        {{ states('sensor.solarflow_pv_ac_systemwirkungsgrad_hour') | float(0) }}
```

Kurz vor Ablauf der Stunde wird hier der Systemwirkungsgrad (Stunde) in dem neuen Sensor "Solarflow Stundendaten" gespeichert.


## Darstellung

[Dashboard](https://github.com/surfer1264/Zendure-Stuff/blob/main/archiv/ha/effizienz/dashboard1)

Fügt den Dashboard Code in eine neue Dashboard Datei ein. Bis auf das Gauge Diagramm links unten sollte nicht viel anzupassen sein.

Für das Dashboard nutze ich folgende HACS-Pakete

- Gauge Card Pro (Gauge links unten)
- apexcharts-card (die beiden Grafiken) 
- iOS Themes - Dark Mode and Light Mode (Background)

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/cf0a4deb-5b1f-47f0-89d2-ebda22aba5d6" />



  