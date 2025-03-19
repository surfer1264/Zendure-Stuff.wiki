
|Original-Sensor|abgeleiteteter Sensor zum NULLEN|Energiesensor (Helfer Integralsensor)|Hilfssensor|Bemerkung|
|---|---|---|---|---|
|Batterie 1 Temp|||| Akkutemperatur|
|Batterie 2 Temp|||| Akkutemperatur|
|Batterie 1 socLevel|||| Ladezustand Akku|
|Batterie 2 socLevel ||||Ladezustand Akku|
|SF Solar Input Power||solarinputpowerintegral||gesamter Eingang DC Solar|
|Output Home Power|SF Output Home Power Filtered|||DC Ausgang zum Wechselrichter [Nullen?](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure)|
|Output Home Power|||sf surplus low; Solarflow Surplus Power|DC Ausgang zum Wechselrichter [Nullen?](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure)|
|Solar Power 1||||Solareingang 1|
|Solar Power 2||||Solareingang 2|
|SF Pack Input Power|SF Pack Input Power Filtered|packinputpowerintegral||Energieabgabe Akku ans Hausnetz [Nullen?](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure)|
|SF Output Pack Power|SF Output Pack Power Filtered|outputpackpowerintegral||Energiebezug Akku von Solar) [Nullen?](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure)|
|Electric Level||||gesamter Ladezustand aller Akkupacks|
|Pack Data||||JSON mit den Daten minVol, maxVol, maxTemp, socLevel|
|Heat State||||0: Heizung läuft nicht; 1: Heizung läuft|
|Pack State||||1: Akkus werden geladen, 0: System im Standby z.B. wegen Bypass, 2: Akkus werden entladen|
|Batterie 1 maxVol||||Zellspannung|
|Batterie 1 minVol||||Zellspannung|
|Batterie 2 maxVol||||Zellspannung|
|Batterie 2 minVol||||<Zellspannung|

SF Output Home Power Filtered