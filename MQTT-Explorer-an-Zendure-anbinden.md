Check vorweg

Um zu überprüfen, ob seitens des Zendure-Brokers überhaupt Daten eures SolarFlows ausgespielt werden, bietet sich das Programm [MQTT-Explorer](http://mqtt-explorer.com/) an, welches es für die gängisten Betriebssysteme gibt.

Erstellt dort eine neue Connection mit euren Zugangsdaten (appKey, appSecret, mqttUrl) wie im Screenshot.

<img width="1265" height="892" alt="image" src="https://github.com/user-attachments/assets/683afca9-2039-45c9-96a9-439f0b75c100" />

Unter Advanced (Button) müsst ihr dann noch euren appKey als Topic abonnieren, also als neue Subscription hinzufügen --> appKey/#.

<img width="1265" height="892" alt="image" src="https://github.com/user-attachments/assets/be7d1da2-5e28-47ac-b83f-7317b446f85d" />

Es sollten dann ziemlich zeitig Werte reinkommen. Wenn ihr alles aufklappt sieht es ungefähr so aus:

<img width="1498" height="1040" alt="image" src="https://github.com/user-attachments/assets/13f59c13-16dc-4203-89bf-874742e99854" />

Unter der Broker-Adresse erscheint ein Eintrag der wie euer appKey lautet (alles in 🔴). Darunter gibt es drei weitere Einträge; switch, sensor, und einen der euren SolarFlow bezeichnet. Wir nennen ihn daher ab jetzt deviceID (alles in 🔵).

switch enthält als Einträge die Bauanleitungen für die bisher verfügbaren Schalter.
sensor enthält als Einträge die Bauanleitungen für die bisher verfügbaren Sensoren.
deviceID enthält als Eintrag die Status der Sensoren, jedoch immer nur diejenigen, deren Wert sich geändert hat.