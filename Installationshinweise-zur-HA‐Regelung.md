### Disclaimer
Die Flowgruppen sind nummeriert.

In den Nodes sind die Sensornamen in jedem Fall zu überprüfen. Die Stellen sind kenntlich gemacht mit:

![image](https://github.com/user-attachments/assets/3ab5add4-3d34-432f-bbab-9555e311c39c)

**Achtung**: 
* Ich nutze einen WR, der "absolut" angesteuert wird (mit Wattzahlen). Die Flows sind 1:1 verwendbar.
* Es gibt auch WRs, die relativ angesteuert werden (Prozentzahl). Weitere Hinweise siehe auch unten unter **(8) Testflows**
* Wer drei Phasen seines Smartmeters auslesen will, muss ebenfalls eine leichte Anpassung vornehmen. Vorarbeit siehe Flow **(8) Testflow**


### (1.1) Initialisierung
Es werden grundlegende Variablen initialisiert. Unter anderem die Wechselrichter-Parameter WRmax und WRmin. Bitte hier korrekt setzen (keine Mondwerte)

![image](https://github.com/user-attachments/assets/ad4da1e5-1f4e-423c-9085-a75401ffcd3f)

### (1.2) Initialisierung Termindaten
Der [Bypass Sensor](https://github.com/surfer1264/Zendure-Stuff/wiki/Weitere-Sensoren) ist eine Ableitung von Zenduredaten. Dafür braucht man die Zendure-Integration.
Falls Ihr das nicht habt/machen wollt...Löscht (oder besser deaktiviert) diesen Teil der Initialisierung.

![image](https://github.com/user-attachments/assets/94729472-c709-4f4d-b16c-e0e3b629a349)

### (2) Reglerfunktion

Hier ist der Sensor des Einspeisesensor (bei mir ein Shelly 1PluasPM) zu überprüfen. Habt Ihr keinen? diese Node löschen. Wenn der Hub keine Energie mehr liefert, dann wird die Reglerfunktion nicht mehr aufgerufen. Das Entfernen dieser Node ist aber unschädlich.

Hier die lokale Abfrage Eures Smartmeters anpassen. (Die IP-Adresse des SmartMeters ist gefragt.) Oder ihr ersetzt die Node durch einen klassischen "current-state" Knoten und lest den relevanten HA-Sensor aus).

Dies ist auch die Stelle (siehe Disclaimer), an der ggf. die **absolute** Reglerfunktion gegen eine **relative** Funktion zu tauschen ist (siehe FLow (8)), je nach Wechselrichter.

Dies ist auch die Stelle (siehe Disclaimer), an der ggf. die 3-Phasenabfrage einzubauen ist (siehe FLow (8)).

![image](https://github.com/user-attachments/assets/a0a74441-2ae5-4159-9e0e-f9de101da7d2)

Dies ist auch die Stelle (Inject-Knoten) wo die Taktung des Reglers zu verändern ist (mein Standard: 5 Sekunden).


### (3.1) Spezial: Bypass
Der [Bypass Sensor](https://github.com/surfer1264/Zendure-Stuff/wiki/Weitere-Sensoren) ist eine Ableitung von Zenduredaten. Dafür braucht man die Zendure-Integration.
Falls Ihr das nicht habt/machen wollt...Löscht diesen Subflow einfach. Unschädlich.

### (3.2) Spezial: Regelalgorithmus aktiv/deaktiv
Hier wird auf eine Änderung des Schalters "Regel Algorithmus aktiv" reagiert. Es erfolgt der Wechsel zwischen Fixeinspeisung und Regelung.

![image](https://github.com/user-attachments/assets/2ccd678c-67a6-42a5-bf91-f8d98c4ea88a)

### (3.3) Spezial: Ausfall Smartmeter
Wenn der Smartmeter ausfällt (kann ja mal vorkommen), dann wird der WR gestoppt, um ein undefiniertes Verhalten zu verhindern (Hub läuft weiter und lädt Akku). Dieser Flow nutzt einen Device- Tracker-Sensor aus der  FRITZ!Box-Tool-Integration.
Diesen Flow kann man auch löschen. Hat sonst keine andere Funktion.

![image](https://github.com/user-attachments/assets/01e36b03-1cb3-48cd-b85f-163db14123e9)

### (3.4) Spezial: Counter zurücksetzen
Ich zähle die Anzahl der Regeleingriffe. Dieser Counter wird jeden Morgen um 08:00 zurückgesetzt.

### (3.5) Spezial: Terminmodus an/aus
Hier wird auf eine Änderung des Schalters "Terminmodus aktiv" reagiert.

### (4) Reaktion auf Änderungen im Dashboard
Daten aus dem Dashboard werden gelesen. Dieser Subflow stellt die sicher, dass Änderungen an den Parametern sofort erfolgen, “ on the fly”

### (5) Terminmodus
kümmert sich um das Handling der Einspeisgrenzen, wenn der Terminservice aktiv ist. Stichwort Terminüberwachung. (läuft einmal pro Minute)

### (6) Hilfe
Zwei **Hilfsflows**

Debug einschalten/ausschalten. Es werden die Daten des Reglers in der Debug-Spalte von Node-Red ausgegeben.

![image](https://github.com/user-attachments/assets/e493bf52-a056-4a4f-9c8d-5a415ba2159c)

Der zweite Flow fängt alle außergewöhnlichen Fehler zur Reglung (aller Flows) ab und listet sie in der Debug-Spalte auf.

![image](https://github.com/user-attachments/assets/beece393-ff2b-447b-ac93-88f51f6e9896)

### (7) Wechselrichter
Hier müsst Ihr die konkreten WR-Sensoren und Aktionen auswählen/verändern, die zu Eurem Wechselrichter passen.
Ggf. eine Anpassung vornehmen in der Function-Node, wenn Ihr einen Wechselrichter betreibt, der über Prozentwerte gesteuert wird. (siehe unten (8) Testflow)

![image](https://github.com/user-attachments/assets/4d978522-8b38-4abc-a84b-9b4384a159dd)

### (8) Testflow

Exemplarisch zeige ich hier, wie man 3 Phasen des Shelly 3-EM ausliest und zu einer "TotalPower" verarbeitet.

![image](https://github.com/user-attachments/assets/38c3680f-34c5-4e3a-a8f4-7a3ab0df33c7)


Falls Ihr eine relative Ansteuerung Eures Wechserichters braucht (in Prozent, z.B. Hoymiles), dann müsst Ihr zwei Codezeilen von ihren Kommentar-Tags befreien im Flow (7.1):

![image](https://github.com/user-attachments/assets/ae862ba9-eed6-4f9d-a0f0-4784377b06fd)

An den Flow in (7.1) wird immer eine Payload in ähnlicher Form übergeben `msg.payload = {einspeisewert: wert3};`. Dies ist immer ein absoluter Wert in Watt. Wenn da ein Prozentwert rauskommen soll, dann muss die function-Node so aussehen:
```
let wrmax = flow.get("WRLeistung"); //WR-Max Leistung holen
let regelwert = msg.payload.einspeisewert; //den Reglerwert lesen (in Watt)
regelwert = (regelwert / wrmax * 100); // den Reglerwert umrechnen in %
msg.payload = { einspeisewert: regelwert }; //die payload neu befüllen
return msg;
```

Aus 400W Einspeisegrenze (hier Übergabe des wert3) wird so ein Regelwert von 400W/800W*100 = 50% (wenn wrmax = 800)

Ob das gut funktioniert? Testen! Den Debug "Knoten 18" dafür aktivieren.

### Hilfestellungen zur Laufzeit

Alle relevanten Variablen sind als FLow-Variablen angelegt und können zur Laufzeit abgefragt werden. Dies hilft zu verstehen, was zur Laufzeit passiert, wenn Ihr im Dashboard rumspielt.

![image](https://github.com/user-attachments/assets/0746b50e-59a6-46a5-9bea-256c54f2a460)





