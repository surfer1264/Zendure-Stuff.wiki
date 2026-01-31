Doku bezieht sich auf Stand von ("Release", "5.5") des NodeRed-Flows

## Disclaimer
Die Flowroutinen sind nummeriert (z.B. 1.1). Meine Erklärungen beziehen sich auf diese Nummern und geben Einstellungshinweise.

Die Doku soll für den Grundeinstieg hilfreich sein. Achtet auf die ❗, dort habt Ihr ggf. Handlungsbedarf und müsst Eure Konfiguration anpassen.

Das Kernsystem sollte laufen durch eine sorgfältige Konfiguration des Konfigurationsknotens in (1.1). 

**In einigen Nodes sind die Sensornamen in jedem Fall zu überprüfen. Die Stellen sind kenntlich gemacht mit dem Kommentar-Node:**

![image](https://github.com/user-attachments/assets/3ab5add4-3d34-432f-bbab-9555e311c39c)


### Meine Konfiguration
![Untitled - Frame 1](https://github.com/user-attachments/assets/86186663-a916-47dc-a15c-f10851a61e68)

Daraus leitet sich ab, dass eine Konfiguration mit einem Hyper/SF800 nie getestet werden konnte. Grundsätzlich sollte das aber möglich sein.

##  Der NodeRed-Code
https://github.com/surfer1264/Zendure-Stuff/blob/main/HARegelung

Wenn Ihr den Flow importiert habt, seht Ihr farbliche Gruppierungen von Routinen:

1️⃣ Initalisierung, der "gelbe" Bereich: Hier werden alle Vorbereitungen getroffen, die Konfiguration abgelegt, Variablen initialisiert. Hier ist in (1.1)  die Konfiguration für Euer System abzubilden. **Wichtig**!

2️⃣ Regelung und Ansteuerung Wechselrichter, der "grüne" Bereich: Hier befindet sich der Regelalgorithmus (2) und die Wechselrichteransteuerung (2.x). Hier sind kleine Anpassungen erforderlich. Achtet auf die entsprechenden Hinweise.

3️⃣ Monitoring, der "orange Bereich", Hier werden bestimmte Ereignisse überwacht (Spannung, SoC Level, oder der Ausfall von Geräten); Hier sind vor Inbetriebnahme in jedem Fall die Sensornamen zu überprüfen.

4️⃣ Dashboard-Verarbeitung, der "blaue" Bereich, Hier werden die Änderungen am Dashboard für alle Regelparameter just-in-time verarbeitet. Hier sind keine Anpassungen erforderlich.

5️⃣ Servicefunktionen, der "graue" Bereich, Hier werden kontextbezogen Regelparaneter angepasst auf Basis des PV-Forecast oder auf Basis von Systemzuständen (SoC Level, etc.). Diese Funktionen können alle deaktiviert werden, sie gehören nicht zu den Kern-Regelfunktionen. Hier sind keine Anpassungen erforderlich.

6️⃣ Debug, der "rote" Bereich, Diese Funktionen (wenn aktiviert) erzeugen Debug-Informationen im Debugbereich von NodeRed und/oder als Datei. Hier sind keine Anpassungen erforderlich.


## Initialisierung

### (1.1) Initialisierung ❗
Hier ist es wichtig ordentlich zu arbeiten, sorgfältig Lesen, auf jeden Fall auch die Kommentare im Knoten selbst!

<img width="668" height="156" alt="image" src="https://github.com/user-attachments/assets/6e724f72-d86d-4d46-9e01-2c731e752932" />

**(1️⃣) mein Wechselrichter**

Es werden grundlegende Variablen initialisiert. Unter anderem die **Wechselrichter-Parameter WRLeistung und WRminLeistung**. Bitte hier korrekt setzen (**keine Mondwerte**). ❗ Es gibt auch WR, deren Startwert größer 0 ist und die eine 0 auch nicht als Wert akzeptieren. Daher kümmert Euch hier um die **korrekten Werte**.
- z.B: APSystemEZ1: WRMin=35W (oder größer)
- z.B: HMS8002T: 3% bedeutet = WRMin=24W (oder größer)

Alle Werte sind wichtig und werden für die Initialisierung benutzt, sie definieren die absoluten Grenzen für den Regel-Algorithmus!!

**Beispiel**: `WRLeistung `= 650W bedeutet, dass der Algorithmus nie über 650W regeln wird, auch wenn der WR praktisch 800W ermöglicht. Eine Angabe von 900W für `WRLeistung` führt bei einem 800W WR zu Fehlern, das Gleiche gilt für 0W für `WRMinLeistung`, wenn der WR "0W" nicht abbilden kann. Hier ist also Korrektheit gefragt.

**(2️⃣) WR Hersteller**

Da ich sowohl mit Hoymiles als auch mit APSystem experimentiert habe, sind beide Wege für Besonderheiten auch im Code enthalten. 
❗Setzt den Parameter entsprechend Eures Wechselrichters `WRHersteller` bitte hier richtig.

- `EZ1` steht dabei für absolute Ansteuerung (in Watt) (z.B.: APSystemEZ1)
- `HMS` steht dabei für relative Ansteuerung (in %) (z.B.: HMS8002T)
- `INT` steht dabei für integrierten WR (z.B.: Hyper/SF800)

**(3️⃣) Output des Hubs zum Haushalt**

Setzt auch den Wert des maximalen Outputs `SFMax` Eures Solarflow (wie in der Zendure-App eingestellt).

**(4️⃣) Ansteuerungen und Ausgänge Eures Systems**

Die vorliegende Implementierung unterstützt verschiedene Aktoren zur Leistungsregelung. Diese werden hier namentlich konfiguriert. Achtet auf die **korrekte Schreibweise** Eurer Sensornamen (sonst läuft NIX).


Es gibt aktuell 5 konfigurierte Ausgangsaktoren des Regelsystems:
* Typ 0: AUS (der Hub hat die volle Kontrolle, keine Regelung durch HA)
* Typ 1: IMMER absolute Einspeisung, z.B: EZ1: ihr nutzt z.B. einen APSystemEZ1 (Typ1) (Nicht Hyper & Co)
* Typ 2: IMMER relative Einspeisung: z.B. HMS:  ihr nutzt z.B. einen Hoymiles HMS8002T (ohne "W") (Typ2) (Nicht Hyper & Co)
* Typ 3: interne Nutzung
* Typ 4: absolute Einspeisung: MAN: ihr nutzt die `Manuelle Leistungsregelung` der Zendure-HA Integration (Typ4) (Hyper und Co.)
* Typ 5: SMT: Aktivierung der Zendure-HA Integration: `Smarte Leistungsregelung` (Typ5), damit wird meine HA Regelung deaktiviert und die Z-HA Regelung aktiviert. In diesem Fall dient das Dashboard nur noch als Monitoring, egal was ihr auf dem Dashboard einstellt.


**Für wen ist welcher Modus geeignet?**

|Ihr habt folgendes Environment....| dann sind folgende Modis geeignet:|WRHersteller 2️⃣ |gültige Typ-Auswahl Dashboard|
|---|---|---|---|
|SF1200 / SF2000 / separater Wechselrichter absolut angesteuert | Modus 1 (EZ1) und 4 (MAN) und 5 (SMT)|EZ1|EZ1/MAN/SMT|
|SF1200 / SF2000 / separater Wechselrichter relativ angesteuert | Modus 2 (HMS) und 4 (MAN) und 5 (SMT)|HMS|HMS/MAN/SMT|
|Hyper, SF800, SF800 Pro, Hubs mit integriertem WR | Modus 4 (MAN) und 5 (SMT)|INT|MAN/SMT|


❗ Welcher Aktor benutzt wird, wird über das Dashboard ausgewählt!. Passt daher Helfer-Variable an `Regler_Ausgang`, in dem ihr die für Euch ungültigen Modis entfernt: (siehe helfer.yaml)

❗ Hyper, SF800 & Co User: streicht die Modis EZ1 und HMS aus der Liste, unbedingt! (siehe zuvor angelegte `helfer.yaml`)

```
  input_select:
    regler_ausgang:
      name: Regler Ausgang
      icon: mdi:format-list-bulleted
      options:
        - AUS
        - EZ1
        - HMS
        - MAN
        - SMT
      initial: AUS
```

<img width="997" height="73" alt="image" src="https://github.com/user-attachments/assets/69f7c420-302f-4cd2-89b7-2a9f2a284f02" />

Diese Einstellung beeinflusst das Ansteuern des Ausgangssignals in Routine (2.1), siehe unten, unbedingt Testen!!!

**(5️⃣) MessengerDienst**

Zwei Flowvariablen sind für die Nutzung eines Messenger-Dienstes zu konfigurieren (siehe Details zum Dienst unten unter (8.1) die Details)
Die Nutzung dieses Dienstes kann hier auch abgewählt werden.

**(6️⃣) PV Forecast Sensoren**

Die Sensoren liefern den **PVForecast** Eures Forecast-Providers des aktuellen, nächsten Tages und halbstündlich den PV Forecast des verbleibenden Tages (in kwh). Zum Standard von HA gehört [forecast.solar](https://forecast.solar) oder installierbar über HACS [SolCast](https://github.com/david-rapan/ha-solcast).

Die Nutzung dieses Dienstes kann hier auch abgewählt werden. `PVForecast `aktiviert die Routine (5.8)

Die Variable `global.set("PV_factor", 0.8);` dient zum Feintuning des PV-Forecast-Dienstes. Über ein paar Tage ist der vorhergesagte Forecast mit der tatsächlichen PV-Leistung zu vergleichen. Der PV_Factor soll beide Werte angleichen.

Beispiel: 
- PV Forecast für den Tag: 3kwh
- Tatsächliche PV-Leistung: 2,1kwh

Dies ergibt einen PV-Faktor von 0,7. Dies ist über ein paar Tage zu beobachten und ggf. anzupassen.

**(7️⃣) Akkupack** 

Aktualisiert Eure Accustack-Daten. Angenommen ihr habt zwei AB2000S, dann sieht die Konfiguration wie folgt aus:

```
  const accustack = {
    1: 1920,
    2: 3840,
    3: 3840,
    4: 3840
  };
```

Aktualisiert die Akku-Monatstabelle, diese werden in der Forecaststeuerung (5.8) benutzt. 

Aktualisiert die Minimaleinstellung der Entladegrenze der Akkus für zwei Jahreszeiten. z.B: 10% (aber nicht kleiner)

Definiert die Warngenze für die untere Zellspannung der Akkus (siehe 3.4), z.B: 3V (aber nicht kleiner)


### (1.2) Initialisierung Termindaten

nichts zu tun

### (1.3) Initialisierung Ausgang

nichts zu tun

## (2) Reglerfunktion ❗

** 1️⃣  **: Hier wird der **Einspeisesensor (bei mir ein Shelly 1PlusPM)** abgefragt (Sensorname konfiguriert oben in (1.1) )
**Idee ist**: Wenn der Hub keine Energie mehr liefert (Standby), dann wird die Reglerfunktion auch nicht mehr aufgerufen. 
**Wichtig:** Wenn Ihr keinen Shelly hinterm WR habt, dann müsst Ihr die Variable `EinspeisSensorExist `auf "off setzen in (1.1)

** 2️⃣  **: ❗Passt die **Abfrage Eures Smartmeters** an. 

Zwei Varianten der Anbindung sind möglich 

- (a) als http/RPC-Anfrage (wie vorgegeben, **IP-Adresse im Knoten anpassen**), es ist nichts weiter zu tun ! Weiter bei 3️⃣! Dies ist die schnellste (Echtzeit)Variante
- (b) oder klassisch mit "get-entity" Knoten (der Sensorname des P1-Sensors ist in (1.1) vorher korrekt zu konfigurieren! Hier kann man auch einen virtuellen P1-Sensor statt des echten P1-Sensors nutzen.

Nutzt Ihr Variante 2, dann müsst ihr noch 
- die Verbindungen entsprechend neu setzen.

<img height="200" alt="image" src="https://github.com/user-attachments/assets/1428d81e-a204-446f-9f30-46fa1209bf8d" />


** 3️⃣ **: Im Inject-Knoten dieser Routine könnt Ihr die **Taktung des Reglers** anpassen (mein Standard: 5 Sekunden). (Erst später damit spielen!!!)

Warum Taktung und nicht Event-gesteuert? Der HTTP-Request des P1-Sensors kann sich nicht selbst triggern.


** 4️⃣  Bypass-Info**: In der Reglerroutine wird die Flowvariable `bypass `abgefragt. Es findet **keine Reglerfunktion** statt, wenn die Flowvariable `bypass `den Wert 1 liefert. Dies bedeutet ein Zendure-Bypass wird durchgeschliffen. (Der Bypass wird erkannt, wenn die Akkus bei 100% stehen)

Die Routine bildet für den Fall: "Bypass ist aktiv im Solarflow" etwas das Verhalten des Hubs (hier SF1200) nach.
Der Hub fährt die Panelleistung runter, um lastfrei das Bypass-Releais zu schalten. 
Die Reglerroutine setzt den Ausgang des WR auf NULL, wenn Zendure-Sensor `electriclevel `100% meldet. Dies soll sicherstellen, dass der Wechselrichter nicht auf einen Schlag eine hohe Leistung abfordert. Damit die Bypass-Energie der Panels dann jedoch durchgelassen wird, wird in der Reglerroutine in 50W Schritten der Wechselrichter geöffnet. (bei 600W = 12 Schritte; bei einem Takt von 5 Sekunden in 60 Sekunden.

** 5️⃣ Reglerroutine, Info:** Die Routine beinhaltet aktuell drei Reglermodule. 
* einen P-Regler 
* eine PI-Regler (experimentell)
* ein PID-Regler (experimentell)

**Ich nutze nur den P-Regler**. Die beiden anderen Modelle sind experimentell. Testet das für Euch aus (Wichtig sind die Parametrisierungen `kp` und `ki`, `kd` die das Verhalten des Reglers beeinflussen).

zum P-Regler:
* Wenn der Regler schwingt oder übersteuert → Kp reduzieren.
* grafische Darstellung der [Reglerroutine](https://github.com/surfer1264/Zendure-Stuff/wiki/Regelalgorithmus)

❗Je Regler-Ausgang kann in Routine 1.3 in der Function-Node der Verstärkungsfaktor (`reglerkP`) gesetzt werden, der Einfluss auf die Geschwindigkeit des Regler nimmt (nur beim Hochregeln). Standard ist kp=1 (das Deltasignal am Smartmeter wird 1:1 an den Ausgang weitergegeben).

zum PI-Regler (experimentell):
* Wenn der Regler träge reagiert → Ki erhöhen.
* Wenn der Regler schwingt oder übersteuert → Ki reduzieren oder Kp reduzieren.

zum PID-Regler (experimentell):
* Wenn der Regler überreagiert (Zappeln, Schwingen): Kd reduzieren; D_Filter kleiner machen (z. B. 0.1)
* Wenn der Regler zu langsam ist: Kp oder Kd erhöhen

** 6️⃣ Debug** Es gibt einen Pfad für das Wegschreiben von Debuginformationen (Aktiviert wird der Teil über eine Hilfsroutine zur Laufzeit (siehe (6)). Im Rahmen der Reglertaktung werden alle relevanten Flow-Variablen weggeschrieben. 

### (2.1) Wechselrichter Ansteuerung

**Achtung:**
Je nach Auswahl des `WRTyp` in der Initialisierung wird das Ansteuerungssignal entsprechend aufbereitet und der jeweils gültige Sensor ermittelt (in der Function-Node `Umwandeln`). Die Sensornamen habt ihr in (1.3) hoffentlich korrekt abgebildet. Wer einen EZ1 oder HMS8002T nutzt, muss vermutlich nichts anpassen.

zur Wiederholung:

* absolute Einspeisung Typ1 : z.B. APSystemEZ1 (nicht für AC-fähige Hubs mit integriertem WR)
* relative Einspeisung TYp2 : z.B. Hoymiles HMS8002T (ohne "W") (nicht für AC-fähige Hubs mit integriertem WR)
* absolute Einspeisung Typ4 : Zendure-HA-Integration: `Manuelle Leistungsregelung` (für alle Hubs, auch Hyper)

![image](https://github.com/user-attachments/assets/db527b98-8271-41d8-af3c-bcf3acfbdb00)

Der Debug "Knoten 18" liefert Euch Infos, ob die korrekten Werte für den WR geliefert werden. Ihr seht, welche Daten an den Ausgang weitergegeben werden (siehe folgendes Bild) und ob der korrekte Ausgang gewählt ist.

![image](https://github.com/user-attachments/assets/fb95ebeb-694c-40a6-832b-2785a203689d)

**Wichtig!**: Es gibt bei den Wechselrichtern die Diskussion rund um die Haltbarkeit der EEPROMs, wenn man im Sekundentakt Steuerungsbefehle an den WR schickt. Die Anzahl der Schreibvorgänge ist je nach Implementierung der Zugriffe durch die Hersteller ggf. begrenzt. Die Hersteller handhaben das unterschiedlich. Ich will hier nur auf das Thema aufmerksam machen. Ich habe keinen Marktüberblick.

Für alle, die einen APSystem EZ1-M häufiger als einmal alle 300 Sekunden beschreiben wollen: Bitte verwendet dafür nur EZ1-M-Wechselrichter, deren Seriennummer mit „Ex70**1**” beginnt. Laut Hersteller halten die Flash-Speicher der neueren EZ1-M das besser aus, wenn sie häufiger als alle 300 Sekunden beschrieben werden. Kann man auch [hier](https://www.home-assistant.io/integrations/apsystems#flash-endurance) nachlesen.

### (2.2) Wechselrichter AN/AUS ❗

**Achtung:** Diese Routine kümmert sich nur um die Wechselrichter. Die Routine ist für Hyper, SF800 und Co. nicht relevant, daher deaktivieren!

...reagiert auf den Schalter an der Oberfläche zum Ausschalten des WR und schaltet den WR Aus oder Ein.

❗ Falls Ihr einen APSystem EZ1 oder HMS8002T habt, müsst Ihr (vermutlich) nix ändern, ansonsten die passenden Sensornamen für die Aktionen Ein/Aus eintragen. Fertig.
In der Initialisierung (Siehe 1.1) müsst Ihr den richtigen `WRHersteller `hinterlegen, damit hier der richtige Pfad zur Laufzeit benutzt wird.

Die Routine ist etwas komplexer geworden, da der EZ1 ein "interessantes" Verhalten zeigt. Ohne Input vom Hub geht der WR offline und ist per WLAN nicht mehr erreichbar. Gleichzeitig wird das Ansprechen der WR-Sensoren und Schalter aber **nicht** immer mit einem Fehler beantwortet, wenn der WR offline ist. (man denkt man hat den WR aktiviert, aber eigentlich ist er gar nicht verfügbar). Das Ein-/Ausschalten des WR muss daher überprüft werden auf Verfügbarkeit des Sensors in einer Schleife, um sicherzustellen, dass die geplante Aktion (Hier An- oder Ausschalten) auch tatsächlich funktioniert.

Diese Behandlung habe ich nur für den AP System EZ1 umgesetzt. Aber nicht für einen anderen Wechselrichter. 

## Monitoring

**Disclaimer: Diese Routinen können auch deaktiviert werden**, sie sind für die Regelfunktion selbst nicht nötig. Wenn Ihr sie benutzt, passt die `device.tracker` ❗ an. (bei mir aus der FritzBox-Tool Integration.)


### (3.3) Spezial: Ausfall Smartmeter oder Hub
Dieser Flow nutzt einen **Device-Tracker-Sensor** ❗aus der  FRITZ!Box-Tool-Integration (über den HA-Store nachladbar). Die Regelung wird aktiviert  / deaktiviert 

Nach dem Wiederanmelden des Shelly werden die gesamten Flowvariablen erneut initialisiert, um das korrekte Funktionieren des Reglers sicherzustellen.

Gleiches gilt für den Solarflow. Geht der Hub offline (WLAN-Status, auch Device-Tracker-Sensor der Fritzbox.), wird der Regelalgorithmus deaktiviert. Geht der Hub wieder Online wird der Regelalgorithmus wieder aktiviert.

<img width="910" height="226" alt="image" src="https://github.com/user-attachments/assets/e5e2a84e-d823-48d9-a54d-061a3a68dda4" />

### (3.4) Spezial: Akku-Spannung zu niedrig
Fällt eine der Akkuspannungen unter einen in (1.1) definierten Wert `minVolLimit` wird ein Batteriealarm ausgelöst.
Die Routine skaliert für beliebig viele Akkus, einfach weitere Akkusensoren am Eingang hinzufügen und mit eindeutigem Topic benennen.

❗Bitte die richtigen Sensornamen Eurer Akkus eintragen!

### (3.5) Einmal am Tag über Forecast und Systemzustand informieren

Nach Sonnenaufgang wird
- ein Systemnachricht aufbereitet
- CSV-Datensatz aufbereitet (zum Wegschreiben in eine Datei)
- eine Nachricht für den angebundenen Messenger aufbereitet (erfordert HACS: Whatsigram, siehe 8.1))

Kann beliebig ausgebaut werden, oder deaktiviert werden. 

Gemeldet wird:
- PV Forecast (in 1.1 konfigurierte Sensoren) (erfordert verfügbare PV Forecast-Sensoren, z.B. SolCast)
- aktueller SoC Level (Z-HA) (siehe 5.2)
- eingestellte Entladegrenze (Z-HA)
- die kleinste Zellspannung eines Akkus (Z-HA) (siehe 3.4)

### (3.6) Spezial: (Nicht-)Verfügbarkeiten melden

Der Ausfall (oder Neustarts) von Geräten wird hier gemeldet. Je nach Verbindung als HA-Message und/oder Messenger-Nachricht (siehe 8.1).

<img width="953" height="255" alt="image" src="https://github.com/user-attachments/assets/ef2563fb-ee22-48e5-b996-8e660b1d9b17" />

Die Verfügbarkeit der Geräte wird hier über Device-Tracker-Entitäten der Fritzbox-Tool-Integration zur Verfügung gestellt.

Die ganze Routine kann deaktiviert werden. Sie erfüllt "nur" eine Nachrichtenfunktion. Die Routine ist generisch und kann um weitere Devicetracker ergänzt werden, die nur mit dem entsprechenden Nachrichtenknoten zu verbinden sind.

### (3.7) Spezial: AdHoc-Status Nachricht versenden

Über das DashBoard kann eine AdHoc-Status-Nachricht generiert werden. (Button: AdHocMsg) 
Je nach Konfiguration in (1.1.) wird die Nachricht entweder über Whatsigram versendet oder als Notification im HA.


## Dashboard

### (4.1) (4.2) Reaktion auf Änderungen im Dashboard
Diese Routinen reagieren auf Veränderungen am Dashboard. Diese Routine stellt sicher, dass alle Änderungen an den Parametern sofort erfolgen, “on the fly”.

### (4.3) Wechsel zwischen Regelalgorithmus und Fixeinspeisung
Hier wird auf eine Änderung des Schalters "Regel Algorithmus aktiv" reagiert. Es erfolgt der Wechsel zwischen **Fixeinspeisung** und **Regelung**.

### (4.4) (4.5) Terminmodus
Diese Routinen kümmern sich um das Handling der Einspeisegrenzen, wenn der Terminservice aktiv ist. Stichwort Terminüberwachung. (läuft einmal pro Minute)

### (4.6) Spezial: Terminmodus an/aus
Hier wird auf eine Änderung des Schalters "Terminmodus aktiv" reagiert. 


## Services

### (5.5) Zähler Regeleingriffe

Ich zähle die Anzahl der Regeleingriffe. Dieser Counter wird jeden Morgen um 08:00 zurückgesetzt.

### (5.4)(5.6)(5.7)(5.8) Services: morgentliche und abendliche Einstellungen ❗

Hier werden Routinen angeboten, mit denen Ihr das Laufzeitverhalten Eures Systems anpassen könnt.
Die **Routinen können alle deaktiviert werden**, wenn kein Bedarf für diese Anpassungen besteht.

(5.4)
Die **Entladegrenzen** werden im Sommer häufig anders eingestellt als im Winter
Diese Routine wertet die monatsspezifische Werte aus (1.1) aus für

* Entladegrenze des Akkupacks
* Sollwert (eher Nulleinspeisung (positiv), eher Nullbezug (eher negativ), oder exakt "0".)
* Maximale Einspeisegrenze (im Winter eher runter, im Sommer eher hoch)

Jeden Morgen nach Sonnenaufgang werden diese Werte (erneut) gesetzt.

**Bedeutung**: Die obigen Werte können tagsüber im Dashboard verändert werden und werden morgens nach Sonnenaufgang automatisch wieder auf die monatsspezifischen Defaultwerte zurückgesetzt. Eine versehentliche Falscheinstellung wird so verhindert.

**Achtung**: Über die Systemvariable `PVForecast` (konfiguriert in (1.1) kann eingestellt werden, ob die Entladegrenze über den PVForecast (5.8) oder über den monatlichen Festwert hier bestimmt wird.

(5.6)
**Eine kleine Spielerei:**
Auf Basis des Akkustandes wird der Sollwert (18:30) gesetzt. (Mehr Nulleinspeisung bei leerem Akku, mehr Nullbezug bei vollem Akku). Feel free to update. Ihr könnt die Grenzwerte hier anpassen. oder die ganze Routine deaktivieren. Ziel: Energie optimal nutzen.

(5.7.)
**Eine kleine Spielerei:**
nach Sonnenuntergang wird der Ladezustand (SoC) halbstündlich geprüft. (zw. 16:00 und 00:00 Uhr)
Bei Abfall unter einen Wert, der 15% über der eingestellten (monatlichen) Entladegrenze liegt, kann die maximale Einspeisung gedrosselt werden. Dies **verringert den Spannungsabfall** in den Akkus und soll die Akkus schützen vor dem schnellen Abfall hin zu kritischen Zellspannungen. Passt den Wert an, aktuell ist gesetzt 130W.)

(5.8.)
Diese Routine nutzt eine **Forecastfunktion** im HA (siehe 1.1) zur Justierung der Entladegrenze der Akkupacks.

Auslöser für die Betrachtung sind:
- Sonnenuntergang 
- Sonnenaufgang +45 Min
- Aufwachen des Hubs (über einen Devicetracker)
- weitere Auslöser selbst ergänzen

**Ziel**: Einstellen der optimalen Depth of Charge für den (nächsten) Tag.

Beispiel: 
- November, 
- untere Ladegrenze 30% bei einem AB2000 (mit 1920Wh) ergibt DoC von 1344Wh
- PV Forecast ergibt z.B. 1650W => dies entspricht einer mögliche Ladetiefe von 86% des AB2000 (oder einer Entladegrenze von 14%)
- die untere Ladegrenze wird auf 14% gesetzt (nach unten abgesichert durch `AbsoluteMinVol`)

**Achtung**: Über die Systemvariable `PVForecast` (konfiguriert in (1.1) kann eingestellt werden, ob die Entladegrenze über den PVForecast (5.8) oder über den monatlichen Festwert (in 5.4) bestimmt wird.

## Debug

### (6.1) Debug

**Debug einschalten/ausschalten**. Zur Laufzeit kann Debug aktiviert werden.
- Es werden diverse Daten des Reglers in der Debug-Spalte von Node-Red ausgegeben. 
- Es wird eine Datei mit Debugdaten erzeigt
 
Hilft zur Laufzeit zu verstehen, welche Daten aktualisiert werden. 
Debugfile: `/addon_configs/a0d7b954_nodered/debug-log1.txt` 

### (6.2) Fange Fehler vom Schreiben auf den WR
Die zweite Routine fängt alle Fehler beim Schreiben von Daten auf den WR ab und listet sie in der Debug-Spalte auf und schreibt einen Eintrag ins Fehlerlog (`/addon_configs/a0d7b954_nodered/debug-log1.txt`) zur späteren Auswertung. Die Idee ist zu Erkennen, ob es Zugriffsprobleme (WLAN? oder andere) gibt.

### (6.3) Initialisierung ins Log schreiben

Bei **jedem Start** der Flows (nach Deploy, nach Restart HA) wird eine Zeile mit den aktuellen Startparametern ins Log geschrieben nach `/addon_configs/a0d7b954_nodered/debug-log1.txt`.

Standardmäßig ist der Verbindungsknoten deaktiviert. Hilfreich ist das insbesondere in der Anlernphase oder, wenn man viel ändert


## (8) Testroutinen

Hier sind [Testroutinen](https://github.com/surfer1264/Zendure-Stuff/blob/main/testflows-nodered) angelegt für Wechselrichter und Smartmeter (Sensornamen ggf. anpassen, nicht vergessen). Damit könnt Ihr schauen/üben, wie Euer WR angesprochen wird. Ausgelegt ist die Routine aktuell auf einen HMS800-2T und einen APSystem EZ1. Die Testroutinen könnt Ihr Euch separat importieren (siehe Link)!

![image](https://github.com/user-attachments/assets/f0c2c90e-aafb-42d3-a4d8-a1b6d9f0ae7e)


### (8.1) Messenger-Dienst Whatsigram

Dies Routine zeigt wie man einfach Nachrichten an einen Messenger-Dienst schicken kann.

Voraussetzung ist:

- die Installation eines HACS-Paketes: [Whatsigram](https://github.com/microteq/whatsigram_messenger)
- die Konfiguration von Whatsigram laut Dokumentation von Whatsigram

Whatsigram nutzt [Callmebot](https://www.callmebot.com/blog/free-api-signal-send-messages)

Man kann wählen Whatsapp, Signal, Telegram als Messenger-Dienst

Einmal eingerichtet kann man sich aus dem Projekt heraus Daten schicken lassen.

Wichtig: In der Konfigurationsroutine (1.1) sind zwei Flow-Variablen korrekt zu konfigurieren
- nutzt ihr den Dienst?: `messengerExists `= "on" (sonst "off")
- der konkrete Name des Messenger-Dienstes ist zu hinterlegen (findet Ihr in den HA-Geräteieinstellungen des Dienstes)

die Funktion ist aktuell angebunden in (6.2 Fehler fangen) und Monitoringfunktionen (3.5) und (3.6)

<img width="866" height="178" alt="image" src="https://github.com/user-attachments/assets/1c3c1b2c-5557-4c4f-b416-7a841ce2d10b" />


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


