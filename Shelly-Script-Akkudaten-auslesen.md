Ursprünglicher Ideengeber: [ZenUser10Ldv6SB](https://forum.zendure.com/u/f7e50a091fedb1f53a7cca42923a3247)

[Doku des Shelly Scriptes](https://github.com/surfer1264/Zendure-Stuff/wiki/Doku-Shelly-Script)

## Was macht das Script
Das Script liest einige Akkudaten der am Solarflow angeschlossenen Akkus aus. (`minVol`, `soclevel`, `temperatur`)

Wenn der `electriclevel `des Systems 100% erreicht, wir deine Nachricht an einen Messenger geschickt 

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

    MQTT.subscribe("MYAppKEY/#", function (topic, msg)


## 2. Voraussetzung 

Über [Callmeabot](https://www.callmebot.com) organisiert man sich einen kostenfreien API-Key für den Messenger seiner Wahl

- Signal
- Telegram
- Whatsapp

im SorceCode des folgenden Scrip ist dann `API-Key` und `Phone-Number` in den entsprechenden zwei Zeilen zu ersetzen (beispielhaft hier für Signal)

	let url = "https://api.callmebot.com/signal/send.php" +
	"?phone=PHONE-STRING" +
	"&apikey=YOUR_API_KEY" +
	"&text=Akku_ist_jetzt_voll_" + Zen + "_Prozent";

Für Whatsapp und andere Dienste sieht der String, bzw- die Reihenfolge ggf. etwas anders aus (die Beispiele seht Ihr auf der Webseite von Callmeabot)


## Das Shelly Script




	// ========== Anfang AkkuVolt =======
	// AkkuVoltCheck
	print("VORSICHT! DIESES SCRIPT SCHAUT NUR ZU, WENN DU DEINEN AKKU KAPUTT MACHST!");

	// INITIALISIERUNG
	let Zen = 0;      // Akkuzustand unbekannt
	let bat = 9;      // Akku-Arbeitsmodus unbekannt
	let modus = "OPEN "; // Akku-Arbeitsmodus unbekannt

	// Globale Datenstruktur für alle Batterien/Zellen
	let packs = {};   // Objekt mit sn als Schlüssel

	// ---------- Druckfunktion für EINEN Akku ----------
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

	// ---------- Druckfunktion für ALLE Akkus ----------
	function DruckAlle() {
		for (let sn in packs) {
			Druck(sn);
		}
	}

	// ---------- MQTT Listener ----------
	MQTT.subscribe("MYAppKEY/#", function (topic, msg) {
		let data = JSON.parse(msg);

		// --- PACKDATEN verarbeiten ---
		if (data.packData) {
			for (let i = 0; i < data.packData.length; i++) {
				let pack = data.packData[i];
				let sn = pack.sn;

				// Falls noch nicht vorhanden, neuen Eintrag mit leeren Defaults anlegen
				if (!packs[sn]) {
					packs[sn] = { soc: undefined, minV: undefined, maxV: undefined, maxT: undefined };
				}

				// Werte nur überschreiben, wenn sie geliefert werden
				if (pack.maxVol !== undefined) {
					packs[sn].maxV = pack.maxVol / 100;
				}
				if (pack.minVol !== undefined) {
					packs[sn].minV = pack.minVol / 100;
				}
				if (pack.maxTemp !== undefined) {
					packs[sn].maxT = pack.maxTemp - 273.1;
				}
				if (pack.socLevel !== undefined) {
					packs[sn].soc = pack.socLevel;
				}

				// Ausgabe für diese Zelle
				Druck(sn);
			}
		}

		// --- PACKZUSTAND ---
		if (data.packState !== undefined) {
			if (bat !== data.packState) {
				bat = data.packState;
				switch (bat) {
					case 0: modus = "STBY "; break; // Standby
					case 1: modus = "LOAD "; break; // Last aktiv
					case 2: modus = "UNLD "; break; // Entladen
				}
				// alle Akkus neu ausgeben
				DruckAlle();
			}
		}

		// --- GESAMTLADEZUSTAND ---
		if (data.electricLevel !== undefined) {
			if (Zen !== data.electricLevel) {
				Zen = data.electricLevel;
				// alle Akkus neu ausgeben
				DruckAlle();

				// Prüfen, ob Akku voll ist (z.B. >= 99%)
				if (Zen >= 99) {
					// Nachricht nur einmal senden (nicht bei jedem MQTT-Update)
					if (!packs.messageSent) {
						packs.messageSent = true;

						let url = "https://api.callmebot.com/signal/send.php" +
								  "?phone=PHONE-STRING" +
								  "&apikey=YOUR_API_KEY" +
								  "&text=Akku_ist_jetzt_voll_" + Zen + "_Prozent";

						print("Sende Benachrichtigung über Signal: " + url);

						Shelly.call("HTTP.GET", { url: url }, function (result, error_code, error_msg) {
							if (error_code === 0) {
								print("✅ Signal-Nachricht erfolgreich gesendet.");
							} else {
								print("❌ Fehler beim Senden über Signal: " + error_msg);
							}
						});
					}
				} else {
					// Wenn Akku wieder unter 95% fällt, darf die Nachricht später erneut gesendet werden
					if (Zen < 95) {
						packs.messageSent = false;
					}
				}
			}
		}
	}); // <-- Schließt MQTT.subscribe sauber

