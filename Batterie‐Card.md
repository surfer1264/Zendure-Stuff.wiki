## Voraussetzung

- HACS Paket: [custom:button-card](https://github.com/custom-cards/button-card)
- Z-HA Integration mit allen Sensoren der Zendure Systeme und Akkus

## Design

konfigurierbares Design

- Breite des Akkurahmens
- Höhe des Akkurahmens
- Multi (aber feste) oder einheitliche (aber dynamische) Farbgebung der Segmente
- Schriftgröße
- freie Platzierung der Lade-/Entladeleistung (2 Optionen), durch Platzierung im oberen Akku-Segment wird die Karte kompakter
- zusätzlich freie Wahl zwischen Akku-Temperatur oder Max.Vol (zusätzlich zu Min-Vol als Standard)

### Beispiele

- **Laden mit pulsierendem Ladeeefekt (in grün) und Pfeil nach unten**
- Wattanzeige unterhalb und Temperatur

<img width ="450" alt="image" src="https://github.com/user-attachments/assets/f5cb67e0-2691-4eb5-b7b1-1884183a7097" />

- **Laden mit pulsierendem Ladeeefekt (in grün) und Pfeil nach unten**
- Wattanzeige oberhalb und Temperatur

<img width="450" height="199" alt="image" src="https://github.com/user-attachments/assets/ff8924db-cd92-4aa2-b922-74c6892ae299" />

- **Laden mit pulsierendem Ladeeefekt (in grün) und Pfeil nach unten**
- Wattanzeige oberhalb und max.Zellspannung
- **links: multi-Farbgebung, rechts: dynamische Farbgebung**
- **Multi** bedeutet: jedes Segmente hat immer die gleiche Farbe, jedes Segment aber eine andere.
- **Dynamik** bedeutet: alle Segemente haben die gleiche Farbe aber in Abhängigkeit vom SoC-Level (dynamisch)


<img width="450" alt="image" src="https://github.com/user-attachments/assets/7144762a-548d-4478-affb-ab4e51de991f" />

- **Entladen mit pulsierendem Ladeeefekt (in rot) und Pfeil nach oben**
- Wattanzeige oberhalb und Temperatur

<img width="450" alt="image" src="https://github.com/user-attachments/assets/91abdaaf-befc-476e-b357-16ed65164817" />


**Akku wird gerade beheizt (pulsierend orange mit Feuer Icon)**

<img width="450" alt="image" src="https://github.com/user-attachments/assets/fa22bdef-c464-485f-8458-1bcf9b2da3c0" />

**die schlanke Variante**

<img width="450" alt="image" src="https://github.com/user-attachments/assets/66215309-0ee8-4339-ac91-6c37664c8f72" />

**4 auf einen Streich**

<img width="450" alt="image" src="https://github.com/user-attachments/assets/76e8d75c-afb7-4e71-b3db-3f2bdbca0558" />


**Akkutemperatur zu hoch**

<img width="450" alt="image" src="https://github.com/user-attachments/assets/5f4e16c9-a56b-4719-b416-5fd9a74570e6" />



### Funktionen
- 5 Sektoren farblich von rot nach grün, oder einheitlich je nach Ladezustand
- Rahmen entspricht Ladezustand (von rot nach grün)
- Anzeige Soc-Level
- Anzeige Lade-/Entladeleistung (kompakt: wahlweise im ersten Segment oder unterhalb des Akkukörpers)
- Anzeige Akku-Status: "Standby", ⬇️ , ⬆️ , "n/a" im obersten Segment
- Anzeige Akku-Status: pulsierender Rahmen um den Akkukörper (rot: Entladen; grün: Laden, orange: Heizen)
- dynamische Pulsieren, das sich der aktuellen Leistung anpasst (kleine Leistung langsam, große Leistung schnell)
- Anzeige Zellspannung (min) und wahlweise Zellspannung (max) oder Akku-Temperatur
- Warnung: Temperatur-Textfarbe: rot ab 50°C oder unter 0°C, orange ab 35°C
- Anzeige Status Akkuheizung: wird durch oranges Pulsieren und ein Icon im oberen Segment signalisiert.
- nicht verfügbarer Akku wird ausgegraut
- **Schriftgrößen, Farbdynamik, Aussehen (Breite/Kompaktheit) konfigurierbar**
- **Konfigurationsblock** am  Anfang des Codeblocks und damit **easy to use**


## Einrichtung der Custom-Batterie-Card

- **Manuelle Card hinzufügen** zum Dashboard
- Code einfügen
- Konfiguration (siehe unten) vornehmen
- Fertig
- für mehrere Akkus nebeneinander ist die Stapel/Querstapel-Card zu benutzen (dort werden die **manuellen Cards** hinzugefügt)

### Konfiguration

#### 🔋 Dokumentation: Custom Battery Card (AB2000)

Diese Karte visualisiert einen Batteriespeicher basierend auf der `custom:button-card`. Sie bietet eine dynamische Füllstandsanzeige, Leistungsfluss-Animationen und die Überwachung von Zellspannung sowie Temperatur.

#### 🛠 Konfiguration (Variables)

Alle Einstellungen werden im Block `variables` vorgenommen. Dies ermöglicht eine schnelle Pflege, ohne den Programmcode der Karte zu verändern.

#### 📡 Sensoren (Entitäten)
| Variable | Beschreibung | Zendure Sensor |
| :--- | :--- | :--- |
| **soc_sensor** | Ladestand in Prozent (%) | sensor.AKKUSN_soc_level
| **state_sensor** | Status (1=Laden, 2=Entladen, 3=Standby) | sensor.AKKUSN_state
| **power_sensor** | Aktuelle Leistung in Watt (W) | sensor.AKKUSN_power
| **min_vol_sensor** | Niedrigste Zellspannung (V) | sensor.AKKUSN_min_vol
| **max_vol_sensor** | Höchste Zellspannung (V) | sensor.AKKUSN_max_vol
| **temp_sensor** | Batterietemperatur (°C) | sensor.AKKUSN_max_temp
| **heat_sensor** | Status der Heizung (on/off) | binary_sensor.HUBNAME_heat_state

#### 🎨 Design-Einstellungen
| Variable | Beschreibung | Optionen |
| :--- | :--- | :--- |
| **label_name** | Anzeigename im Kopf der Karte | Text (z.B. AB2000) |
| **max_power** | Referenz für maximale Animationsgeschwindigkeit | Zahl (z.B. 600) |
| **battery_width** | Breite des Akkukörpers | Pixel (z.B. 65) |
| **battery_height** | Höhe des Akkukörpers | Pixel (z.B. 100) |
| **power_inside_battery** | Watt-Anzeige innerhalb der Batterie | true / false |
| **cells_display_type** | Wert im Fußbereich | vol (Spannung) / temp (Temperatur) |
| **battery_color_mode** | Farbmodus der Segmente | dynamic (einheitlich) / multi (bunt) |

#### ✍️ Schriftgrößen
* **font_size_header**: Titel & SoC % (Standard: 16px)
* **font_size_power**: Watt-Anzeige (Standard: 14px)
* **font_size_cells**: Fußzeile Volt/Temp (Standard: 12px)

---

### ⚡ Logik & Funktionen

#### 1. Farbmodi (`battery_color_mode`)
* **dynamic**: Alle gefüllten Segmente haben die gleiche Farbe. Die Farbe ändert sich mit dem SoC (Rot bei leerem Akku, Grün bei vollem Akku).
* **multi**: Jedes Segment hat eine feste Farbe (Stufen: Rot, Orange, Gelb, Hellgrün, Dunkelgrün).

#### 2. Animations-Logik
Die Karte nutzt einen "Glow-Effekt" (Pulsieren), der signalisiert, dass Energie fließt:
* **Laden**: Grünes Leuchten, Icon: `mdi:chevron-double-down`.
* **Entladen**: Rotes Leuchten, Icon: `mdi:chevron-double-up`.
* **Heizen**: Oranges Leuchten, Icon: `mdi:fire`.
* **Geschwindigkeit**: Die Pulsfrequenz erhöht sich automatisch, wenn die Leistung (Watt) steigt.

#### 3. Automatische Höhenanpassung
Die Karte berechnet ihre Gesamthöhe selbstständig: `Akkuhöhe (battery_height) + Puffer (ca. 65px)`. So bleiben die Proportionen immer gewahrt.

---

### 📝 Pflegehinweise
* **Sensoren**: Beim Austausch von Hardware müssen nur die Sensor-IDs im `variables`-Block angepasst werden.
* **Icons**: Es werden Standard Material Design Icons (MDI) verwendet.


## Code

https://github.com/surfer1264/Zendure-Stuff/blob/main/Battery_Card/custom-button-card

Nach der Übernahme ist der Konfigurationsblock, anzupassen

Beispiel 1:

```
# Konfiguration Start
variables:
  soc_sensor: sensor.AKKUSN_soc_level
  state_sensor: sensor.AKKUSN_state
  power_sensor: sensor.AKKUSN_power
  min_vol_sensor: sensor.AKKUSN_min_vol
  max_vol_sensor: sensor.AKKUSN_max_vol
  temp_sensor: sensor.AKKUSN_max_temp
  heat_sensor: binary_sensor.HUBNAME_heat_state
  label_name: AB2000
  max_power: 600
  battery_width: 70 # besonders breit
  battery_height: 100
  power_inside_battery: true # Poweranzeige im oberen Zellsegement
  cells_display_type: vol # Anzeige der max.Vol (statt Temp)
  battery_color_mode: dynamic # alle Segemente mit gleicher Farbe abhängig von SoC Level
  font_size_header: 16px # große Schrift
  font_size_power: 13px
  font_size_cells: 12px
# Konfiguration Ende
```


Beispiel 2:

```
# Konfiguration Start
variables:
  soc_sensor: sensor.AKKUSN_soc_level
  state_sensor: sensor.AKKUSN_state
  power_sensor: sensor.AKKUSN_power
  min_vol_sensor: sensor.AKKUSN_min_vol
  max_vol_sensor: sensor.AKKUSN_max_vol
  temp_sensor: sensor.AKKUSN_max_temp
  heat_sensor: binary_sensor.HUBNAME_heat_state
  label_name: AB2000
  max_power: 600
  battery_width: 50 # schlanker
  battery_height: 100
  power_inside_battery: false # Poweranzeige unterhalb des Akkukörpers anzeigen (eigene Zeile)
  cells_display_type: temp # Akkutemp anzeigen statt max.Vol
  battery_color_mode: multi # jedes Segment mit eigener Farbe 
  font_size_header: 12px # kleine Schrift
  font_size_power: 10px # kleine Schrift
  font_size_cells: 10px # kleine Schrift
# Konfiguration Ende```

