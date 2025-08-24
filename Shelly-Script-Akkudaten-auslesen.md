`// ========== Anfang AkkuVolt =======`
`// AkkuVolt104`
`print("VORSICHT! DIESES SCRIPT SCHAUT NUR ZU, WENN DU DEINEN AKKU KAPUTT MACHST!");`

`// INITIALISIERUNG`
`let Zen = 0;      // Akkuzustand unbekannt`
`let bat = 9;      // Akku-Arbeitsmodus unbekannt`
`let modus = "OPEN "; // Akku-Arbeitsmodus unbekannt`

`// Globale Datenstruktur für alle Batterien/Zellen`
`let packs = {};   // Objekt mit sn als Schlüssel`

`// ---------- Druckfunktion ----------`
`function Druck(sn) {`
    `if (sn) {`
        `let daten = packs[sn];`
        `if (!daten) return;`
        `print(modus + `
              `sn + ": " +`
              `(daten.soc !== undefined ? daten.soc + "%" : "-%") + " " +`
              `(daten.minV !== undefined ? daten.minV + "V" : "-V") + " .. " +`
              `(daten.maxV !== undefined ? daten.maxV + "V" : "-V") + " " +`
              `(daten.maxT !== undefined ? daten.maxT + "°" : "-°"));`
    `}`
    `// keine else-Ausgabe mehr → nur Akku-Zeilen mit Modus`
`}`

`// ---------- MQTT Listener ----------`
`MQTT.subscribe("L12M1wmp/#", function (topic, msg) {`
    `let data = JSON.parse(msg);`

    `// --- PACKDATEN verarbeiten ---`
    `if (data.packData) {`
        `for (let i = 0; i < data.packData.length; i++) {`
            `let pack = data.packData[i];`
            `let sn = pack.sn;`

            `// Falls noch nicht vorhanden, neuen Eintrag mit Defaults anlegen`
            `if (!packs[sn]) {`
                `packs[sn] = { soc: undefined, minV: undefined, maxV: undefined, maxT: undefined };`
            `}`

            `// Werte nur überschreiben, wenn sie geliefert werden`
            `if (pack.maxVol !== undefined) {`
                `packs[sn].maxV = pack.maxVol / 100;`
            `}`
            `if (pack.minVol !== undefined) {`
                `packs[sn].minV = pack.minVol / 100;`
            `}`
            `if (pack.maxTemp !== undefined) {`
                `packs[sn].maxT = pack.maxTemp - 273.1;`
            `}`
            `if (pack.socLevel !== undefined) {`
                `packs[sn].soc = pack.socLevel;`
            `}`

            `// Ausgabe für diese Zelle (immer mit Modus davor)`
            `Druck(sn);`
        `}        `
    `}`

    `// --- PACKZUSTAND ---`
    `if (data.packState !== undefined) {`
        `if (bat !== data.packState) {`
            `bat = data.packState;`
            `switch (bat) {`
                `case 0: modus = "STBY "; break; // Standby`
                `case 1: modus = "LOAD "; break; // Last aktiv`
                `case 2: modus = "UNLD "; break; // Entladen`
            `}`
            `// keine separate Ausgabe hier – Modus wird beim nächsten packData-Ausdruck mit angezeigt`
        `}`
    `}`

    `// --- GESAMTLADEZUSTAND ---`
    `if (data.electricLevel !== undefined) {`
        `if (Zen !== data.electricLevel) {`
            `Zen = data.electricLevel;`
            `// ebenfalls keine separate Ausgabe, SOC wird in den Akkuzeilen mit ausgegeben`
        `}`
    `}`
`});`
