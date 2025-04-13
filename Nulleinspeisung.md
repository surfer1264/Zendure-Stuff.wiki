# Einfacher PI Regler
Ziel ist Nulleinspeisung mit Hysterese.
Dies bedeutet die Regelung arbeitet nicht absolut auf NULL sondern bringt den zu regelnden Wert in den durch die Hysterese definierten Regelbereich.

![image](https://github.com/user-attachments/assets/337fbd2d-20ff-4303-af44-04f3db8a3a57)


## Voraussetzungen
 - ein Shelly 3EM:` sensor.wohnung_channel_a_power` Dieser Sensor bildet den realen Bezug des Haushalts ab.
 - ein Hoymiles WR, dessen Ausgangssignal sich ändern lässt:` number.dtu_leistungsbegrenzung`. Dieser Sensor ist beim Hoymiles ein Prozentwert. 0% entspricht **geschlossen**; 100% entspricht **offen**; vergleichbares gibt es sicher auch bei anderen WRs

## Initialisierung
 Hier werden nur Startwerte gesetzt, die in der Reglerroutine Verwendung finden.
 Der wichtigste anzupassende Wert, ist die Leistung des Wechserichters.

Die Variable `WRLeistung` ist auf den Sollwert des WRs zu setzen.
Ich nutze einen HMS-800-2T mit 800W Ausgangsleistung.

Die Variable `Sollwert` legt die zu regelnde Zielgröße fest. Hier könnte also auch ein abweichender Wert als NULL definiert werden.
Zusmamen mit der Hysterese kann man so Regelbereiche defnieren. (z.B. von -10W..0...10W; oder 0W...10...20W).

Die Variable `Hysterese` definiert den Regelbereich.
Liegt der Istwert innerhalb der Hysterese reagiert der Regler nicht.

## Arbeitsweise
Der Flow startet alle drei Sekunden.

Der Flow ermittelt den Istwert und damit die Abweichung zum Sollwert (`Fehler`)

Der `Fehler `wird umgerechnet auf die prozentuale Abweichung (**Delta**) zur maximalen WR-Leistung.

Beispiel: Der Shelly3EM meldet einen Bezug von 100W. Diese Abweichung vom Sollwert entspricht einem **Delta** 12,5% der Wechselrichterleistung (von 800W).

Im Ergebnis wird der Ausgang des Wechselrichter um diesen Prozentwert **Delta**) beaufschlagt, im vorliegenden Beispiel um 12,5% weiter geöffnet, was eben genau 100W entspricht.
Der hier berechnete Ausgabewert wird natürlich immer auf den Wertebereich 0..100% begrenzt.

Ontop wird der verbleibende Fehler zum Regelbereich regelmäßig kumuliert (`iSumme`) und führt je nach Vorzeichen des Fehlers zu einer Verstärkung oder Reduktion des **Delta-Wertes**.

Download des Node-Red-Flows

´´´



