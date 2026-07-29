# 🔋 AkkuWatchDog — Shelly Akku-Überwachungsskript

## ⚠️ Warnhinweis

> **VORSICHT!**
> Dieses Skript **beobachtet nur** den Zustand deines Akkus.
> Es greift **nicht aktiv ein**, wenn du falsche Ladestrategien oder Spannungen einsetzt.
> Verwende es also **auf eigene Verantwortung!**
> **Teste ordentlich**

## Was macht der AkkuWatchDog?

✅ Das Script liest die Akkudaten der angeschlossenen Akkus aus (`minVol`, `maxVol`, `socLevel`, Temperatur). Alle Packs eines Geräts werden automatisch gefunden (Temperatur des Hyper/Hubs ist ebenfalls dabei).

✅ **NEU — Multi-Device:** Für zenSDK-Geräte kann eine **beliebige Anzahl Hubs** gleichzeitig überwacht werden (einfach als Liste in der Konfiguration eintragen). Das Script skaliert ohne Codeänderung von 1 auf N Geräte.

✅ **WARNUNG:** Wenn das `electricLevel` eines Geräts über die Vollschwelle steigt, wird eine Nachricht verschickt — **pro Gerät einzeln**, mit Label zur Identifikation.

✅ **WARNUNG:** Wenn `minVol` einer Zelle unter den Schwellwert fällt, wird eine Nachricht verschickt — **pro Gerät einzeln**.

✅ **NEU — Übertemperatur:** Wenn die Geräte-Temperatur (Hyper/Hub) den Schwellwert überschreitet, wird ebenfalls eine eigene Warnung verschickt — pro Gerät einzeln.

✅ Alle Warnschwellen (Voll, Unterspannung, Temperatur) gelten **global für alle konfigurierten Geräte gleichermaßen** — es gibt bewusst keine Schwellwerte pro Gerät, um die Konfiguration einfach zu halten.

✅ **STATUS:** Sendet zum Sonnenaufgang (`+Offset`) und zum Sonnenuntergang (`+Offset`) **eine einzige Sammel-Nachricht für alle Geräte gemeinsam**. Jede Zeile zeigt SOC, Geräte-Temperatur und die kleinste Zellspannung eines Geräts, identifiziert über die letzten 4 Zeichen seiner Seriennummer. Die Zeilenlänge pro Gerät ist fest, dadurch bleibt die Nachricht auch bei vielen Geräten kurz und wird nicht zum Problem für Messenger-APIs mit Längenlimits (mehr dazu unten unter „Beispielausgaben“).

✅ **NEU — Robustheit:** Wiederholungsversuche bei Verbindungsfehlern (konfigurierbar), ein Zyklus-Watchdog gegen hängende Durchläufe, und ein Fehler-Schwellenwert: Ist ein Gerät mehrfach in Folge nicht erreichbar, wird das **einmalig gemeldet** (inkl. automatischer „Fehler behoben“-Meldung, sobald es wieder erreichbar ist) — statt bei jedem Zyklus erneut zu spammen.

✅ Alle nötigen Konfigurationsparameter sind zentral in einem `CONFIG`-Block am Scriptanfang einstellbar.

✅ Benachrichtigungen funktionieren wahlweise über **Signal**, **WhatsApp** (beide via [Callmebot](https://www.callmebot.com)) oder einen **generischen Webhook** (z. B. für Home Assistant) — es ist immer genau **ein** Kanal gleichzeitig aktiv, umschaltbar über einen einzigen Konfigurationswert. (Telegram/Facebook werden von Callmebot ebenfalls angeboten, sind in diesem Script aber nicht als eigener Kanal verdrahtet — lassen sich nach demselben Muster ergänzen, oder laufen einfach über den Webhook-Kanal.)

✅ Die Schwellwerte für alle überwachten Werte sind als Konfigurationswerte definiert und jederzeit anpassbar.

## Systeme

- SF1200/SF2000
- Hyper
- alle ZenSDK-Devices (ab 2025, z. B. SF800, SF2400Pro, usw.) — **inklusive Multi-Device-Betrieb mit mehreren Hubs gleichzeitig**

## Was muss ich tun? (Kurzfassung)

- 1️⃣ Besorge Dir den Zugang zu den Serverdiensten von Zendure mit Script (nur für SF1200/2000 und Hyper nötig)
- 2️⃣ Richte mit diesen Zugangsdaten eine Verbindung in einem Shelly Device ein! (nur für SF1200/2000 und Hyper)
- 3️⃣ Richte eine Verbindung zu einem Messenger-Dienst ein [Callmebot](https://www.callmebot.com) (optional)
  - ohne einen Messenger-Dienst werden die Daten nur auf der Shelly-Konsole ausgegeben
- 4️⃣ Richte nun das **WatchDog-Script** ein.

## 1. Voraussetzung (Zugangsdaten)

**Achtung1:** Hast du bereits Deinen `APPKey` und `APPSecret`, dann kannst Du diesen Schritt überspringen! Gehe direkt zu 2.

**Achtung2:** Nur relevant für SF1200/2000 und Hyper, alle ZenSDK-Geräte werden lokal angesprochen! Gehe direkt zu 3.

Im Shelly Device muss eine MQTT-Verbindung zum Zendure-Server hergestellt werden. Dafür braucht man die Zugangsdaten.

D:\Uspace\git\Zendure-Stuff\shelly_script\AkkuWatchDogMulti

- [fertiges Script für Shelly zum Abfragen der Credentials](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/AkkuWatchDogMulti/GetSecretfromZendure), (⚠️ die Shelly Devices sollen direkt im WLAN/LAN hängen, nicht versteckt hinter irgendwelchen Power-LAN Repeatern, das ist eine häufige Fehlerquelle beim Request der Credentials).

Für dieses Script braucht Ihr die **Seriennummer** Eures Hubs und die **EMail-Adresse** mit der Euer Hub registriert ist. Die Daten sind im Script an entsprechender Stelle zu ersetzen.

```
// Seriennummer & Account hier eintragen:
let SN = "SERIENNUMMER_HUB";
let ACCOUNT = "EMAIL_HUB_ANMELDUNG";
```

Dieses Script ladet Ihr nun in die Script-Engine des Shelly Devices und startet es.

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

**Achtung:** Nur relevant für SF1200/2000 und Hyper, alle ZenSDK-Geräte werden lokal angesprochen! Gehe direkt zu 3.

Mit diesen Daten richtet man dann auf dem Shelly-Device zunächst eine MQTT-Verbindung ein. Achtet auf korrekte Schreibweise von `Serveradresse`, `AppKey` und `AppSecret`.

<img height="600" alt="image" src="https://github.com/user-attachments/assets/694b05b0-878e-4629-9544-9c73f905a521" />

Nach SAVE und REBOOT sollte „Device is connected“ stehen.

<img height="600" alt="image" src="https://github.com/user-attachments/assets/255fb4f4-63c7-46a2-9ad2-6f9367f73576" />

## 3. Messenger Deiner Wahl anbinden

**Achtung:** Wer kein Messaging möchte, kann das im AkkuWatchDog deaktivieren und diesen Punkt hier überspringen. Gehe direkt zu Punkt 4.

Über [Callmebot](https://www.callmebot.com) organisiert man sich einen kostenfreien API-Key für den Messenger seiner Wahl (Signal, Telegram, Whatsapp, Facebook).

(WIE?: man sendet eine Nachricht an den BOT von **seinem Messenger** und erhält den API-Key und eine PHONE-ID zurück, siehe Webseite von CallMeBot.)

Hier das Beispiel für Signal-Messenger:
```
Richtet im Messenger (hier Signal) einen Kontakt ein mit +34 644 52 74 88 (nennt den Kontakt wie ihr wollt)
Sendet folgende Nachricht mit dem Messenger (hier Signal) an den neuen Kontakt: "I allow callmebot to send me messages"
Der BOT antwortet mit dem persönlichen apikey
```

_Info: die Phone-ID, die zurückkommt, ist ggf. eine eindeutige 🆔, die so aussehen kann (nur Beispiel): 25a7d32b-0c51-44d8-b11b-c5bc73294abc. Ihr könnt die API mit der UUID anstelle der Telefonnummer verwenden._

<img width="450" height="467" alt="image" src="https://github.com/user-attachments/assets/e4849b80-851e-4e43-9c47-50db11ecd77b" />

**Alternative — Webhook (z. B. Home Assistant):** Statt Signal/WhatsApp kann das Script eine Nachricht auch per POST-Request an eine beliebige Webhook-URL senden (JSON-Body `{"message": "..."}`). Praktisch, wenn du ohnehin Home Assistant nutzt: dort per `persistent_notification.create` oder `notify.notify` weiterverarbeiten. Kein CallMeBot-Account nötig, dafür muss der Webhook in deinem Zielsystem existieren.

Wenn Ihr einen anderen Messenger nutzt, schaut auf [Callmebot](https://www.callmebot.com) nach.

## 4. Das Shelly Script — Der AkkuWatchDog

**IMMER** den aktuellen Code verwenden, es gibt Varianten:

- für alle zenSDK Hubs (ab SF800 aufwärts)
  - **NEU:** Multi-Device-Variante (beliebig viele Geräte, Sammel-Status, Robustheits-Features) 
    - [Multi-Variante](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/AkkuWatchDogMulti/zenSDKWatchDog_multi)
  - [die alte zenSDK Einzelgerätevariante](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/AkkuWatchDogMulti/zenSDKWatchDog)

- SF1200/2000:
  - [nur Warnung, ohne Statusmeldungen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/AkkuWatchDogMulti/Shelly_Akku_Volt)
  - [Warnung- und Statusmeldungen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/AkkuWatchDogMulti/Shelly_Akku_Volt_Status)

- Hyper: (Überwachung der Gerätetemperatur des Hyper ist ontop dabei)
  - [nur Warnung, ohne Statusmeldungen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/AkkuWatchDogMulti/Shelly_Akku_Volt_Hyper_Temp)
  - [Warnung- und Statusmeldungen](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/AkkuWatchDogMulti/Shelly_Volt_Akku_Hyper_Temp_Status)

### Konfiguration (Multi-Device-Variante)

Das Script ist noch zu konfigurieren — alles zentral im `CONFIG`-Block am Anfang der Datei.

1️⃣ **Geräte eintragen** (ersetzt die frühere einzelne `url`-Zeile):

```js
devices: [
  { ip: "192.168.178.143", label: "SF2400",     enabled: true },
  { ip: "192.168.178.144", label: "Fatamorgana", enabled: true },
  { ip: "192.168.178.145", label: "Hub3",        enabled: true }
],
```

Pro Gerät: die IP-Adresse des Hubs, ein frei wählbares Label für Logs/Meldungen, und `enabled` zum schnellen Ein-/Ausschalten ohne das Gerät aus der Liste zu löschen. Beliebig viele Einträge möglich.

2️⃣ **Nachrichtenkanal wählen:**

```js
signal: {
  enabled: true,                // Benachrichtigungen an/aus
  typ: "SIGNAL",                 // "SIGNAL", "WHATSAPP" oder "WEBHOOK"
  phone: "PHONE-STRING",         // nur SIGNAL/WHATSAPP
  apiKey: "YOUR_API_KEY",        // nur SIGNAL/WHATSAPP
  webhookUrl: "http://<IP>:8123/api/webhook/<deine-webhook-id>"  // nur WEBHOOK
},
```

Genau ein `typ` ist zur gleichen Zeit aktiv.

3️⃣ **Schwellwerte** (gelten global für alle Geräte):

```js
vollSchwelle: 99,    // % - ab wann ein Gerät als "voll" gilt
entladeReset: 90,    // % - ab wann eine erneute Vollmeldung wieder möglich ist
minVoltWarn: 2.9,     // V - Unterspannungsgrenze je Zelle
minVoltReset: 3.1,    // V - Erholungsgrenze
tempWarn: 45.0,       // Grad C - Übertemperatur-Warnung
tempReset: 30.0,      // Grad C - Erholungsgrenze
sunriseOffset: 0,     // Minuten (negativ = davor, positiv = danach)
sunsetOffset: 0,
```

Es wird so lange keine erneute Meldung geschickt, bis der jeweilige Reset-Wert wieder über-/unterschritten wurde.

4️⃣ **Betriebsparameter** (Neu gegenüber der Einzelgerät-Version, betreffen Stabilität beim Skalieren):

```js
pollIntervalMs: 60000,   // Zyklus-Intervall - Minimum 60000 ms, wird sonst automatisch angehoben
httpTimeout: 8,          // Sekunden pro Geräte-Anfrage
maxRetries: 3,           // Wiederholungen bei Verbindungsfehlern
retryDelayMs: 2000,      // Wartezeit zwischen Wiederholungen
errorThreshold: 5,       // Meldung erst nach so vielen Fehlversuchen in Folge
watchdog: 30000,         // Notbremse für einen kompletten Zyklus (wird ggf. automatisch angehoben)
```

⚠️ Nutzt die Schwellwerte zum Testen, ihr könnt sie auf andere Werte setzen, um zu schauen, ob alles funktioniert. DO IT.

5️⃣ **Achtung: Struktur einer Messengernachricht**

Nur relevant, wenn ihr selbst was an den Nachrichtentexten ändert.

Wenn Ihr eigene Nachrichten kreiert, achtet auf EINFACHE Texte: Shelly bzw. der Empfänger kann einen Request ggf. stillschweigend ablehnen (kein HTTP-Fehler, weil der Aufruf formal gültig ist, aber der Server die Anfrage verwirft oder ignoriert).

Die Multi-Device-Variante prüft beim Webhook-Kanal inzwischen den tatsächlichen HTTP-Statuscode der Antwort (nicht nur, ob der Request technisch rausging) und kann bei aktiviertem Debug-Modus den Antwort-Body mitloggen — das hilft, genau diese Art von „stillem“ Fehler schnell zu erkennen.

### Konfiguration (MQTT-Scripte: SF1200/2000 und Hyper)

Die vier klassischen Scripte (`Shelly_Akku_Volt`, `Shelly_Akku_Volt_Hyper_Temp`, `Shelly_Akku_Volt_Status`, `Shelly_Volt_Akku_Hyper_Temp_Status`) sprechen die Geräte **nicht lokal per REST** an, sondern über die **MQTT-Verbindung zum Zendure-Server** (siehe Abschnitte 1 und 2 oben, `AppKey`/`AppSecret`). Sie sind **Einzelgerät-Scripte** ohne `devices[]`-Liste — jede Instanz überwacht genau einen `AppKey`-Kontext. Die Konfiguration erfolgt über einzelne `let`-Variablen am Scriptanfang, nicht über einen `CONFIG`-Block.

**Welches Script hat welche Einstellungen:**

| Einstellung | Shelly_Akku_Volt | Shelly_Akku_Volt_Hyper_Temp | Shelly_Akku_Volt_Status | Shelly_Volt_Akku_Hyper_Temp_Status |
|---|---|---|---|---|
| `mqttTopic` | ✅ | ✅ | ✅ | ✅ |
| `signalPhone` / `signalKey` | ✅ | ✅ | ✅ | ✅ |
| `useSignal` (an/aus-Schalter) | ✅ | ⚠️ **fehlt** | ✅ | ✅ |
| `vollSchwelle` / `entladeReset` / `minVoltWarn` / `minVoltReset` | ✅ | ✅ | ✅ | ✅ |
| `tempWarn` / `tempReset` | – | ✅ | – | ✅ |
| `sunriseOffset` / `sunsetOffset` + Sammel-Status | – | – | ✅ | ✅ |

⚠️ **Bei `Shelly_Akku_Volt_Hyper_Temp` gibt es keinen `useSignal`-Schalter** — Nachrichten werden immer verschickt. Wer das deaktivieren will, muss den Aufruf `sendSignalMessage(...)` im Code selbst auskommentieren.

1️⃣ **MQTT-Topic** (euer `AppKey` aus Schritt 1):

```js
let mqttTopic = "MYAppKEY/#";
```

`MYAppKEY` durch den echten AppKey ersetzen, den ihr in Schritt 1 von Zendure erhalten habt. Das `/#`-Suffix bleibt stehen (MQTT-Wildcard für alle Unter-Themen).

2️⃣ **Signal/CallMeBot-Zugangsdaten** (in allen vier Scripten gleich benannt):

```js
let signalPhone = "PHONE-STRING";    // z. B. +4917XXXXXXXX oder UUID
let signalKey   = "YOUR_API_KEY";
```

3️⃣ **Messaging an/aus** (wo vorhanden, siehe Tabelle oben):

```js
let useSignal = true;
```

4️⃣ **Schwellwerte** (in allen vier Scripten vorhanden):

```js
let vollSchwelle = 99;    // Prozent, ab wann Akku als "voll" gilt
let entladeReset = 95;    // Prozent, ab wann erneute Vollmeldung erlaubt ist
let minVoltWarn  = 3.0;   // Volt, Unterspannungsgrenze
let minVoltReset = 3.1;   // Volt, Erholungsgrenze
```

Nur in den beiden Hyper-Varianten zusätzlich:

```js
let tempWarn  = 40.0;     // °C, Temperaturgrenze für Alarm
let tempReset = 30.0;     // °C, Grenze für Rücksetzen der Warnung
```

5️⃣ **Sonnenaufgang/-untergang-Offsets** (nur in den beiden „_Status“-Varianten):

```js
let sunriseOffset = 0;    // Minuten (negativ = davor, positiv = danach)
let sunsetOffset  = 0;    // Minuten
```

**Wichtiger Unterschied zur Multi-Device-Variante:** Der Sammel-Status dieser vier Scripte listet **alle Zell-Packs des einen angeschlossenen Hubs** einzeln auf (eine Zeile pro Pack, mit SOC und minV) — nicht mehrere Geräte. Da hier immer nur ein Hub pro Script-Instanz überwacht wird, ist Nachrichtenlänge in der Praxis kein Thema; die feste Kurzform aus der Multi-Device-Variante (letzte 4 SN-Zeichen, ein Wert pro Kennzahl) wurde hier bewusst nicht übernommen, weil sie für diesen Anwendungsfall keinen Vorteil bringt.


## Script starten

Nach dem Scriptstart seht Ihr in der Konsole erste Daten.

**Achtung:** Die Datenbereitstellung kann dauern, erst recht bei mehreren Akkus. Gebt dem Script also Zeit.

<img width="607" alt="image" src="https://github.com/user-attachments/assets/559c51ed-a4e4-4fc1-822e-216fce850da6" />

**Beispiel einer Log-Ausgabe** (MQTT-Script, hier `Shelly_Akku_Volt_Status` mit einem Hub und zwei Packs — die Reihenfolge kann leicht variieren, da Signal-Versand und MQTT-Nachrichten asynchron eintreffen):

```
⚡ Starte AkkuVolt-Watchdog — bitte vorsichtig benutzen!
✅ Sunrise Schedule (@sunrise+0) erstellt
✅ Sunset Schedule (@sunset+0) erstellt
📨 Sende Signal-Nachricht...
📡 Überwachung aktiv. Astro-Berichte geplant.
✅ Nachricht erfolgreich gesendet.
UNKN JO2A00000000000: 74% 3.32V .. 3.43V 27.1°
UNKN JO2A00000000001: 77% 3.31V .. 3.42V 27.3°
```

Für die Multi-Device-Variante (mehrere zenSDK-Hubs gleichzeitig) sieht das Start-Banner deutlich ausführlicher aus und es gibt zusätzlich eine kompakte Pro-Gerät-Zeile nach jedem Poll-Zyklus — siehe „Beispielausgaben“ direkt im Anschluss.

## Beispielausgaben

**Start-Banner in der Konsole** (Auszug, 3 Geräte konfiguriert):

```
--------------------------------
Version 1.0 Multi-Device
AkkuVolt Watchdog Multi-Device gestartet
Geraete    : 3 konfiguriert, 3 aktiv
  - [dev0] SF2400 (192.168.178.143)
  - [dev1] Fatamorgana (192.168.178.144)
  - [dev2] Hub3 (192.168.178.145)
Intervall  : 60000 ms
HTTP-Timeout: 8 s | Retries: 3 | Retry-Delay: 2000 ms
Watchdog   : 68000 ms
Err.Thresh : 5
Voll ab    : 99% (Reset bei 90%)
MinVolt-Warn: 2.9V (Reset bei 3.1V)
Temp-Warn  : 45 Grad C (Reset bei 30 Grad C)
Nachrichten: aktiviert (SIGNAL)
--------------------------------
```

**Konsolen-Ausgabe pro Zyklus** (nicht als Nachricht, nur im Log — eine Zeile pro Gerät nach jedem Poll-Durchlauf, mit Label zur besseren Lesbarkeit):

```
Geraete-Status:
  SF2400 (CD56: 75%, 28.4grd, 3.25V)
  Fatamorgana (EF78: 72%, 38.4grd, 3.15V)
  Hub3 (GH90: n/a, n/a, n/a)
```

**Sammel-Status zum Sonnenaufgang/-untergang** (eine Nachricht, alle Geräte, feste Zeilenlänge pro Gerät — die letzten 4 Zeichen der Seriennummer identifizieren das Gerät):

```
🌅 Morgen-Update:
CD56: 75%, 28.4grd, 3.25V
EF78: 72%, 38.4grd, 3.15V
GH90: 52%, 36.4grd, 2.90V
```

Nicht erreichbare Geräte bleiben in der Liste, zeigen aber `n/a` für alle Werte statt veralteter Zahlen:

```
🌇 Abend-Update (Sonnenuntergang):
CD56: 78%, 27.1grd, 3.28V
EF78: n/a, n/a, n/a
GH90: 55%, 35.0grd, 2.95V
```

**Einzelmeldungen** (jeweils pro Gerät, mit Label zur Zuordnung):

```
🔋 SF2400: Akku ist jetzt voll (99%)
```
```
⚠️ Fatamorgana: Zelle JO2A00000000000 hat nur 2.87V!
```
```
🔥 Hub3: Achtung! Geraete-Temperatur zu hoch: 47.2 °C
```

**Fehler-Schwellenwert erreicht** (nach `errorThreshold` aufeinanderfolgenden Fehlversuchen, inkl. automatischer Erholungs-Meldung):

```
Fatamorgana Fehler (connect): Geraet nicht erreichbar (...)
5 Versuche in Folge fehlgeschlagen.
```
```
Fatamorgana: Fehler (connect) behoben, laeuft wieder normal.
```

**Start-Meldung** (einmalig, unabhängig vom ersten Poll-Zyklus):

```
✅ AkkuVolt Watchdog Multi-Device gestartet (3 von 3 Geraeten aktiv).
```

## Wie das mit den Scripten funktioniert?

Rufe die Shelly-Cloud-Umgebung auf und folge den Anweisungen entsprechend der Bilderserie:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/f045cbb6-95f8-4202-b208-ac45459b55c0" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/4967b875-90cd-45ab-bc21-7088003354dc" />

<img width="800"  alt="image" src="https://github.com/user-attachments/assets/c45632eb-32d4-4145-9da1-fcaec285d35b" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/4cf57245-f1e7-4b2b-bd77-070d5bdc1326" />

## Insight

`HTTP://192.168.178.143/properties/report`

`http://192.YYY.XXX.ZZZ/properties/report` liefert für einen SF2400Pro:

```json
{"timestamp":1777649723,"messageId":157,"sn":"EEEEEEEEEEEEEE","version":2,"product":"solarFlow2400Pro","properties":{"heatState":0,"packInputPower":0,"outputPackPower":0,"outputHomePower":0,"remainOutTime":59940,"packState":0,"electricLevel":100,"gridInputPower":0,"solarInputPower":0,"solarPower1":0,"solarPower2":0,"solarPower3":0,"solarPower4":0,"pass":0,"reverseState":0,"socStatus":0,"hyperTmp":2991,"gridOffPower":0,"dcStatus":0,"pvStatus":0,"acStatus":0,"dataReady":1,"gridState":1,"BatVolt":5095,"socLimit":1,"faultLevel":0,"acCouplingState":57344,"offGridState":0,"dryNodeState":1,"writeRsp":0,"acMode":1,"inputLimit":50,"outputLimit":0,"socSet":1000,"minSoc":200,"gridStandard":0,"gridReverse":2,"inverseMaxPower":1200,"lampSwitch":1,"gridOffMode":2,"IOTState":2,"Fanmode":0,"Fanspeed":0,"bindstate":0,"factoryModeState":0,"OTAState":0,"LCNState":0,"oldMode":0,"VoltWakeup":0,"ts":1777649146,"tsZone":14,"smartMode":1,"chargeMaxLimit":2400,"phaseSwitch":1,"batCalTime":0,"packNum":1,"rssi":-57,"is_error":0},"packData":[{"sn":"JO2A00000000000","packType":500,"socLevel":100,"state":0,"power":0,"maxTemp":3001,"totalVol":5090,"batcur":0,"maxVol":343,"minVol":336,"softVersion":4352}]}
```

**Wichtig fürs Script-Verständnis:** Es gibt **zwei verschiedene Seriennummern** in dieser Antwort:
- `sn` auf der obersten Ebene (hier `"EEEEEEEEEEEEEE"`) = Seriennummer des **Hubs selbst**. Wird in der Multi-Device-Sammel-Nachricht (letzte 4 Zeichen) zur Identifikation verwendet.
- `packData[].sn` (hier `"JO2A00000000000"`) = Seriennummer des **einzelnen Akku-Packs**. Wird in den Unterspannungs-Warnungen verwendet, da ein Hub mehrere Packs haben kann.

Wer das Script anpasst: `sn` liegt auf oberster Ebene, **nicht** innerhalb von `properties` — ein leicht zu übersehender Stolperstein.