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
- Schriftfarbe
- freie Platzierung der Lade-/Entladeleistung (2 Optionen), durch Platzierung im oberen Akku-Segment wird die Karte kompakter
- zusätzlich freie Wahl zwischen Akku-Temperatur oder Max.Vol (zusätzlich zu Min-Vol als Standard)
- vier Farbpaletten zur Auswahl (classic, ocean, desert, ios)

### Beispiele

Achtung: die Werte (z.B. Soc) sind hier nur Testwerte und nicht synchron mit der Anzeige

<img width="450" alt="image" src="https://github.com/user-attachments/assets/5802203d-bd87-4c6a-8b54-7eef1d3aa980" />

<img width="450" alt="image" src="https://github.com/user-attachments/assets/f66e0e91-bf39-4684-be4c-c89162bc4968" />

<img width="450" alt="image" src="https://github.com/user-attachments/assets/7b06d84f-d601-4b33-8810-54572851d04f" />

<img width="450" alt="image" src="https://github.com/user-attachments/assets/55b5cb21-b0ee-441b-a497-8f6379dbe1d8" />

<img width="450" alt="image" src="https://github.com/user-attachments/assets/950f98f5-4380-42a2-bb80-8a6193680bca" />

<img width="450" alt="image" src="https://github.com/user-attachments/assets/ce59af2a-afa6-4a03-a28e-f0d7820c799c" />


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
| Variable | Beschreibung | Optionen; Fettdruck = default |
| :--- | :--- | :--- |
| **label_name** | Anzeigename im Kopf der Karte | Text (z.B. AB2000) |
| **max_power** | Referenz für maximale Animationsgeschwindigkeit | Zahl (z.B. 600) |
| **battery_width** | Breite des Akkukörpers | Pixel (default **65**) |
| **battery_height** | Höhe des Akkukörpers | Pixel (default **110**) |
| **segment_count** | Anzahl Akkusegmente |Anzahl (default **10**)|
| **power_inside_battery** | Watt-Anzeige innerhalb der Batterie | true / **false** (default)|
| **font_color_power** | Farbe der Poweranzeige | white; **#e6e6e6** (default]; lightblue, green, yellow, #ffffff, usw., use [FarbCodes](https://austingil.com/css-named-colors/) |
| **cells_display_type** | Wert im Fußbereich | vol (min.Vol, Spannung) / **temp** (Temperatur, default) |
| **battery_color_mode** | Farbmodus der Segmente | dynamic (einheitlich) / **multi** (bunt, default) |
| **color_scheme** | Farbpalette für Segmente |ios / ocean / desert / **classic** (default)|

#### ✍️ Schriftgrößen
- **font_size_header**: Titel & SoC % (Standard: **16px**)
- **font_size_power**: Watt-Anzeige (Standard: **14px**)
- **font_size_cells**: Fußzeile Volt/Temp (Standard: **12px**)

---

### ⚡ Logik & Funktionen

#### Farbmodi (`battery_color_mode`)
- **dynamic**: Alle gefüllten Segmente haben die gleiche Farbe. Die Farbe ändert sich mit dem SoC (je nach Farbpalette).
- **multi**: Jedes Segment hat eine feste Farbe (je nach Farbpalette).

#### Farbpaletten (`color_scheme`)
- **classic** (default)
- **ocean**
- **desert**
- **ios** für das "ios-dark-mode-blue-red"-Background Theme 

Je nach Palette und bei Einstellung `power_inside_battery: true` kann die Wattanzeige mit der Defaultfarbe nicht gut sichtbar sein. Daher wählt mit `font_color_power` die richtige Farbe aus den [FarbCodes](https://austingil.com/css-named-colors/) aus. Default ist **#e6e6e6** $\Large\color{#e6e6e6}{\blacksquare}$

#### Animations-Logik
Die Karte nutzt einen "Glow-Effekt" (Pulsieren), der signalisiert, dass Energie fließt:
* **Laden**: Grünes Leuchten, Icon: `mdi:chevron-double-down`.
* **Entladen**: Rotes Leuchten, Icon: `mdi:chevron-double-up`.
* **Heizen**: Oranges Leuchten, Icon: `mdi:fire`.
* **Geschwindigkeit**: Die Pulsfrequenz erhöht sich automatisch, wenn die Leistung (Watt) steigt.

#### Automatische Höhenanpassung
Die Karte berechnet ihre Gesamthöhe selbstständig: `Akkuhöhe (battery_height) + Puffer (ca. 65px)`. So bleiben die Proportionen immer gewahrt.

---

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
  segment_count: 1 # nur ein Akkusegment (1 nur sinnvoll mit dynamic color_mode)
  power_inside_battery: true # Poweranzeige im oberen Zellsegement
  font_color_power: white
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
  segment_count: 10 # 10 Akkusegmente
  power_inside_battery: false # Poweranzeige unterhalb des Akkukörpers anzeigen (eigene Zeile)
  font_color_power: yellow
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

### Steuerung über Variablen-Schnittstelle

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
3. **Segmente:** Ein Array mit `segCount` Elementen `{Array.from({length: segCount}`. Jedes Segment berechnet seinen Füllstand (`sFill`) basierend auf dem SoC.


### 🏎 Animations-Engine

Die Frequenz des Pulsierens wird dynamisch über die Variable `pulseSpeed` berechnet:

Default: max_power = 600

* **Hohe Last (>75% von `max_power`):** 0.6s (sehr schnell) (>400W)
* **Mittlere Last (>50%):** 1.0s (>300W)
* **Niedrige Last (>25%):** 1.8s (>150W)
* **(>20W)**: 2.5s
* **Erhaltung/Standby:** kein Pulsieren

### 🌈 Farb-Logik

Die Karte nutzt ein Array `bColors` (zwei Paletten stehen zur Auswahl):
- classicPal = ['#8b0000', '#ff0000', '#ff4500', '#ff8c00', '#ffd700', '#d4ff00', '#99ff00', '#44ff44', '#00cd00', '#018c01'];
- oceanPal = ['#1a237e', '#283593', '#0277bd', '#00838f', '#0097a7', '#00bfa5', '#00c853', '#64dd17', '#76ff03', '#b2ff59'];
- desertPal = ['#3E2723', '#5D3A1A', '#704214', '#8B5A2B', '#A67B5B', '#C19A6B', '#D2B48C', '#EEDC9A', '#F4E4BC', '#FFF5E1'];

* Im Modus `multi` wird jedem Index `i` fest eine Farbe zugewiesen.
* Im Modus `dynamic` wird über `Math.min(Math.floor(socVal / 20), sgement_count-1)` die aktuelle SoC-Farbe auf alle Segmente angewendet.

---
### 🌈 Farbpaletten Übersicht

# Farbpaletten Übersicht

| Index | Hex (Classic) | Vorschau | | Hex (Ocean) | Vorschau | | Hex (Desert) | Vorschau |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `#8b0000` | $\Large\color{#8b0000}{\blacksquare}$ | | `#1a237e` | $\Large\color{#1a237e}{\blacksquare}$ | | `#FFF5E1` | $\Large\color{#FFF5E1}{\blacksquare}$ |
| 2 | `#ff0000` | $\Large\color{#ff0000}{\blacksquare}$ | | `#283593` | $\Large\color{#283593}{\blacksquare}$ | | `#F4E4BC` | $\Large\color{#F4E4BC}{\blacksquare}$ |
| 3 | `#ff4500` | $\Large\color{#ff4500}{\blacksquare}$ | | `#0277bd` | $\Large\color{#0277bd}{\blacksquare}$ | | `#EEDC9A` | $\Large\color{#EEDC9A}{\blacksquare}$ |
| 4 | `#ff8c00` | $\Large\color{#ff8c00}{\blacksquare}$ | | `#00838f` | $\Large\color{#00838f}{\blacksquare}$ | | `#D2B48C` | $\Large\color{#D2B48C}{\blacksquare}$ |
| 5 | `#ffd700` | $\Large\color{#ffd700}{\blacksquare}$ | | `#0097a7` | $\Large\color{#0097a7}{\blacksquare}$ | | `#C19A6B` | $\Large\color{#C19A6B}{\blacksquare}$ |
| 6 | `#d4ff00` | $\Large\color{#d4ff00}{\blacksquare}$ | | `#00bfa5` | $\Large\color{#00bfa5}{\blacksquare}$ | | `#A67B5B` | $\Large\color{#A67B5B}{\blacksquare}$ |
| 7 | `#99ff00` | $\Large\color{#99ff00}{\blacksquare}$ | | `#00c853` | $\Large\color{#00c853}{\blacksquare}$ | | `#8B5A2B` | $\Large\color{#8B5A2B}{\blacksquare}$ |
| 8 | `#44ff44` | $\Large\color{#44ff44}{\blacksquare}$ | | `#64dd17` | $\Large\color{#64dd17}{\blacksquare}$ | | `#704214` | $\Large\color{#704214}{\blacksquare}$ |
| 9 | `#00cd00` | $\Large\color{#00cd00}{\blacksquare}$ | | `#76ff03` | $\Large\color{#76ff03}{\blacksquare}$ | | `#5D3A1A` | $\Large\color{#5D3A1A}{\blacksquare}$ |
| 10 | `#018c01` | $\Large\color{#018c01}{\blacksquare}$ | | `#b2ff59` | $\Large\color{#b2ff59}{\blacksquare}$ | | `#3E2723` | $\Large\color{#3E2723}{\blacksquare}$ |

| Index | Hex (Classic) | Vorschau | | Hex (Ocean) | Vorschau | | Hex (Desert) | Vorschau | | Hex (ioS Neon) | Vorschau |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `#8b0000` | $\Large\color{#8b0000}{\blacksquare}$ | | `#1a237e` | $\Large\color{#1a237e}{\blacksquare}$ | | `#3E2723` | $\Large\color{#3E2723}{\blacksquare}$ | | `#2e1a47` | $\Large\color{#2e1a47}{\blacksquare}$ |
| 2 | `#ff0000` | $\Large\color{#ff0000}{\blacksquare}$ | | `#283593` | $\Large\color{#283593}{\blacksquare}$ | | `#5D3A1A` | $\Large\color{#5D3A1A}{\blacksquare}$ | | `#4a148c` | $\Large\color{#4a148c}{\blacksquare}$ |
| 3 | `#ff4500` | $\Large\color{#ff4500}{\blacksquare}$ | | `#0277bd` | $\Large\color{#0277bd}{\blacksquare}$ | | `#704214` | $\Large\color{#704214}{\blacksquare}$ | | `#311b92` | $\Large\color{#311b92}{\blacksquare}$ |
| 4 | `#ff8c00` | $\Large\color{#ff8c00}{\blacksquare}$ | | `#00838f` | $\Large\color{#00838f}{\blacksquare}$ | | `#8B5A2B` | $\Large\color{#8B5A2B}{\blacksquare}$ | | `#1a237e` | $\Large\color{#1a237e}{\blacksquare}$ |
| 5 | `#ffd700` | $\Large\color{#ffd700}{\blacksquare}$ | | `#0097a7` | $\Large\color{#0097a7}{\blacksquare}$ | | `#A67B5B` | $\Large\color{#A67B5B}{\blacksquare}$ | | `#0d47a1` | $\Large\color{#0d47a1}{\blacksquare}$ |
| 6 | `#d4ff00` | $\Large\color{#d4ff00}{\blacksquare}$ | | `#00bfa5` | $\Large\color{#00bfa5}{\blacksquare}$ | | `#C19A6B` | $\Large\color{#C19A6B}{\blacksquare}$ | | `#01579b` | $\Large\color{#01579b}{\blacksquare}$ |
| 7 | `#99ff00` | $\Large\color{#99ff00}{\blacksquare}$ | | `#00c853` | $\Large\color{#00c853}{\blacksquare}$ | | `#D2B48C` | $\Large\color{#D2B48C}{\blacksquare}$ | | `#006064` | $\Large\color{#006064}{\blacksquare}$ |
| 8 | `#44ff44` | $\Large\color{#44ff44}{\blacksquare}$ | | `#64dd17` | $\Large\color{#64dd17}{\blacksquare}$ | | `#EEDC9A` | $\Large\color{#EEDC9A}{\blacksquare}$ | | `#00bfa5` | $\Large\color{#00bfa5}{\blacksquare}$ |
| 9 | `#00cd00` | $\Large\color{#00cd00}{\blacksquare}$ | | `#76ff03` | $\Large\color{#76ff03}{\blacksquare}$ | | `#F4E4BC` | $\Large\color{#F4E4BC}{\blacksquare}$ | | `#00e676` | $\Large\color{#00e676}{\blacksquare}$ |
| 10 | `#018c01` | $\Large\color{#018c01}{\blacksquare}$ | | `#b2ff59` | $\Large\color{#b2ff59}{\blacksquare}$ | | `#FFF5E1` | $\Large\color{#FFF5E1}{\blacksquare}$ | | `#ccff90` | $\Large\color{#ccff90}{\blacksquare}$ |

---

## 📝 Pflegehinweise, Wartung & Fehlerbehebung

* **Höhenanpassung:** Die `height` der `card` berechnet sich per JS: `parseInt(variables.battery_height) + 65px`. Bei Überlagerungen im Dashboard sollte dieser Pufferwert geprüft werden.
* **Icon-Rendering:** Die Symbole für Laden/Entladen nutzen `mdi:chevron-double-up/down`. Die Größe ist auf `15px` fixiert.

* **Sensoren**: Beim Austausch von Hardware müssen nur die Sensor-IDs im `variables`-Block angepasst werden.
* **Icons**: Es werden Standard Material Design Icons (MDI) verwendet.