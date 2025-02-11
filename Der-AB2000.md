# Allgemeines zu LiFePO4 Akkus 

## WICHTIG

Das wichtige vorweg: **Das BMS im AB1000/2000/2000S ermittelt nicht zuverlässig den State of Charge (SOC).**

Das ist die [grösste Schwäche](https://github.com/surfer1264/Zendure-Stuff/wiki/Der-AB2000#gr%C3%B6%C3%9Fte-schw%C3%A4che-des-ab2000).

Warum das so ist, versuche ich in diesem Beitrag zu erläutern.

Viele Hersteller setzen LiFePO4-Zellen ein. Die Grundprobleme sind identisch (also nicht Zendure-spezifisch!!). Die Kunst der Hersteller liegt darin, diese Problematik bestmöglich hinter guter Messtechnik und einem guten BMS zu verstecken. 

Wenn man ein paar Dinge beachtet, dann sind die Zendure-Akkus super einsetzbar.

## Der Ladezustand (SoC)

Üblicherweise wird der Ladezustand (SoC = State of Charge) von Akkus über die Batteriespannung ermittelt.
Je höher die Nennspannung der Batterie, desto vollständiger ist die Batterie geladen und umgekehrt. Das funktioniert bei LiFePO4 nicht (gut).

**Fakt1:** LiFePo Akkus haben aber eine extrem flache Lade und Entladekurve. Im Wiki findet man genau folgendes Bild:

![Ladekurve](https://github.com/surfer1264/Zendure-Stuff/blob/main/LIFePO4_charge_discharge_diagram.svg.png)

Die Kurve kann stundenlang (je nach Belastung) auf dem gleichen Spannungslevel verweilen. Das bedeutet, der Spannungslevel allein reicht nicht, um den Ladezustand zu bestimmen.
Wenn man auf die Ladekurven einzelner Akkuzellen schaut, dann liegt bei Standard 3,2V Zellen der Unterschied zw. SoC 80% und SoC 20% vielleicht bei ca. 0,2V.

Das folgende Bild (mein Akku) zeigt, dass über mehrere Stunden der SoC um ca. 10% fällt, während die Zellspannung konstant bleibt.

![Delta](https://github.com/surfer1264/Zendure-Stuff/blob/main/delta_soc.jpeg)


**Fakt 2:** Alternativ kann der SoC über das Messen der Lade- und Entladeströme gemessen werden. Hierfür braucht es gute Messtechnik im Akku. Dem liegt zu Grunde:

`Spannung (v) * Strom (A) = Leistung (W) * Zeit (h) = Arbeit gemessen in Wh`

Die AB2000 verfügen über eine Kapazität von 40Ah. Lade- und Entladeströme können gemessen und zu einer Bestimmung des SoC herangezogen werden. 

**Fakt 3:** Die Zellchemie

In einem Akku sind viele Akkuzellen verbaut. Die Zellen in einer Batterie sind nie zu 100 % gleich. Aus diesem Grund sind einige Zellen früher voll aufgeladen bzw. entladen, als andere. Hier greift das BMS (Batteriemanagementsystem) (nur) im Ladevorgang ein und versucht einen Ausgleich herzustellen. Man unterscheidet hier passive Balancer und aktive Balancer.

Passive Balancer "verbrennen" über vorgeschaltete Widerstände an den Zellen Energie, die schon besonders gut geladen sind, bis die anderen Zellen aufgeholt haben. Das BMS misst dabei kontinuierlich die Zellspannungen.

Aktive Balancer verteilen die Energie von gut geladenen Zellen auf die noch schwachen Zellen aktiv.

**Fakt 4:** Zuständig für das Ermitteln eines zuverlässigen SoC ist das Batteriemanagementsystem (BMS). 

Es hat drei Aufgaben:
* das Überladen zu verhindern
* das Tiefentladen zu verhindern
* den Zellabgleich herbeizuführen (das Ausgleichen der Ladezustände der Akkuzellen eines Akkus)

**Fakt 5:** LiFePO-Zellen sind temperaturfühlig. Die Zellspannungen sind bei unterschiedlichen Temperaturen und gleichem Ladezustand eben nicht gleich. Den SoC nur aus der Spannung abzuleiten, reicht also auch hier nicht. Bei tiefen Temperaturen kann es zu stärkeren Spannungsabfällen kommen. Dies wirkt sich offensichtlich auch im BMS zu einer Neubewertung des SoC aus.

![Temp](https://github.com/surfer1264/Zendure-Stuff/blob/main/temp.jpeg)

**Fakt 6:** Der Spannungslevel ist Lastabhängig. Grosse Entnahmen, großer Spannungsabfall. Kleine Entnahmen, kleiner Spannungsabfall. Beides im folgenden Bild gut ablesbar. Nutzt man den CT-Modus mit wechselnden Lasten, würde man auch dieses JoJo des Spannungslevel sehen. Normales Verhalten.

![Spannungsabfall](https://github.com/surfer1264/Zendure-Stuff/blob/main/Spannungsabfall.JPEG)


**Fazit:**
Der Ladezustand einer Batterie wird beeinflusst von:
* Lade- und Entladeströmen, 
* der spezifischen Belastung (schnelles versus langsames Laden/Entladen), die Belastung hat Einfluss auf die Zelldrift
* der Intelligenz des BMS und der verbauten Messtechnik.
* Temperatur

**Dies alles hat Einfluss auf die Zellspannung und taugt deshalb nicht für die Ermittlung des SoC bei LiFePO4.**


Das Verhalten ist wirklich sehr beeinflusst von Betriebs- und Umgebungsbedingungen.

## Der AB2000
* Der AB2000 ist ein Akku mit (vermutlich 2 Lagen von) 15 klassischen 3,2V LiFePO4-Zellen (15*3,2V = 48V).
* Er hat eine Kapazität von 40Ah. (der AB1000 mit 20Ah)
* Der Zellabgleich wird über einen passiven Balancer beim Ladevorgang hergestellt, Wichtig ist, dass der Zellabgleich nur erreicht wird **beim Aufladen** auf 100%.
* Der Akku ist wintertauglich, hier geht es zum [Wintertest (externer Link)](https://www.smartzone.de/zendure-ab2000-akku-test/)

Das BMS des Akkus ist durchschnittlich:
* Es verhindert das Überladen. Die obere Zellspannung von 3,6 V ist so eine magische Grenze, die nicht überschritten werden sollte, obwohl einige User auch schon 3,65V (volMax) gesehen haben.
* Es orchestriert den Zellabgleich. (Nicht besonders effizient, mglw. zu schwach ausgelegt)
* Es verhindert (nach Erfahrung vieler Nutzer) nicht effektiv die Tiefentladung.

### Größte Schwäche des AB2000
Das BMS ermittelt **nicht zuverlässig** den State of Charge (SOC).
Der SoC wird offensichtlich messtechnisch/ rechnerisch ermittelt (siehe oben Fakt 2). Dies leider nicht sehr genau. Die Bewertung der Zellspannungen spielt scheinbar nur eine Rolle am oberen Ladepunkt und unteren Entladepunkt. 

**Fakt:** Insbesondere nach langen Dunkelphasen und sehr unterschiedlichen Lastphasen (Laden und Entladen) **verliert der SoC extrem an Genauigkeit**. Ein Problem, das explizit im Winter zu Tage tritt.

**Auswirkung 1:**

* Der SoC fällt von 30% auf 0%
* Der SoC steigt von 80% auf 100%

Diese Sprünge werden oft von Nutzern beobachtet. (siehe auch [Lademanagement und Kalibrierung](https://github.com/surfer1264/Zendure-Stuff/wiki/Lademanagement-und-Kalibrierung))

Hier wird ganz offensichtlich, dass sich das BMS beim SoC „verrechnet“.

**Auswirkung 2:**

Bei Nutzung wechselnder Lasten (häufiger Wechsel von Laden und Entladen, z.B. Smart CT) scheint sich dieser **”Rechen-/Messfehler” sogar schnell zu potenzieren.**

Offensichtlich werden Lade-/Entladeströme nicht genau genug erfasst.


**Auswirkung 3:**

Obwohl eine Ladegrenze eingestellt ist, wird diese plötzlich nach unten durchbrochen. Die **konfigurierte Entladegrenze** hilft wenig, wenn der Vergleichswert (SoC) nicht korrekt ermittelt werden kann.

**Auswirkung 4:**

User schreiben: "Mein AB2000 meldet einen SoC von 50%, müsste also ca. 1,0kwh laden, lädt aber schon 1,5kwH und ist immer noch nicht voll. Was soll ich tun?" Antwort: Warten!

Oder: “Der Akku meldete 50% und schaltete nach 0,5kwH Ladung in den Bypass. Hat der AB2000 jetzt Kapazität verloren?” Antwort: Nein!

Ein inkorrekter SoC kann nicht als Referenzpunkt für derartige Berechnungen genutzt werden und führt deshalb immer wieder zu Verwirrung.

**Wiederholung: Das BMS ermittelt nicht zuverlässig den State of Charge (SOC).** 

Die konkreten Ursachen für diese Verhalten liegen zunächst in der LieFePO4-Technologie selbst begründet. Mit präziser und guter Technik und einem guten und ausgefeilten BMS kann man dem sicher Herr werden. Vermutlich steckt in den Zendure Akkus von beidem nicht ganz so viel drin. Es ist eine Massenware. Vermutlich ist das auch ein Kostenaspekt in der Herstellung. Vermutlich...vermutlich...(zu) günstige Messtechnik, langsame AD-Wandler, rudimentäres BMS, SW-Fehler….alles möglich. Darum soll es hier auch gar nicht gehen.


### Kalibrierung, Laden auf 100%
Um den SoC wieder genau zu machen, braucht es den Zellausgleich und das Herstellen der maximalen Zellspannung, also Laden auf 100%. 

Viele User setzen die Ladegrenze auf 90% oder 95% oder 98%. Dies erfüllt **NICHT** den Zweck des Zellabgleichs. Denn wie real sind 90% nach wenigen Tagen eines Hin und Her‘s? 

Einen Blick in die Kalibrierung und Ladekurve findet Ihr unter folgendem Link: [Lademanagement und Kalibrierung](https://github.com/surfer1264/Zendure-Stuff/wiki/Lademanagement-und-Kalibrierung)

### Empfehlungen 
Aus diesem Verhalten heraus ergeben sich Empfehlungen, insbesondere für die kalte und dunkle Jahreszeit.

* Entladegrenze **mind. 30% (oder höher)**, ihr vergrößert damit die Reserve nach unten. Im Sommer kann dieser Wert gerne bei 15% stehen.
* Der Betriebsmodus spielt auch eine Rolle für die Genauigkeit des SoC. Konstantes Laden/Entladen ist besser als der Flippermodus. Ständige Micro Lade- und Entladezyklen (Smart CT forciert das) beschleunigen unausgewogene Zellspannungen und foppen das BMS schneller, als ein **kontinuierliches Laden und Entladen**,
* **regelmäßiges Aufladen auf 100%** ermöglichen, (im Sommer kein Ding, im Winter muss man sich ggf. mal kümmern)
* den Akku im Winter **verpacken (Thermobox)** ist hilfreich aber nicht notwendig für das interne Temperaturmanagement ([Link](https://amzn.eu/d/94CFyX5) )
* die AB1000 (im Gegensatz zu AB1000S) im Winter reinholen, wenn mit viel Minusgraden zu rechnen ist.
* Hub Abschalten nachts, statt Entladung nur beenden.
* hier für mehr Details vorbei schauen [Winterbetrieb](https://github.com/surfer1264/Zendure-Stuff/wiki/Winterbetrieb)

### Alternative Empfehlungen
All diese Empfehlungen verhindern nicht, dass der SoC ungenau ist und bleibt. Es verbleibt viel Unsicherheit. 
Wer hierfür Zeit hat, sollte sich die Zellspannungen organisieren, die standardmäßig von Zendure nicht in der App mitgeliefert werden. Nur die untere Zellspannung gibt den ehrlichen Blick auf den Gesundheitszustand des Akkus wieder.
**Genau hier greift [mein Projekt](https://github.com/surfer1264/Zendure-Stuff) an.**

Mit HomeAssistent überwache ich die relevanten Parameter der Solaranlage und greife im Notfall automatisiert ein.

![Bild1](https://github.com/surfer1264/Zendure-Stuff/blob/main/Bild1_HA.jpeg)


Der Blick auf die untere Zellspannung hilft sehr zu verstehen, wie der Akku bei den eigenen Lastszenarien tickt, was geht und was nicht geht, wie er sich bei Kälte verhält, usw. 
Im Winter halte ich den Akku über 3,2V. (Komfortzone).

Folgendes Bild zeigt den Verlauf der unteren Zellspannung über einen Zeitraum von knapp 4 Wochen. Der Akku wurde über 20 Tage nicht auf 100% gebracht und war trotzdem jederzeit erreichbar, ansprechbar und einsatzbereit.

![Min_Vol](https://github.com/surfer1264/Zendure-Stuff/blob/main/minVol.jpeg)
