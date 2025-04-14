# Einfacher PI Regler
Ziel ist Nulleinspeisung (oder Nullbezug) mit Hysterese.
Dies bedeutet die Regelung arbeitet nicht absolut auf NULL sondern bringt den zu regelnden Wert in den durch die Hysterese definierten Regelbereich.

Durch Definition des Sollwertes mit Offset lässt sich Nulleinspeisung (keine Einspeisung ins Netz) oder Nullbezug (kein Bezug aus dem Netz) realisieren.

![image](https://github.com/user-attachments/assets/337fbd2d-20ff-4303-af44-04f3db8a3a57)

## Voraussetzungen
 - ein Shelly 3EM oder anderen Smartmeter, der das Verbrauchssignal im HA zur Verfügung stellt. Ich nutze den Shelly 3EM:` sensor.wohnung_channel_a_power` Dieser Sensor bildet den realen Bezug des Haushalts ab.
 - einen Wechselrichter, dessen Ausgangssignal man mit HA beeinflussen kann. Ich habe einen Hoymiles WR, dessen Ausgangssignal sich ändern lässt über den Sensor:` number.dtu_leistungsbegrenzung`. Dieser Sensor ist beim Hoymiles ein Prozentwert. 0% entspricht **geschlossen**; 100% entspricht **offen**

## Initialisierung
 Hier werden nur Startwerte gesetzt, die in der Reglerroutine Verwendung finden.
 Der wichtigste anzupassende Wert, ist die Leistung des Wechserichters.

Die Variable `WRLeistung` ist auf den Sollwert des WRs zu setzen.
Ich nutze einen HMS-800-2T mit 800W Ausgangsleistung.

Die Variable `Sollwert` legt die zu regelnde Zielgröße fest. Hier könnte also auch ein abweichender Wert als NULL definiert werden. Positive Werte (Nulleinspeisung), negative Werte (Nullbezug).

Die Variable `Hysterese` definiert den Regelbereich.
Bei einer Hysterese von 10(W) reagiert der Regler nicht, wenn der Sollwert zwischen z.B: +10W und -10W pendelt (bei einem Sollwert von Null)

Zusammen mit der Hysterese kann man so Regelbereiche defnieren. (z.B. von -10W..0...10W; oder 0W...10...20W).


## Arbeitsweise
Der Flow startet alle drei Sekunden.

* Er prüft, ob der Solarflow überhaupt Online ist. (im WLAN: `device_tracker.solarhub` ). Dies ist ein Sensor, den die FritzBox zur Verfügung stellt.
* Er prüft, ob überhaupt schon Energie ausgeliefert wird. (`sensor.sf_output_home_power_filtered`). (siehe [Nullen von OutputHomePower](https://github.com/surfer1264/Zendure-Stuff/wiki/Spezialbehandlung:-Nullen-von-OutputHomePower)) Dies ist ein Sensor des Zendure Solarflows.

Diese ersten zwei Schritte sollen sicherstellen, dass der Flow überhaupt nur arbeitet, wenn sinnvoll (z.B. Hub ist nachts ausgeschaltet, oder Hub liefert noch keine Energie, weil Entladegrenze erreicht)

Der Flow ermittelt die Abweichung zum Sollwert.

Der Sollwert wird umgerechnet auf die prozentuale Abweichung (**Delta**) zur maximalen WR-Leistung.

Beispiel: Der Shelly3EM meldet einen Bezug von 100W. Dies entspricht einem **Delta** 12,5% der Wechselrichterleistung.

Im Ergebnis wird der Wechselrichter um diesen Prozentwert **Delta**) beaufschlagt, im vorliegenden Beispiel um 12,5% weiter geöffnet, was eben genau 100W entspricht.
Der hier berechnete Ausgabewert wird natürlich immer auf den Wertebereich 0..100% begrenzt.

Beispiel: Der Shelly3EM meldet einen Bezug von 100W. Diese Abweichung vom Sollwert entspricht einem **Delta** 12,5% der Wechselrichterleistung (von 800W).

Im Ergebnis wird der Ausgang des Wechselrichter um diesen Prozentwert **Delta**) beaufschlagt, im vorliegenden Beispiel um 12,5% weiter geöffnet, was eben genau 100W entspricht.
Der hier berechnete Ausgabewert wird natürlich immer auf den Wertebereich 0..100% begrenzt.

Ontop wird der verbleibende Fehler zum Regelbereich regelmäßig kumuliert (`iSumme`) und führt je nach Vorzeichen des Fehlers zu einer Verstärkung oder Reduktion des **Delta-Wertes**. Hier geht es um das Feinjustieren.

## Einstellung am SolarFlow

* Alle Energiemodis deaktivieren
* Nur Grundeinspeisung einstellen und den Ausgang des Hubs auf den maximalen Wert zum Wechselrichter einstellen.

## Download

[Download des NodeRed-Flows](https://github.com/surfer1264/Zendure-Stuff/blob/main/Nulleinspeisung)

## Der NodeRed-Code
```
[
    {
        "id": "479e3443afedb613",
        "type": "tab",
        "label": "Nulleinspeisung",
        "disabled": false,
        "info": "# Einfacher PI Regler\r\nZiel ist Nulleinspeisunf mit Hysterese.\r\nDies bedeutet die Regelung arbeitet nicht absolut auf NULL sondern auf bringt den zu regelnden Wert in einen definierten Regelbereich.\r\n\r\n\r\n## Voraussetzungen\r\n - ein Shelly 3EM:` sensor.wohnung_channel_a_power` Dieser Sensor bildet den realen Bezug des Haushalts ab.\r\n - ein Hoymiles WR, dessen Ausgangssignal sich ändern lässt:` number.dtu_leistungsbegrenzung`. Dieser Sensor ist beim Hoymiles ein Prozentwert. 0% entspricht **geschlossen**; 100% entspricht **offen**\r\n\r\n## Initialisierung\r\n Hier werden nur Startwerte gesetzt, die in der Reglerroutine Verwendung finden.\r\n Der wichtigste anzupassende Wert, ist die Leistung des Wechserichters.\r\n\r\nDie Variable `WRLeistung` ist auf den Sollwert des WRs zu setzen.\r\nIch nutze einen HMS-800-2T mit 800W Ausgangsleistung.\r\n\r\nDie Variable `Sollwert` legt die zu regelnde ZIelgröße fest. Hier könnte also auch ein abweichender Wert als NULL definiert werden.\r\nZusmamen mit der Hysterese kann man so Regelbereiche defnieren. (z.B. von -10W..0...10W; oder 0W...10...20W).\r\n\r\nDie Variable `Hysterese` definiert den Regelbereich.\r\nBei einer Hysterese von 10(W) reagiert der Regler nicht, wenn der Sollwert zwischen z.B: +10W und -10W pendelt.\r\n\r\n## Arbeitsweise\r\nDer Flow startet alle drei Sekunden.\r\n\r\nDer Flow ermittelt die Abweichung zum Sollwert.\r\n\r\nDer Sollwert wird umgerechnet auf die prozentuale Abweichung (**Delta**) zur maximalen WR-Leistung.\r\n\r\nBeispiel: Der Shelly3EM meldet einen Bezug von 100W. Dies entspricht einem **Delta** 12,5% der Wechselrichterleistung.\r\n\r\nIm Ergebnis wird der Wechselrichter um diesen Prozentwert **Delta**) beaufschlagt, im vorliegenden Beispiel um 12,5% weiter geöffnet, was eben genau 100W entspricht.\r\nDer hier berechnete Ausgabewert wird natürlich immer auf den Wertebereich 0..100% begrenzt.\r\n\r\nOntop wird der verbleibende Fehler zum Regelbereich regelmäßig kumuliert und führt je nach Vorzeichen des Fehlers zu einer Verstärkung oder Reduktion des **Delta-Wertes**.\r\n\r\n\r\n\r\n\r\n\r\n",
        "env": []
    },
    {
        "id": "0378d1e9a37ea9e1",
        "type": "group",
        "z": "479e3443afedb613",
        "name": "Konfiguration",
        "style": {
            "label": true
        },
        "nodes": [
            "81141fb3bdeda68b",
            "c8834489133e6e2d",
            "ccf3094869725777",
            "807d99b6b158e42f",
            "0d26d669eec255f1",
            "436cd61c383e13f5",
            "b70ed3aa940ae44f"
        ],
        "x": 54,
        "y": 39,
        "w": 552,
        "h": 282
    },
    {
        "id": "10ee3e67e420e634",
        "type": "group",
        "z": "479e3443afedb613",
        "style": {
            "stroke": "#999999",
            "stroke-opacity": "1",
            "fill": "none",
            "fill-opacity": "1",
            "label": true,
            "label-position": "nw",
            "color": "#a4a4a4"
        },
        "nodes": [
            "1",
            "3",
            "4",
            "12b4b149cb437718",
            "aa6c47c92470d76f"
        ],
        "x": 54,
        "y": 359,
        "w": 1052,
        "h": 142
    },
    {
        "id": "1",
        "type": "inject",
        "z": "479e3443afedb613",
        "g": "10ee3e67e420e634",
        "name": "Alle 2 Sekunden",
        "props": [],
        "repeat": "3",
        "crontab": "",
        "once": true,
        "onceDelay": "4",
        "topic": "",
        "x": 190,
        "y": 400,
        "wires": [
            [
                "aa6c47c92470d76f"
            ]
        ]
    },
    {
        "id": "3",
        "type": "function",
        "z": "479e3443afedb613",
        "g": "10ee3e67e420e634",
        "name": "PI-Regler",
        "func": "// Ziel: 0 W Bezug/Einspeisung\nlet leistung = Number(msg.payload); //vom Shelly3EM\nlet WRmax = flow.get (\"WRLeistung\"); //max. WR Leistung\nlet Soll = flow.get (\"Sollwert\"); //max. WR Leistung\n\n// Regelabweichung = Ziel - Ist\n// Hysterese-Bereich\nlet hyst = flow.get (\"Hysterese\");\n\n//Wie groß ist die Abweichung von NULL?\nlet fehler = flow.get(\"fehler\");\nif (Math.abs(leistung) > hyst) {\n    fehler = Math.round(Soll - leistung);\n}\n// Regler-Parameter\nconst Kp = 1;\nconst Ki = 0.02;\n\n// Historie laden \nlet iSumme = flow.get(\"iSumme\") || 0;\n// Fehlerabweichung aktualisieren\nif (fehler > WRmax) {\n  iSumme += fehler;\n  flow.set(\"iSumme\", iSumme);\n}\n\n//letzte Einstellung des WR laden\nlet vorher = flow.get(\"letzteBegrenzung\") || 50;\n\n// Änderung des Regelsignals berechnen (PI-Regelung) \nlet delta = (Kp * Math.round(fehler/WRmax*100)) + (Ki * iSumme/WRmax*100);\n// Neue WR-Begrenzung berechnen\nlet neu = Math.round(vorher - delta);\n\n// Begrenzung auf gültige Werte zwischen 0% (geschlossen) oder 100% (offen)\nneu = Math.max(0, Math.min(100, neu));\nflow.set(\"letzteBegrenzung\", neu);\n\n//node.warn({\n//  vorher,\n//  neu\n//});\n\n\nmsg.payload = neu;\nreturn msg;\n",
        "outputs": 1,
        "timeout": "",
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 780,
        "y": 460,
        "wires": [
            [
                "4"
            ]
        ]
    },
    {
        "id": "4",
        "type": "api-call-service",
        "z": "479e3443afedb613",
        "g": "10ee3e67e420e634",
        "name": "Setze Begrenzung",
        "server": "homeassistant",
        "version": 7,
        "debugenabled": false,
        "action": "number.set_value",
        "floorId": [],
        "areaId": [],
        "deviceId": [],
        "entityId": [
            "number.dtu_leistungsbegrenzung"
        ],
        "labelId": [],
        "data": "{\"value\": \"{{ payload }}\"}",
        "dataType": "json",
        "mergeContext": "",
        "mustacheAltTags": false,
        "outputProperties": [],
        "blockInputOverrides": false,
        "domain": "number",
        "service": "set_value",
        "target": {
            "entity_id": "number.dtu_leistungsbegrenzung"
        },
        "x": 990,
        "y": 460,
        "wires": [
            []
        ]
    },
    {
        "id": "12b4b149cb437718",
        "type": "api-current-state",
        "z": "479e3443afedb613",
        "g": "10ee3e67e420e634",
        "name": "Energiebezug lesen",
        "server": "285afb99.5208c4",
        "version": 3,
        "outputs": 1,
        "halt_if": "",
        "halt_if_type": "str",
        "halt_if_compare": "is",
        "entity_id": "sensor.wohnung_channel_a_power",
        "state_type": "str",
        "blockInputOverrides": true,
        "outputProperties": [
            {
                "property": "payload",
                "propertyType": "msg",
                "value": "",
                "valueType": "entityState"
            },
            {
                "property": "data",
                "propertyType": "msg",
                "value": "",
                "valueType": "entity"
            }
        ],
        "for": "0",
        "forType": "num",
        "forUnits": "minutes",
        "override_topic": false,
        "state_location": "payload",
        "override_payload": "msg",
        "entity_location": "data",
        "override_data": "msg",
        "x": 560,
        "y": 460,
        "wires": [
            [
                "3"
            ]
        ]
    },
    {
        "id": "81141fb3bdeda68b",
        "type": "change",
        "z": "479e3443afedb613",
        "g": "0378d1e9a37ea9e1",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "fehler",
                "pt": "flow",
                "to": "0",
                "tot": "num"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 420,
        "y": 80,
        "wires": [
            []
        ]
    },
    {
        "id": "c8834489133e6e2d",
        "type": "inject",
        "z": "479e3443afedb613",
        "g": "0378d1e9a37ea9e1",
        "name": "",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "topic",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": true,
        "onceDelay": "2",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 170,
        "y": 100,
        "wires": [
            [
                "81141fb3bdeda68b",
                "ccf3094869725777",
                "807d99b6b158e42f",
                "0d26d669eec255f1",
                "436cd61c383e13f5",
                "b70ed3aa940ae44f"
            ]
        ]
    },
    {
        "id": "ccf3094869725777",
        "type": "change",
        "z": "479e3443afedb613",
        "g": "0378d1e9a37ea9e1",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "iSumme",
                "pt": "flow",
                "to": "0",
                "tot": "num"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 430,
        "y": 120,
        "wires": [
            []
        ]
    },
    {
        "id": "807d99b6b158e42f",
        "type": "change",
        "z": "479e3443afedb613",
        "g": "0378d1e9a37ea9e1",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "letzteBegrenzung",
                "pt": "flow",
                "to": "50",
                "tot": "num"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 460,
        "y": 160,
        "wires": [
            []
        ]
    },
    {
        "id": "0d26d669eec255f1",
        "type": "change",
        "z": "479e3443afedb613",
        "g": "0378d1e9a37ea9e1",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "WRLeistung",
                "pt": "flow",
                "to": "800",
                "tot": "num"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 440,
        "y": 200,
        "wires": [
            []
        ]
    },
    {
        "id": "436cd61c383e13f5",
        "type": "change",
        "z": "479e3443afedb613",
        "g": "0378d1e9a37ea9e1",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "Hysterese",
                "pt": "flow",
                "to": "10",
                "tot": "num"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 440,
        "y": 240,
        "wires": [
            []
        ]
    },
    {
        "id": "b70ed3aa940ae44f",
        "type": "change",
        "z": "479e3443afedb613",
        "g": "0378d1e9a37ea9e1",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "Sollwert",
                "pt": "flow",
                "to": "0",
                "tot": "num"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 430,
        "y": 280,
        "wires": [
            []
        ]
    },
    {
        "id": "aa6c47c92470d76f",
        "type": "api-current-state",
        "z": "479e3443afedb613",
        "g": "10ee3e67e420e634",
        "name": "SolarFlow Online?",
        "server": "285afb99.5208c4",
        "version": 3,
        "outputs": 2,
        "halt_if": "home",
        "halt_if_type": "str",
        "halt_if_compare": "is",
        "entity_id": "device_tracker.solarhub",
        "state_type": "str",
        "blockInputOverrides": true,
        "outputProperties": [
            {
                "property": "payload",
                "propertyType": "msg",
                "value": "",
                "valueType": "entityState"
            },
            {
                "property": "data",
                "propertyType": "msg",
                "value": "",
                "valueType": "entity"
            }
        ],
        "for": "0",
        "forType": "num",
        "forUnits": "minutes",
        "override_topic": false,
        "state_location": "payload",
        "override_payload": "msg",
        "entity_location": "data",
        "override_data": "msg",
        "x": 330,
        "y": 460,
        "wires": [
            [
                "12b4b149cb437718"
            ],
            []
        ]
    },
    {
        "id": "homeassistant",
        "type": "server",
        "name": "Home Assistant",
        "version": 5,
        "addon": true,
        "rejectUnauthorizedCerts": true,
        "ha_boolean": "y|yes|true|on|home|open",
        "connectionDelay": true,
        "cacheJson": true
    },
    {
        "id": "285afb99.5208c4",
        "type": "server",
        "name": "Home Assistant",
        "addon": true
    }
]
```



