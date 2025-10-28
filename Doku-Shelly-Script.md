

⸻

📖 Dokumentation des Skripts AkkuVolt105

1. Allgemeiner Hinweis

Das Script verarbeitet per MQTT empfangene Daten zu Batteriepacks (Akkus).
Es sammelt Daten zu jedem Akku in einer globalen Struktur (packs) und gibt diese anschließend formatiert mit print() aus.

⸻

2. Initialisierung

- let Zen = 0;      // Gesamt-Ladezustand (State of Charge, SoC) unbekannt
- let bat = 9;      // Akku-Arbeitsmodus unbekannt
- let modus = "OPEN "; // Textdarstellung des Akku-Modus
- let packs = {};   // Globale Datenstruktur, Key = Seriennummer (sn) des Akkus


* Zen: Gesamt-Ladezustand aller Packs (wird aus data.electricLevel gefüllt).
* bat: aktueller Akku-Arbeitsmodus (Standby, Laden, Entladen).
* modus: Textdarstellung des Modus, für die Ausgabe.
* packs: ein Objekt, in dem jedes Pack mit Seriennummer als Schlüssel abgelegt wird.

⸻

3. Druckfunktion für einen Akku

`    function Druck(sn) {`
    `let daten = packs[sn];`
    `if (!daten) return;`
    `print(modus +`
          `sn + ": " +`
          `(daten.soc !== undefined ? daten.soc + "%" : "-%") + " " +`
          `(daten.minV !== undefined ? daten.minV + "V" : "-V") + " .. " +`
          `(daten.maxV !== undefined ? daten.maxV + "V" : "-V") + " " +`
          `(daten.maxT !== undefined ? daten.maxT + "°" : "-°"));`
          `}`

* Ausgabeformat:

MODUS SN: SOC% minV .. maxV maxT°


* Beispiel:

LOAD 123456: 85% 3,45V .. 4,15V 28°


⸻

4. Druckfunktion für alle Akkus

    function DruckAlle() {
    for (let sn in packs) {
        Druck(sn);
    }
    }

* Schleife über alle bekannten Akkus (packs) → ruft jeweils Druck(sn) auf.

⸻

5. MQTT Listener
**Achtung**: MyAppKey muss mit dem eigenen und richtigen `AppKey `ersetzt werden

    MQTT.subscribe("**MyAppKey**/#", function (topic, msg) {
    let data = JSON.parse(msg);

* Abonniert alle Topics unter MyAppKey/#.
* Erwartet JSON-Nachrichten und parsed sie in data.

⸻

a) Packdaten verarbeiten

    if (data.packData) {
    for (let i = 0; i < data.packData.length; i++) {
        let pack = data.packData[i];
        let sn = pack.sn;

        if (!packs[sn]) {
            packs[sn] = { soc: undefined, minV: undefined, maxV: undefined, maxT: undefined };
        }

        if (pack.maxVol !== undefined) {
            packs[sn].maxV = pack.maxVol / 100;
        }
        if (pack.minVol !== undefined) {
            packs[sn].minV = pack.minVol / 100;
        }
        if (pack.maxTemp !== undefined) {
            packs[sn].maxT = pack.maxTemp - 273.1;  // Umrechnung von Kelvin in °C
        }
        if (pack.socLevel !== undefined) {
            packs[sn].soc = pack.socLevel; // State of Charge in %
        }

        Druck(sn);
    }        
}

	•	Pro empfangenem packData-Eintrag:
	•	Seriennummer als Schlüssel (sn).
	•	Speicherung von Min-/Max-Spannung, Temperatur und Ladezustand.
	•	Temperaturumrechnung: Kelvin → °C (- 273.1).
	•	Spannungen: durch 100 teilen (z. B. 345 → 3.45).
	•	Danach direkte Ausgabe.

⸻

b) Packzustand verarbeiten

    if (data.packState !== undefined) {
    if (bat !== data.packState) {
        bat = data.packState;
        switch (bat) {
            case 0: modus = "STBY "; break; // Standby
            case 1: modus = "LOAD "; break; // Last aktiv
            case 2: modus = "UNLD "; break; // Entladen
        }
        DruckAlle();
    }
}

	•	Wenn sich der Arbeitsmodus ändert → modus setzen → alle Akkus neu ausgeben.

⸻

c) Gesamtladezustand verarbeiten

    if (data.electricLevel !== undefined) {
    if (Zen !== data.electricLevel) {
        Zen = data.electricLevel;
        DruckAlle();
    }
}

	•	Wenn sich der Gesamt-SOC (electricLevel) ändert → alle Akkus neu ausgeben.


Benachrichtigung senden:
Wenn der Akku ≥ 99 % geladen ist.
Nur einmal pro Ladevorgang (durch packs.messageSent abgesichert).
Reset des Sendeflags:
Sobald der Ladezustand wieder unter 95 % fällt, kann beim nächsten Voll-Laden erneut eine Nachricht gesendet werden.

⸻

🔄 Anpassung: Punkt → Komma

Damit Spannungen und Temperaturen mit Komma statt Punkt ausgegeben werden, kannst du in der Druck()-Funktion z. B. toLocaleString('de-DE') verwenden:

function formatDE(val, unit) {
    if (val === undefined) return "-" + unit;
    return val.toLocaleString('de-DE') + unit;
}

function Druck(sn) {
    let daten = packs[sn];
    if (!daten) return;

    print(modus +
          sn + ": " +
          (daten.soc !== undefined ? daten.soc + "%" : "-%") + " " +
          formatDE(daten.minV, "V") + " .. " +
          formatDE(daten.maxV, "V") + " " +
          formatDE(daten.maxT, "°"));
}

Beispielausgabe:

LOAD 123456: 85% 3,45V .. 4,15V 28,3°


⸻
