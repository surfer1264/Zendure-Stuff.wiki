
- Node-Red Code als Flow importieren </br>
- Sensoren gemäß eigener Lichtleiste anpassen </br>
- Verwendung findet hier eine [Govee H607C](https://eu.govee.com/de-de/products/govee-floor-lamp-2) </br>
- [Govee Integration](https://github.com/lasswellt/govee-homeassistant) </br>
- Die einzelnen Segmente der Lampe werden gemäß Ladezustand aktiviert von tiefrot bis Dunkelgrün </br>
  - '#8b0000', // 1: Tiefrot (Kritisch) </br>
  - '#ff0000', // 2: Rot</br>
  - '#ff8c00', // 3: Dunkelorange</br>
  - '#ffd700', // 4: Gelb</br>
  - '#d4ff00', // 5: Gelb-Grün</br>
  - '#44ff44', // 6: Hellgrün</br>
  - '#00cd00', // 7: Grün</br>
  - '#018c01'  // 8: Dunkelgrün (Voll/Vollgeladen)</br>

|100%|50%|
|---|---|
|<img height="500" alt="image" src="https://github.com/user-attachments/assets/6e6f4d14-5781-4bb5-9d5c-aea8ffe8e3c2" />|<img height="500" alt="image" src="https://github.com/user-attachments/assets/20b86e5c-1c0a-47ed-a953-2c372264f38f" />|



Anbei der Node-Red-Code

```
[
    {
        "id": "f743fc2a4be1f5d1",
        "type": "group",
        "z": "46800d85c4d958f9",
        "style": {
            "label": true,
            "stroke": "#999999",
            "color": "#a4a4a4"
        },
        "nodes": [
            "07335a69e5894a77",
            "927078ee51af5fc2",
            "71ab126e06f68b54",
            "09c46f9dc12fb4a7",
            "3df309ef7f77d26f",
            "3f29f9e14bff0cec",
            "20d0cae097605469",
            "65713e86aa76a297",
            "b088b50f8597f069",
            "dbb865eabcb8485e"
        ],
        "x": 214,
        "y": 1479,
        "w": 1102,
        "h": 282
    },
    {
        "id": "07335a69e5894a77",
        "type": "inject",
        "z": "46800d85c4d958f9",
        "g": "f743fc2a4be1f5d1",
        "name": "Trigger Solarflow",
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
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 340,
        "y": 1560,
        "wires": [
            [
                "20d0cae097605469"
            ]
        ]
    },
    {
        "id": "927078ee51af5fc2",
        "type": "function",
        "z": "46800d85c4d958f9",
        "g": "f743fc2a4be1f5d1",
        "name": "Calc Segments",
        "func": "const batteryLevel = parseFloat(msg.payload);\n\n// Palette optimiert für 8 Segmente (Tiefrot bis Hellgrün)\nconst classicPal = [\n    '#8b0000', // 1: Tiefrot (Kritisch)\n    '#ff0000', // 2: Rot\n    '#ff8c00', // 3: Dunkelorange\n    '#ffd700', // 4: Gelb\n    '#d4ff00', // 5: Gelb-Grün\n    '#44ff44', // 6: Hellgrün\n    '#00cd00', // 7: Grün\n    '#018c01'  // 8: Dunkelgrün (Voll/Vollgeladen)\n];\n\n// Hilfsfunktion: Hex zu RGB Array [r, g, b]\nfunction hexToRgb(hex) {\n    const r = parseInt(hex.slice(1, 3), 16);\n    const g = parseInt(hex.slice(3, 5), 16);\n    const b = parseInt(hex.slice(5, 7), 16);\n    return [r, g, b];\n}\n\n// Status Update unter der Node\nlet statusColor = \"green\";\nif (batteryLevel < 20) statusColor = \"red\";\nelse if (batteryLevel < 50) statusColor = \"yellow\";\nnode.status({ fill: statusColor, shape: \"dot\", text: `Batterie: ${batteryLevel}%` });\n\nconst totalSegments = 8;\n// Berechnung: Wie viele der 8 Segmente sollen leuchten\nconst activeSegments = Math.round((batteryLevel / 100) * totalSegments);\n\nlet messages = [];\n\nfor (let i = 1; i <= totalSegments; i++) {\n    let turnOn = i <= activeSegments;\n    let segmentColor = hexToRgb(classicPal[i - 1]);\n\n    messages.push({\n        payload: {\n            action: turnOn ? \"light.turn_on\" : \"light.turn_off\",\n            data: {\n                entity_id: `light.floor_lamp_2_segment_${i}`,\n                ...(turnOn ? { rgb_color: segmentColor, brightness: 255 } : {})\n            }\n        }\n    });\n}\n\nreturn [messages];",
        "outputs": 1,
        "timeout": "",
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 830,
        "y": 1540,
        "wires": [
            [
                "3f29f9e14bff0cec"
            ]
        ]
    },
    {
        "id": "71ab126e06f68b54",
        "type": "api-call-service",
        "z": "46800d85c4d958f9",
        "g": "f743fc2a4be1f5d1",
        "name": "Set Segments",
        "server": "285afb99.5208c4",
        "version": 7,
        "debugenabled": false,
        "action": "payload.action",
        "floorId": [],
        "areaId": [],
        "deviceId": [],
        "entityId": [],
        "labelId": [],
        "data": "payload.data",
        "dataType": "msg",
        "mergeContext": "",
        "mustacheAltTags": false,
        "outputProperties": [],
        "blockInputOverrides": false,
        "domain": "payload",
        "service": "action",
        "x": 1210,
        "y": 1540,
        "wires": [
            []
        ]
    },
    {
        "id": "09c46f9dc12fb4a7",
        "type": "inject",
        "z": "46800d85c4d958f9",
        "g": "f743fc2a4be1f5d1",
        "name": "Test 50%",
        "props": [
            {
                "p": "payload"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "payload": "50",
        "payloadType": "num",
        "x": 620,
        "y": 1680,
        "wires": [
            [
                "927078ee51af5fc2"
            ]
        ]
    },
    {
        "id": "3df309ef7f77d26f",
        "type": "inject",
        "z": "46800d85c4d958f9",
        "g": "f743fc2a4be1f5d1",
        "name": "Test 20%",
        "props": [
            {
                "p": "payload"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "19",
        "payloadType": "num",
        "x": 620,
        "y": 1720,
        "wires": [
            [
                "927078ee51af5fc2"
            ]
        ]
    },
    {
        "id": "3f29f9e14bff0cec",
        "type": "delay",
        "z": "46800d85c4d958f9",
        "g": "f743fc2a4be1f5d1",
        "name": "Rate Limit",
        "pauseType": "rate",
        "timeout": "5",
        "timeoutUnits": "seconds",
        "rate": "1",
        "nbRateUnits": "1",
        "rateUnits": "second",
        "randomFirst": "1",
        "randomLast": "5",
        "randomUnits": "seconds",
        "drop": false,
        "allowrate": false,
        "outputs": 1,
        "x": 1010,
        "y": 1540,
        "wires": [
            [
                "71ab126e06f68b54"
            ]
        ]
    },
    {
        "id": "20d0cae097605469",
        "type": "api-current-state",
        "z": "46800d85c4d958f9",
        "g": "f743fc2a4be1f5d1",
        "name": "SoC",
        "server": "285afb99.5208c4",
        "version": 3,
        "outputs": 1,
        "halt_if": "",
        "halt_if_type": "str",
        "halt_if_compare": "is",
        "entity_id": "sensor.solarherwegh_electric_level",
        "state_type": "str",
        "blockInputOverrides": true,
        "outputProperties": [
            {
                "property": "payload",
                "propertyType": "msg",
                "value": "string",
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
        "x": 570,
        "y": 1560,
        "wires": [
            [
                "927078ee51af5fc2"
            ]
        ]
    },
    {
        "id": "65713e86aa76a297",
        "type": "inject",
        "z": "46800d85c4d958f9",
        "g": "f743fc2a4be1f5d1",
        "name": "Test 70%",
        "props": [
            {
                "p": "payload"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "70",
        "payloadType": "num",
        "x": 620,
        "y": 1640,
        "wires": [
            [
                "927078ee51af5fc2"
            ]
        ]
    },
    {
        "id": "b088b50f8597f069",
        "type": "inject",
        "z": "46800d85c4d958f9",
        "g": "f743fc2a4be1f5d1",
        "name": "Test 100%",
        "props": [
            {
                "p": "payload"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "100",
        "payloadType": "num",
        "x": 620,
        "y": 1600,
        "wires": [
            [
                "927078ee51af5fc2"
            ]
        ]
    },
    {
        "id": "dbb865eabcb8485e",
        "type": "server-state-changed",
        "z": "46800d85c4d958f9",
        "g": "f743fc2a4be1f5d1",
        "name": "SoC",
        "server": "285afb99.5208c4",
        "version": 6,
        "outputs": 1,
        "exposeAsEntityConfig": "",
        "entities": {
            "entity": [
                "sensor.solarherwegh_electric_level"
            ],
            "substring": [],
            "regex": []
        },
        "outputInitially": false,
        "stateType": "str",
        "ifState": "",
        "ifStateType": "str",
        "ifStateOperator": "is",
        "outputOnlyOnStateChange": true,
        "for": "0",
        "forType": "num",
        "forUnits": "minutes",
        "ignorePrevStateNull": false,
        "ignorePrevStateUnknown": false,
        "ignorePrevStateUnavailable": false,
        "ignoreCurrentStateUnknown": false,
        "ignoreCurrentStateUnavailable": false,
        "outputProperties": [
            {
                "property": "payload",
                "propertyType": "msg",
                "value": "string",
                "valueType": "entityState"
            },
            {
                "property": "data",
                "propertyType": "msg",
                "value": "",
                "valueType": "eventData"
            },
            {
                "property": "topic",
                "propertyType": "msg",
                "value": "",
                "valueType": "triggerId"
            }
        ],
        "x": 570,
        "y": 1520,
        "wires": [
            [
                "927078ee51af5fc2"
            ]
        ]
    },
    {
        "id": "285afb99.5208c4",
        "type": "server",
        "name": "Home Assistant",
        "addon": true,
        "rejectUnauthorizedCerts": true,
        "ha_boolean": "",
        "connectionDelay": false,
        "cacheJson": false,
        "heartbeat": false,
        "heartbeatInterval": "",
        "statusSeparator": "",
        "enableGlobalContextStore": false
    },
    {
        "id": "1492de2a0337e1ca",
        "type": "global-config",
        "env": [],
        "modules": {
            "node-red-contrib-home-assistant-websocket": "0.80.3"
        }
    }
]
```