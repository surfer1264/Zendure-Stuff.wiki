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

### Beispiele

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
- Sektoren farblich von rot nach grün, oder einheitlich je nach Ladezustand (konfigurierbar)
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
| Variable | Beschreibung | Optionen |
| :--- | :--- | :--- |
| **label_name** | Anzeigename im Kopf der Karte | Text (z.B. AB2000) |
| **max_power** | Referenz für maximale Animationsgeschwindigkeit | Zahl (z.B. 600) |
| **battery_width** | Breite des Akkukörpers | Pixel (z.B. 65) |
| **battery_height** | Höhe des Akkukörpers | Pixel (z.B. 100) |
| **segment_count** | Anzahl Akkusegmente |Anzahl (z.N. 10)|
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

https://github.com/surfer1264/Zendure-Stuff/blob/main/Battery_Card/custom-battery-card

```
	type: custom:button-card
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
	  battery_width: 65
	  battery_height: 110
	  segment_count: 6
	  power_inside_battery: false
	  cells_display_type: temp
	  battery_color_mode: dynamic
	  font_size_header: 16px
	  font_size_power: 13px
	  font_size_cells: 12px
	entity: "[[[ return variables.soc_sensor ]]]"
	show_name: false
	show_icon: false
	show_state: true
	font-family: monospace
	state_display: |
	  [[[
		const s = states[variables.soc_sensor];
		const isOff = !s || ['unavailable', 'unknown'].includes(s.state);
		const valText = isOff ? 'n/a' : parseFloat(s.state).toFixed(0) + ' %';
		const textColor = isOff ? '#999999' : '#ffffff';
		const fSize = variables.font_size_header || '16px';
		return `
		  <div style="display: flex; justify-content: center; align-items: center; gap: 8px; height: 16px; font-family: monospace; font-size: ${fSize}; font-weight: 700; color: ${textColor};">
			<span>${variables.label_name}:</span>
			<span>${valText}</span>
		  </div>
		`;
	  ]]]
	styles:
	  grid:
		- grid-template-areas: |
			[[[ 
			  return variables.power_inside_battery 
			  ? "'header' 'batt' 'cells'" 
			  : "'header' 'batt' 'power' 'cells'" 
			]]]
		- grid-template-columns: 1fr
		- grid-template-rows: |
			[[[ 
			  return variables.power_inside_battery 
			  ? "16px auto 16px" 
			  : "16px auto 20px 16px" 
			]]]
	  card:
		- padding: 4px 8px 8px 8px
		- border-radius: 16px
		- background: var(--ha-card-background, var(--card-background-color, '#1c1c1e'))
		- box-shadow: var(--ha-card-box-shadow, '0px 2px 8px rgba(0,0,0,0.3)')
		- border: 1px solid rgba(255,255,255,0.05)
		- height: |
			[[[ 
			  const bH = parseInt(variables.battery_height) || 100;
			  const baseHeight = bH + 65; 
			  return variables.power_inside_battery ? (baseHeight) + 'px' : (baseHeight + 20) + 'px';
			]]]
	  state:
		- grid-area: header
		- align-self: start
	  custom_fields:
		batt:
		  - grid-area: batt
		  - display: flex
		  - justify-content: center
		  - align-items: center
		  - margin-top: "-2px"
		  - margin-bottom: 2px
		power:
		  - grid-area: power
		  - font-size: "[[[ return variables.font_size_power ]]]"
		  - font-weight: 600
		  - align-self: center
		  - display: "[[[ return variables.power_inside_battery ? 'none' : 'block' ]]]"
		cells:
		  - grid-area: cells
		  - align-self: center
	custom_fields:
	  cells: |
		[[[
		  const minS = states[variables.min_vol_sensor];
		  const maxS = states[variables.max_vol_sensor];
		  const tmpS = states[variables.temp_sensor];
		  const mode = variables.cells_display_type || 'temp';
		  const fSize = variables.font_size_cells || '12px';

		  if (!minS || minS.state === 'unavailable' || !tmpS || tmpS.state === 'unavailable') 
			return `<span style="color: #888888; font-size: ${fSize};">- / -</span>`;
		  
		  const fmtV = v => parseFloat(v).toFixed(2) + ' V';
		  const fmtT = v => parseFloat(v).toFixed(0) + ' °C';
		  let secondValue = "";
		  let secondColor = "rgba(230,230,230,0.9)";

		  if (mode === 'vol') {
			secondValue = fmtV(maxS ? maxS.state : 0);
		  } else {
			const temp = parseFloat(tmpS.state);
			secondColor = (temp > 50 || temp < 0) ? '#ff5252' : temp > 35 ? '#ff7f00' : 'rgba(230,230,230,0.9)';
			secondValue = fmtT(tmpS.state);
		  }
		  return `<div style="font-size: ${fSize};"><span style="color: rgba(230,230,230,0.9);">${fmtV(minS.state)} / </span><span style="color: ${secondColor}; font-weight: bold;">${secondValue}</span></div>`;
		]]]
	  power: |
		[[[
		  const pS = states[variables.power_sensor];
		  const fSize = variables.font_size_power || '14px';
		  if (!pS || ['unavailable', 'unknown'].includes(pS.state)) return `<span style="color: #888888; font-size: ${fSize};">- W</span>`;
		  return `<span style="color: rgba(230,230,230,0.9); font-size: ${fSize};">${parseFloat(pS.state).toFixed(0)} W</span>`;
		]]]
	  batt: |
		[[[
		  const sState = states[variables.soc_sensor];
		  const pState = states[variables.power_sensor];
		  const hState = states[variables.heat_sensor];
		  const bWidth = variables.battery_width || 63;
		  const bHeight = variables.battery_height || 100;
		  const fSize = variables.font_size_power || '14px';
		  const colorMode = variables.battery_color_mode || 'multi';
		  const segCount = parseInt(variables.segment_count) || 5;
		  const wattFontCol = 'rgba(230,230,230,0.9)';

		  const isOff = !sState || ['unavailable', 'unknown'].includes(sState.state);
		  const isHeating = hState && (hState.state === 'on' || hState.state === '1');
		  const socVal = isOff ? 0 : Math.max(0, Math.min(100, parseFloat(sState.state)));
		  const watt = pState ? Math.abs(parseFloat(pState.state)) : 0;
		  const wattReal = pState ? parseFloat(pState.state).toFixed(0) : 0;

		  let pulseSpeed = '3s';
		  if (watt > (variables.max_power * 0.75)) pulseSpeed = '0.6s';
		  else if (watt > (variables.max_power * 0.5)) pulseSpeed = '1s';
		  else if (watt > (variables.max_power * 0.25)) pulseSpeed = '1.8s';
		  else if (watt > 20) pulseSpeed = '2.5s';

		  const hPerSeg = 100 / segCount;
		  const getStepColor = (p) => {
			if (p < 20) return '#ff0000';
			if (p < 40) return '#ff7f00';
			if (p < 60) return '#ffd600';
			if (p < 80) return '#c6ff00';
			return '#00c853';
		  };
		  
		  const activeColor = isOff ? '#888888' : getStepColor(socVal);
		  const bStatus = states[variables.state_sensor]?.state;
		  let bArrow = 'n/a';
		  let animation = 'none';

		  if (!isOff) {
			if (isHeating) {
			  bArrow = `<ha-icon icon="mdi:fire" style="width: 22px; height: 22px; color: #ff9800;"></ha-icon>`;
			  animation = `batt-pulse-heat 1.5s infinite ease-in-out`;
			} else if (bStatus === '1') {
			  const arrowCol = '#00e676';
			  const icon = `<ha-icon icon="mdi:chevron-double-down" style="width: 15px; height: 20px; color: ${arrowCol};"></ha-icon>`;
			  bArrow = variables.power_inside_battery 
				? `<div style="display: flex; align-items: center;">${icon}<span style="color: ${wattFontCol}; margin-left: 2px;">${wattReal}W</span></div>` 
				: icon;
			  animation = `batt-pulse-green ${pulseSpeed} infinite ease-in-out`;
			} else if (bStatus === '2') {
			  const arrowCol = '#ff5252';
			  const icon = `<ha-icon icon="mdi:chevron-double-up" style="width: 15px; height: 20px; color: ${arrowCol};"></ha-icon>`;
			  bArrow = variables.power_inside_battery 
				? `<div style="display: flex; align-items: center;">${icon}<span style="color: ${wattFontCol}; margin-left: 2px;">${wattReal}W</span></div>` 
				: icon;
			  animation = `batt-pulse-red ${pulseSpeed} infinite ease-in-out`;
			} else {
			  bArrow = `<span style="color: #ffffff; font-size: 12px; font-weight: 700;">St.by</span>`;
			}
		  }

		  return `
			<style>
			  @keyframes batt-pulse-green { 0%, 100% { box-shadow: 0 0 4px 1px rgba(0,230,118,0.2); } 50% { box-shadow: 0 0 25px 3px rgba(0,230,118,0.8); } }
			  @keyframes batt-pulse-red { 0%, 100% { box-shadow: 0 0 4px 1px rgba(255,82,82,0.2); } 50% { box-shadow: 0 0 25px 3px rgba(255,82,82,0.8); } }
			  @keyframes batt-pulse-heat { 0%, 100% { box-shadow: 0 0 4px 1px rgba(255,152,0,0.2); } 50% { box-shadow: 0 0 25px 4px rgba(255,152,0,0.8); } }
			</style>
			<div style="display: flex; flex-direction: column; align-items: center;">
			  <div style="width: 18px; height: 5px; background: ${activeColor}; border-radius: 2px 2px 0 0; margin-bottom: -1px;"></div>
			  <div style="position: relative; width: ${bWidth}px; height: ${bHeight}px; display: flex; flex-direction: column-reverse; gap: 2px; border: 2px solid ${activeColor}; border-radius: 6px; padding: 2px; box-sizing: border-box; background: rgba(0,0,0,0.2); animation: ${animation};">
				<div style="position: absolute; top: 4px; left: 50%; transform: translateX(-50%); font-size: ${fSize}; font-weight: 900; z-index: 2; white-space: nowrap; text-shadow: 1px 1px 2px rgba(0,0,0,0.8); display: flex; align-items: center; justify-content: center;">
				  ${bArrow}
				</div>
				${Array.from({length: segCount}, (_, i) => {
				  const currentMax = (i + 1) * hPerSeg;
				  const sFill = isOff ? 0 : Math.max(0, Math.min(1, (socVal - i * hPerSeg) / hPerSeg));
				  const segColor = colorMode === 'dynamic' ? activeColor : getStepColor(currentMax);
				  return `<div style="flex: 1; background: rgba(255,255,255,0.08); border-radius: 1px; position: relative; overflow: hidden;">
					<div style="position: absolute; bottom: 0; width: 100%; height: ${sFill * 100}%; background: ${segColor}; transition: height 0.4s ease;"></div>
				  </div>`;
				}).join('')}
			  </div>
			</div>
		  `;
		]]]
```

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
  battery_height: 100
  segment_count: 6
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
  segment_count: 10
  power_inside_battery: false # Poweranzeige unterhalb des Akkukörpers anzeigen (eigene Zeile)
  cells_display_type: temp # Akkutemp anzeigen statt max.Vol
  battery_color_mode: multi # jedes Segment mit eigener Farbe 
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
