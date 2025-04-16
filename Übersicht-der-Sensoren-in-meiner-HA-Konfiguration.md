Das ist die Übersicht der (meiner) verwendeten Sensoren und insbesondere **ihrer Beziehung zueinander**.
* Spalte 1: Das sind die Originalsensoren von Zendure (über MQTT zur Verfügung gestellt) und gepflegt in der `mqtt.yaml`.
* Spalte 2: Diese Sensoren korrigieren Schwächen Ihrer Quell-Sensoren, z.B. das NICHT-Nullen, wenn NULL), diese Sensoren werden in der `template.yaml` definiert und beziehen sich auf die Originalsensoren
* Spalte 3: Zendure stellt nur Powersensoren zur Verfügung, um z.B. aber den Energiewert des Solarinputs darzustellen, muss ein weiterer Sensor angelegt werden (Integralsensor), die Integralsensoren verwenden ebenfalls die Original- oder auch abgeleiteten Sensoren. Diese Sensoren können im Energie-Dashboard des HA verwendet werden.
* Spalte 4: Hier werden nur Hilfssensoren aufgeführt, die benötigt werden, für die in Spalte 2 aufgeführten Sensoren.


|Original-Sensor|abgeleiteteter Sensor zum NULLEN oder Hilfssensor|Energiesensor für Energie-Dashboard (Helfer Integralsensor)|Hilfssensor|Bemerkung|
|---|---|---|---|---|
|[MQTT.yaml](https://github.com/surfer1264/Zendure-Stuff/blob/main/mqtt.yaml_2_Akkus)|[template.yaml](https://github.com/surfer1264/Zendure-Stuff/blob/main/template.yaml)|`Geräte/Dienste => Helfer`|`Geräte/Dienste => Helfer`||
|Batterie 1 Temp|||| Akkutemperatur 1|
|Batterie 2 Temp|||| Akkutemperatur 1|
|Batterie 1 socLevel|||| Ladezustand Akku 1|
|Batterie 2 socLevel ||||Ladezustand Akku 2|
|SF Solar Input Power||solarinputpowerintegral||gesamter Eingang DC Solar|
|Output Home Power|SF Output Home Power Filtered;|||DC Ausgang zum Wechselrichter [Nullen?](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure)|
||Solarflow Surplus Power ||sf surplus low |Hilfssensor um Output Home Power sauber zu Nullen|
|Solar Power 1||||Solareingang 1|
|Solar Power 2||||Solareingang 2|
|SF Pack Input Power|SF Pack Input Power Filtered|packinputpowerintegral||Energieabgabe Akku ans Hausnetz [Nullen?](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure)|
|SF Output Pack Power|SF Output Pack Power Filtered|outputpackpowerintegral||Energiebezug Akku von Solar) [Nullen?](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure)|
|Electric Level||||gesamter Ladezustand aller Akkupacks|
|Pack Data||||JSON mit den Daten minVol, maxVol, maxTemp, socLevel|
|Heat State||||0: Heizung läuft nicht; 1: Heizung läuft|
|Pass Mode||||Bypass-Modus (0: Automatisch, 1: Immer aus, 2: Immer ein)|
|Pack State||||1: Akkus werden geladen, 0: System im Standby z.B. wegen Bypass, 2: Akkus werden entladen|
|Batterie 1 maxVol||||Zellspannung|
|Batterie 1 minVol||||Zellspannung|
|Batterie 2 maxVol||||Zellspannung|
|Batterie 2 minVol||||Zellspannung|
||[Batterie OUT/IN](https://github.com/surfer1264/Zendure-Stuff/wiki/Weitere-Sensoren)|||Wert des Ladens oder Entladens in einem Sensor (Plus/Minus)|
||[Bypass](https://github.com/surfer1264/Zendure-Stuff/wiki/Weitere-Sensoren)|||0: kein Bypass; 1: Bypass an|


### HA Dashboard 
All diese Sensoren finden sich am Ende in folgendem HA_Dashboard wieder:

![image](https://github.com/user-attachments/assets/ccc24205-7745-4c16-a92e-8ad5f4861163)
