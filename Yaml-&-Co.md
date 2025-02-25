## yaml und Co

Ich experimentiere ständig mit den _yamls_.
Diese _yaml_ war gedacht für die Arbeit **mit einem Akku** und unterstützte meine ersten Schritte mit dem HA.

[mqtt.yaml (für einen Akku)](https://github.com/surfer1264/Zendure-Stuff/blob/main/mqtt.yaml.txt), die Einfache

Die folgende _yaml_ ist sehr optimiert. Ich stellte fest, dass im System-Protokoll des HA Warnings und Errors auftauchten, die viel mit den yaml-Definitionen zu tun haben, am Ende (vielleicht) nicht schlimm, vielleicht aber doch.

[mqtt.yaml (für 2 Akkus)](https://github.com/surfer1264/Zendure-Stuff/blob/main/mqtt.yaml_2_Akkus), stark verbessert und robust gemacht, weniger Warnungen und Fehler in der Protokolldatei des HA


Wenn Ihr die Files nutzt:
* Erstellt eine Kopie
* Nennt die Datei _mqtt.yaml_
* Kopiert sie in das Konfigurationsverzeichnis vom HA


Folgende Sensoren sind in der yaml (für 2 Akkus) angelegt; hier ein Auszug

sensor:
- name: "Batterie 1 maxTemp" (Akkutemperatur)
- name: "Batterie 2 maxTemp" (Akkutemperatur)
- name: "Batterie 1 socLevel" (Ladezustand Akku)
- name: "Batterie 2 socLevel" (Ladezustand Akku)
- name: SF Solar Input Power (gesamter Eingang DC)
- name: Output Home Power (DC Ausgang zum Wechselrichter)
- name: Solar Power 1 (Solareingang 1)
- name: Solar Power 2 (Solareingang 2)
- name: SF Pack Input Power (Energieabgabe Akku ans Hausnetz)
- name: SF Output Pack Power (Energiebezug Akku von Solar)
- name: Electric Level (gesamter Ladezustand aller Akkupacks)
- name: Pack Data (JSON mit den Daten minVol, maxVol, maxTemp, socLevel)
- name: "Heat State" (0 Heizung läuft nicht; 1 Heizung läuft)
- name: Pack State (1 Akkus werden geladen, 0 System im Standby (z.B. im Bypass), 2 Akkus werden entladen
- name: "Batterie 1 maxVol" (Zellspannung)
- name: "Batterie 1 minVol" (Zellspannung)
- name: "Batterie 2 maxVol" (Zellspannung)
- name: "Batterie 2 minVol" (Zellspannung)


Denkt dran in den yamls zu ersetzen.

`<deviceID> `
`<appKey/deviceID>`
`<EurePVHubSeriennummer>`
`<Seriennummer des Akkus>`

Die eckigen Klammern müssen alle verschwunden sein.

## Optionale Profi Tricks

**SF Pack Input Power** (Energieabgabe Akku ans Hausnetz) und **SF Output Pack Power** (Energiebezug Akku von Solar) werden nicht kontinuierlich geliefert, das Ausbleiben der Daten führt z.B.: dazu, dass die letzten Werte stehen bleiben (beim Wechsel vom Laden des Akkus in den Standby oder beim Wechsel vom Entladen in den AUS-Modus in der Nacht). Die Daten können daher auch nicht fehlerfrei aufbereitet und gut verwendet werden in Energie-Dashboards des HA.

Ich habe für mich daher folgenden Trick gefunden:
 
Es gibt das Konzept der _Tenplate Sensoren_ im HA (aus einzelnen Werten anderer Sensoren, können eigenständige Sensoren abgeleitet werden). Der Vorteil ist, nach einer geeigneten Definition werden diese automatisch verwaltet und erstellt und sind auch in der Helfer-Ansicht vom HA sichtbar. Der Definition kann man eine Reihe von Verarbeitungsregeln mitgeben, z.B.: auf Null setzen, wenn eine Bedingung erfüllt ist usw. usf.

* Erzeuge eine [template.yaml](https://github.com/surfer1264/Zendure-Stuff/blob/main/template.yaml).
* Lege sie am gleichen Ort ab, wie die mqtt.yaml
* Binde die template.yaml in die configuration.yaml ein mit:

`template: !include template.yaml`

Mit meiner im Code erreich abgelegten _template.yaml_ werden folgende zwei Sensoren angelegt und von Ihren Ursprungssensoren abgeleitet:

- name: "SF Output Pack Power Filtered" => abgeleitet von "SF Output Pack Power"
- name: "SF Pack Input Power Filtered" => abgeleitet von ""SF Pack Input Power"

allerdings werden die Werte in Abhängigkeit von _Pack State_ zum richtigen Zeitpunkt bei Statusübergängen erfolgreich genullt.
Es entstehen damit reale Wertekurven.

Hiermit lassen sich dann auch **Energiewerte** ableiten. Dafür muss man jeweils einen weiteren Sensor erzeugen (Stichwort Helfer => Integralsensor)
Die Integralsensoren sind dann einbindbar in das Energie-Dashboard vom HA.
