# Herbeiführen einer Kalibrierung und Überwachung der Zellspannung
## Ziel und Motivation
LiFePO-Akkus sollten regelmäßig kalibriert werden. Dies bedeutet ein Zellabgleich ist herbeizuführen durch das Laden der Akkus auf 100%.
Es gibt in den Zendure Systemen (SF1200/SF2000) keinen Mechanismus, der dies automatisch organisiert. 
Erzwungen werden kann das Laden auf 100% nur (insbesondere im Winter) durch Deaktivieren aller Einspeisemodis.

Gefährlich sind auch Tiefentladungen, wenn man sie nicht frühzeitig bemerkt.

Folgendes Projekt überwacht:
- die unteren Zellspannungen der Akkus
- überwacht den Zeitraum seit letzter Kalibrierung auf 100%
- riegelt bei Überschreiten bzw. Unterschreiten der Zielwerte den Wechselrichter ab. 

Erreicht wird damit:
- Tiefentladung der Akkus wird unterbunden
- ggf. das Aufladen auf 100% forciert
- nach Erreichen der 100% Grenze wird die Einspeisung wieder freigegeben.


## Disclaimer
Dies ist ein experimentelles Projekt. Anwendung auf eigene Gefahr und Verantwortung. Testet gut, macht Euch mit dem Projekt vertraut und konfiguriert es nach Euren Wünschen. 
Anpassungen werden ggf. erforderlich sein bezugnehmend auf Eure Gesamtkonfiguration.

## Meine Konfiguration
 - SF1200 (konfiguriert auf Region Global)
 - AB2000/AB1000S
 - Hoymiles HMS8002T mit [DTU Wlite S](https://www.amazon.de/Hoymiles-DTU-Wlite-S-Datenübertragungseinheit-Mikrowechselrichter-Steuersatz/dp/B0CNJ1D9ZT?th=1)
 - Shelly 3EM
 - HomeAssistent-HW: [Home Assistent Green](https://www.home-assistant.io/green/)

## Voraussetzungen
Ich wiederhole hier nur die wesentlichen Schritte, die an anderer Stelle wirklich verständlich beschrieben sind:

Die Basis und tiefe Details für die Zendure Anbindung findet Ihr hier bei [z-master42](https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant). Das war u.a. mein Startpunkt.

Also man braucht (**für meine Konfiguration**)

 - eine Home Assistent Installation (Ich nutze den HA Green)
 - den HACS Community Store (optional) [HACS](https://www.simon42.com/hacs-installieren-home-assistant/#was-ist-mit-dem-update-auf-hacs-20), für die Hoymiles Integration
 - Mosqitto-Broker (ein HA Add-on)
 - eine Node-Red HA-Installation (ein HA Add-on), Deaktivieren der SSL Option
 - Studio Code Server (ein HA Add-on) (optional) ist eine gute Empfehlung zum Editieren von Konfigurationsdateien
 - eine [Hoymiles Integration](https://github.com/suaveolent/ha-hoymiles-wifi), wenn man einen Hoymiles Wechselrichter und die dazugehörige [DTU Wlite S](https://www.amazon.de/Hoymiles-DTU-Wlite-S-Datenübertragungseinheit-Mikrowechselrichter-Steuersatz/dp/B0CNJ1D9ZT?th=1) hat, ansonsten müsst ihr schauen, was für Euren WR so an Paketen existiert. Die Hoymiles Integration erhält man über den HACS.
 - eine [Zendure Integration](https://www.justiot.de/smart-home/anleitung-zendure-solarflow-superbase-in-home-assistent-einbinden/). Hier ist beschrieben:
      - **Schritt1:** wie man sich den Zugang zu den MQTT-Daten organisiert (appKey/deviceID). 
      - **Schritt2:** den Mosquitto Client einrichtet
      - Hier nur die wesentlichen API-Calls für **Schritt1**.
      - API-Call (Windows) für Regionseinstellung in der Zendure-App auf "Global"
        - ```curl -i -v --json "{'snNumber': 'EureHubSeriennummer', 'account': 'EureEmailadresse'}" https://app.zendure.tech/v2/developer/api/apply```
      - API Call (Windows) Regionseinstellung in der Zendure-App auf einem "Europäischen Land"
        - ```curl -i -v --json "{'snNumber': 'EureHubSeriennummer', 'account': 'EureEmailadresse'}" https://app.zendure.tech/eu/developer/api/apply```
      - Als Antwort erhält man `appkey `und `secret` und die `mqtturl` in folgender Form (diese Daten gut merken)
        - ```{"code":200,"success":true,"data":{"appKey":"EuerAppKey","secret":"EuerAppSecret","mqttUrl":"mqtt.zen-iot.com","port":1883},"msg":"Successful operation"}```
      - Die URL des Brokers und der Port wurden euch ebenfalls mit der o.a. Antwort geliefert: `mqtt.zen-iot.com` oder `mqtt-eu.zen-iot.com` mit Port 1883. Verwendet die richtige URL (und nicht irgendeine, die Ihr irgendwo aufgeschnappt habt.)
      - Wenn Ihr der [Zendure Integration](https://www.justiot.de/smart-home/anleitung-zendure-solarflow-superbase-in-home-assistent-einbinden/) gut gefolgt seid (**Schritt2**), dann ist der Mosquitto-Broker nun richtig konfiguriert und die Topics Deines Zendure-Systems sind im HA sichtbar und verwendbar. Ab hier kann es im HA schon losgehen!!

- **Schritt3:** Wenn man jetzt noch seine eigene Konfiguration bauen will, muss man etwas tiefer in die Konfiguration einsteigen. 
  - Für das Benutzen der Zellspannungen `minVol` sind nämlich Anpassungen an einer zu erstellenden `mqtt.yaml` im HA vorzunehmen. Die MQTT_Daten liefern die `minvol` nicht als Einzelwert sondern in der `packdata`-Entität zusammen mit weiteren Werten. Für `minvol` müssen Anpassungen also an der `mqtt.yaml` vorgenommen werden, um die Daten aus dem MQTT-packdata-String herauszulösen.
  - Mehr zu den [yamls](https://github.com/surfer1264/Zendure-Stuff/wiki/Yaml-&-Co) und *meinen Erweiterungen* findet Ihr hier.
  - Überprüft Eure yaml-Datei mit einem [yaml-Validator](https://jsonformatter.org/yaml-validator), Falsche Einrückungen, falsche Leerzeichen nach Copy/Paste sind häufig ein Problem.  
  - Nebenan gibt es noch ein paar [Profitips](https://github.com/surfer1264/Zendure-Stuff/wiki/yaml-Profi-Tricks-f%C3%BCr-Zendure) rund um das Nullen einiger Spezialwerte.

Nicht vergessen!! eine Zeile in die `configuration.yaml` im Home Assistent zu setzen:

`mqtt: !include mqtt.yaml`



## Installation
Importiere den Quellcode (  [Node-red_flow](https://github.com/surfer1264/Zendure-Stuff/blob/main/Node-red_flow)) des Flows in Deine Node-Red-Instanz und passe die Namen der Entitäten an die Namensgebung in Deiner HA-Instanz an.
Passe die Parameter nach Deinen Wünschen an.

Hier gibt es eine kleine [Beschreibung](https://github.com/surfer1264/Zendure-Stuff/wiki/Das-Node-Red-Projekt) des Projektes.





