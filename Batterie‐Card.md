## Voraussetzung

- HACS Paket: [custom:button-card](https://github.com/custom-cards/button-card)
- Z-HA Integration mit allen Sensoren der Zendure Systeme und Akkus

## Design

konfigurierbares Design

- Breite des Akkurahmens
- Höhe des Akkurahmens
- Anzahl der Akkusegmente
- Multi (aber feste) oder einheitliche (aber Dynamische) Farbgebung der Segmente
- Schriftgröße
- freie Platzierung der Lade-/Entladeleistung (2 Optionen), durch Platzierung im oberen Akku-Segment wird die Karte kompakter
- zusätzlich freie Wahl zwischen Akku-Temperatur oder Max.Vol (zusätzlich zu Min-Vol als Standard)
- zwei Farbpaletten zur Auswahl

### Beispiele

<img width="489" height="184" alt="image" src="https://github.com/user-attachments/assets/f66e0e91-bf39-4684-be4c-c89162bc4968" />

<img width="489" height="185" alt="image" src="https://github.com/user-attachments/assets/7b06d84f-d601-4b33-8810-54572851d04f" />

<img width="492" height="208" alt="image" src="https://github.com/user-attachments/assets/8fcadad1-d555-4e1e-b970-1bce0dffe311" />

<img width="486" height="228" alt="image" src="https://github.com/user-attachments/assets/031fa2f7-eff1-4bed-99e5-28f553a8895f" />

<img width="491" height="232" alt="image" src="https://github.com/user-attachments/assets/ce59af2a-afa6-4a03-a28e-f0d7820c799c" />



- **Farbpalette** (zwei zur Auswahl)
<img width="450" alt="image" src="https://github.com/user-attachments/assets/cb71f4d4-9a5c-45a2-b0c4-52dec3a2c709" />


- **Segmentierung** (konfigurierbar)
<img width="450" height="195" alt="image" src="https://github.com/user-attachments/assets/45234681-4586-4da4-8893-791241d62aa4" />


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
- Wattanzeige unterhalb, Temperatur, **10 Segmente**

<img width="450" alt="image" src="https://github.com/user-attachments/assets/5547d2b1-64a2-4afe-8929-4b59255cac87" />


**Akku wird gerade beheizt (pulsierend orange mit Feuer Icon)**

<img width="450" alt="image" src="https://github.com/user-attachments/assets/fa22bdef-c464-485f-8458-1bcf9b2da3c0" />

**die schlanke Variante**

<img width="450" alt="image" src="https://github.com/user-attachments/assets/66215309-0ee8-4339-ac91-6c37664c8f72" />

**4 auf einen Streich**

<img width="450" alt="image" src="https://github.com/user-attachments/assets/76e8d75c-afb7-4e71-b3db-3f2bdbca0558" />


**Akkutemperatur zu hoch**

<img width="450" alt="image" src="https://github.com/user-attachments/assets/5f4e16c9-a56b-4719-b416-5fd9a74570e6" />



### Funktionen
- Sektoren farblich abgesetzt je nach gewählter Farbpalette, oder einheitlich je nach Ladezustand (konfigurierbar)
- Rahmen entspricht Ladezustand (je nach gewählter Farbpalette)
- Anzeige Soc-Level
- Anzeige Lade-/Entladeleistung (kompakt: wahlweise im ersten Segment oder unterhalb des Akkukörpers)
- Anzeige Akku-Status: "Standby", ⬇️ , ⬆️ , "n/a" im obersten Segment
- Anzeige Akku-Status: pulsierender Rahmen um den Akkukörper (rot: Entladen; grün: Laden, orange: Heizen)
- dynamische Pulsieren, das sich der aktuellen Leistung anpasst (kleine Leistung langsam, große Leistung schnell)
- Anzeige Zellspannung (min) und wahlweise Zellspannung (max) oder Akku-Temperatur
- Warnung: Temperatur-Textfarbe: rot ab 50°C oder unter 0°C, orange ab 35°C
- Anzeige Status Akkuheizung: wird durch oranges Pulsieren und ein Icon im oberen Segment signalisiert.
- nicht verfügbarer Akku wird ausgegraut
- **Schriftgrößen, Farbdynamik, Farbpalette, Aussehen (Breite/Kompaktheit) konfigurierbar**
- **Konfigurationsblock** am  Anfang des Codeblocks und damit **easy to use**


## Einrichtung der Custom-Batterie-Card

- **Manuelle Card hinzufügen** zum Dashboard
- Code einfügen
- Konfiguration (siehe unten) vornehmen
- Fertig
- für mehrere Akkus nebeneinander ist die Stapel/Querstapel-Card zu benutzen (dort werden die **manuellen Cards** hinzugefügt)

### Code

https://github.com/surfer1264/Zendure-Stuff/blob/main/Battery_Card/custom-battery-card


### Konfiguration

#### 🔋 Dokumentation: Custom Battery Card 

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
| Variable | Beschreibung | Optionen; Fettdruck = Default |
| :--- | :--- | :--- |
| **label_name** | Anzeigename im Kopf der Karte | Text (z.B. AB2000) |
| **max_power** | Referenz für maximale Animationsgeschwindigkeit | Zahl (z.B. 600) |
| **battery_width** | Breite des Akkukörpers | Pixel (z.B. **63**) |
| **battery_height** | Höhe des Akkukörpers | Pixel (z.B. **100**) |
| **segment_count** | Anzahl Akkusegmente |Anzahl (z.B. **10**)|
| **power_inside_battery** | Watt-Anzeige innerhalb der Batterie | true / **false**|
| **cells_display_type** | Wert im Fußbereich | vol (Spannung) / **temp** (Temperatur) |
| **battery_color_mode** | Farbmodus der Segmente | dynamic (einheitlich) / **multi** (bunt) |
| **color_scheme** | Farbpalette für Segmente |ocean / **classic**|

#### ✍️ Schriftgrößen
- **font_size_header**: Titel & SoC % (Standard: **16px**)
- **font_size_power**: Watt-Anzeige (Standard: **14px**)
- **font_size_cells**: Fußzeile Volt/Temp (Standard: **12px**)

---

### ⚡ Logik & Funktionen

#### Farbmodi (`battery_color_mode`)
- **dynamic**: Alle gefüllten Segmente haben die gleiche Farbe. Die Farbe ändert sich mit dem SoC (je nach Farbpalette).
- **multi**: Jedes Segment hat eine feste Farbe (je nach Farbpalette).

#### Animations-Logik
Die Karte nutzt einen "Glow-Effekt" (Pulsieren), der signalisiert, dass Energie fließt:
* **Laden**: Grünes Leuchten, Icon: `mdi:chevron-double-down`.
* **Entladen**: Rotes Leuchten, Icon: `mdi:chevron-double-up`.
* **Heizen**: Oranges Leuchten, Icon: `mdi:fire`.
* **Geschwindigkeit**: Die Pulsfrequenz erhöht sich automatisch, wenn die Leistung (Watt) steigt.

#### Automatische Höhenanpassung
Die Karte berechnet ihre Gesamthöhe selbstständig: `Akkuhöhe (battery_height) + Puffer (ca. 65px)`. So bleiben die Proportionen immer gewahrt.

---

### 📝 Pflegehinweise
* **Sensoren**: Beim Austausch von Hardware müssen nur die Sensor-IDs im `variables`-Block angepasst werden.
* **Icons**: Es werden Standard Material Design Icons (MDI) verwendet.


## Beispiele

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
  battery_height: 100 #Pixel
  segment_count: 1 # nur ein Akkusegment
  power_inside_battery: true # Poweranzeige im oberen Zellsegement
  cells_display_type: vol # Anzeige der max.Vol (statt Temp)
  battery_color_mode: dynamic # alle Segemente mit gleicher Farbe abhängig von SoC Level
  color_scheme: ocean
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
  battery_height: 110 # Pixel
  segment_count: 10 # 1ß Akkusegmente
  power_inside_battery: false # Poweranzeige unterhalb des Akkukörpers anzeigen (eigene Zeile)
  cells_display_type: temp # Akkutemp anzeigen statt max.Vol
  battery_color_mode: multi # jedes Segment mit eigener Farbe 
  color_scheme: classic
  font_size_header: 12px # kleine Schrift
  font_size_power: 10px # kleine Schrift
  font_size_cells: 10px # kleine Schrift
# Konfiguration Ende
```


---

# 🛠 Technische Dokumentation: Custom Battery Card

Diese Dokumentation beschreibt die technische Struktur und die Logik-Module der `custom:button-card` zur Visualisierung von Batteriespeichern in Home Assistant.

## Einleitung

Die Karte nutzt JavaScript (JSTemplate) innerhalb von YAML, um Zustände in Echtzeit zu berechnen.

### 🧱 Grid-System

Das Layout wird über ein CSS-Grid gesteuert, das sich dynamisch an die Konfiguration anpasst:

* **Bereich `header**`: Fixiert auf 16px Höhe. Enthält Name und SoC.
* **Bereich `batt**`: Flexibler Bereich (auto). Beherbergt den SVG-ähnlichen Akkukörper.
* **Bereich `power**`: Optionaler Bereich (20px), nur sichtbar wenn `power_inside_battery: false`.
* **Bereich `cells**`: Fußzeile (16px) für technische Parameter.

---

## Variablen-Schnittstelle (API)

Die Steuerung erfolgt über den `variables:`-Block. Dies ermöglicht die Wiederverwendung der Karte für mehrere Akkus durch einfaches Kopieren des Codes und Ändern der Variablen.

| Gruppe | Variable | Typ | Funktion |
| --- | --- | --- | --- |
| **Data** | `soc_sensor` | Entity ID | Basis-Entity für den Ladestand |
|  | `state_sensor` | Entity ID | Status-Flag (Laden/Entladen/Standby) |
| **Design** | `battery_height` | Integer | Definiert die vertikale Streckung in Pixeln |
|  | `battery_color_mode` | String | `dynamic` (SoC-abhängig) vs. `multi` (Segment-fest) |
| **Logic** | `max_power` | Integer | Skalierungswert für die Animations-Frequenz |

---

## Logik-Module

### 🔋 Akku-Visualisierung (`batt: |`)

Der Akkukörper wird nicht über ein Bild, sondern über verschachtelte HTML-Container gerendert:

1. **Batterie-Kopf:** Ein kleiner `div` mit abgerundeten Ecken oben.
2. **Hauptkörper:** Ein Container mit `border` und `animation` (Box-Shadow-Glow).
3. **Segmente:** Ein Array mit 5 Elementen (`Array.from({length: 5})`). Jedes Segment berechnet seinen Füllstand (`sFill`) basierend auf dem SoC:
* 



### 🏎 Animations-Engine

Die Frequenz des Pulsierens wird dynamisch über die Variable `pulseSpeed` berechnet:

* **Hohe Last (>75% von `max_power`):** 0.6s (sehr schnell)
* **Mittlere Last (>50%):** 1.0s
* **Niedrige Last (>25%):** 1.8s
* **Erhaltung/Standby:** 2.5s - 3.0s

### 🌈 Farb-Logik

Die Karte nutzt ein Array `bColors = ['#ff0000', '#ff7f00', '#ffd600', '#c6ff00', '#00c853']`.

* Im Modus `multi` wird jedem Index `i` fest eine Farbe zugewiesen.
* Im Modus `dynamic` wird über `Math.min(Math.floor(socVal / 20), 4)` die aktuelle SoC-Farbe auf alle Segmente angewendet.

---

## CSS-Animationen (@keyframes)

Die Karte implementiert drei hardwarebeschleunigte Animationen für visuelles Feedback:

* `batt-pulse-green`: Aktives Laden.
* `batt-pulse-red`: Aktives Entladen.
* `batt-pulse-heat`: Heizungsmodus aktiv (priorisiert vor Laden/Entladen).

---

## Wartung & Fehlerbehebung

* **Höhenanpassung:** Die `height` der `card` berechnet sich per JS: `parseInt(variables.battery_height) + 65px`. Bei Überlagerungen im Dashboard sollte dieser Pufferwert geprüft werden.
* **Icon-Rendering:** Die Symbole für Laden/Entladen nutzen `mdi:chevron-double-up/down`. Die Größe ist auf `15px` fixiert.

---
