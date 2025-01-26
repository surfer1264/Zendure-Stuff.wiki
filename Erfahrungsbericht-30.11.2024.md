Dies ist der erste Winter (2024/2025) für meine AB2000

Dass der SOC Level (Ladezustand) kein zuverlässiger Wert ist, wissen wir bereits. Er springt von 50 auf 100, oder auch in die andere Richtung.

Viel machen kann man da nicht, außer sinnvoll überwachen. Das BMS der Zendure Akkus ist schwach. Es schützt nicht gegen Tiefentladung.

Seit einem Monat habe ich ein detailliertes Monitoring mit Home Assistent (Bild1, siehe unten) am Start, das mir helfen soll das Betriebsverhalten besser zu verstehen und so die passenden Systemeinstellungen (für mich) zu finden.

Zwei Impulse möchte ich heute geben
1. für Verständnis der Akkutechnologie werben, denn die Akkuchemie lässt sich nicht überlisten. Ich zeige anhand meines AB2000 einen Tagesverlauf auf. Die soll helfen zu verstehen, warum der SOC-Level so schwer zu ermitteln ist
2. Empfehlung: investiert in Monitoring und externe Statistik 📉

Was ist so besonders?

LiFePo-Zellen haben eine Besonderheit….nämlich eine extrem flache Lade und Entladekurve.
Der Ladezustand einer Zelle wird über Ihre Spannung ermittelt. Das ist allerdings nicht so einfach, wie folgende zwei Bilder zeigen


**Siehe Bild2:** Ladekurve

![Bild2](https://github.com/surfer1264/Zendure-Stuff/blob/main/Bild2_HA.jpeg)


Zwischen 09 und 12:30 steigt die Zellspannung um 0,1 V und der SOC Level steigt um 50% (von 40% auf 90%). Anders gesprochen…0,01 V machen hier 5% Anstieg SOC aus.

**Siehe Bild3:** Entladekurve (bei konstant 60 W)

![Bild3](https://github.com/surfer1264/Zendure-Stuff/blob/main/Bild3_HA.jpeg)


Zwischen 15:30 und 09:00 nächster Morgen fällt die Zellspannung von 3,33V auf 3,23V. Der SOC Level fällt in der Zeit um 65% (von 100 auf 35%), 0,01V machen hier einen Sprung von 6,5% aus
Noch krasser: zw. 15:30 und 24:00 war der Spannungsabfall bei 0,02V bei 30% Verlust von Akkukapazität.
Bei Erreichen der Entladegrenze stoppt die Einspeisung und die Spannung stabilisiert sich bei 3,27V.

Temperaturempflindlichkeit und hohe Entladeströme führen zu weiteren Spannungsschwankungen, die zum Teil größer sind als oben aufgezeigt..

Der SOC kann also nicht am Spannungslevel selbst festgemacht werden. Um einen guten SOC zu ermitteln muss richtig gute Messtechnik und ein gutes BMS integriert werden. Das steckt aber nicht in den Zendure Akkus drin.

**Fazit:**

Der SOC-Level als alleiniges Instrument für den Zustand des Akkus ist nicht zuverlässig. Zuviele Faktoren beeinflussen den SOC-Level.
Insbesondere in langen Dunkelphasen ohne Kalibrierung bei 100% verliert sich der Wert im Nirwana.  

Grund ist: Im Bereich der Ladung von 10% bis 90% zeigen die Zellen sowohl bei Aufladung als auch bei Entladung nur eine geringe Veränderung der Zellspannung. DAS IST SO!

Selbst im Wiki findet man als Aussage folgenden Nachteil: "Aufgrund des flachen Spannungsverlaufs wird die Bestimmung des Ladezustands erschwert."

**Was machen wir damit?**

Eine sinnvolle Überwachung mache ich nur an den Zellspannungen fest (Min-Vol: dem kleinsten Zellspannungswert).  
Solange dieser Wert nicht unter 3,1V fällt werde ich aktuell nicht nervös, egal was der SOC mir mitteilt.


Leider sind die Zellspannungswerte nur mit etwas Aufwand zu ermitteln. Ein ioBroker oder HomeAssistent muss da schon her, aber es lohnt sich.
Noch nie war Überwachung so einfach. 

**Bild 1** zeigt mein Überwachungs-Dashboard. Statistik inclusive.

![Bild1](https://github.com/surfer1264/Zendure-Stuff/blob/main/BIld1_HA.jpeg)


**Bild 4** zeigt die Temperaturkurve meines Akkus (eingepackt in einer Thermobox) im Vergleich zur Außentemperatur (ein Netatmo-Sensor)

![Bild4](https://github.com/surfer1264/Zendure-Stuff/blob/main/Bild4_HA.jpeg)

**Bild 5 **zeigt nochmal in Gänze die Zellspannungskurve (min und max). Die Zelldrift ist absolut minimal. Nicht der Rede wert.

![Bild5](https://github.com/surfer1264/Zendure-Stuff/blob/main/Bild5_HA.jpeg)

