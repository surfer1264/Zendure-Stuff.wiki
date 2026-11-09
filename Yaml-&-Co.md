## yaml und Co

Mit einer `mqtt.yaml` erstellt man seine eigene Konfiguration. Man definiert selbst die Sensoren und vergibt Namen und Regeln. 

Ich experimentiere ständig mit den _`yamls`_. Diese benötigt man, um sich von der generischen Konfiguration zu lösen und auch um ein paar spezifische Daten zu erhalten (z.B. die wichtigen Zellspannungen). Man kann damit auf das automatische Erstellen und Anlegen der Sensoren verzichten. **Ich nutzte die Vorlage von zmaster42**.

Die **folgende _yaml_ ist etwas angepasst**. Ich stellte fest, dass im System-Protokoll des HA Warnings und Errors auftauchten, die viel mit den yaml-Definitionen zu tun haben, am Ende (vielleicht) nicht schlimm. Ursprung sind [z-master42s](https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant) wertvolle Vorarbeiten. [mqtt.yaml (für 2 Akkus)](https://github.com/surfer1264/Zendure-Stuff/blob/main/archiv/ha/yaml/mqtt.yaml_2_Akkus).

Ontop sind die Definitionen robuster gemacht.

- vermeidet fehlerhafte 0-Werte,
- setzt Werte nicht auf Null, wenn nicht geliefert, übernimmt vorhergehende Werte.
- unterstützt Statistik/History (state_class: measurement),
- setzt Default Werte 


Wenn Ihr die Files nutzt:
* Erstellt eine Kopie.
* Nennt die Datei `mqtt.yaml`
* Kopiert sie in das Konfigurationsverzeichnis vom HA `config`
* **Deaktivert in der Mosquitto-Konfiguration unbedingt in "MQTT Optionen konfigurieren" die "automatische MQTT-Erkennung"** (die legt nämlich ständig irgendwelche Sensoren an, die dann ungültig sind, großes Fehlerpotential am Anfang!!)


Folgende Sensoren sind in der yaml (für 2 Akkus) angelegt; hier nur der Name-Auszug:
Passt ggf. die Namensgebung nach Euren Bedürfnissen an.

sensor:

- name: "SN Batterie 1"
- name: "SN Batterie 2"
- name: "Batterie 1 Temp" (Akkutemperatur)
- name: "Batterie 2 Temp" (Akkutemperatur)
- name: "Batterie 1 socLevel" (Ladezustand Akku)
- name: "Batterie 2 socLevel" (Ladezustand Akku)
- name: SF Solar Input Power (gesamter Eingang DC Solar)
- name: Output Home Power (DC Ausgang zum Wechselrichter) [Nullen?](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure)
- name: Solar Power 1 (Solareingang 1)
- name: Solar Power 2 (Solareingang 2)
- name: SF Pack Input Power (Energieabgabe Akku ans Hausnetz) [Nullen?](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure)
- name: SF Output Pack Power (Energiebezug Akku von Solar) [Nullen?](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure)
- name: Electric Level (gesamter Ladezustand aller Akkupacks)
- name: Pack Data (JSON mit den Daten minVol, maxVol, maxTemp, socLevel)
- name: "Heat State" (0: Heizung läuft nicht; 1: Heizung läuft)
- name: Pack State (1: Akkus werden geladen, 0: System im Standby z.B. wegen Bypass, 2: Akkus werden entladen)
- name: "Batterie 1 maxVol" (Zellspannung)
- name: "Batterie 1 minVol" (Zellspannung)
- name: "Batterie 2 maxVol" (Zellspannung)
- name: "Batterie 2 minVol" (Zellspannung)


Denkt dran in der `mqtt.yaml` zu ersetzen.

`<deviceID> `
`<appKey/deviceID>`
`<EurePVHubSeriennummer>`
`<Seriennummer Akku x>`

Die eckigen Klammern müssen alle verschwunden sein.

Nicht vergessen!! eine Zeile in die `configuration.yaml` im `config` Verzeichnis im Home Assistent zu setzen:

```automation: !include automations.yaml
script: !include scripts.yaml
scene: !include scenes.yaml
group: !include groups.yaml
mqtt: !include mqtt.yaml
```

***

**Hinweise für Hyper Nutzer**

In meiner mqtt.yaml wird folgender Pfad benutzt zum Auslesen der Daten 

`state_topic: <appkey>/<deviceID>/state`

Von einem Hyper-User gab es den Hinweis, dass nur über folgenden Pfad die Akkudaten zu lesen sind (explizit `minVol`, `maxVol`, `temp`, `soclevel`)

`state_topic: "/appkey/<deviceID>/properties/report"`

Ich selbst konnte das nicht verifizieren. 


***

Diese (erste) _yaml_ war gedacht für die Arbeit **mit einem Akku** und unterstützte meine ersten Schritte mit dem HA. (Nutze ich nicht mehr, funktionierte aber) [mqtt.yaml (für einen Akku)](https://github.com/surfer1264/Zendure-Stuff/blob/main/archiv/ha/yaml/mqtt.yaml)