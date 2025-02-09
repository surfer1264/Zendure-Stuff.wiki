# Bypass, or not

In den Solarflows kann man festlegen, was mit Energieüberschüssen passieren soll. Dafür gibt es die _Bypass-Einstellungen_. (Ich beziehe mich hier insbesondere auf SF1200 und SF2000.)

* Bypass IMMER EIN 
* Bypass Automatik
* Bypass IMMER AUS


Ich will hier nicht auf  Sinn und Zweck im Allgemeinen eingehen, sondern auf **die Wirkung für den Akku**.


## Bypass EIN

Dieser Modus bedeutet, das sämtliche Energie von den Solarpanelen direkt eingespeist wird. 
Der Akku ist im Prinzip **abgeklemmt**. Es wird **keine Energie im Akku zwischengelagert**.

## Bypass Automatik

Bis zum vollständigen Aufladen des Akkus erfolgt eine Einspeisung ins Hausnetz **gemäß Energieplan** (Termin, Grundeinspeisung, Intelligenter Abgleich, etc.). Erreicht der Akku die Ladegrenze (100%), wird der Bypass aktiviert und sämtliche Energie von den Solarpanelen direkt ins Hausnetz eingespeist. **Der Akku wird von der Ladespannung getrennt**. Im Bild kann man sehen, wie nach der Trennung von den Solarmodulen die Spannung der Zellen abfällt auf ca. 3,33V.  

Erst wenn die PV-Leistung unter ca. 20W fällt, wird der Bypassmodus automatisch beendet, der Akku wieder "angeklemmt" und an der Energieeinspeisung beteiligt. 

![Ladekurve Bypass Automatik](https://github.com/surfer1264/Zendure-Stuff/blob/main/Ladekurve%20_%20Bypass%20AUTOMATIK.JPG)

## Bypass AUS

Bis zum vollständigen Aufladen des Akkus erfolgt eine Einspeisung ins Hausnetz **gemäß Energieplan** (Termin, Grundeinspeisung, Intelligenter Abgleich, etc.).  Erreicht der Akku die Ladegrenze (100%), bleibt der jeweilige Energieplan weiter aktiv. Die Leistung der Solarpanele wird dabei im Zweifel auf den Wert des aktiven Energieplans gedrosselt. Der Akku bleibt weiter aktiv und hängt an der Ladespannung. Im Bild sieht man, dass die Zellspannung weiter hoch bleibt. Man sieht allerdings auch, dass der passive Balancer, der für den Zellabgleich zuständig ist, hier offensichtlich seine Arbeit einstellt. Die Differenz zwischen _minVol_ und _maxVol_ ist schon erheblich. Das ganze normalisiert sich erst wieder, wenn der Entladevorgang startet.

Das Dauerladen der Zellen hat negativen Einfluss auf die Ladezyklenanzahl und damit die Lebensdauer der Zellen.

![Ladekurve Bypass AUS](https://github.com/surfer1264/Zendure-Stuff/blob/main/Ladekurve%20_%20Bypass%20AUS.JPG)


## Wirkung auf Lebensdauer
LifePO4 wird durch Tiefentladen aber auch durch Überladen gestresst. Beides hat einen negativen Effekt auf die Ladezyklenanzahl und damit die Lebensdauer.

Erhaltungs- oder Dauerladen (wie bei Bypass IMMER AUS) an der oberen Spannungsgrenze ist weder notwendig noch der Lebensdauer zuträglich. Nach Erreichen der Vollladung wird eigentlich immer die Abschaltung des Ladestroms empfohlen. Daher ist aus einer **Lebensdauerperspektive** der Modus "Bypass Automatik" die bessere Wahl.

Wer Nulleinspeisung (also keine Abgabe von Überschuss ins öffentliche Netz) realisieren will oder muss, der muss den Bypass deaktivieren mit den obigen Folgen für den Akku.

Alles Gute ist nie beisammen. 

## Alternative: Laden mit wenig Stress

Was wäre, wenn man die Ladegrenze auf 90% stellt?

Die optimale Betriebsspannung liegt im Bereich 3,1V bis 3,3V. Unterhalb 3V oder an der Ladeobergrenze von 3,6V haben die Zellen **Stress**.

Ich habe die Ladeobergrenze auf 90% gesetzt und den Bypass auf IMMER AUS gesetzt.
Das Ergebnis sieht man am folgenden Bild. Gegen 14:30 ist der SOC-Level 90% erreicht.
Die Ladespannung steigt bis dahin kaum über die 3,4V und fällt nach Erreichen der Ladegrenze sofort auf ein normales Niveau zurück. 
Der Akku bleibt weiter aktiv. Der Energiemodus (in meinem Fall der intelligente Abgleich) verrichtet weiter seine Arbeit. Die Leistung der Solarpanele wird ggf. gedrosselt. Der Akku wird punktuell geladen/entladen. 

**Wirkung:** 

* Man verzichtet auf die letzten 10% Kapazität, wenn man sich das leisten will.
* Inwiefern die 90% tatsächlich auch 90% sind, lässt sich hier schlecht beantworten, denn der Fakt, dass das BMS den SoC nicht exakt ermitteln kann bleibt ja erhalten.
* Auf alle Fälle **stressarm** für den Akku mit positiver Langzeitwirkung. Die stressigen 3,6V werden hier nicht angesteuert.
* Zelldrift lässt sich in dem kurzen Test (1,5h) nicht feststellen.

Trotzdem wäre auch hier die Empfehlung immer mal wieder auf die 100% zu gehen. 

Leider ist dieser Weg mit einigen manuellen Aufwänden verbunden, das Runter- und Hochsetzen der Ladegrenze und das bewusste Ansteuern der 100% muss man eben im Blick behalten. Das ist alles kein Selbstläufer in diesem Modus.


![Laden bis 90](https://github.com/surfer1264/Zendure-Stuff/blob/main/Bild6_HA.jpeg)
