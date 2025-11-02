# 🔋 AkkuWatchDog — MQTT Akku-Überwachungsskript

## ⚠️ Warnhinweis

> **VORSICHT!**
> Dieses Skript **beobachtet nur** den Zustand deines Akkus.
> Es greift **nicht aktiv ein**, wenn du falsche Ladestrategien oder Spannungen einsetzt.
> Verwende es also **auf eigene Verantwortung!**
> **Teste ordentlich**

Ursprünglicher Ideengeber: [ZenUser10Ldv6SB](https://forum.zendure.com/u/f7e50a091fedb1f53a7cca42923a3247)

[Doku des Shelly Scriptes](https://github.com/surfer1264/Zendure-Stuff/wiki/Doku-Shelly-Script) - in einer seiner ersten Fassungen

## Was macht das Script
✅ Das Script liest einige Akkudaten der am Solarflow angeschlossenen Akkus aus. (`minVol`, `maxVol`,`soclevel`, `temperatur`)

✅ Wenn der `electriclevel `des Systems größer 99% erreicht, wird eine Nachricht an einen Messenger geschickt.

✅ Wenn `minVol `unter einen Schwellwert fällt, wird eine Nachricht an einen Messenger geschickt.

✅ Alle Konfigurationsparameter (Topic, Telefonnummer, AppKey, ) sind jetzt oben im Script einstellbar.

✅  Benachrichtigungen für „Akku voll“ und „Zelle unter 3 V“ funktionieren hier mit Signal (aber anpassbar für Whatsapp, Telegram)

✅ Die Schwellwerte für die Benachrichtigungen der zu überwachenden Werte sind als Variablen definiert und können im Script oben angepasst werden 

## 1. Voraussetzung 
Im Shelly Device muss eine MQTT Verbindung zum Zendure Server hergestellt werden. 

Hierfür benötigt man die `Serveradresse `und den `AppKey `und das `AppSecret` 
- Siehe [HIER](https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant) ), dort wird kurz erklärt, wie ihr unter Windows oder Linux mit dem _curl_ Befehl an diese Daten kommt.
- oder Siehe hier ein fertiges Script für Shelly zum Abfragen der Credentials: https://github.com/surfer1264/Zendure-Stuff/blob/main/GetSecretfromZendure

Mit diesen Daten richtet man dann mit dem Shelly-Device zunächst eine MQTT-Verbindung ein.

<img height="600" alt="image" src="https://github.com/user-attachments/assets/694b05b0-878e-4629-9544-9c73f905a521" />

Nach SAVE und REBOOT

<img height="600" alt="image" src="https://github.com/user-attachments/assets/255fb4f4-63c7-46a2-9ad2-6f9367f73576" />


Den `Appkey` braucht man dann noch für das folgendes Shelly-Script und muss dort gegen "MyAppKey" ersetzt werden in folgender Zeile.

	// MQTT-Topic deines BMS oder Gateways:
	let mqttTopic   = "MYAppKEY/#";

## 2. Voraussetzung 

Über [Callmebot](https://www.callmebot.com) organisiert man sich einen kostenfreien API-Key für den Messenger seiner Wahl

- Signal
- Telegram
- Whatsapp
- Facebook

(WIE?: man sendet eine Nachricht an den BOT von seinem Messenger und erhält den API-Key und eine PHONE-ID zurück, siehe Webseite von CallMeBot)

im SourceCode des folgenden Scrip ist dann `API-Key` und `Phone-Number` in den entsprechenden zwei Zeilen zu ersetzen (beispielhaft hier für Signal)

	// Signal (CallMeBot) Einstellungen:
	let signalPhone = "PHONE-STRING";    // z. B. +4917XXXXXXXX
	let signalKey   = "YOUR_API_KEY";    // dein API Key


Für Whatsapp und andere Dienste sieht der String, bzw- die Reihenfolge ggf. etwas anders aus (die Beispiele seht Ihr auf der Webseite von [Callmebot](https://www.callmebot.com))

Dies ist der Aufruf für Signal. der url-Aufbau für die anderen beiden Messenger ist leicht anzupassen.

	// Signal-Nachricht senden:
	function sendSignalMessage(text) {
		let url = "https://api.callmebot.com/signal/send.php" +
				  "?phone=" + signalPhone +
				  "&apikey=" + signalKey +
				  "&text=" + text;

	// Whatsapp-Nachricht senden: TESTEN/TESTEN
	function sendSignalMessage(text) {
		let url = "https://api.callmebot.com/whatsapp.php" +
				  "?phone=" + signalPhone +
				   "&text=" + text +;
				   "&apikey=" signalKey;

## 3. Schwellwerte

Stellt Euch die Schwellwerte entsprechend ein. 
Eine Meldung wird geschickt beim Erreichen des Schwellwertes/Warnschwelle. Es wird so lange keine Meldung mehr geschickt bis der jeweilige RESET-Wert Über/unterschritten wird.

	// Schwellwerte:
	let vollSchwelle = 99;               // Prozent, ab wann Akku als „voll“ gilt, größer als....!!!
	let entladeReset = 95;               // Prozent, ab wann erneute Vollmeldung erlaubt ist
	let minVoltWarn  = 3.0;              // Volt, Unterspannungsgrenze, kleiner als...!!!
	let minVoltReset = 3.1;              // Volt, Erholungsgrenze zum Zurücksetzen der Warnung

## Achtung: Struktur einer Messengernachricht

Wenn Ihr selber Nachrichten für Euren Messenger kreiert, dann achtet auf EINFACHE Texte: 
Leerzeichen, Sonderzeichen, Symbole sind nicht erlaubt!🚫 (ohne Vorkehrungen)

**Beispiel:**

Wenn `text = "ONLY A TEST Akku ist jetzt voll (1%)"` ist, dann enthält es Leerzeichen und Sonderzeichen 

Shelly bricht den Request stillschweigend ab (gibt keinen HTTP-Fehler, weil der Aufruf formal gültig ist, aber der Server die Anfrage verwirft).

Erlaubt ist

`text = "ONLY_A_TEST_Akku_ist_jetzt_voll_(" + Zen + "%)")`

Um die Funktionsfähigkeit des Sendens zu testen, nehmt den Kommentarbegrenzer // aus der letzten Zeile raus, startet das Script und schaut, ob die Nachricht ankommt. Hinterher baut Ihr die Kommentarbegrenzer // wieder ein.


## Das Shelly Script

IMMER den aktuellen Code verwenden: [HIER](https://github.com/surfer1264/Zendure-Stuff/blob/main/Shelly_Akku_Volt)

Alternative für Hyper (Überwachung der Gerätetemperatur des Hyper): [HIER](https://github.com/surfer1264/Zendure-Stuff/blob/main/Shelly_Akku_Volt_Hyper_Temp)


	// ========== AkkuVolt Watchdog mit Signal-Benachrichtigungen ==========
	// Erkennt Akku-Zustand und sendet Nachrichten bei:
	//  - Akku voll (>= 99 %)
	//  - Unterspannung einzelner Zellen (< 3.0 V)

	print("⚡ Starte AkkuVolt-Watchdog — bitte vorsichtig benutzen!");

	// ==================== EINSTELLUNGEN ====================

	// MQTT-Topic deines BMS oder Gateways:
	let mqttTopic   = "MYAppKEY/#";

	// Signal (CallMeBot) Einstellungen:
	let signalPhone = "PHONE-STRING";    // z. B. +4917XXXXXXXX
	let signalKey   = "YOUR_API_KEY";    // dein API Key

	// Schwellwerte:
	let vollSchwelle = 99;               // Prozent, ab wann Akku als „voll“ gilt
	let entladeReset = 90;               // Prozent, ab wann erneute Vollmeldung erlaubt ist
	let minVoltWarn  = 3.0;              // Volt, Unterspannungsgrenze
	let minVoltReset = 3.1;              // Volt, Erholungsgrenze zum Zurücksetzen der Warnung

	// ==================== VARIABLEN ====================
	let Zen = 1;                         // Gesamt-Ladezustand
	let bat = 9;                         // Akku-Arbeitsmodus
	let modus = "OPEN ";                 // Textdarstellung Modus
	let packs = {};                      // Datenstruktur für alle Zellen

	// Flags für Nachrichten
	let akkuVollMsgSent = false;         // ob Akku-Vollmeldung bereits gesendet wurde
	let lowVoltMsgSent = {};             // Objekt: pro Zelle merken, ob Unterspannungswarnung gesendet wurde

	// ==================== HILFSFUNKTIONEN ====================

	// Signal-Nachricht senden:
	function sendSignalMessage(text) {
		let url = "https://api.callmebot.com/signal/send.php" +
				  "?phone=" + signalPhone +
				  "&apikey=" + signalKey +
				  "&text=" + text;

		print("📨 Sende Signal-Nachricht: " + url);

		Shelly.call("HTTP.GET", { url: url }, function (result, error_code, error_msg) {
			if (error_code === 0) {
				print("✅ Nachricht erfolgreich gesendet.");
			} else {
				print("❌ Fehler beim Senden: " + error_msg);
			}
		});
	}

	// Ausgabe eines einzelnen Akkus:
	function Druck(sn) {
		let daten = packs[sn];
		if (!daten) return;
		print(modus +
			  sn + ": " +
			  (daten.soc !== undefined ? daten.soc + "%" : "-%") + " " +
			  (daten.minV !== undefined ? daten.minV + "V" : "-V") + " .. " +
			  (daten.maxV !== undefined ? daten.maxV + "V" : "-V") + " " +
			  (daten.maxT !== undefined ? daten.maxT + "°" : "-°"));
	}

	// Ausgabe aller Akkus:
	function DruckAlle() {
		for (let sn in packs) {
			Druck(sn);
		}
	}

	// ==================== MQTT HANDLER ====================

	MQTT.subscribe(mqttTopic, function (topic, msg) {
		let data = JSON.parse(msg);

		// --- PACKDATEN ---
		if (data.packData) {
			for (let i = 0; i < data.packData.length; i++) {
				let pack = data.packData[i];
				let sn = pack.sn;

				if (!packs[sn]) {
					packs[sn] = { soc: undefined, minV: undefined, maxV: undefined, maxT: undefined };
					lowVoltMsgSent[sn] = false; // pro Zelle initialisieren
				}

				// Werte übernehmen
				if (pack.maxVol !== undefined) packs[sn].maxV = pack.maxVol / 100;
				if (pack.minVol !== undefined) {
					packs[sn].minV = pack.minVol / 100;

					// --- Unterspannung prüfen ---
					if (packs[sn].minV < minVoltWarn) {
						if (!lowVoltMsgSent[sn]) {
							lowVoltMsgSent[sn] = true;
							sendSignalMessage("Zelle_" + sn + "hat_nur_" + packs[sn].minV + "_V!");
						}
					} else if (packs[sn].minV > minVoltReset) {
						lowVoltMsgSent[sn] = false;
					}
				}
				if (pack.maxTemp !== undefined) packs[sn].maxT = pack.maxTemp - 273.1;
				if (pack.socLevel !== undefined) packs[sn].soc = pack.socLevel;

				Druck(sn);
			}
		}

		// --- PACKZUSTAND ---
		if (data.packState !== undefined) {
			if (bat !== data.packState) {
				bat = data.packState;
				switch (bat) {
					case 0: modus = "STBY "; break;
					case 1: modus = "LOAD "; break;
					case 2: modus = "UNLD "; break;
				}
				DruckAlle();
			}
		}

		// --- GESAMTLADEZUSTAND ---
		if (data.electricLevel !== undefined) {
			if (Zen !== data.electricLevel) {
				Zen = data.electricLevel;
				DruckAlle();

				if (Zen >= vollSchwelle) {
					if (!akkuVollMsgSent) {
						akkuVollMsgSent = true;
						sendSignalMessage("Akku_ist_jetzt_voll_(" + Zen + "%)");
					}
				} else if (Zen < entladeReset) {
					akkuVollMsgSent = false;
				}
			}
		}
	});

	print("📡 MQTT-Überwachung aktiv auf Topic:", mqttTopic);
	//Test einer Nachricht
	//sendSignalMessage("ONLY_A_TEST_Akku_ist_jetzt_voll_(" + Zen + "%)");


## Ausgabe ( beispielhaft)

⚡ Starte AkkuVolt + HyperTemp Watchdog — bitte vorsichtig benutzen!
📡 MQTT-Überwachung aktiv auf Topic: MYAppKEY/#

📨 Sende Signal-Nachricht: https://api.callmebot.com/signal/send.php?phone=%2B4917XXXXXXXX&apikey=YOUR_API_KEY&text=%E2%9C%85%20Watchdog%20gestartet%20%E2%80%93%20Shelly-%C3%9Cberwachung%20aktiv.
✅ Nachricht erfolgreich gesendet.

OPEN  A1001: 97% 3.42V .. 3.47V  28.9°
OPEN  A1002: 97% 3.43V .. 3.46V  29.1°
🌡️ Hyper Temperatur: 27.5 °C

LOAD  A1001: 99% 3.49V .. 3.54V  30.0°
LOAD  A1002: 99% 3.48V .. 3.53V  30.2°
🌡️ Hyper Temperatur: 31.8 °C
📨 Sende Signal-Nachricht: https://api.callmebot.com/signal/send.php?phone=%2B4917XXXXXXXX&apikey=YOUR_API_KEY&text=%F0%9F%94%8B%20Akku%20ist%20jetzt%20voll%20(99%25)
✅ Nachricht erfolgreich gesendet.

UNLD  A1001: 94% 3.32V .. 3.36V  27.7°
UNLD  A1002: 93% 3.31V .. 3.35V  27.8°
🌡️ Hyper Temperatur: 35.0 °C

UNLD  A1001: 92% 3.00V .. 3.33V  28.1°
⚠️ Zelle A1001 hat nur 3.00V!
📨 Sende Signal-Nachricht: https://api.callmebot.com/signal/send.php?phone=%2B4917XXXXXXXX&apikey=YOUR_API_KEY&text=%E2%9A%A0%EF%B8%8F%20Zelle%20A1001%20hat%20nur%203.00V%21
✅ Nachricht erfolgreich gesendet.

UNLD  A1001: 91% 2.98V .. 3.32V  28.0°
🌡️ Hyper Temperatur: 42.6 °C
📨 Sende Signal-Nachricht: https://api.callmebot.com/signal/send.php?phone=%2B4917XXXXXXXX&apikey=YOUR_API_KEY&text=%F0%9F%94%A5%20Achtung%21%20Hyper-Temperatur%20zu%20hoch%3A%2042.6%20%C2%B0C
✅ Nachricht erfolgreich gesendet.

STBY  A1001: 94% 3.36V .. 3.39V  26.7°
STBY  A1002: 94% 3.37V .. 3.40V  26.5°
🌡️ Hyper Temperatur: 28.7 °C
