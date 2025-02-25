# Herbeiführen einer Kalibrierung und Überwachung der Zellspannung
## Ziel
LiFePO-Akkus müssen regelmäßig kalibriert werden. Dies bedeutet ein Zellabgleich ist herbeizuführen durch das Laden der Akkus auf 100%.
Es gibt in den Zendure Systemen (SF1200/SF2000) aber keinen Mechanismus, der dies automatisch organisiert. 
Erzwungen kann das Laden auf 100% nur (insbesondere im Winter) durch Deaktivieren aller Einspeisemodis.

Mein Ziel war es zunächst über eine externe Automatisierung die Ladung auf 100% zu erzwingen, wenn x Tage (x = konfigurierbar) kein Zellableich stattgefunden hat. Die Einspeisung über den Wechselrichter sollte unterbunden werden, damit keine weitere Entladung stattfindet. Nach Erreichen der 100% Grenze sollte die Einspeisung wieder freigegeben werden.

Mittlerweile hat sich mein Ansatz leicht gewandelt. **Die Zellspannung ist der entscheidende Faktor.** Mein Akku konnte im Dezember 2024 26 Tage ohne das Aufladen auf 100% überleben. Die Überwachung der Zellspannung ist daher zielführender.

Die folgende Überwachung und Steuerung orientiert sich daher auch mehr an der unteren Zellspannung, als an der zurückliegenden Dauer der letzten Kalibrierung auf 100%.

## Disclaimer
Dies ist ein experimentelles Projekt. Anwendung auf eigene Gefahr und Verantwortung.
Anpassungen werden ggf erforderlich sein bezugnehmend auf Eure Gesamtkonfiguration.

## Meine Konfiguration
 - SF1200
 - AB2000/AB1000S
 - Hoymiles HMS8002T
 - Shelly 3EM
 - HomeAssistent-HW: [Home Assistent Green](https://www.home-assistant.io/green/)

## Voraussetzungen
 - eine Home Assistent Installation
 - Mosqitto-Broker Add-on
 - eine Node-Red HA-Installation (über Add-on)
 - eine [Hoymiles Integration](https://github.com/suaveolent/ha-hoymiles-wifi)
 - eine [Zendure Integration](https://www.justiot.de/smart-home/anleitung-zendure-solarflow-superbase-in-home-assistent-einbinden/)
      - Hier ist beschrieben wie man sich den Zugang zu den MQTT-Daten organisiert (appKey/deviceID).
      - Der Mosquitto-Broker ist damit richtig konfiguriert!
      - und die Topics Deines Zendure-Systems sind im HA sichtbar und verwendbar.
 - Wenn man jetzt noch seine eigene Konfiguration bauen will (Stichwort yaml) findet man eine vertiefende/ weitergehende Beschreibung hier von [z-master42](https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant)
 - Für das Benutzen der Zellspannungen _minVol_ sind nämlich Anpassungen an der mqtt.yaml im HA vorzunehmen. Die MQTT_Daten liefern die _min_vol_ nicht als Einzelwert sondern in der _packdata_-Entität zusammen mit weiteren Werten. 
Für _min_vol_ müssen Anpassungen also an der MQTT.yaml vorgenommen werden, um die Daten aus dem MQTT-packdata-String herauszulösen.
Eine [MQTT.yaml](https://github.com/surfer1264/Zendure-Stuff/blob/main/mqtt.yaml.txt) ist im Codebereich angefügt und enthält die Werte minVol, maxVol, SOC Level, Akkutemperatur und weitere (Danke für [bzachs Quelle](https://pastebin.com/4Qf6VbrU) ).
Eine zweite [Mqtt.yaml für zwei Akkus](https://github.com/surfer1264/Zendure-Stuff/blob/main/mqtt.yaml_2_Akkus) gibt es auch und ist deutlich fehlertoleranter für den HA aufbereitet.
Ersetzt werden müssen in der MQTT.yaml folgende Strings mit Euren Daten !!! (deviceID, appKey/deviceID, EurePVHubSeriennummer)
- Überprüft Eure yaml-Datei mit einem [yaml-Validator](https://jsonformatter.org/yaml-validator), Falsche Einrückungen, falsche Leerzeichen nach Copy/Paste sind häufig ein Problem.  
- Ganz unten gibt es noch ein paar Profitips rund um das Nullen einiger Spezialwerte.

Nicht vergessen!! eine Zeile in die configuration.yaml im Home Assistent zu setzen:

`mqtt: !include mqtt.yaml`



## Installation
Importiere den Quellcode (  [Node-red_flow](https://github.com/surfer1264/Zendure-Stuff/blob/main/Node-red_flow)) des Flows in Deine Node-Red-Instanz und passe die Namen der Entitäten an die Namensgebung in Deiner HA-Instanz an.
Passe die Parameter nach Deinen Wünschen an.

## yaml und Co

[mqtt.yaml (für einen Akku)](https://github.com/surfer1264/Zendure-Stuff/blob/main/mqtt.yaml.txt), die Einfache

[mqtt.yaml (für 2 Akkus)](https://github.com/surfer1264/Zendure-Stuff/blob/main/mqtt.yaml_2_Akkus), stark verbessert und robust gemacht, weniger Warnungen und Fehler in der Protokolldatei des HA

Download der Files, dann Anlegen einer mqtt.yaml im Configverzeichnis von HA mit dem heruntergeladenen Inhalt.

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




