# Zendure Hub – Logger / Monitor & Web-Dashboard

Ein schlankes Python-Tool, das die Daten eines Zendure SolarFlow regelmäßig abfragt, dauerhaft aufzeichnet und in einem
Live-Dashboard im Browser darstellt.

---

## Was macht das Script

Das Script erfüllt drei Aufgaben gleichzeitig in einem einzigen Prozess:

1. **Datenaufzeichnung (Logger):** Es ruft im eingestellten Intervall den
   Report-Endpunkt des Geräts ab und speichert die Werte parallel in einer
   CSV-Datei (für Excel & Co.) und einer SQLite-Datenbank (für Auswertungen
   und den Verlauf).
2. **Live-Dashboard (Webserver):** Es stellt unter `http://localhost:8095`
   eine Weboberfläche bereit, die die aktuellen Geräte- und Akkudaten anzeigt
   und einen Leistungsverlauf (Solar, Ausgang, Ladestand) als Diagramm darstellt.
3. Optional: **Benachrichtigungen** (Signal via CallMeBot)

**Der Clou**: Das Dashboard holt seine Daten vom Python-Server, **nicht** direkt
vom Gerät.

Produktname, Seriennummer und Version werden dynamisch aus dem Report
übernommen und in der Oberfläche angezeigt.

[Das Script zum Download](https://github.com/surfer1264/Zendure-Stuff/blob/main/simplemon/zendure_dashboard.py)

[Konfigurationsdatei zum Download](https://github.com/surfer1264/Zendure-Stuff/blob/main/simplemon/config.py)

---

## Voraussetzungen

- **Python 3.7 oder neuer** (geprüft mit aktuellen 3.x-Versionen).
  - z.B. https://www.python.org/downloads/ 
  - z.B. unter Windows über den Microsoft Store laden
- **Keine externen Pakete** – es wird ausschließlich die Python-Standard-
  bibliothek verwendet (`http.server`, `sqlite3`, `urllib`, `json`, `csv`).
- Das Diagramm im Dashboard nutzt Chart.js, das per CDN nachgeladen wird.
  Dafür braucht der **Browser** (nicht der Python-Server) eine Internet-
  verbindung. Ohne Internet funktionieren Logging und Live-Werte trotzdem,
  nur das Verlaufsdiagramm bleibt leer.
- Der Zendure-Hub muss **im selben Netzwerk** erreichbar sein und ihren Report unter
  `http://<GERÄTE-IP>/properties/report` als JSON ausliefern.
  - nur zenSDK-fähige Geräte (nicht für Hyper, SF1200 und SF2000)

---

## Konfiguration

Alle Einstellungen stehen in der separaten Datei **`config.py`**, die im selben
Ordner wie `zendure_dashboard.py` liegen muss. Nur dort etwas ändern – das
Hauptscript muss nicht angefasst werden und kann bei einem Update einfach ersetzt
werden, ohne dass deine Einstellungen verloren gehen.

Fehlt `config.py` oder ist ein Eintrag nicht vorhanden, bricht das Script beim
Start mit einer klaren Fehlermeldung ab (statt eines kryptischen Absturzes).

Die folgenden Werte werden in `config.py` gesetzt:

| Konstante       | Standardwert                                  | Bedeutung                                              |
|-----------------|-----------------------------------------------|--------------------------------------------------------|
| `DEVICE_URL`    | `http://IP-ADRESSE/properties/report`    | Adresse des Report-Endpunkts der Zendure               |
| `POLL_INTERVAL` | `30`                                          | Abstand zwischen zwei Abfragen in Sekunden             |
| `WEB_PORT`      | `8085`                                         | Port, unter dem das Dashboard erreichbar ist           |
| `DEVICE_LABEL`  | `Hub`                                       | Kurzer Gerätename im Energiefluss-Diagramm (Mittelknoten) |
| `CSV_FILE`      | `zendure_log.csv`                              | Dateiname / Pfad der Geräte-CSV-Logdatei               |
| `PACK_CSV_FILE` | `zendure_packs.csv`                            | Dateiname / Pfad der Akku-CSV (eine Zeile pro Pack)    |
| `DB_FILE`       | `zendure_log.db`                               | Dateiname / Pfad der SQLite-Datenbank                  |
| `RETENTION_DAYS`| `7`                                            | Gleitender DB-Bestand: ältere Zeilen werden gelöscht (CSV bleibt unbegrenzt) |
| `MAX_POINTS`    | `600`                                          | Obergrenze der im Chart angezeigten Datenpunkte        |
| `WRITE_CSV`     | `True`                                         | CSV-Dateien schreiben (`False` = nur DB, keine CSV)    |
| `QUIET`         | `False`                                        | `True` unterdrückt Routine-Meldungen; Fehler, DB-Migration und Startmeldungen erscheinen immer |
| `USE_SIGNAL`    | `False`                                        | Master-Schalter für Signal-Benachrichtigungen          |
| `SIGNAL_PHONE`  | `+49170XXXXXXX`                                | Eigene Signal-Nummer (für CallMeBot)                   |
| `SIGNAL_KEY`    | `DEIN_API_KEY`                                 | CallMeBot API-Key                                      |
| `MESSENGER_TYP  | `SIGNAL`                                     | SIGNAL oder WHATSAPP                                   |
| `TEMP_WARN` / `TEMP_RESET`     | `45.0` / `35.0`               | Temperaturgrenze °C / Rücksetzgrenze                   |
| `MIN_VOLT_WARN` / `MIN_VOLT_RESET` | `2.9` / `3.1`             | Zell-Unterspannungsgrenze V / Erholungsgrenze          |
| `VOLL_SCHWELLE` / `ENTLADE_RESET`  | `99` / `90`               | „Akku voll"-Schwelle % / erneute Meldung erlaubt ab    |
| `USE_SMARTMETER = False`  | `True` / `False`               | Anzeige des Smartmeter-Momentanwertes (im Takt `POLL_ABFRAGE`) erlauben|
| `SMARTMETER_URL = "http://192.168.178.XXX/rpc/EM.GetStatus?id=0"` | IP des 3EM Pro/ Smartmeters               | IP-Adresse des Smartmeters einsetzen, REST Call: jeder Smartmeter, der REST unterstützt, kann damit hier angesprochen werden  |

Die Felddefinitionen `PROPS`, `PACK_FIELDS` und `PACK_TYPES` sind technischer
Natur (Datenbankstruktur) und stehen weiterhin **im Hauptscript**, nicht in
`config.py` – sie bestimmen, welche Werte geloggt werden.

**Wichtigster Schritt:** Trage bei `DEVICE_URL` die IP-Adresse deiner Zendure ein.

### Weitere Werte aufzeichnen

Möchtest du zusätzliche Geräte-Werte loggen, ergänze einfach den passenden
Feldnamen in der Liste `PROPS`. Für zusätzliche Akku-Werte ergänze ihn in
`PACK_FIELDS` (bei nicht-numerischen oder Integer-Feldern zusätzlich den Typ
in `PACK_TYPES`).

Wenn Du wissen willst, welche Daten Dein Hub liefert, dann gebe im Browser ein: `http://IP_des_HUB/properties/report`

Beim nächsten Start passiert dann automatisch:

- CSV: Eine neue Datei bekommt den erweiterten Header; eine bestehende CSV
  wird unverändert weitergeführt (neue Spalten erscheinen erst in einer frisch
  angelegten Datei).
- Datenbank: Fehlende Spalten werden **automatisch per Migration ergänzt**
  (`ALTER TABLE`). Du musst die bestehende `zendure_log.db` also **nicht**
  löschen – die Historie bleibt erhalten, alte Zeilen haben in der neuen
  Spalte `NULL`. Jede ergänzte Spalte wird auf der Konsole gemeldet.

Das Entfernen eines Feldes aus den Listen ist ebenfalls unkritisch: Die Spalte
bleibt in der DB bestehen (wird nur nicht mehr befüllt), weil die Inserts die
Spalten namentlich ansprechen.

### vom Gerät aufgezeichnet

Aktuell im Script hinterlegt:

    PROPS = [
        "electricLevel", "packInputPower", "outputPackPower", "outputHomePower",
        "gridInputPower", "solarInputPower", "solarPower1", "solarPower2",
        "solarPower3", "solarPower4", "packState",
        "hyperTmp", "BatVolt", "outputLimit", "inputLimit", "socSet",
        "minSoc", "acMode", "rssi", "is_error",
    ]

### vom Akku aufgezeichnet

Aktuell im Script hinterlegt:

    PACK_FIELDS = ["sn", "socLevel", "state", "power", "maxTemp",
                   "totalVol", "batcur", "maxVol", "minVol"]


---

## Start

Stelle sicher, dass **`config.py` und `zendure_dashboard.py` im selben Ordner**

Im Verzeichnis des Scripts ausführen:

```bash
python3 zendure_dashboard.py
```

Danach im Browser öffnen:

```
http://localhost:8095
```

Auf der Konsole erscheint bei jeder Abfrage eine Statuszeile, z. B.:

```
Logging http://192.168.178.143/properties/report alle 30s -> zendure_log.csv + zendure_log.db
Dashboard:  http://localhost:8095
14:32:10  SoC=20%  Solar=0W  Out=0W
```

Beenden mit `Strg + C`.

> **Tipp:** Soll das Dashboard von anderen Geräten im Netzwerk erreichbar sein,
> nutze die IP des PCs, auf dem das Script läuft, z. B. `http://192.168.178.50:8095`.
> Der Server lauscht bereits auf allen Schnittstellen (`0.0.0.0`).

---
## Benachrichtigungen (Signal via CallMeBot)

Das Script kann bei drei Ereignissen eine Signal-Nachricht senden:

- **Übertemperatur:** Gerätetemperatur über `TEMP_WARN` (Standard 45 °C).
- **Zell-Unterspannung:** niedrigste Zellspannung eines Packs unter `MIN_VOLT_WARN` (Standard 2,9 V).
- **Akku voll:** Ladestand erreicht `VOLL_SCHWELLE` (Standard 99 %).

Jede Warnung wird **nur einmal** gesendet und erst dann wieder „scharf gestellt",
wenn der Wert in den sicheren Bereich zurückkehrt (Hysterese über die
`*_RESET`-Grenzen). Das verhindert wiederholte Nachrichten, wenn ein Wert um die
Schwelle pendelt.

**Aktivieren:** `USE_SIGNAL = True` setzen und `SIGNAL_PHONE` sowie `SIGNAL_KEY`
eintragen. Der API-Key wird einmalig bei CallMeBot eingerichtet (siehe
`callmebot.com`). Steht `USE_SIGNAL` auf `False`, werden keinerlei Nachrichten
gesendet – das Logging und Dashboard laufen davon unberührt weiter.

Beim Start wird – sofern aktiviert – eine kurze Testnachricht gesendet, damit du
siehst, dass der Versand funktioniert.


## Erzeugte Daten

Das Script legt im Arbeitsverzeichnis drei Dateien an, die fortlaufend
ergänzt werden:

### 1. Geräte-CSV (`zendure_log.csv`)

Eine Zeile pro Abfrage. Erste Spalten sind Zeitstempel (`ts` als Unix-Zeit,
`dt` als lesbare Zeit) und `hub_sn` (Seriennummer des Hubs), danach folgen alle
Werte aus `PROPS`. Ideal zum Öffnen in Excel, LibreOffice oder zur schnellen
Sichtprüfung.

### 2. Akku-CSV (`zendure_packs.csv`)

Eine Zeile **pro Akku-Pack** pro Abfrage. Erste Spalten sind `ts`, `dt` und
`packIndex` (0, 1, 2 … bei mehreren Packs), danach die Pack-Felder: `sn`,
`socLevel`, `state`, `power`, `maxTemp`, `totalVol`, `batcur`, `maxVol`,
`minVol`. Bei zwei Packs entstehen also pro Abfrage zwei Zeilen.

### 3. SQLite-Datenbank (`zendure_log.db`)

Enthält zwei Tabellen:

- **`device`** – ein Datensatz pro Abfrage mit den Geräte-Properties
  (Ladestand, Solarleistung, Ausgangsleistung, Temperatur, Spannung usw.).
  Zusätzlich wird in der Spalte `hub_sn` die Seriennummer des Hubs
  mitgespeichert – so bleibt bei jeder Zeile nachvollziehbar, von welchem Gerät
  sie stammt (nützlich, falls später ein zweiter Hub dazukommt).
- **`packs`** – ein Datensatz **je Akku-Pack** pro Abfrage. Da mehrere Packs
  möglich sind, werden hier Seriennummer, Ladestand, Leistung, Temperatur und
  Zellspannungen (`minVol` / `maxVol`) jedes einzelnen Packs gespeichert.
- **`energy_daily`** – ein Datensatz **pro Kalendertag** mit der berechneten
  Tages-Arbeit (kWh) für Solar, Haus, Netz, Akku geladen und entladen. Diese
  Tabelle wird einmal täglich (und beim Start) fortgeschrieben und bleibt
  **dauerhaft erhalten** – auch nachdem die Rohdaten desselben Tages durch die
  Retention gelöscht wurden. Dadurch reicht die Energie-Statistik im Dashboard
  beliebig weit zurück, ohne dass die Rohdaten ewig aufgehoben werden müssen.

Die DB hält von den **Rohdaten** (`device`, `packs`) nur einen **gleitenden
Bestand** der letzten `RETENTION_DAYS` Tage vor (Standard 7). Ältere Zeilen
werden beim Start und danach einmal täglich automatisch gelöscht, damit die
Datenbank nicht unbegrenzt wächst und das Dashboard schnell bleibt. Die
Tages-Statistik (`energy_daily`) und die **CSV-Dateien sind davon ausgenommen**
und dienen als vollständiges Langzeit-Archiv.


Beispiel-Abfrage der letzten 10 Geräte-Datensätze:

```bash
sqlite3 zendure_log.db "SELECT dt, electricLevel, solarInputPower, outputHomePower FROM device ORDER BY ts DESC LIMIT 10;"
```

https://sqlitebrowser.org/

### Hinweise zu einigen Werten

Die meisten Werte werden als **Rohwerte** in CSV/DB gespeichert; das Dashboard
rechnet sie für die Anzeige um. **Ausnahme:** Die Temperaturen werden bereits
**vor dem Speichern** in ganze Grad Celsius umgewandelt.

| Feld                          | Rohwert | Bedeutung           |
|-------------------------------|---------|---------------------|
| `hyperTmp`, `maxTemp`         | ganze Grad Celsius   | umgewandelt nach (3041 - 2731) / 10C, gerundet     |
| `BatVolt`, `totalVol`         | 4876    | 4876 → 48,76 V      |
| `socSet`, `minSoc`            | 150    | 150 → 15 %        |
| `remainOutTime`              | Sekunden| 59940 → 16,65 h     |
| `electricLevel`, `socLevel`   | Prozent | direkt in %         |
| `minVol`, `maxVol`            | 325 | 325 → 3,25 V       |

---

## Dashboard im Überblick

Das Dashboard aktualisiert die Live-Werte alle 5 Sekunden (Daten stammen aus
dem letzten Poll des Servers) und lädt den Verlauf einmal pro Minute neu.

Angezeigt werden:

- **Geräte-Kacheln:** Ladestand, Solar ein, Ausgang Haus, Akku laden,
  Akku entladen, Netz ein, Temperatur, Batteriespannung, WLAN-Signal.
- **Leistungsverlauf:** Solar, Ausgang Haus, Akku laden (positiv) und Akku
  entladen (negativ, nach unten) als Watt-Linien sowie der Ladestand (SoC) auf
  einer zweiten Achse. Über die Schalter **200 / 400 / 600** rechts oben wählst
  du, wie viele der jüngsten Messpunkte angezeigt werden (Start: 200). Einzelne
  Linien lassen sich per Klick auf die Legende aus- und einblenden.
- **Akku-Packs:** je Pack eine Karte mit Ladestand, Leistung, Spannung,
  Maximaltemperatur sowie min./max. Zellspannung und der Zelldifferenz
  (nützlich für die Beurteilung der Akku-Balance).
- **Zellspannungen je Pack (Verlauf):** für jeden erkannten Akku-Pack ein
  eigenes Liniendiagramm mit der niedrigsten und höchsten Zellspannung über die
  Zeit. Die Diagramme werden dynamisch erzeugt – bei mehreren Packs erscheint
  je Pack ein Diagramm. Hinweis: Das Gerät liefert nur min/max je Pack, nicht
  die Spannung jeder einzelnen Zelle.
- **Arbeit heute (kWh):** Tages-Kacheln für Solar, Haus, Netz, Akku geladen und
  entladen, plus ein Tagesbalken-Diagramm über alle erfassten Tage. Die
  Energie wird aus den Leistungswerten integriert (Leistung × Zeit), da das
  Gerät keine eigenen Energiezähler liefert. Zeitlücken durch Geräteausfälle
  werden dabei verworfen. Die Tageswerte werden dauerhaft in der Tabelle
  `energy_daily` gespeichert und bleiben auch nach Ablauf der Rohdaten-Retention
  erhalten – die Statistik reicht also beliebig weit zurück.

---

<img width="800" alt="image" src="https://github.com/user-attachments/assets/cc208606-47a0-4f22-9ba3-9d0be4300ce8" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/4e43b8c6-088b-4184-abf2-0b0d5b11d4a2" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/45d3632c-3f60-4d11-8a2d-255fe7282a9e" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/004412aa-8e2a-4826-81da-dfa18e3d7edd" />





---

## Endpunkte des Webservers

Falls du die Daten in andere Tools einbinden willst:

| Pfad        | Inhalt                                                        |
|-------------|--------------------------------------------------------------|
| `/`         | Das Dashboard (HTML)                                          |
| `/data`     | Letzter abgerufener Report als JSON (inkl. Zeitstempel)       |
| `/history`  | Bis zu 200 letzte Verlaufspunkte (Zeit, SoC, Solar, Ausgang) |
| `/packhistory?n=N` | min/max-Zellspannungsverlauf je Pack, gruppiert nach Seriennummer; N wie bei `/history` |
| `/energy?days=N` | Tages-Arbeit in kWh je Sensor (Solar/Haus/Netz/Laden/Entladen); dauerhaft gespeicherte Werte + aktueller Tag, optional auf die letzten N Tage begrenzt |

## Hinweise

Das Script loggt exakt EIN Gerät (Hub) mit seinem Akkustapel. 
Für ein weiteres Gerät das Script kopieren, die CSV-Namen anpassen, die Ziel-DB anpassen, IP-Adresse anpassen und starten, wie oben beschrieben.

Zur Vorbereitung auf einen möglichen zweiten Hub wird die Hub-Seriennummer
(`hub_sn`) bei jedem Datensatz in der `device`-Tabelle und der Geräte-CSV
mitgespeichert.

