Quelle: https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant mit Anpassungen

## Zugangsdaten beschaffen

### Vorbereitung

Voraussetzung zur Nutzung ist ein Account bei Zendure (den ja jeder dadurch haben sollte, bei Registrierung des Hubs). Für den Abruf der MQTT-Daten des eigenen SolarFlow benötigt man einen `appKey `und ein `appSecret`. Um diese beiden Werte zu erhalten, benötigt ihr, neben der `Emailadresse `mit der ihr euch bei Zendure registriert habt, die `Seriennummer` eures PV-Hubs.

### Vorgehen auf einem Microsoft Betriebssystem

Öffnet mit Windows-Taste + R die Eingabeaufforderung.

Gebt cmd ein.

Gebt folgenden Befehl in der Kommandozeile ein:

- Regionseinstellung in der Zendure-App auf "Global"

```
curl -i -v --json "{'snNumber': 'EureHubSeriennummer', 'account': 'EureEmailadresse'}" https://app.zendure.tech/v2/developer/api/apply`
`
```

- Regionseinstellung in der Zendure-App auf einem "Europäischen Land"
```
curl -i -v --json "{'snNumber': 'EureHubSeriennummer', 'account': 'EureEmailadresse'}" https://app.zendure.tech/eu/developer/api/apply
```
Zuvor habt ihr natürlich eure Seriennummer und eure verwendete Emailadresse anstelle der Platzhalter eingetragen.


### Vorgehen auf einem Linux Betriebssystem

Öffnet mit Strg+Alt+T ein Terminalfenster.

Gebt folgenden Befehl in der Kommandozeile ein:

Regionseinstellung in der Zendure-App auf "Global"

```
curl -i -X POST -H 'Content-Type: application/json' -d '{"snNumber": "EureHubSeriennummer", "account": "EureEmailadresse"}' https://app.zendure.tech/v2/developer/api/apply
```

Regionseinstellung in der Zendure-App auf einem "Europäischen Land"

```
curl -i -X POST -H 'Content-Type: application/json' -d '{"snNumber": "EureHubSeriennummer", "account": "EureEmailadresse"}' https://app.zendure.tech/eu/developer/api/apply
```

Zuvor habt ihr natürlich eure Seriennummer und eure verwendete Emailadresse anstelle der Platzhalter eingetragen.

**Antwort**

Habt ihr keine Fehler gemacht, sollte eine Antwort wie folgt erscheinen:

{"code":200,"success":true,"data":{"appKey":"**EuerAppKey**","secret":"**EuerAppSecret**","mqttUrl":"mqtt.zen-iot.com","port":1883},"msg":"Successful operation"}

Anstelle der Platzhalter findet ihr dann euren `appKey` und euer `appSecret`. Beides sind Buchstaben-Zahlen-Kombinationen.


## MQTT Explorer einrichten

Um zu überprüfen, ob seitens des Zendure-Brokers überhaupt Daten eures SolarFlows ausgespielt werden, bietet sich das Programm [MQTT-Explorer](http://mqtt-explorer.com/) an, welches es für die gängisten Betriebssysteme gibt.

Erstellt dort eine neue Connection mit euren Zugangsdaten (`appKey`, `appSecret`, `mqttUrl`) wie im Screenshot.

Achtung schaut welcher Server Euch in der Antwort geliefert wurde : `mqtt.zen-iot.com` (GLOBAL) oder `mqtt-eu.zen-iot.com` (EU) mit Port 1883.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/683afca9-2039-45c9-96a9-439f0b75c100" />

**Ganz wichtig:** Unter Advanced (Button) müsst ihr dann noch euren appKey als Topic abonnieren, also als neue Subscription hinzufügen --> **appKey/#.**

<img width="900" alt="image" src="https://github.com/user-attachments/assets/be7d1da2-5e28-47ac-b83f-7317b446f85d" />

Es sollten dann ziemlich zeitig Werte reinkommen. Wenn ihr alles aufklappt sieht es ungefähr so aus:

<img width="900````" alt="image" src="https://github.com/user-attachments/assets/13f59c13-16dc-4203-89bf-874742e99854" />

Unter der Broker-Adresse erscheint ein Eintrag der wie euer `appKey `lautet (alles in 🔴). Darunter gibt es drei weitere Einträge; _**switch**_, _**sensor**_, und einen der euren **SolarFlow** bezeichnet. Wir nennen ihn daher ab jetzt _**deviceID**_ (alles in 🔵).

- _**switch**_ enthält als Einträge die Bauanleitungen für die bisher verfügbaren Schalter.
- _**sensor**_ enthält als Einträge die Bauanleitungen für die bisher verfügbaren Sensoren.
- _**deviceID**_ enthält als Eintrag die Status der Sensoren, jedoch immer nur diejenigen, deren Wert sich geändert hat.

Im state-Element der _**deviceID**_ findet ihr die _**packdata**_-Entität mit all den Akku-Daten
 
<img width="900" alt="image" src="https://github.com/user-attachments/assets/ff5194c6-1eca-46f7-98e4-6ca6df05294e" />
