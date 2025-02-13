# Bypass, or not

In den Solarflows kann man festlegen, was mit Energieüberschüssen passieren soll. Dafür gibt es die _Bypass-Einstellungen_. (Ich beziehe mich hier insbesondere auf SF1200 und SF2000.)

* Bypass IMMER EIN 
* Bypass Automatik
* Bypass IMMER AUS


Ich will hier nicht auf  Sinn und Zweck im Allgemeinen eingehen, sondern auf **die Wirkung für den Akku**.


## Bypass immer EIN

Dieser Modus bedeutet, das sämtliche Energie von den Solarpanelen direkt eingespeist wird. 
Der Akku ist im Prinzip **abgeklemmt**. Es wird **keine Energie im Akku zwischengelagert**.

## Bypass Automatik

Bis zum vollständigen Aufladen des Akkus erfolgt eine Einspeisung ins Hausnetz **gemäß Energieplan** (Termin, Grundeinspeisung, Intelligenter Abgleich, etc.). Erreicht der Akku die Ladegrenze (100%), wird der Bypass aktiviert und sämtliche Energie von den Solarpanelen direkt ins Hausnetz eingespeist. **Der Akku wird von der Ladespannung getrennt**. Im Bild kann man sehen, wie nach der Trennung von den Solarmodulen die Spannung der Zellen abfällt auf ca. 3,33V. Während der Bypass aktiv ist, werden sämtliche Energiepläne des Hubs ignoriert. 

Erst wenn die PV-Leistung unter ca. 20W fällt, wird der Bypassmodus automatisch beendet, der Akku wieder "angeklemmt" und an der Energieeinspeisung beteiligt. 

![Ladekurve Bypass Automatik](https://github.com/surfer1264/Zendure-Stuff/blob/main/Ladekurve%20_%20Bypass%20AUTOMATIK.JPG)

## Bypass immer AUS

Bis zum vollständigen Aufladen des Akkus erfolgt eine Einspeisung ins Hausnetz **gemäß Energieplan** (Termin, Grundeinspeisung, Intelligenter Abgleich, etc.).  Erreicht der Akku die Ladegrenze (100%), bleibt der jeweilige Energieplan weiter aktiv. Die Leistung der Solarpanele wird dabei im Zweifel auf den Wert des aktiven Energieplans gedrosselt. Der Akku bleibt weiter aktiv und **hängt an der Ladespannung**. Im Bild sieht man, dass die Zellspannung weiter hoch bleibt bei 3,55V. Man sieht allerdings auch, dass der passive Balancer, der für den Zellabgleich zuständig ist, hier offensichtlich seine Arbeit einstellt. Die Differenz zwischen _minVol_ und _maxVol_ ist schon erheblich. Das ganze normalisiert sich erst wieder, wenn der Entladevorgang startet.

Das Dauerladen der Zellen hat negativen Einfluss auf die Ladezyklenanzahl und damit die Lebensdauer der Zellen.

![Ladekurve Bypass AUS](https://github.com/surfer1264/Zendure-Stuff/blob/main/Ladekurve%20_%20Bypass%20AUS.JPG)


## Wirkung auf Lebensdauer
LifePO4 wird durch Tiefentladen aber auch durch Überladen gestresst. Beides hat einen negativen Effekt auf die Ladezyklenanzahl und damit die Lebensdauer.

Erhaltungs- oder Dauerladen (wie bei Bypass IMMER AUS) an der oberen Spannungsgrenze ist weder notwendig noch der Lebensdauer zuträglich. Nach Erreichen der Vollladung wird eigentlich immer die Abschaltung des Ladestroms empfohlen. Daher ist aus einer **Lebensdauerperspektive** der Modus "Bypass Automatik" die bessere Wahl.

Wer Nulleinspeisung (also keine Abgabe von Überschuss ins öffentliche Netz) realisieren will oder muss, der muss den Bypass deaktivieren mit den obigen Folgen für den Akku.

Alles Gute ist nie beisammen. 

Unter [Laden mit wenig Stress](https://github.com/surfer1264/Zendure-Stuff/wiki/Lademanagement-und-Kalibrierung) habe ich noch eine Alternative beleuchtet.

