# 🔋 HubMonitor — Shelly-Script

## Was macht der HubMonitor
✅ Das Script liest die Hub- und Akkudaten des angeschlossenen Systems (nur zenSDK-fähige Geräte der Generation 2025/2026 und folgend)

✅ alle 60 Sekunden erfolgt eine Ausgabe auf der Shelly Konsole (konfigurierbar)

✅ alle 60 Minuten (konfigurierbar) wird eine Nachricht an einen Messenger Deiner Wahl geschickt, funktioniert hier mit **Signal** (aber anpassbar für **Whatsapp**, **Telegram**)

✅ Alle nötigen Konfigurationsparameter sind im Script einstellbar.

## Systeme

- alle ZenSDK-Devices (ab 2025, z.B. SF800, SF2400Pro, usw.)

## Was muss ich tun? (Kurzfassung)

1️⃣ Richte eine Verbindung zu einem Messenger Dienst ein [Callmebot](https://www.callmebot.com) (optional)
  - ohne einen Messenger Dienst werden die Daten nur auf der Shelly Konsole ausgegeben 

2️⃣ Richte nun das **HubMonitor-Script** ein.


## 1. Messenger Deiner Wahl anbinden 

**Achtung:** Wer kein Messaging möchte, kann das im Script deaktivieren und diesen Punkt hier überspringen.

Über [Callmebot](https://www.callmebot.com) organisiert man sich einen kostenfreien API-Key für den Messenger seiner Wahl

- Signal
- Telegram
- Whatsapp
- Facebook

(WIE?: man sendet eine Nachricht an den BOT von **seinem Messenger** und erhält den API-Key und eine PHONE-ID zurück, siehe Webseite von CallMeBot).

Hier das Beispiel für Signal-Messenger
```
Richtet im Messenger (hier Signal) einen Kontakt ein mit +34 644 52 74 88 (Nennt den Kontakt wie ihr wollt)
Sendet folgende Nachricht mit dem Messenger (hier Signal) an den neuen Kontakt: "I allow callmebot to send me messages" 
Der BOT antwortet mit dem persönlichen apikey
```

_Info: die Phone-ID, die zurückkommt ist ggf. eine eindeutige 🆔, die so aussehen kann (nur Beispiel): 25a7d32b-0c51-44d8-b11b-c5bc73294abc. Ihr könnt die API mit der UUID anstelle der Telefonnummer verwenden._


Wenn Ihr einen anderen Messenger nutzt, schaut auf [Callmebot](https://www.callmebot.com) nach.


## 2. Das Shelly Script — Der HubMonitor

**IMMER** den aktuellen Code verwenden, es gibt Varianten 

- für alle zenSDK Hubs (ab SF800 aufwärts)
  - [HubMonitor](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/HubControl) 


### Konfiguration

Das Script ist noch zu konfigurieren:

1️⃣  relevant für alle zenSDK Geräte (ab 2025, SF800 bis SF2400Pro): die IP Adresse Eures Hubs eingeben.

       url: "http://192.168.178.143/properties/report", // Change your IP HERE 

2️⃣  
**Daten aus Schritt 1:**

`API-Key` und `Phone-String` in den entsprechenden zwei Zeilen ersetzen (beispielhaft hier für Signal)

Falls Ihr die Signalisierung nicht nutzen wollt, könnt Ihr diesen Punkt überspringen.

	// Signal (CallMeBot) Einstellungen:
	let signalPhone = "PHONE-STRING";    // z. B. +4917XXXXXXXX oder UID
	let signalKey   = "YOUR_API_KEY";    // dein API Key


Für Whatsapp und andere Dienste sieht der String, bzw- die Reihenfolge ggf. etwas anders aus (die Beispiele seht Ihr auf der Webseite von [Callmebot](https://www.callmebot.com))

Dies ist der Aufruf für Signal. der url-Aufbau/Aufruf für die anderen Messenger ist leicht anzupassen.

	// Signal-Nachricht senden:
	function sendSignalMessage(text) {
		let url = "https://api.callmebot.com/signal/send.php" +
				  "?phone=" + signalPhone +
				  "&apikey=" + signalKey +
				  "&text=" + text;


3️⃣ 
**Messaging aktivieren/deaktivieren**

Falls Ihr die Signalisierung über Messages nicht nutzen wollt, müsst Ihr folgenden Parameter auf `false` setzen.

	// Messagesteuerung:
	let useSignal = true;                // Signal-Benachrichtigungen aktivieren/deaktivieren

4️⃣ 
**Polling Intervall**

Alle 60 Sekunden werden die Daten in die Shelly Konsole geschrieben. Das Intervall kann hier angepasst werden (in Millisekunden)

       pollIntervalMs: 60000 // alle 60Sekunden werden die Werte in die Konsole geschrieben 


5️⃣ 
**Messenger Sende Intervall**

Alle 60 Minuten wird eine NAchricht an Signal oder Co. gesendet (wenn zugelassen und eingerichtet). Das Intervall kann hier angepasst werden (in Minuten )

         let signalIntervalMin = 60;  // Signal höchstens alle 60 Minuten



## Wie das mit den Scripten funktioniert?

Rufe die Shelly-Cloud-Umgebung auf und folge den Anweisungen entsprechend der Bilderserie:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/f045cbb6-95f8-4202-b208-ac45459b55c0" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/4967b875-90cd-45ab-bc21-7088003354dc" />

<img width="800"  alt="image" src="https://github.com/user-attachments/assets/c45632eb-32d4-4145-9da1-fcaec285d35b" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/4cf57245-f1e7-4b2b-bd77-070d5bdc1326" />


## Insight

HTTP://192.168.178.143/properties/report

http://192.YYY.XXX.ZZZ/properties/report liefert für einen SF2400Pro

```
{"timestamp":1777649723,"messageId":157,"sn":"EEEEEEEEEEEEEE","version":2,"product":"solarFlow2400Pro","properties":{"heatState":0,"packInputPower":0,"outputPackPower":0,"outputHomePower":0,"remainOutTime":59940,"packState":0,"electricLevel":100,"gridInputPower":0,"solarInputPower":0,"solarPower1":0,"solarPower2":0,"solarPower3":0,"solarPower4":0,"pass":0,"reverseState":0,"socStatus":0,"hyperTmp":2991,"gridOffPower":0,"dcStatus":0,"pvStatus":0,"acStatus":0,"dataReady":1,"gridState":1,"BatVolt":5095,"socLimit":1,"faultLevel":0,"acCouplingState":57344,"offGridState":0,"dryNodeState":1,"writeRsp":0,"acMode":1,"inputLimit":50,"outputLimit":0,"socSet":1000,"minSoc":200,"gridStandard":0,"gridReverse":2,"inverseMaxPower":1200,"lampSwitch":1,"gridOffMode":2,"IOTState":2,"Fanmode":0,"Fanspeed":0,"bindstate":0,"factoryModeState":0,"OTAState":0,"LCNState":0,"oldMode":0,"VoltWakeup":0,"ts":1777649146,"tsZone":14,"smartMode":1,"chargeMaxLimit":2400,"phaseSwitch":1,"batCalTime":0,"packNum":1,"rssi":-57,"is_error":0},"packData":[{"sn":"JO2A00000000000","packType":500,"socLevel":100,"state":0,"power":0,"maxTemp":3001,"totalVol":5090,"batcur":0,"maxVol":343,"minVol":336,"softVersion":4352}]}
```
