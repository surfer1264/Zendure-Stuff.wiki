Der Shelly Multi Device Controller (**SMDC**) folgt folgenden Designprinzipien, die in Folge erläutert werden. Die Reihenfolge gibt dabei auch eine Priorisierung vor, ist also nicht zufällig gewählt

- Stabilität
- Nulleinspeisung
- Effizienz
- Erhalt der Leistungsfähigkeit des Gesamtsystems


## 1️⃣ Stabilität

Herausforderungen sind:
- asynchrone Request 
  - Antworten kommen irgendwann oder nie
  - begrenzte Aufnahmefähigkeit des Shelly Environments (der "Briefkasten" zum Versenden von Requests ist voll und das führt unweigerlich zum Absturz)

Der Anspruch ist:
- **24/7 (läuft immer)**
  - Requests werden seriell versendet (schützt den "Briefkasten")  
  - der Watchdog (ein Buchhalter) überwacht das Regelintervall. Werden die Arbeiten in einem Intervall nicht abgeschlossen, wird kein neues Intervall 
gestartet (schützt den Shelly vor Überlastung)
  - alte Antworten werden einfach verworfen
    - asynchron heißt "der Brief ist raus" ..."schauen wir mal wann die Antwort kommt"
    - der Controller stellt sicher (über einen Zähler) dass nur passende Antworten im intervall verarbeitet werden, Antworten aus alten Intervallen werden einfach verworfen
- **TakeOver und Fehlertoleranz** - ein nicht verfügbares Gerät wird sofort ersetzt, d.h. seine Lasten werden von anderen Geräten übernommen
  - WLAN-Aussetzer oder andere Probleme machen Solarflows ggf. nicht verfügbar, Das erkennt der Controller sofort und nimmt das Gerät sofort aus der Lastverteilung, merkt man nicht, steht aber im Log
- **Transparent** "Sag Bescheid wenn's schlimm ist, ansonsten halt die Klappe" - ein Kommunikationsmodul informiert sofort über Ausnahmesituationen
  - Fehler in der Kommunikation kommen häufiger vor als man denkt (httpGetError), sind aber meist unkritisch, eine serielle Häufung kann aber kritisch sein
  - je Fehlertyp gibt es einen Fehlerzähler (`errorThreshold`). Wenn dieser Wert überschritten ist, geht eine Meldung raus (an Whatsapp/Signal oder als Webhook), die Fehlerbehebung (meist magische Selbstheilung) wird  auch berichtet
  - die beste Meldung ist **keine** Meldung

Das neueste Konzept (**Skipmode**) ist: "Frage die Solarflows nur dann, wenn sich der Gridwert (Smartmeter) zu weit weg bewegt von seinem Sollwert (meist NULL)". Dies entlastet massiv die jeweiligen Endpunkte im Shelly und den Solarflows. Im Tagesbetrieb werden bis zu 40% weniger Anfragen gestellt, Im Nachtbetrieb bis zu 60% weniger Anfragen, ganz ohne Einfluss auf Regelgeschwindigkeit.

## 2️⃣ Nulleinspeisung und Nullbezug

**Begriffe**
- Nulleinspeisung - nichts ins Netz abgeben
- Nullbezig - nichts aus dem Netz beziehen

Defacto kann der Controller beides.

Die Verbraucher takten immer schneller als die Regelhardware (Solarflows) reagieren kann (3 Sek Reaktionszeit). Der Gridwert (Smartmeter) pendelt daher ständig auf und ab um den geplanten Sollwert. Auch ohne Regelung würde man eine ständiges Flattern beobachten können.

Die **Regelhardware** müsste doppelt so schnell reagieren können, um jede Änderung just in time auszugleichen. Das kann sie aber nicht.

Konzepte zu Regelung
- Das **Regelintervall** (Standard 4000 ms)
  - bestimmt die Taktrate des Reglers
  - Die Reaktionszeit der Solarflows ist größer 3 Sekunden, ein schnellerer Takt macht also gar keinen Sinn.
  - ein zu enger Takt bei vielen Solarflows sorgt im Zweifel für Überlastung. Der Watchdog sorgt für das Aussetzen des nächsten Taktes, unter diesen Aspekten sind stabile 4500ms besser, als ständige verschobene 4000ms Intervalle (siehe Gesamtdoku für mehr Hinweise)
- **Sollwert** (Standard 0W)
  - Sollwert ins Plus (z.B: 20W) verschiebt das Pendeln in den Plus-Bereich (Nulleinspeisung)
  - Sollwert ins Negative (z.B. -20W) verschiebt das Pendeln in den Negativ-Bereich (Nullbezug)
- **Hyysterese** (oder Deadband, Standard 12W) 
  - ein Band, das um den SOllwert gelegt wird, in dem KEINE Regelaktionen stattfinden
  - Sollwert 0W und Hysterese 12W bedeutet zwischen -12W und +12W findet keine Regelaktion statt
  - entlastet massiv die Endpunkte der Solarflows
  - verhindert, das die Solarflows das Flattern des Gridwertes versuchen nachzuvollziehen, was ihnen eh nie gelingt
  - 12W ist ein sehr guter Kompromiss zwischen Genauigkeit, Regellast, Schreibhäufigkeit auf die Solarflows, (immer die 3 Sekunden Reaktionszeit der Solarflows im Kopf behalten)
- **Damping** (Standard 0,65)
  - das Sollwertabweichung wird nie 1:1 durchgereicht, weil das für massives Überschwingen der Regelwerte sorgt, ein Pendeln zwischen -1000W und +1000W ist möglich
  - Was bedeutet Damping = 0,65?
    - eine Sollwertabweichung von 100W wird nur mit Faktor 0,65 (65W) weitergegeben
    - nach drei Takten (falls sich der Verbrauch nicht ändert) beträgt die Abweichung vom Sollwert exakt 4,2% (oder 4,2W im gegeb. Beispiel)
    - Damping trägt massiv zur Beruhigung der Regelaktivitäten bei
    - Damping hoch => Beschleunigung aber unruhig; Damping runter => Verlangsamung aber viel ruhiger, die Regelung springt nicht jeder Änderung hinterher
    - der Controller validiert Damping zw. 0.1 und 1 (andere Werte sind nicht zugelassen) - be careful!!

## 3️⃣ Effizienz

- **Once Only Prinzip**
  - wenn ein Solarflow die Last tragen kann dann soll er es tun.
  - DC/AC Verluste sind hoch im niedrigen Lastbereich 
  - DC/DC Verluste sind im Vergleich dazu verschwindend gering

anbei die Effizienzmessungen eins Users "Henry"zu SF2400AC/SF2400AC+

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/64942191-ba03-436f-9582-b6ec166a02ec" />
<img width="500"  alt="image" src="https://github.com/user-attachments/assets/9b038226-c432-4a96-b412-89cfb0218224" />

**Beispiel:**

**Fall 1:**
- drei Solarflows mit PV
- je 200W PV Eingang
- Hauslast 300W

**Wie aufteilen?**
Häufige Erwartung
- PV von allen drei nutzen, Rest in den Speicher 

| Position         | Dev1 | Dev2 | Dev3 | Hauslast |
|------------------|-----:|-----:|-----:|---------:|
| Summe PV         |  200 |  200 |  200 |      600 |
| in Speicher      |   70 |   70 |   70 |      210 |
| WR-Verlust       |   30 |   30 |   30 |       90 |
| Hauseinspeisung  |  100 |  100 |  100 |      300 |

von 600W PV/DC gehen 300W AC direkt ins Haus mit einem Aufwand von 390W DC, nur 210W DC gehen in den Speicher.

**Fall 2:**
- drei Solarflows mit PV
- je 200W PV Eingang
- Hauslast 900W

**Wie aufteilen?**
Häufige Erwartung
- PV von allen drei nutzen, Rest in den Speicher 

| Position         | Dev1 | Dev2 | Dev3 | Hauslast |
|------------------|-----:|-----:|-----:|---------:|
| Summe PV         |  200 |  200 |  200 |      600 |
| aus Speicher     |  130 |  130 |   130|      390 |
| WR-Verlust       |   30 |   30 |   30 |       90 |
| Hauseinspeisung  |  300 |  300 |  300 |      900 |

600W PV/DC + 300W Akku/DC gehen ins Haus. Dafür müssen 990W aufgewendet werden, um die WR Verluste auszugleichen




