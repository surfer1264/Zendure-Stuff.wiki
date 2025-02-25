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
Ich wiederhole hier nur die wesentlichen Schritte, die an anderer Stelle wirklich gut beschrieben sind:

 - eine Home Assistent Installation (Ich nutze den HA Green)
 - Mosqitto-Broker über Add-on Store installieren 
 - eine Node-Red HA-Installation (über Add-on)
 - eine [Hoymiles Integration](https://github.com/suaveolent/ha-hoymiles-wifi)
 - eine [Zendure Integration](https://www.justiot.de/smart-home/anleitung-zendure-solarflow-superbase-in-home-assistent-einbinden/)
      - Hier ist beschrieben wie man sich den Zugang zu den MQTT-Daten organisiert (appKey/deviceID). **Wichtig**
      - Der Mosquitto-Broker ist damit richtig konfiguriert!
      - und die Topics Deines Zendure-Systems sind im HA sichtbar und verwendbar. Ab hier kann es im HA schon losgehen !!
- Wenn man jetzt noch seine eigene Konfiguration bauen will, findet man eine vertiefende/ weitergehende Beschreibung hier von [z-master42](https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant). Dort geht es um das Bauen einer passenden mqtt.yaml
- Für das Benutzen der Zellspannungen _minVol_ sind nämlich Anpassungen an der mqtt.yaml im HA vorzunehmen. Die MQTT_Daten liefern die _min_vol_ nicht als Einzelwert sondern in der _packdata_-Entität zusammen mit weiteren Werten. Für _min_vol_ müssen Anpassungen also an der MQTT.yaml vorgenommen werden, um die Daten aus dem MQTT-packdata-String herauszulösen.
- Eine [MQTT.yaml](https://github.com/surfer1264/Zendure-Stuff/blob/main/mqtt.yaml.txt) ist im Codebereich angefügt und enthält die Werte minVol, maxVol, SOC Level, Akkutemperatur und weitere. Dies ist ein gute Start und ich beziehe mich auf folgende Quelle (Danke für [bzachs Quelle](https://pastebin.com/4Qf6VbrU) ).
- Eine zweite von mir **erweiterte und sehr fehlertolerante** [Mqtt.yaml für zwei Akkus](https://github.com/surfer1264/Zendure-Stuff/blob/main/mqtt.yaml_2_Akkus) **für eine Konfiguration mit 2 Akkus **ist ebenfalls im Codebereich verfügbar.
- Ersetzt werden müssen in der MQTT.yaml folgende Strings mit Euren Daten !!! (`<deviceID>`, `<appKey/deviceID>`, `<EurePVHubSeriennummer>`, `<Eure Akkuseriennummer>`
- Überprüft Eure yaml-Datei mit einem [yaml-Validator](https://jsonformatter.org/yaml-validator), Falsche Einrückungen, falsche Leerzeichen nach Copy/Paste sind häufig ein Problem.  
- Nebenan gibt es noch ein paar [Profitips](https://github.com/surfer1264/Zendure-Stuff/wiki/Yaml-&-Co) rund um das Nullen einiger Spezialwerte.

Nicht vergessen!! eine Zeile in die configuration.yaml im Home Assistent zu setzen:

`mqtt: !include mqtt.yaml`



## Installation
Importiere den Quellcode (  [Node-red_flow](https://github.com/surfer1264/Zendure-Stuff/blob/main/Node-red_flow)) des Flows in Deine Node-Red-Instanz und passe die Namen der Entitäten an die Namensgebung in Deiner HA-Instanz an.
Passe die Parameter nach Deinen Wünschen an.

Hier gibt es eine kleine [Beschreibung](https://github.com/surfer1264/Zendure-Stuff/wiki/Das-Node-Red-Projekt).





