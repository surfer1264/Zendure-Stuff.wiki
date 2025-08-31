### Disclaimer
Die Flowroutinen sind nummeriert. Meine Erklärungen beziehen sich auf diese Nummern.

Ich gebe hier Änderungshinweise, keine Erklärungen WIE das ganze im Detail funktioniert, das müsst ihr ggf. selbst erschließen. Die Doku sollte jedoch für den Grundeinstieg hilfreich sein. Achtet auf die ❗, dort habt Ihr ggf. Handlungsbedarf und müsst Eure Konfiguration anpassen.

**In den Nodes sind die Sensornamen in jedem Fall zu überprüfen. Die Stellen sind kenntlich gemacht mit dem Commentar-Node:**

![image](https://github.com/user-attachments/assets/3ab5add4-3d34-432f-bbab-9555e311c39c)


#### Meine Konfiguration
![Untitled - Frame 1](https://github.com/user-attachments/assets/86186663-a916-47dc-a15c-f10851a61e68)


### (1.1) Initialisierung ❗
(1) Es werden grundlegende Variablen initialisiert. Unter anderem die **Wechselrichter-Parameter WRLeistung und WRminLeistung**. Bitte hier korrekt setzen (keine Mondwerte). ❗ Es gibt auch WR, dessen Startwert größer 0 ist und eine 0 auch nicht als Wert akzeptieren (z.B: APSystemEZ1: WRMin=35W)!

![image](https://github.com/user-attachments/assets/ad4da1e5-1f4e-423c-9085-a75401ffcd3f)

(2) Da ich sowohl mit Hoymiles (relative Ansteuerung) als auch mit APSystem (absolute Ansteuerung) experimentiert habe, sind beide Wege auch im Code enthalten. 
❗Setzt den Parameter entsprechend Eures Wechselrichters `WRHersteller` bitte hier richtig.

- `ABS` steht dabei für absolute Ansteuerung (in Watt) (z.B.: APSystemEZ1)
- `REL` steht dabei für relative Ansteuerung (in %) (z.B.: HMS8002T)

Der Parameter stellt sicher, dass das Ausgangssignal für den Wechselrichter entweder als Wattzahl oder als Prozentzahl übergeben wird.

(3) Setzt auch den Wert des maximalen Outputs `SFMax` Eures Solarflow (wie in der Zendure-App eingestellt).

Alle Werte sind wichtig und werden für die Initialisierung benutzt, sie definieren die absoluten Grenzen für den Regel-Algorithmus!!

**Beispiel**: WRLeistung = 650W bedeutet, dass der Algorithmus nie über 650W regeln wird, auch wenn der WR praktisch 800W ermöglicht.

<img width="817" height="146" alt="image" src="https://github.com/user-attachments/assets/fb27f8c1-841f-47f4-97ca-f4fd7fecdf69" />


### (1.2) Initialisierung Termindaten ❗
Für die Bypass-Erkennung nutze ich den Solarflow-Sensor `electriclevel`. Dafür braucht man eine Zendure-Integration. ❗

<img width="807" alt="image" src="https://github.com/user-attachments/assets/a98bb6d5-d640-40e8-a4c0-24ddff6e01d9" />

### (1.3) Initialisierung Ausgang ❗
Die vorliegende Implementierung unterstützt verschiedene Aktoren zur Leistungsregelung.

* 1: absolute Einspeisung: EZ1: z.B. APSystemEZ1 (Typ1)
* 2: relative Einspeisung: HMS:  z.B. Hoymiles HMS8002T (ohne "W") (Typ2)
* 3: absolute Einspeisung: OUT: `outputlimit` des Hubs direkt ansprechen (Typ3) 
* 4: absolute Einspeisung: MAN: `Manuelle Leistungsregelung` der Zendure-HA Integration (Typ4)
* 5: SMT: Aktivierung der Zendure-HA Integration: `Smarte Leistungsregelung`, damit wird meine HA Regelung deaktiviert und die Z-HA Regelung aktiviert. In diesem Fall dient das Dashboard nur noch als Monitoring, egal was ihr auf dem Dashboard einstellt.

Hinweis: Option 3 ist eher experimentell und wird an der Oberfläche nicht angeboten!

Habt ihr z.B. nur einen Typ1 (und nutzt die anderen Typen nicht, dann überschreibt die Sensornamen Typ2 mit Eurem Typ1-Sensornamen. 
Nutzt ihr nur die Z-HA-Integration braucht ihr nur Typ3 und Typ4, usw. usf. Im Dashboard dürft ihr dann auch nur die jeweils gültige Option benutzen. Idealerweise passt ihr die Helfervariable an, so dass sie nur die gültigen Optionen anbietet. Löscht die Optionen aus der Helfervariable, die Ihr nicht braucht.

<img width="634" height="562" alt="image" src="https://github.com/user-attachments/assets/2bb24442-a0a3-459f-9ed7-5345f3f9128a" />


![image](https://github.com/user-attachments/assets/8d6fe20e-575a-4bde-96d9-426e3d7e920f)

<img width="1040" height="212" alt="image" src="https://github.com/user-attachments/assets/2e52ccb3-fdae-4c81-a05c-364c99fcb1bc" />

❗**ACHTUNG, ACHTUNG:** achtet auf die Richtigkeit der Sensornamen, das obige Bild gibt MEINE Sensordaten wieder. Es ist super wahrscheinlich, dass die Sensornamen bei Euch andere Namen tragen! Diese Sensornamen werden in (7) übergeben. ❗


Der Ausgang lässt sich im Dashboard auswählen:

<img width="997" height="73" alt="image" src="https://github.com/user-attachments/assets/69f7c420-302f-4cd2-89b7-2a9f2a284f02" />

Wie oben erwähnt, ich habe mit Hoymiles und APSystem experimentiert, insofern existieren hier beide Auswahlen. Wenn Ihr also z.B. einen `EZ1` betreibt, ergibt die Auswahl von `HMS` im Dashboard keinen Sinn. ❗**Entfernt die jeweils nicht benutzte Option am Besten aus der Helfervariable `Regler_Ausgang` Damit verhindert ihr ausversehen eine falsche Ausgabeoption zu wählen**

Diese Einstellung beeinflusst das Ansteuern des Ausgangssignals in Routine (7.1), siehe unten, unbedingt Testen!!!

### (1.4) Setzen der Entladegrenze der Akkus nach Monat

Die Entladegrenzen werden im Sommer häufig anders eingestellt als im Winter
❗ In dieser Routine (Function-Node) können die monatsspezifische Entladegrenzen konfiguriert werden. 
Jeden Morgen nach Sonnenaufgang wird diese Entladegrenze (erneut) gesetzt. 
❗ Das Setzen der Entladegrenze setzt die Z-HA-Integration voraus. Der Sensorname der Entladegrenze muss in (1.3.) richtig gesetzt werden.

<img width="916" height="149" alt="image" src="https://github.com/user-attachments/assets/a43720ea-9646-4f82-aa03-0e86aa7dcc3d" />

### (2) Reglerfunktion ❗

**Erstens**: ❗ Hier wird der **Einspeisesensor (bei mir ein Shelly 1PlusPM)** abgefragt (Sensorname konfiguriert oben in (1.3) )
**Idee ist**: Wenn der Hub keine Energie mehr liefert, dann wird die Reglerfunktion auch nicht mehr aufgerufen. Wenn Ihr keinen Shelly hinterm WR habt, dann müsst Ihr den Flow hier umbauen (bzw. die beiden umrandeten Knoten überbrücken oder löschen)

**Zweitens**: ❗Passt die **Abfrage Eures Smartmeters** an. (Entweder als http/RPC-Anfrage oder klassisch mit "current-state" Knoten). Hier muss jeweils der korrekte Sensor hinterlegt werden (entweder der von der zu überwachenden Phase oder der `act_total_power-Wert`, falls Ihr drei Phasen betrachten wollt. Nutzt Ihr den http request (empfohlen) braucht Ihr die IP-Adresse Eures Smartmeters.

![image](https://github.com/user-attachments/assets/116844f9-2c83-4ff5-a9d0-9f879bb6c73c)


**Drittens**: Im Inject-Knoten dieser Routine könnt Ihr die **Taktung des Reglers** anpassen (mein Standard: 5 Sekunden). (Erst später damit spielen!!!)

**Viertens: Bypass-Info**: In der Reglerroutine wird die Flowvariable `bypass `abgefragt. Es findet **keine Reglerfunktion** statt, wenn die Flowvariable `bypass `den Wert 1 liefert. Dies bedeutet ein Zendure-Bypass wird durchgeschliffen. (Der Bypass wird erkannt, wenn die Akkus bei 100% stehen)

Die Routine bildet für den Fall: "Bypass ist aktiv im Solarflow" etwas das Verhalten des Hubs (hier SF1200) nach.
Der Hub fährt die Panelleistung runter, um lastfrei das Bypass-Releais zu schalten. 
Die Reglerroutine setzt den Ausgang des WR auf NULL, wenn Zendure-Sensor `electriclevel `100% meldet. Dies soll sicherstellen, dass der Wechselrichter nicht auf einen Schlag eine hohe Leistung abfordert. Damit die Bypass-Energie der Panels dann jedoch durchgelassen wird, wird in der Reglerroutine in 50W Schritten der Wechselrichter geöffnet. (bei 600W = 12 Schritte; bei einem Takt von 5 Sekunden in 60 Sekunden.

**Fünftens: Reglerroutine, Info:** Die Routine beinhaltet aktuell drei Reglermodule. 
* einen P-Regler 
* eine PI-Regler (experimentell)
* ein PID-Regler (experimentell)

Ich nutze nur den P-Regler. Die beiden anderen Modelle sind experimentell. Testet das für Euch aus (Wichtig sind die Parametrisierungen `kp` und `ki`, `kd` die das Verhalten des Reglers beeinflussen).

zum P-Regler:
* Wenn der Regler schwingt oder übersteuert → Kp reduzieren.

❗Je Regler-Ausgang kann in Routine 1.3 in der Function-Node der Verstärkungsfaktor (`reglerkP`) gesetzt werden, der Einfluss auf die Geschwindigkeit des Regler nimmt (nur beim Hochregeln). Standard ist kp=1 (das Deltasignal am Smartmeter wird 1:1 an den Ausgang weitergegeben).

zum PI-Regler (experimentell):
* Wenn der Regler träge reagiert → Ki erhöhen.
* Wenn der Regler schwingt oder übersteuert → Ki reduzieren oder Kp reduzieren.

zum PID-Regler (experimentell):
* Wenn der Regler überreagiert (Zappeln, Schwingen): Kd reduzieren; D_Filter kleiner machen (z. B. 0.1)
* Wenn der Regler zu langsam ist: Kp oder Kd erhöhen

**Sechstens: Debug** Es gibt einen Pfad für das Wegschreiben von Debuginformationen (Aktiviert wird der Teil über eine Hilfsroutine zur Laufzeit (siehe (6)). Im Rahmen der Reglertaktung werden alle relevanten Flow-Variablen weggeschrieben. 

### (3.2) Spezial: Regelalgorithmus aktiv/deaktiv
Hier wird auf eine Änderung des Schalters "Regel Algorithmus aktiv" reagiert. Es erfolgt der Wechsel zwischen **Fixeinspeisung** und **Regelung**.

![image](https://github.com/user-attachments/assets/67fecb83-b059-475c-9dde-e69ca559d610)

### (3.3) Spezial: Ausfall Smartmeter
Wenn der Smartmeter ausfällt (kann ja mal vorkommen), dann wird der WR gedrosselt auf 80W, um ein undefiniertes Verhalten zu verhindern (Hub läuft weiter und lädt Akku). Dieser Flow nutzt einen **Device-Tracker-Sensor** aus der  FRITZ!Box-Tool-Integration (über den HA-Store nachladbar). Mein Device Tracker Sensor für den Shelly 3EM heißt bspw.: `device_tracker.shellyem3_349454718efc`

Nach dem Wiederanmelden des Shelly werden die gesamten Flowvariablen erneut initialisiert, um das korrekte Funktionieren des Reglers sicherzustellen.

Gleiches gilt für den Solarflow. Geht der Hub offline (WLAN-Status, auch Device-Tracker-Sensor der Fritzbox.), wird der Regelalgorithmus deaktiviert. Geht der Hub wieder Online wird der Regelalgorithmus wieder aktiviert.

<img width="910" height="226" alt="image" src="https://github.com/user-attachments/assets/e5e2a84e-d823-48d9-a54d-061a3a68dda4" />

**Diese Routine kann auch deaktiviert werden**, sie ist für die Regelfunktion selbst nicht nötig. Habt ihr keine FRITZ!Box, gibt es auch immer andere Möglichkeiten, die Verfügbarkeit eines Gerätes abzufragen. ChatGPT wird Euch Vorschläge unterbreiten. Diese Routine macht das System nur robuster.


### (3.4) Spezial: Counter zurücksetzen
Ich zähle die Anzahl der Regeleingriffe. Dieser Counter wird jeden Morgen um 08:00 zurückgesetzt.

Gleichzeitig werden hier die Flowvariablen erneut initialisiert, um das korrekte Funktionieren des Reglers täglich sicherzustellen.

❗Es können Initialwerte für die Maximale Einspeisung und den Sollwert hier vorgegeben werden. Diese werden jeden Morgen neu gesetzt.

<img width="946" height="211" alt="image" src="https://github.com/user-attachments/assets/1b1990f2-86e5-4bb6-b332-d4128e96cc0e" />


### (3.6) Spezial: Verfügbarkeit der Shellys melden

Der Ausfall (oder Neustarts) der (beiden) Shelly-Devices wird gemeldet und die Debugnachrichten werden in eine Datei (debug-log.txt) geschrieben. 

(Diese Routine kann auch deaktiviert werden, sie ist für die Regelfunktion selbst nicht nötig. Wenn Ihr sie benutzt, passt die `device.tracker` an. (bei mir aus der FritzBox-Tool Integration.)

![image](https://github.com/user-attachments/assets/0f2f7400-edf0-43ab-b6e1-804e4f6b3ddb)

![image](https://github.com/user-attachments/assets/846df304-b59a-4b3d-aa34-b4a42c06881d)


### (4.1) (4.2) Reaktion auf Änderungen im Dashboard
Diese Routinen reagieren auf Veränderungen am Dashboard. Diese Routine stellt sicher, dass alle Änderungen an den Parametern sofort erfolgen, “on the fly”.

### (5.1) (5.2) Terminmodus
Diese Routine kümmert sich um das Handling der Einspeisegrenzen, wenn der Terminservice aktiv ist. Stichwort Terminüberwachung. (läuft einmal pro Minute)

### (5.3) Spezial: Terminmodus an/aus
Hier wird auf eine Änderung des Schalters "Terminmodus aktiv" reagiert. 

### (6) Hilfe
Zwei **Hilfsflows**

**Debug einschalten/ausschalten**. Es werden diverse Daten des Reglers in der Debug-Spalte von Node-Red ausgegeben. Hilft zur Laufzeit zu verstehen, welche Daten aktualisiert werden. Wenn Debug läuft wird auch eine Datei mit Daten weggeschrieben aus der Reglerfunktion. `/addon_configs/a0d7b954_nodered/debug-log1.txt`

Die zweite Routine fängt alle außergewöhnlichen Fehler zur Regelung (des Flows) ab, listet sie in der Debug-Spalte auf und schreibt einen Eintrag ins Fehlerlog (debug-log.txt) zur späteren Auswertung.

![image](https://github.com/user-attachments/assets/596a1f1e-d07d-4c71-bc19-afc21b4b736c)

![image](https://github.com/user-attachments/assets/80dfa339-5e98-4101-b18c-b6fddeb0fd23)

![image](https://github.com/user-attachments/assets/55fead84-3450-4c7a-a8f9-b4cae5d12e17)


### (7) Wechselrichter

**Achtung:**
Je nach Auswahl des `WRTyp` in der Initialisierung wird das Ansteuerungssignal entsprechend aufbereitet und der jeweils gültige Sensor ermittelt (in der Function-Node `Umwandeln`). Die Sensornamen habt ihr in (1.3) hoffentlich korrekt abgebildet. Wer einen EZ1 oder HMS8002T nutzt, muss vermutlich nichts anpassen.

* 1: absolute Einspeisung Typ1 : z.B. APSystemEZ1
* 2: relative Einspeisung TYp2 : z.B. Hoymiles HMS8002T (ohne "W")
* 3: absolute Einspeisung Typ3 : Zendure-HA-Integration: `outputlimit` des Hubs direkt ansprechen 
* 4: absolute Einspeisung Typ4 : Zendure-HA-Integration: `Manuelle Leistungsregelung`

![image](https://github.com/user-attachments/assets/db527b98-8271-41d8-af3c-bcf3acfbdb00)

Ob das gut funktioniert? Testen! Den Debug "Knoten 18" dafür aktivieren, dort seht Ihr welche Daten an den Ausgang weitergegeben werden (siehe folgendes Bild) und ob der korrekte Ausgang gewählt ist.

![image](https://github.com/user-attachments/assets/fb95ebeb-694c-40a6-832b-2785a203689d)


**Dringende Empfehlung:** Baut Euch einen kleinen [Testflow](https://github.com/surfer1264/Zendure-Stuff/blob/main/Testflow_WR_Shelly), nehmt einen function-Node, initialisiert dort einen Einspeisewert und übergebt diesen an Euren WR. Es ist wahrscheinlich, dass diverse WR's divers angesprochen werden. Das solltet Ihr vorher rausbekommen. Diese Erfahrungen dann mappen. Beispiele für Testflows findet Ihr unter (8).

### (7.2) Wechselrichter AN/AUS ❗

...reagiert auf den Schalter an der Oberfläche zum Ausschalten des WR und schaltet den WR Aus oder Ein.

❗ Falls Ihr einen APSystem EZ1 oder HMS8002T habt, müsst Ihr (vermutlich) nix ändern, ansonsten die passenden Sensornamen für die Aktionen Ein/Aus eintragen. Fertig.
In der Initialisierung (Siehe 1.1) müsst Ihr den richtigen `WRHersteller `hinterlegen, damit hier der richtige Pfad zur Laufzeit benutzt wird.

![image](https://github.com/user-attachments/assets/25f78c34-491c-4ca5-98e1-c7d2ade87311)

### (8) Testroutinen

Hier sind Testroutine angelegt für Euren Wechselrichter (Sensornamen anpassen, nicht vergessen). Damit könnt Ihr schauen/üben, wie Euer WR angesprochen wird. Ausgelegt ist die Routine aktuell auf einen HMS800-2T und einen APSystem EZ1.

![image](https://github.com/user-attachments/assets/f0c2c90e-aafb-42d3-a4d8-a1b6d9f0ae7e)


### Hilfestellungen zur Laufzeit

Alle relevanten Variablen sind als Flow-Variablen angelegt und können zur Laufzeit abgefragt werden. Dies hilft zu verstehen, was zur Laufzeit passiert, wenn Ihr im Dashboard rumspielt.

![image](https://github.com/user-attachments/assets/0746b50e-59a6-46a5-9bea-256c54f2a460)


### TESTEN

* Aktiviert den Debugknoten in der Wechselrichterroutine (7), in der Debugspalte werden die Signale, die an den WR gehen ausgegeben

![image](https://github.com/user-attachments/assets/fa9341bf-f3af-4a84-9f7e-fedae6d38343)

* Schaut in der Reglerroutine (2) auf den Shelly-3EM-Power-Node. Werden dort alle 5 Sekunden die Powerwerte des Shelly angezeigt?

![image](https://github.com/user-attachments/assets/dedbb021-2710-4bce-a565-922ca5eccd3d)

* Sind alle Variablen nachvollziehbar gesetzt? (Kontextdaten)

![image](https://github.com/user-attachments/assets/46f3ef20-fb05-45d7-bbda-beaf03fdf785)


Bevor Ihr die Regelung in Betrieb nehmt....
* Versetzt den Solarflow-Hub in den Basismodus, bedeutet keinen Energiemodus, kein CT-Modus, kein IAM ist aktiv.


**und Los Gehts!**


