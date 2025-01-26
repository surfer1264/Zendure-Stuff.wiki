# Allgemeines zu LiFePO Akkus und dem Ladezustand (SoC)

Üblicherweise wird der Ladezustand (SoC = State of Charge) von Akkus über die Batteriespannung ermittelt.
Je höher die Nennspannung der Batterie, desto vollständiger ist die Batterie geladen und umgekehrt.

**Fakt1:** LiFePo Akkus haben aber eine extrem flache Lade und Entladekurve. Die Kurve kann stundenlang (je nach Belastung) auf dem gleichen Spannungslevel verweilen. Das bedeutet, der Spannungslevel allein reicht nicht, um den Ladezustand zu bestimmen.
Wenn man auf die Ladekurven einzelner Akkuzellen schaut, dann liegt bei Standard 3,2V Zellen der Unterschied zw. SoC 80% und SoC 20% vielleicht bei ca. 0,2V.

**Fakt 2:** Alternativ kann der SoC über das Messen der Lade- und Entladeströme gemessen werden. Hierfür braucht es gute Messtechnik im Akku.

`Spannung (v) * Strom (A) = Leistung (W) * Zeit (h) = Arbeit gemessen in Wh`

**Fakt 3:** Die Zellchemie
In einem Akku sind viele Akkuzellen verbaut. Die Zellen in einer Batterie sind nie zu 100 % gleich. Aus diesem Grund sind einige Zellen früher voll aufgeladen bzw. entladen, als andere. Hier greift das BMS (Batteriemanagementsystem) ein und versucht einen Ausgleich herzustellen. Man unetrscheidet hier passive Balancer und aktive Balancer.

passive Balancer "verbrennen" über vorgeschaltete Widerstände an den Zellen Energie, die schon besonders gut geladen sind, bis die anderen Zellen aufgeholt haben. Das BMS misst dabei kontinuierlich die Zellspannungen.

aktive Balancer verteilen die Energie von gute geladenen Zellen auf die noch schwachen Zellen aktiv.

**Fakt 4:** Zuständig für das Ermitteln eines zuverlässigen SoC ist das Batteriemanagementsystem (BMS). 

Es hat drei Aufgaben:
* das Überladen zu verhindern
* das Tiefentladen zu verhindern
* den Zellabgleich herbeizuführen (das Ausgleichen der Ladezustände der Akkuzellen eines Akkus)

**Fakt 5:** LiFePO-Zellen sind temperaturfühlig. Die Zellspannungen sind bei unterschiedlichen Temperaturen und gleichem Ladezustand eben nicht gleich. Den SoC nur aus der Spannung abzuleiten reicht also auch hier nicht.

**Fazit:**
* Der Ladezustand einer Batterie ist abhängig von:
* Zellspannung
* Temperatur
* Belastung (schnelle versus langsames Laden/Entladen), die Belastung hat Einfluss auf die Zelldrift
* der Intelligenz des BMS und der verbauten Messtechnik

## Der AB2000
* Der AB2000 ist ein Akku mit 15 klassischen 3,2V LiFePO-Zellen (15*3,2V = 48V).
* Der Zellabgleich wird über einen passiven Balancer beim Ladevorgang hergestellt, Wichtig ist, dass der Zellabgleich nur erreicht wird beim Aufladen auf 100%.
* Das BMS des Akkus ist durchschnittlich:
* Es verhindert das Überladen, Die obere Zellspannung von 3,6 V darf nie überschritten werden. Dies zerstört die Zellen.
* Es orchestriert den Zellabgleich.


Die Messung oder soll ich sagen die Interpretation einer Zellspannung kann dann eben um x% daneben liegen. Die Ausgabe eines SoC von 25% kann in Wahrheit der realen Zellchemie auch nur ein SoC von 5% sein. Für das Aufladen gilt hier das Gleiche. Der SoC springt von 70% auf 100%, weil die letzte Zelle sich nun auch überlegt hat, Ihre max. Zielspannung zu erreichen.

Kalibrierung
Um den SoC wieder genau zu machen, braucht es den Zellausgleich und das Herstellen der maximalen Zellspannung, also Laden auf 100%.

Mit dem Wissen muss man in der kalten Jahreszeit ein paar Vorkehrungen treffen, wenn man seinen Akku schützen will, u.a. die Entladegrenze nach oben schrauben 20% oder auch gerne 30%.

Der Betriebsmodus. 
Der Betriebsmodus spielt auch eine Rolle für die Genauigkeit des SoC. Ständige Micro Lade- und Entladezyklen (Smart CT forciert das) beschleunigen unausgewogene Zellspannungen und foppen das BMS schneller, als ein kontinuierliches Laden und Entladen. 


Was ist nun also optimale Betriebsbedingungen? Optimal bezieht sich dabei auf das Ziel einer langen Lebensdauer !!

Wohlfühltemperatur 5…25 Grad
Betriebsbereich: SoC zw. (10%) 20% - 80% (90%)
konstantes Betriebsmodell (versus Flippern Laden/Entladen)
Regelmäßiges Aufladen auf 100%, auf jeden Fall.

Diese optimalen Bedingungen können oder wollen wir nicht immer bieten. Das ist auch fein und kann der Akku auch bis zu einem gewissen Grad aushalten. Nur wissen muss man das und würdigen muss man das. 

Wenn Eure Akkus also die Hufe heben, dann ist (meist) nicht Zendure schuld, sondern dann habt Ihr Eure Akkus schlecht behandelt. Und JA Überraschung: Akkus sind keine Plug und Play Geräte die man in allen möglichen und unmöglichen Betriebsbedingungen einsetzt und dann einfach 10 Jahre laufen lässt. Leider Nein! Ein wenig Aufmerksamkeit und Wissen ist angebracht.


Wie betreibe ich meinen Akku (einen AB2000)?
ideralerweise läuft der 24h (Strom fließt, Strom erzeugt Wärme, besonders im WInter fein)

Sommer:
Entladegrenze 15% (manchmal auch 10%)
Intelligenter Abgleich mit 6..8 Plugs
Max. 400W vom Hub zum WR, damit befindet sich der Akku sehr, sehr oft im Laden von Überschuss
100% Ladegrenze

Winter:
Entladegrenze: 20..30%
Intelligenter Abgleich mit eher 2..4 Plugs oder sogar ganz
gedrosselt auf konstante Grundeinspeisung
Akku verpackt in Thermobox (Siehe Hintergrundbild Profil)
100% Ladegrenze