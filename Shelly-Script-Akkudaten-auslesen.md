# 🔋 AkkuWatchDog — Shelly Akku-Überwachungsskript

## ⚠️ Warnhinweis

> **VORSICHT!**
> Dieses Skript **beobachtet nur** den Zustand deines Akkus.
> Es greift **nicht aktiv ein**, wenn du falsche Ladestrategien oder Spannungen einsetzt.
> Verwende es also **auf eigene Verantwortung!**
> **Teste ordentlich**


## Was macht der AkkuWatchDog?
✅ Das Script liest einige Akkudaten der am Solarflow angeschlossenen Akkus aus. (`minVol`, `maxVol`,`soclevel`, `temperatur`). Es werden alle Akkus automatisch gefunden. (Temperatur des Hypers auch dabei) 

✅ **WARNUNG:** Wenn der `electriclevel `des Systems größer 99% erreicht, wird eine Nachricht an einen Messenger geschickt.

✅ **WARNUNG:** Wenn `minVol `unter einen Schwellwert fällt, wird eine Nachricht an einen Messenger geschickt. 

✅ **STATUS:** Sendet zum Sonnenaufgang `+Offset` und zum Sonnenaufgang `+Offset` eine Zustandsmeldung an einen Messenger.  (`minVol`, `soclevel`)

✅ Alle nötigen Konfigurationsparameter sind im Script einstellbar.

✅ Benachrichtigungen für „Akku voll“ und „Zelle unter 3 V“ funktionieren hier mit **Signal** (aber anpassbar für **Whatsapp**, **Telegram**)

✅ Die Schwellwerte für die Benachrichtigungen der zu überwachenden Werte sind als Variablen definiert und können im Script angepasst werden 

## Systeme
- SF1200/SF2000
- Hyper
- **NEU:** alle ZenSDK-Devices (ab 2025, z.B. SF800, SF2400Pro, usw.)

## Was muss ich tun? (Kurzfassung)

- 1️⃣ Besorge Dir den Zugang zu den Serverdiensten von Zendure mit Script
- 2️⃣ Richte mit diesen Zugangsdaten eine Verbindung in einem Shelly Device ein!
- 3️⃣ Richte eine Verbindung zu einem Messenger Dienst ein [Callmebot](https://www.callmebot.com) (optional)
  - ohne einen Messenger Dienst werden die Daten nur auf der Shelly Konsole ausgegeben 
- 4️⃣ Richte nun das **WatchDog-Script** ein.


## 1. Voraussetzung (Zugangsdaten)

**Achtung1:** Hast du bereits Deinen `APPKey` und `APPSecret`, dann kannst Du diesen Schritt überspringen! Gehe direkt zu 2.

**Achtung2:** Nur relevant für SF1200/2000 und Hyper, alle ZenSDK Geräte werden lokal angesprochen! Gehe direkt zu 3.

Im Shelly Device muss eine MQTT Verbindung zum Zendure Server hergestellt werden. Dafür braucht man die Zugangsdaten.

- [fertiges Script für Shelly zum Abfragen der Credentials](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/GetSecretfromZendure), (⚠️ die Shelly Devices sollen direkt im WLAN/LAN hängen, nicht versteckt hinter irgendwelchen Power—LAN Repeatern, das ist eine häufige Fehlerquelle beim Request der Credentials).

Für dieses Script braucht Ihr die **Seriennummer** Eures Hubs und die **EMail Adresse** mit der Euer Hub registriert ist. Die Daten sind im Script an entsprechender Stelle zu ersetzen.

```
// Seriennummer & Account hier eintragen:
let SN = "SERIENNUMMER_HUB";
let ACCOUNT = "EMAIL_HUB_ANMELDUNG";
```

Dieses Script ladet Ihr nun in die Script Engine des Shelly Devices und startet es.

[Wie bringe ich Scripte in ein Shelly-Device?](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen#wie-das-mit-den-scripten-funktioniert)

**Im Ergebnis erhaltet Ihr:**

`Serveradresse` und den `AppKey` und das `AppSecret`

```
// ============= Ende Secret =============
// richtige Antwort von Zendure: 
// {"code":200,"success":true,"data":
// {"appKey":"myAPPKEY","secret":"mySECRET",
// "mqttUrl":"myMQTTURL","port":1883},"msg":"Operation successful"}

//Manchmal geben beide Serverregionen gültige Credentials zurück — du bekommst also vielleicht zwei Sätze:
//EU-Key + MQTT-Server für Europa
//Global-Key + MQTT-Server für International

//Du musst dann den Satz verwenden, je nachdem, wo deine Geräte JETZT angemeldet ist.
```

Daten gut speichern!

## 2. Verbindung einrichten (Shelly Device)

**Achtung:** Nur relevant für SF1200/2000 und Hyper, alle ZenSDK Geräte werden lokal angesprochen! Gehe direkt zu 3

Mit diesen Daten richtet man dann auf dem Shelly-Device zunächst eine MQTT-Verbindung ein. Achtet auf korrekte Schreibweise von `Serveradresse `und `AppKey `und `AppSecret`

<img height="600" alt="image" src="https://github.com/user-attachments/assets/694b05b0-878e-4629-9544-9c73f905a521" />

Nach SAVE und REBOOT sollte da Device is connected stehen. 

<img height="600" alt="image" src="https://github.com/user-attachments/assets/255fb4f4-63c7-46a2-9ad2-6f9367f73576" />

## 3. Messenger Deiner Wahl anbinden 

**Achtung:** Wer kein Messaging möchte, kann das im AkkuWatchDog deaktivieren und diesen Punkt hier überspringen. Gehe direkt zu Punkt 4.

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

Die Kommunikation sieht beispielhaft so aus:

<img width="450" height="467" alt="image" src="https://github.com/user-attachments/assets/e4849b80-851e-4e43-9c47-50db11ecd77b" />


Wenn Ihr einen anderen Messenger nutzt, schaut auf [Callmebot](https://www.callmebot.com) nach.


## 4. Das Shelly Script — Der AkkuWatchDog

**IMMER** den aktuellen Code verwenden, es gibt Varianten 

- für alle zenSDK Hubs (ab SF800 aufwärts)
  - [Warnung- und Statusmeldungen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zenSDKWatchDog) 

- SF1200/2000: 
  - [nur Warnung, ohne Statusmeldungen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Shelly_Akku_Volt)
  - [Warnung- und Statusmeldungen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Shelly_Akku_Volt_Status)

- Hyper: (Überwachung der Gerätetemperatur des Hyper ist ontop dabei)
  - [nur Warnung, ohne Statusmeldungen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Shelly_Akku_Volt_Hyper_Temp)
  - [Warnung- und Statusmeldungen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Shelly_Volt_Akku_Hyper_Temp_Status)

### Konfiguration

Das Script ist noch zu konfigurieren:

1️⃣ 
**Daten aus Schritt 1:**

🅰️ Nur relevant für SF1200/2000 und Hyper

Den `Appkey` im Script für "MyAppKey" einsetzen.

	// MQTT-Topic deines BMS oder Gateways:
	let mqttTopic   = "MYAppKEY/#";

🅱️ relevant für alle zenSDK Geräte (ab 2025, SF800 bis SF2400Pro): die IP Adresse Eures Hubs eingeben.

       url: "http://192.168.178.143/properties/report", // Change your IP HERE 

2️⃣ 
**Daten aus Schritt 3:**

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
**Schwellwerte**

Stellt Euch die Schwellwerte entsprechend ein. 
Eine Meldung wird geschickt beim Erreichen des Schwellwertes/Warnschwelle. Es wird so lange keine Meldung mehr geschickt bis der jeweilige RESET-Wert wieder über-/unterschritten wird.

	// Schwellwerte:
	let vollSchwelle = 99;               // Prozent, ab wann Akku als „voll“ gilt, größer als....!!!
	let entladeReset = 95;               // Prozent, ab wann erneute Vollmeldung erlaubt ist
	let minVoltWarn  = 3.0;              // Volt, Unterspannungsgrenze, kleiner als...!!!
	let minVoltReset = 3.1;              // Volt, Erholungsgrenze zum Zurücksetzen der Warnung
 	// Statusmeldungen zum Sunrise, Sundown mit Offset
	let sunriseOffset = -5;              // Minuten (negativ = davor, positiv = danach)
	let sunsetOffset  = 10;              // Minuten


4️⃣
**Messaging aktivieren/deaktivieren**

Falls Ihr die Signalisierung über Messages nicht nutzen wollt, müsst Ihr folgenden Parameter auf `false` setzen.

	// Messagesteuerung:
	let useSignal = true;                // Signal-Benachrichtigungen aktivieren/deaktivieren

⚠️ Benutzt die Schwellwerte zum Testen, ihr könnt sie auf andere Werte setzen, um zu schauen, ob alles funktioniert. DO IT.


5️⃣ 
**Achtung: Struktur einer Messengernachricht**

Nur relevant, wenn ihr was ändert!

Wenn Ihr selber Nachrichten für Euren Messenger kreiert, dann achtet daher auf EINFACHE Texte: 

Shelly bricht den Request ggf. stillschweigend ab (gibt keinen HTTP-Fehler, weil der Aufruf formal gültig ist, aber der Server die Anfrage verwirft).


[Doku des Shelly Scriptes](https://github.com/surfer1264/Zendure-Stuff/wiki/Doku-Shelly-Script) - in einer seiner ersten Fassungen

## Script starten

Nach dem Scriptstart seht Ihr in der Konsole erste Daten.

**Achtung:** Die Datenbereitstellung kann dauern, erst Recht bei mehreren Akkus. Gebt dem Script also Zeit

<img width="607" alt="image" src="https://github.com/user-attachments/assets/559c51ed-a4e4-4fc1-822e-216fce850da6" />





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
