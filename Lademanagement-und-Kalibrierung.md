Die Kalibrierung erfolgt bei der maximalen Ladespannung. Diese liegt bei max. 3,6V einer Zelle. Ich habe hier eine typische Ladekurve mitgebracht.

Der passive Balancer versucht alle Zellen auf dieses Niveau zu bringen. Dieser Schritt ist gegen 13:00 erreicht. Das gelingt nicht perfekt wie man an der Differenz der beiden Kurven _maxVol_ und _minVol_ erkennt. 

Gegen 12:30 kann man schön sehen, wie der State of Charge (SoC) einen Sprung um gut 20% nach oben macht.
Wie mehrfach beschrieben ist das BMS des AB2000 nach längeren Dunkelphasen und längerer Nicht-Kalibrierung und diversen Mikro-Lade- und Entladezyklen nicht mehr in der Lage den Ladezustand exakt zu bestimmen. Diese Sprünge sind daher nicht zu vermeiden und damit keine Besonderheit.

Um 13:00 ging der SF1200 in den Bypass über. Der Akku wird von der Ladespannung getrennt. Der Spannungslevel fällt in Folge auf ca. 3,33V ab, ohne das eine Entladung stattfindet. (Auch das ist ganz normal)

Gegen 16:00 wird der Bypass beendet. Der Entladevorgang setzt ein. 

Ein Blick auf die letzten knapp zwei Stunden in der Grafik zeigt, dass die Zellspannung waagerecht verläuft, während die Kapazität um 10% sinkt. Das BMS errechnet/ misst die Kapazität (SoC) anhand der abfließenden Ströme, die Spannung kann hier nicht verwendet werden, weil in dieser Phase konstant. 

![Ladekurve](https://github.com/surfer1264/Zendure-Stuff/blob/main/Ladekurve.PNG)


