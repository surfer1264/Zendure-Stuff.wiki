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

https://github.com/surfer1264/Zendure-Stuff/blob/751ec69480b6e37487075454f5c0a100acf81058/mqtt.yaml_2_Akkus#L197C1-L212C39

Hiermit lassen sich dann auch **Energiewerte** ableiten. Dafür muss man jeweils einen weiteren Sensor erzeugen (Stichwort Helfer => Integralsensor)
Die Integralsensoren sind dann einbindbar in das Energie-Dashboard vom HA.
