Anbei ein paar Ideen, wie man ein Lademanagement der Akkus betreiben kann (natürlich, oder leider nur) mit Home Assistant Mitteln (oder ioBroker, oder….)  

**Lademanagement** hat dabei zwei Ziele:

- Akku schützen (keine Tiefentladung, und oft genug voll ohne extra Klimmzüge)
- Akkukapazität optimal ausnutzen, Ausnutzung der maximalen Depth of Charge (DoC). 

**Mit HA lassen sich diese Ziele dynamisch verbinden. Schutz und maximale Auslastung der verfügbaren Akkukapazität ist damit kein Widerspruch mehr.**

**Welche Methoden kommen zum Einsatz:**

- Regel- und Systemparameter automatisiert nach Jahreszeit einstellen. (Schutz des Akkus)
- PV-Forecast Angebote nutzen, um die Entladegrenzen des Akkus zu justieren (maximale Auslastung nach Wetter)
- Entladeleistung nach Akkukapazität einstellen (Spannungsabfall/Belastung reduzieren vor dem Erreichen der unteren Ladegrenze)


## 1.) Die untere Ladegrenze ist im Winter anders einzustellen, als im Sommer.
Die untere Ladegrenze schützt vor Tiefentladung, wenn richtig eingestellt. Akkus werden im Winter selten voll und manchmal fast gar nicht geladen. Warum sollten Akkus an der unteren Ladegrenze betrieben werden? Man setzt die Entladegrenze also hoch (sogar auf 50%) und schafft Reserven nach unten.

**Maßnahme:**

Im HA ist eine Wertetabelle hinterlegt. Jeden Morgen wird die untere Entladegrenze gesetzt (und noch ein paar andere Werte). Im Juli z.B.: auf 10%, im Dezember auf 40%.
```
const config = {
    1:  { akku_min: 40, sollwert: 10, maxeinspeisung: 200 },
    2:  { akku_min: 30, sollwert: 10, maxeinspeisung: 200 },
    3:  { akku_min: 20, sollwert:  5, maxeinspeisung: 400 },
    4:  { akku_min: 20, sollwert:  5, maxeinspeisung: 400 },
    5:  { akku_min: 15, sollwert:  5, maxeinspeisung: 400 },
    6:  { akku_min: 10, sollwert:  0, maxeinspeisung: 500 },
    7:  { akku_min: 10, sollwert:  0, maxeinspeisung: 500 },
    8:  { akku_min: 10, sollwert:  0, maxeinspeisung: 500 },
    9:  { akku_min: 15, sollwert:  5, maxeinspeisung: 400 },
    10: { akku_min: 25, sollwert:  5, maxeinspeisung: 400 },
    11: { akku_min: 25, sollwert: 10, maxeinspeisung: 300 },
    12: { akku_min: 40, sollwert: 10, maxeinspeisung: 200 }
};
```

**Vollautomat**: Ich mach nix.

## 2.) PV Forecast nutzen
**Besonders im Winter:** Es gibt auch sonnige Tage, die will man nutzen. Ärgerlich wenn die Entladegrenze bei 50% steht, aber die Sonne morgen ballert und die Ladetiefe des Akkus nicht genutzt werden kann. Man verschenkt Energie.

**Maßnahme:**

Jeden Abend (Sonnenuntergang) wird der PV-Forecast des nächsten Tages ermittelt und die untere Ladegrenze angepasst, im Zweifel von 40% auf 23% verändert (Beispiel). Der Akku wird entladen und ist bereit für mehr am nächsten Tag.

Ziel: die Ladeleistung des nächsten Tages ausnutzen und verfügbar machen.

**Vollautomat:** Ich mach nix.

## 3.) Forecast ändert sich auch über Nacht.

**Maßnahme:**

Jeden Morgen (Sonnenaufgang +45 Min) wird der PV-Forecast des aktuellen Tages ermittelt und die untere Ladegrenze ggf. angepasst, wenn der PV Forecast höher ausfällt, als die eingestellte DoC (Depth of Charge), d.h. im Zweifel von 40% auf 23% verändert (Beispiel). Die Einspeisung vom Akku beginnt sofort und macht Platz für neue Energie. 

Ziel: die Ladeleistung des aktuellen Tages ausnutzen und verfügbar machen

**Vollautomat:** Ich mach nix.


## 4.) Jeden Tag wird der PV-Forecast für den Rest des Tages geprüft (im Halb-Stundentakt).

- Reicht der PV-Forecast, den Akku voll zu bekommen, bleibt der Akku am Netz und ist Teil der Einspeisestrategie, 
- Reicht der Forecast nicht, wird der Akku abgeklemmt (Soft Off Wechselrichter). 

Diese Entscheidung wird halbstündlich geprüft und unterstützt die Akkus gen 100% zu bringen. Wenn's klappt gut, wenn nicht : auch gut. 

Mit Sonnenuntergang wird die Energie des Akkus in jedem Fall bereitgestellt. Der WR wird geöffnet.

**Vollautomat:** Ich mach nix.

## 5.) Wenn der SoC sich seiner Entladegrenze nähert (minSoC + 15% ), wird die Entladeleistung reduziert, dies reduziert den Spannungsabfall ( Akkuschutz). Leer wird der Akku sowieso von allein.

**Vollautomat**: Ich mach nix.

Das Spiel geht am nächsten Morgen wieder bei (1) los.

## Fazit
Die Systemparameter sind per Default so eingestellt, dass der Akku vor Tiefentladung geschützt wird.
Gleichzeitig wird der PV Foracast verwendet, um die Entladegrenze (nach unten) zu justieren bei guten Forecastwerten (unter Berücksichtigung der eigenen Ladekapazitäten.


Ich habe bloß den SF1200 und einen HA Green.

Beides zusammen ist mein „personell HEMS“ und das alles ziemlich lokal und sehr zuverlässig.
Z-HA ist natürlich Grundlage und den Rest findet Ihr wie immer hier. 

https://github.com/surfer1264/Zendure-Stuff/wiki/Regeln-mit-HomeAssistent 