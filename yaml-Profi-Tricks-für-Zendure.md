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

`- name: Pack State
  unique_id: <deviceID>SFpackState
  state_topic: <appKey>/<deviceID>/state
  ## value_template: '{{ value_json.packState | 'N/A' }}'
  ## value_template: "{{ value_json.packState if 'packState' in value_json else 'N/A' }}"
  value_template: >-
    {% if value_json.packState is defined and value_json.packState | string != "" %}
      {{ value_json.packState }}
    {% else %}
      {{ states('sensor.solarflow_pack_state') | default('N/A') }}
    {% endif %} 
  device:
    name: SolarFlow
    identifiers: <EurePVHubSeriennummer>
    manufacturer: Zendure
    model: SmartPV Hub 1200 Controller
`

Hiermit lassen sich dann auch **Energiewerte** ableiten. Dafür muss man jeweils einen weiteren Sensor erzeugen (Stichwort Helfer => Integralsensor)
Die Integralsensoren sind dann einbindbar in das Energie-Dashboard vom HA.
