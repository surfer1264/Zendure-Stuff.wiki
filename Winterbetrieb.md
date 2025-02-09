
## Was macht der Akku bei Minusgraden?

Ein Aufladen der AB2000/2000S/1000S bei negativen Temperaturen erfolgt nicht. Die Darstellung im Datenblatt des AB2000 ist nicht korrekt und wurde von Zendure für das Folgemodell AB2000S korrigiert.

Die Selbserwärmungsfunktion bringt das Innere des Akkus in den Plusbereich. Dies erfolgt nur mit PV Leistung in Kombination mit SF1200 und SF2000. Der Ladevorgang startet bei beiden Akkus nur im Plusbereich. Die Erwärmungsfunktion bringt das Innere auf +8 Grad. Erst danach startet die Ladefunktion. Erwärmen und Laden erfolgt nicht parallel.

**Zusammengefasst: Keine PV Leistung => keine Erwärmung. Keine Plusgrade (im Akku) => keine Ladung.**

Die Betriebsbereiche sind wie folgt definiert: 

* Ladetemperatur `0℃~55℃`
* Entladetemperatur `-20℃~60℃`
* Automatische Selbsterhitzungsfunktion `-20℃~0℃`

Die Heizung wird **nicht** mit Akkuenergie betrieben, sondern nur mit Energie von den Panels.


## Wie betreibt man den Akku im Winter?

**Wiederholung**: Das BMS ermittelt nicht zuverlässig den State of Charge (SOC)! [Grundlagenwissen](https://github.com/surfer1264/Zendure-Stuff/wiki/Der-AB2000)

**Damit funktioniert auch die eingestellte Entladegrenze nicht immer korrekt.** Ein schneller Spannungsabfall führt offensichtlich im BMS zu einer Neubewertung des SoC, der eben mal schnell von 30% auf Null fallen kann, wie oft geschrieben wird von Usern.

**Was kann man tun?**

**Ein Tipp vorweg:** 
Überflüssige Akkukapazität abbauen (vorher auf 100% Laden, auf 80% Entladen und ab in den warmen Keller), Warum sollten 3 oder 4 AB2000 im Winter draußen stehen, wenn sie nie voll werden. Aber der eine, der stehen bleibt, wird eben bestmöglich bedient.

Ich gebe hier nur meine Erfahrungen wieder, die für mich so gut funktionieren:

* Ich verzichte im Winter auf den Smart CT Modus, das Wechseln zw. niedrigen und hohen Lasten, der Wechsel zw. Laden und Entladen verstärkt den BMS Fehler zur Bewertung des SoC.
* Ich nutze im Winter nur Grundeinspeisung, ggf. ergänzt um den Intelligenten Abgleich mit max. 2 ShellyPlugs. Konstantes Entladen ist hier der Fokus.
* Ich entlade den Akku mit max. 400 W.
* der Akku steht in einer Thermobox ([Link](https://amzn.eu/d/94CFyX5) ) auf dem Balkon. Das kann 5 bis 15 Grad Unterschied ausmachen. Ist der Akku aktiv, erzeugen die Ströme Wärme. Die Box hält die Wärme fest. (Siehe Bild unten)
* Die Entladegrenze hoch gesetzt auf mindestens 30%. Damit spiele ich allerdings, z.B. Dezember 50%, Januar 35%, Februar 25%
* Hin und wieder kalibrieren lassen ([Kalibrieren](https://github.com/surfer1264/Zendure-Stuff/wiki/Lademanagement-und-Kalibrierung)), auch wenn ich das noch nicht einmal erzwungen habe (für mich ist die untere Zellspannung ausschlaggebend), es liefert aber mehr Sicherheit.
* Den Hub Nachts bei Erreichen der Entladegrenze **Abschalten** lassen (und nicht nur Entladung stoppen). “Entladen stoppen” bedeutet: keine Einspeisung mehr, ABER der Hub wird weiter versorgt, damit findet eine Entladung statt und hier spielt die eingestellte Entladegrenze keine Rolle mehr!!


## Andere Überwachung

Auf Grund der Unzuverlässigkeit des SoC überwache ich die minimale Zellspannung mit dem HomeAssistent, hole die Daten per MQTT und stoppe automatisiert jeden Entladevorgang bei Unterschreiten eines kritischen Wertes (das ist noch nicht einmal passiert).

Der wirkliche Mehrwert dieser Überwachung ist, dass man seinen Akku wirklich kennenlernt. Wie verhält sich der Akku in dem Umfeld bei den entsprechenden Betriebs- und Lastbedingungen. **Diese machen wirklich den Unterschied.** Das macht es kompliziert.

Folgendes Bild gibt die untere Zellspannung im Dezember wieder. 25 Tage ohne Kalibrierung. Keine Probleme. Der SoC spielt überhaupt keine Rolle mehr.

Frühmorgens beim Kaffee gibt es eine Mail (exakt eine Stunde nach Sonnenaufgang) mit den Schlüsselparametern des Akkus. Das war’s. Der Rest läuft ohne mein Eingreifen. Alles unter 3V wäre kritisch. Die Kurve ist davon weit weg. 

![Min_Vol](https://github.com/surfer1264/Zendure-Stuff/blob/main/minVol.jpeg)


Folgendes Bild gibt den Status des Akkus im Januar 2025 wieder. Zwei Werte werden hier angezeigt.
Der SoC Level in % (linke Skala) und die minimale Zellspannung in Volt (rechte Skala) täglich eine Stunde nach Sonnenaufgang.
Falls der Akku an einem Tag auf 100% geladen werden konnte, werden stattdessen diese Werte angezeigt.

Aus der Kurve lässt sich ableiten:

* Wir oft der Akku die 100% ereicht hat (3 mal)
* welche Entladegrenze aktiv war (anfangs 40%, später 35%)
* wie die Zellspannung sich am Morgen verhält (mein System ist nachts immer AUS, wenn Entladegrenze erreicht, was im Winter fast täglich der Fall ist.) Die untere Zellspannung lag keinen Tag unter 3,2V. Das ist Komfortzone! Genau da will ich den Akku haben. 


![Akkustatus](https://github.com/surfer1264/Zendure-Stuff/blob/main/akkustatus.jpg)

## Thermobox und Temperatur

**Bild** zeigt die Temperaturkurve meines Akkus (eingepackt in einer Thermobox) im Vergleich zur Außentemperatur (ein Netatmo-Sensor). Differenz fast bei  15 Grad (im Betrieb des Akkus)

![Bild4](https://github.com/surfer1264/Zendure-Stuff/blob/main/Bild4_HA.jpeg)
