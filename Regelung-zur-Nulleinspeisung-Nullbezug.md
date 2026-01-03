# Disclaimer

Folgende Implementierung zeigt eine Reglerimplementierung, die sehr genau und zeitnah einen gewünschten Energiebedarf bereitstellt. Je nach Konfiguration ist diese als Nulleinspeisung oder Nullbezug einsetzbar.


Die Implementierung hat keinen Produktstatus. Insofern sind keine kontinuierlichen Anpassungen zu erwarten. Versteht es als einen sehr reifen Prototypen, den Ihr an Eure Bedürfnisse anpassen könnt. 80% der Basisarbeit ist gemacht. 


**Use at your own risk!**

Die folgende Beschreibung richtet sich an Kenner und Nutzer vom HomeAssistent. Es handelt sich hier um keine Integration, die man mit einem Klick installiert. HA-Grundkenntnisse sind hilfreich.

- Ihr könnt Helfer im HA anlegen, 
- Ihr könnt Entitäten umbenennen im Code, 
- Ihr könnt Node-Red-Knoten anpassen,
- Ihr könnt Integration im HA installieren, verwalten
- Ihr könnt das Debugging nutzen,
- ein SmartMeter ist verfügbar im HA,
- ein Wechselrichter ist verfügbar im HA
- [Zendure-HA](https://github.com/zendure/Zendure-HA), liefert alle Entitäten der Solarflows und Zendure-Akkus und mit dem Zendure Manager auch eine Smarte Leistungssteuerung.

**Dies sind Voraussetzungen für die Einrichtung.**
Dennoch versuche ich die Schritte der Einrichtung sehr detailliert wieder zu geben. Grundverständnis von NodeRed-Konzepten wird vorausgesetzt.

**Wichtig!**: Es gibt bei den Wechselrichtern die Diskussion rund um die Haltbarkeit der EEPROMs, wenn man im Sekundentakt Steuerungsbefehle an den WR schickt. Die Anzahl der Schreibvorgänge ist je nach Implementierung der Zugriffe durch die Hersteller ggf. begrenzt. Die Hersteller handhaben das unterschiedlich. Ich will hier nur auf das Thema aufmerksam machen. Ich habe keinen Marktüberblick.

Für alle, die einen APSystem EZ1-M häufiger als einmal alle 300 Sekunden beschreiben wollen: Bitte verwendet dafür nur EZ1-M-Wechselrichter, deren Seriennummer mit „Ex70**1**” beginnt. Laut Hersteller halten die Flash-Speicher der neueren EZ1-M das besser aus, wenn sie häufiger als alle 300 Sekunden beschrieben werden. Kann man auch [hier](https://www.home-assistant.io/integrations/apsystems#flash-endurance) nachlesen.


Ich stelle bereit: 

* [Code zum Anlegen der Helfervariablen](https://github.com/surfer1264/Zendure-Stuff/blob/main/helfer.yaml) Wichtig!
* [Code zum Einrichten eines Dashboards](https://github.com/surfer1264/Zendure-Stuff/blob/main/dashboard_regelung) als initiales Beispiel
* immer ganz frisch [Node Red Code](https://github.com/surfer1264/Zendure-Stuff/blob/main/HARegelung)
* [eine vertiefende Einrichtungsdokumentation](https://github.com/surfer1264/Zendure-Stuff/wiki/Installationshinweise-zur-HA%E2%80%90Regelung)
* [Release 5.4.0](https://github.com/surfer1264/Zendure-Stuff/releases/tag/5.4.0)
* [aktueller Codestand](https://github.com/surfer1264/Zendure-Stuff/blob/main/HARegelung)

**Ansonsten gilt: Selbst ist der Mann oder die Frau 😀**


# Installation
## Vorbereitung
Habt Ihr einen Sensor verfügbar, der Euch Euren Hausverbrauch zur Verfügung stellt? (z.B. Shelly3EM)

Habt Ihr eine Möglichkeit, Euren Wechselrichterausgang mit HA-Mitteln zu beeinflussen? (z.B: WR APSystem EZ1)

Ihr habt die Zendure-Integration am Start für Euren Hub: [Zendure-HA-Integration](https://github.com/zendure/Zendure-HA)

Wenn Ihr alles mit JA beantwortet, dann weitermachen.

### Hilfs-Sensoren anlegen
Diese Hilfssensoren müssen angelegt werden. ES gibt dafür drei Wege:

* 1️⃣  **Kopiert Euch die Definitionen aus dieser Datei:** [Helfervariablen](https://github.com/surfer1264/Zendure-Stuff/blob/main/helfer.yaml) und übernehmt die Helfer-Definitionen in die `configuration.yaml`.
* 2️⃣ oder kopiert die `helfer.yaml` als `helfer-zendure.yaml` in das `packages` Verzeichnis von HA und legt in der configuration.yaml folgenden Eintrag an.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/dd289b6e-b3c2-49ae-8adb-6b2ce1ff2cf5" />
 
 
* 3️⃣ ihr könnt die Helfer nach den Vorgaben natürlich auch manuell anlegen (HA => Einstellungen => Geräte und Dienste => Helfer). Nennt die Entitäten bitte auch genau so, **dann lässt sich das Dashboard fast 1:1 übernehmen.**

|Sensorname|Entität|Sensortyp|
|---|---|---|
|Regler Init|input_button.regler_init|Taste, Dient der Re-Initialisierung der Reglerparameter von der Oberfläche/Dashboard aus|
|Regel-Algorithmus aktiv|input_boolean.regler_aktiv|Boolsche Eingabe, Schalter, Hier wird nur die Reglerfunktion selbst deaktiviert, die verbleibenden HA-Energiemodi bleiben aktiv|
|Regler WR Aus|input_boolean.regler_wr_aus|Boolsche Eingabe, Schalter, Wechselrichter EIN/AUS|
|Batterie kritisch|input_boolean.batterie_kritisch|Boolsche Eingabe|
|Regler kp|input_number.regler_kp|Zahlenwert Eingabe, min:0,8, max:1, Schrittweite 0,1|
|Regler Hysterese|input_number.regler_hysterese|Zahlenwert-Eingabe, min:5, max: 35, Schrittweite 5|
|Regler maximale Einspeisung|input_number.regler_maximale_einspeisung|Zahlenwert-Eingabe, min:0, max: 800, Schrittweite 10|
|Regler minimale Einspeisung|input_number.regler_minimale_einspeisung|Zahlenwert-Eingabe, min:0, max: 800, Schrittweite 10|
|Letzte Kalibrierung|input_number.letzte_kalibrierung|Zahlenwert-Eingabe, min:0, max: 100, Schrittweite 1|
|Regler Sollwert|input_number.regler_sollwert|Zahlenwert-Eingabe, min:-20, max:20, Schrittweite 5|
|Regler Inkrement, zählt Regleraktivitäten|input_number.regler_inkrement|Zählervariable (nur Info), wird in den Node-Red Flows erzeugt|
|Regler Terminmodus|input_boolean.regler_terminmodus|Boolsche Eingabe, Schalter, Terminmodus aktivieren/deaktivieren|
|Regler Timer Auswahl, (aktiver Termin)|input_text.regler_timer_auswahl|Hier wird der jeweils aktive Terminmodus zwischengespeichert Date1, Date2, Date3|
|Regler Wert1 Termin1|input_number.regler_wert1_termin1|Einspeisebegrenzung, Zahlenwert-Eingabe, min:0, max:800, Schrittweite 10|(
|Regler Wert2 Termin2|input_number.regler_wert2_termin2|Einspeisebegrenzung, Zahlenwert-Eingabe, min:0, max:800, Schrittweite 10|
|Regler Wert3 Termin3|input_number.regler_wert3_termin3|Einspeisebegrenzung, Zahlenwert-Eingabe, min:0, max:800, Schrittweite 10|
|Regler1|input_datetime.regler1|Zeitpunkt Eingabe, nur Uhrzeit|
|Regler2|input_datetime.regler2|Zeitpunkt Eingabe, nur Uhrzeit|
|Regler3|input_datetime.regler3|Zeitpunkt Eingabe, nur Uhrzeit|
|IgnoreBypass|input_boolean.ignorebypass|Boolsche Eingabe, Schalter; Soll der Bypass des Hubs ignoriert werden?|
|Regler Bypass|input_number.regler_bypass|Einspeisebegrenzung, Zahlenwert-Eingabe, min:0, max:800, Schrittweite 25|
|Regler Ausgang|input_select.regler_ausgang|Auswahl möglicher Aktoren für die Regelung, EZ1, HMS, OUT, MAN, SMT|
|Regler Typ|input_select.regler_typ|Reglertyp: P, PI, PID auswählbar|


### Verwendete (notwendige) Sensoren

Folgende Sensoren sind nötig und ggf. schon vorhanden: 

- einen Shelly 3EM oder anderen Smartmeter, der das Verbrauchssignal im HA zur Verfügung stellt. Ich nutze den Shelly 3EM Pro aktuell: `sensor.shellypro3em_power_actual_total` Dieser Sensor bildet den realen Bezug des Haushalts ab (alle drei Phasen).
  - Alternativ kann der Shelly 3EM Pro lokal abgefragt werden mit: `http://<IP-Adresse>/rpc/EM.GetStatus?id=0`
  - Alternativ kann auch der Shelly 3EM lokal abgefragt werden mit: `http://<IP-Adresse>/emeter/0 `
- einen Wechselrichter, dessen Ausgangssignal man mit HA beeinflussen kann. Ich nutze einen APSystem EZ1-WR: Sensor: `number.solar_maximale_leistung`
- Ladezustand des Akkusystems `electriclevel` (Z-HA Integration).

Diese Sensoren sind essentiell für das Funktionieren des Reglers und müssen ggf. von Euch durch adäquate Sensoren ersetzt werden.
Wenn Ihr HA schon eine Weile benutzt, dann sind diese Sensoren (unter anderem Namen) bereits Teil Eurer Konfiguration.

Nicht alle Wechselrichter-Hersteller bieten eine Integration für den HomeAssistent an und ihr müsst prüfen, ob es die Möglichkeit gibt die Ausgangsleistung steuern zu können. Hier hilft Euch nur Google und die HomeAssistent Community.

Sucht schon mal Eure Sensornamen aus dem HA raus, gemäß folgender Liste....das braucht ihr noch zur Konfiguration.

|Art|mein Sensorname|Euer adäquater Sensorname|Bemerkung|
|---|---|---|---|
|Einspeisesensor hinterm WR (nicht zwingend, aber hilfreich)|sensor.solarhub_power||mein ShellyPlus1PM|
|entweder WR-Sensor für absolute Einspeisung|number.solar_maximale_leistung||mein APSystemEZ1|
|oder WR Sensor für relative Enspeisung|number.dtu_leistungsbegrenzung||mein HMS8002T|
|Sensor Outputlimit des Hubs (**Z-HA**)|number.solar_output_limit||schaut in der Zendure-HA Integration nach|
|Sensor Manuelle Leistungssteuerung (**Z-HA**)|number.zendure_manager_manual_power||schaut in der Zendure-HA Integration nach|
|Ladezustand des Akkusystems (**Z-HA**)|sensor.solarflow_electric_level|| schaut in der Zendure Integration nach|

### Verwendete (hilfreiche) Sensoren

Folgende Sensoren sind hilfreich, aber nicht unbedingt erforderlich. 
**Alle Sensoren werden im Dashboard zur Anzeige benutzt.**

|Gerät|Entität|Nutzen|im Flow benutzt|zur Anzeige|Alternative|
|---|---|---|---|---|---|
|Status des Bypass|sensor.sf_bypass|Meldet, ob der Solarflow-Hub im Bypass steckt|Nein|Ja|[Bypass Sensor selber anlegen](https://github.com/surfer1264/Zendure-Stuff/wiki/Weitere-Sensoren), oder Zendure-Integration nutzen|
|Status des Hub|sensor.solarflow_pack_state|Zeigt den Hubstatus an|Nein|Ja|Ist Teil der Zendure Integration|
|Laden/Entladen|sensor.batterie_out_in|Meldet einen positiven oder negativen Powerwert|Nein|Ja|[Selber anlegen, siehe:](https://github.com/surfer1264/Zendure-Stuff/wiki/Weitere-Sensoren), Hierfür braucht man aber auch die Zendure Integration|
|diverse Device Tracker|Device Tracker der Fritz!Box-Tool-Integration|hilfreich zur Überwachung der Shelly-Geräte, aber nicht notwendig für die Regelung selbst|Ja|Nein||

## Installation
1. [Helfervariablen anlegen](https://github.com/surfer1264/Zendure-Stuff/blob/main/helfer.yaml) (wie oben angegeben)
2. Verwendete (notwendige) Sensoren prüfen, Namen der Sensoren aufschreiben
3. Verwendete (hilfreiche) Sensoren prüfen, Anlegen, Namen der Sensoren aufschreiben
4. Dashboard einrichten (nach Vorgabe), Sensornamen, wenn nötig, ändern.
5. Testen, das Dashboard sollte aussehen , wie auf dem Bild, (keine Fehler, keine fehlenden, ungültigen Sensoren sichtbar)
6. Erst jetzt dem Node-Red-Code widmen
7. Alle Entwicklerhinweise zu Anpassungen lesen und umsetzen.
8. Testen, Testen, Testen

### Dashboard einrichten
[Dashboard laden und einfügen](https://github.com/surfer1264/Zendure-Stuff/blob/main/dashboard_regelung)
Den Code könnt Ihr über die Edit-Ansicht im HA (siehe Bild) einfügen. Legt dafür bitte ein nagelneues Dashboard an.

Ersetzt ggf. `sensor.wohnung_channel_a_power` mit Eurem Verbrauchssensor, sowie `sensor.solarhub_power`, `sensor.solarflow_electric_level`, `sensor.batterie_out_in` mit den passenden Sensornamen. (Suchen/Ersetzen im Quellcode geht super)

![image](https://github.com/user-attachments/assets/30c09930-66fe-49de-8436-e1bf3cc63105)


Ich benutze übrigens das 

**iOS Themes - Dark Mode and Light Mode -** als Background 

im HACS als Paket zum Download


### NodeRed-Flows einrichten

Bevor ihr loslegt, beschäftigt Euch mit ein paar [Testflows](https://github.com/surfer1264/Zendure-Stuff/blob/main/testflows-nodered). Lest euren Wechselrichter aus oder steuert ihn mal an. Lest Euren Shelly/Smartmeter aus. Funktioniert das alles?

Dann erst startet mit der HA-Regelung

[Download der Node-Red-Flows](https://github.com/surfer1264/Zendure-Stuff/blob/main/HARegelung)

[spezifische Hinweise zur Installation/Konfiguration](https://github.com/surfer1264/Zendure-Stuff/wiki/Installationshinweise-zur-HA‐Regelung)

**VIEL SPASS**

### TESTEN
Zum Testen und Werte beobachten: 

Nutzt den Debugmodus (im Node Red, siehe Hilfsflows) und schaut Euch die Werte an.

Bevor Ihr die Regelung aktiviert, also die Regelung in Betrieb nehmt....
* Versetzt den Solarflow-Hub in den Basismodus, bedeutet kein Energiemodus, kein CT-Modus, kein IAM ist aktiv.

**und Los Gehts!**

### Schamtische Darstellung
am Besten in einem neuen Tab öffnen: [RAW](https://raw.githubusercontent.com/surfer1264/Zendure-Stuff/main/Schema%20HARegelung.jpg)

![Schema HA Regelung](https://github.com/surfer1264/Zendure-Stuff/blob/main/Schema%20HARegelung.jpg)

