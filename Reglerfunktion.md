# Werbeblock
[Regelung in HA in Kurzvorstellung](https://github.com/surfer1264/Zendure-Stuff/wiki/Regeln-mit-HomeAssistent)

# Disclaimer

Folgende Implementierung zeigt eine Reglerimplementierung, die sehr genau und zeitnah einen gewünschten Energiebedarf bereitstellt. Je nach Konfiguration ist diese als Nulleinspeisung oder Nullbezug einsetzbar.


Die Implementierung hat keinen Produktstatus. Insofern sind keine kontinuierlichen Anpassungen zu erwarten. Versteht es als einen sehr reifen Prototypen, den Ihr an Eure Bedürfnisse anpassen könnt. 80% der Basisarbeit ist gemacht. 


**Use at your own risk!**


# Funktion des Reglers
Die Implementierung ist im Kern
- eine intelligente Regelung mit frei wählbarem Sollwert (und Hysterese) mit
- einer frei konfigurierbaren Einspeisebegrenzung (quasi Akkupriorität)
- mit terminierbarer Umschaltung der Einspeisebegrenzung (quasi Terminmodus included)

Ein **3-1 Regler**, weil Smart-CT-Modus, Terminmodus und Akkupriomodus **integriert funktionieren** und **nicht als ENTWEDER/ODER** fungieren.
Das ganze wird über EINE Oberfläche im HA gesteuert. Die ganze Regelung **läuft lokal** in Eurem WLAN.

**Vergleich mit den Zendurefunktionen**
|Funktion|Zendure|mein HA Regler|
|---|---|---|
Grundeinspeisung einstellbar|entspricht Basismodus, Grundeinstellung, | Ja|
|frei wählbarer Sollwert für Regelung|Nein|Ja, -20W..+20W|
|Nulleinspeisung|entspricht SmartCT, bleibt allerdings immmer 20..30W unter dem Nullwert|Ja, durch Einstellung des Sollwertes auf 0..bis +20W|
|Regelung auf Null|Nein|Ja mit Hysterese|
|Nullbezug|Nein|Ja, durch Einstellung des Sollwertes auf -20W..bis 0W, für alle Anforderungen unterhalb der WR-Leistung|
|Hysterese einstellbar|Nein|Ja, 5...35W, Hiermit entsteht **ein Regelbereich**|
|Geschwindigkeit|Hub1200/Hub2000 sehr langsam, 200W pro Minute|die Hubs bestimmen auch hier das Zeitverhalten, kleine Änderungen sofort , große Änderungen dauern auch mehrere Sekunden, je nach Taktung|
|Überschusspriorisierung|Akkuprioritätsmodus, allerdings nur mit festem Einspeisewert (100W)|Ja, **Einspeisegrenze beliebig wählbar**, der Regler arbeitet unterhalb dieser Grenze weiter auf den Sollwert|
|flexibler Terminmodus|Terminmodus mit festen Einspeisewerten, beliebig viele Termine|zu drei Tageszeiten kann die Einspeisebegrenzung angepasst werden, unterhalb der Grenzen wird auf Sollwert ausgeregelt, **zusätzlicher Vorteil**: auch im aktiven Termin kann die Einspeisgrenze dynamisch verändert werden!|
|Bypass||Ich arbeite mit Bypass automatisch im Hub, der Bypass wird durchgeleitet wenn Akku 100%, die Energiemenge kann aber eingeschränkt werden|
|Warnmodul Zellspannung|NEIN|Ja: Warnung bei Unterschreiten einer definierten Zellspannung|


**Meine Konfiguration**
![Untitled - Frame 1](https://github.com/user-attachments/assets/24b4d339-4a45-4a5d-a13f-2119b3ec9b42)

* Wechselrichter APSystem EZ1: Dieser Wechselrichter verfügt über 
  * eine lokale API, ist also lokal an den HA angebunden
  * eine [HomeAssistent-Integration](https://www.home-assistant.io/integrations/apsystems/), die über den HA-Store geladen werden kann
* Shelly 3EM Pro, als Smartmeter, [Shelly-Produkte](https://www.home-assistant.io/integrations/shelly/) sind gut in HomeAssistent integriert. Der Shelly 3EM (Pro) kann auch lokal über HTTP-Requests ausgelesen werden, ohne ihn von der Cloud zu trennen.
* Zendure Hub SF1200: [Zendure-zMaster42-Integration](https://github.com/z-master42/solarflow/wiki/Einbindung-in-Home-Assistant#einrichtung-von-mqtt-in-home-assistant) oder [Zendure-HA-Integration](https://github.com/Zendure/Zendure-HA) (**letztere dringend empfohlen**)
* ein Shelly Plus1PM dient als Einspeisepunkt für das BKW.

**FAQ / Fragen**

**Frage**: Kann die Implementierung auf mehrere Wechselrichter aufgeteilt werden?

**Antwort**: JA, das errechnete Korrektursignal kann in der Reglerfunktion auf zwei oder mehr WR aufgeteilt werden. Zwei Zeilen Code, einfach. Müsst Ihr halt machen :-)

**Frage**: Können alle Phasen überwacht werden?

**Antwort**: Im Prinzip Ja, das hängt von Eurem Smartmeter ab. Der Shelly 3EM(Pro) liefert für jede Phase einen Sensor, aber auch einen Sensor für `Total`. Im Zweifel baut man sich die Saldierung in einer `function-Node` selber nach durch Abfragen der drei Eingänge.

**Frage**: Wie oft fragt der Regler den Istwert ab?

**Antwort**: Konfigurierbar ab 1 Sekunde (im Flow) aufwärts, Ich arbeite mit 5 Sekunden-Takt. (Genau genug!) Kürzere Zyklen machen kaum einen Unterschied. Beispiel: die verzögerte Regelung auf eine Anforderung von 600W macht pro Sekunde einen “Verlust” oder “Gewinn” von 0,16 Wh aus. Auch wenn das 1000 mal am Tag passiert, dann sind das 160 Wh am Tag. Selbst wenn der HA das alles schnell kann, die Umschaltträgheit von Hub und WR liegen über einer Sekunde.

**Frage**: Wird der Zendure Hub von der Cloud entkoppelt?

**Antwort**: Nein, mein Projekt setzt das weder voraus, noch greift es in die Zendure-Logik ein.

**Frage**: Erfolgt die Regelung über das Internet?

**Antwort**: Hängt davon ab, welcher Ausgabemodus verwendet wird. Nein bei Wechselrichteransteuerung, die Regelung erfolgt lokal. Der Smartmeter wird lokal über HA ausgelesen, der Wechselrichter wird lokal angesteuert. 
Wenn die Manuelle Leistungssteuerung angesteuert wird (von Z-HA), dann erfolgt die Steuerung durch Z-HA, wahlweise über die Cloud oder lokal.

**Frage**: Können andere Smartmeter und Wechselrichter genutzt werden?

**Antwort**: Ja, wenn es eine relevante HA Integration für die WR gibt. Die zur Verfügung gestellten Routinen/Sensoren sind dann ggf. anzupassen. Mittlerweile ist APSystemEZ1 und HMS8002T direkt integriert (Sensornamen konfigurieren und im Dashboard auswählbar)

**Frage**: Kann ich das System auch für Hubs mit integriertem Wechselrichter einsetzen? 

**Antwort**: Ja, die Z-HA Integration liefert all erforderlichen Sensoren. Mein Regelsystem kann an die sogenannte "Manuelle Leistungssteuerung" der Z-HA-Integration andocken. Die manuelle Leistungssteuerung fungiert als "Wechselrichter"-aktor.


# Benutzung/Funktion

<img width="1153" alt="image" src="https://github.com/user-attachments/assets/5e940f2a-6533-4280-815a-d08ae2467b84" />

* Die gesamte Home Assistent Implementieurung kann aktiviert/deaktiviert werden. (Hier wird lediglich die Ansteuerung an den WR deaktiviert, Die Zendure Prozesse können wieder übernehmen), **die vorliegende Implementierung ist wirkungslos**
* Der **Regelalgorithmus** selbst kann aktiviert/deaktiviert werden. Ist der **Regelalgorithmus** deaktiviert, gilt die **Einspeisegrenze als fixer Wert** (quasi Akkuprio).
* Der Regelausgang kann nach oben begrenzt (**(max) Einspeisegrenze**) werden. Anforderungen oberhalb des Grenzwertes werden beschnitten, unterhalb des Grenzwertes exakt nach Bedarf ausgeregelt.
  * Beispiel Einspeisegrenze 270W. Es werden nie mehr als 270W vom Hub in das Hausnetz abgegeben. Werden aber nur 85W gebraucht, dann werden exakt nur diese bereit gestellt. Die Grenze wirkt wie eine Akkupriorität. Alle PV Leistungen oberhalb der 270W gehen in den Akku.
* Für den Regelausgang kann ein Minimalwert festgelegt werden (**(min) Einspeisegrenze**).   
* **Sollwert**, definiert den anzustrebenden Sollwert
  * +20W, strebt eine Nulleinspeisung an, keine Einspeisung ins Netz!
  * 0W !
  * -20W, strebt einen Nullbezug an (kein Bezug aus dem Netz, für alle Anforderungen unterhalb der WR-Leistung)!
  * zusammen mit einer **Hysterese** wird ein Regelbereich definiert. Beispiel: Eine 10W-Hysterese bei Sollwert von 5W definiert einen Regelbereich von -5W bis +15W. Der Regelalgorithmus bringt den Istwert in diesen Regelbereich. 
* Ein **Terminmodus** bietet drei Uhrzeiten, zu denen die Einspeisebegrenzung täglich angepasst wird. Das Regelverhalten bleibt erhalten:
  * Unterhalb der Grenze wird auf den Sollwert geregelt, nach oben wird entsprechend begrenzt.
  * **Goodie:** Die Einspeisegrenze kann "on the fly" angepasst werden, es ist kein neuer Termin nötig, daher reichen die drei Schaltzeiten auch völlig ( meiner Meinung nach )
* Der Wechselrichter selbst kann deaktiviert werden (absolute Akkupriorisierung), Der Wechselrichter wird softwareseitig ausgeschaltet!

* Im Header zeigt das Dashboard 
  * einen Schalter für die Auswahl des Ausgangs (AUS, EZ1, HMS, Z-HA-Integration)
  * den Status des Bypass (1:AN; 0:Aus) (Entität der Z-HA-Integration)
  * den Status des Hub (0:Standby; 1:Laden; 2:Entladen)
  * einen Zähler für die Anzahl der Regeleingriffe (24h, von 08:00 bis 08:00) 
  * die aktuell gesetzte Einspeisegrenze (max. Regelausgang, als Kontrollwert)
  * Das Ausgangslimit des Solarflow-Hubs (Entität der Z-HA-Integration, als Kontrollwert)
  * den aktiven Termin an (Date1, Date2, Date3, als Kontrollwert)
  * den Gesamtstatus der Akkus (electriclevel, als Kontrollwert)
  * eine Initialisierungstaste (zur manuellen Initalisierung aller internen Regelparameter)

![image](https://github.com/user-attachments/assets/1300c1c2-965f-4a9e-ad0a-1a9d005471d5)

Die vorliegende Implementierung unterstützt **verschiedene Aktoren zur Leistungsregelung**. ( Ausgangsmodi,die man nicht alle braucht, ich war es nur leid fünf Versionen des Projektes anzulegen, sondern habe für eigene Testzwecke die Implementierung so flexibel gestaltet.) 

Folgende Ansteuerungen (Ausgangsmodi) stehen zur Auswahl:

* Typ1: absolute Einspeisung: **EZ1**: z.B. APSystemEZ1 
* Typ2: relative Einspeisung: **HMS**:  z.B. Hoymiles HMS8002T (ohne "W")
* Typ3: reserviert
* Typ4: absolute Einspeisung: **MAN**: [Zendure-HA-Integration](https://github.com/zendure/Zendure-HA) : `Manuelle Leistungsregelung`
* Typ5: **SMT**: Aktivierung der [Zendure-HA-Integration](https://github.com/zendure/Zendure-HA) : `Smarte Leistungsregelung`, damit wird meine HA Regelung deaktiviert und die Z-HA Regelung aktiviert 

Der Ausgang lässt sich im Dashboard auswählen!

* In der aktuellen Implementierung wird der Regelalgorithmus deaktiviert, wenn der Zendure-Hub in den Bypass (meint hier: die Akkus auf 100% gehen)  springt. **Der Wechselrichter wird komplett geöffnet.** Der Regelalgorithmus wird wieder aktiviert, wenn der Hub den Bypass verlässt.
  * konkret bedeutet das: der Zendure Hub geht in den Bypass, wenn Akku voll, der HA-Regler erkennt: Akku voll, der HA-Regelalgorithmus öffnet den WR vollständig und deaktiviert den Regelalgorithmus im gleichen Moment
* Aktuell kann der Bypass ebenfalls begrenzt werden durch einen entsprechenden Schieberegler (dies gilt nur für die Ansteuerungen EZ1, HMS, OUT, da nur hier der Regel-Algorithmus die volle Kontrolle über den jeweiligen Ausgang hat.)

## Wirkung der Regelparameter

Die Reglung berücksichtigt 

* die Grenzen des Wechselrichters (konfiguriert einmalig im Code)
* ontop, die eingestellten Einspeisegrenzen (Min, Max, einstellbar an der Oberfläche)

Das Regelsignal pendelt damit zwischen den Einspeisegrenzen. Jede Anforderung innerhalb der Grenzen wird exakt ausgeregelt. Anforderungen oberhalb und unterhalb der Grenzen werden exakt begrenzt durch den eingestellten Wert. Zu den (drei) eingestellten Uhrzeiten kann die obere Einspeisebegrenzung automatisch angepasst werden (quasi eine Art Terminservice und terminierte Akkupriorisierung). Die untere Einspeisegrenze kann nur manuell über das Dashboard angepasst werden.

<img width="1573" alt="image" src="https://github.com/user-attachments/assets/e319686c-2d5b-430b-a60b-fc090fa808d8" />



### Schamtische Darstellung
am Besten in einem neuen Tab öffnen: [RAW](https://raw.githubusercontent.com/surfer1264/Zendure-Stuff/main/Schema%20HARegelung.jpg)

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/4c28cdb0-def9-439d-8a4f-c7da8bdcde70" />

