## Vorbereitungen im HA
Um meine Flows verwenden zu können sind im HomeAssistent folgende Helfervariablen anzulegen (Bereich Geräte und Dienste):
 - Anlegen einer numerischen Helfervariable (eine Zahlenwerteingbe) (_Letzte Kalibrierung_). Diese Variable gibt die Anzahl der Tage wieder, die vergangen sind, seit der letzten Kalibierung. Diese Variable wird in den Flows überprüft (Zeitüberschreitung)
 - Anlegen einer Helfer-Zählvariable - (_akku voll_). Wenn Akku voll, dann +1.  Ich will damit zählen wie oft der Akku auf 100% geht (nur Information)
 - Anlegen einer Helfer-Boolean-Variable (Schalter/Button) _ladung_erreicht_ . Am Tag der 100% Ladung wird die Variable auf TRUE gesetzt ansonsten FALSE. Die Variable wird nur für den Export benutzte für eine externe Statistik.
 - Anlegen einer Helfer-Boolean-Variable (Schalter/Button) _batterie_kritisch_. Die Variable wird auf _True_ gesetzt, wenn minVol unter einen Schwellwert fällt und die letzte Kalibrierung einen Wert überschreitet. Diese Variable steuert den Wechselrichter (An oder Aus)

Folgende Entities der HA-Integrationen werden verwendet:
 - electriclevel (Akku-Ladezustand (alle relevanten Akkus, MQTT)
 - button.wechselrichter_ausschalten (Hoymiles WR)
 - button.wechselrichter_ansschalten (Hoymiles WR)
 - minVol (AB2000, AB1000S, MQTT)

## Dokumentation
Die Umsetzung erfolgt mit Node-Red. Mein Ziel mit dem Project war auch ein paar Konzepte mit Node-Red auszuprobieren (E-Mail versenden, Dateien schreiben, join-Node, function-Node, etc.). Ein paar Dinge sind ggf. überflüssig geworden. Bedient Euch und passt an.


### 1. Hilfsflows
 1. Der erste Hilfsflow setzt den Helfer _Letzte Kalibrierung_ auf den Wert 0 (eine Art Reset). Dieser Flow kann auch verwendet werden, um jeden anderen Wert einzustellen.
 2. Mit dem zweiten Hilfsflow wird der WR auf AUS gesetzt. (_button.wechselrichter_ausschalten_)
 3. Mit dem dritten Hilfsflow lässt sich der Akku abfragen (_electriclevel_)

 Alle drei **Hilfsflows** sind experimentell, anpassbar und werden für den Betrieb **nicht** benötigt.

### 2. Überwachungsflow Akku 100%
Der Flow wird mit Statuswechsel des Akkus auf 100% automatisch angestoßen.

Ist _electriclevel_ = 100% 
 - wird der Helfer _Letzte Kalibierung_ auf "0" (heute) gesetzt. (Wird in diversen Flows abgefragt)
 - wird der Helfer _ladung_erreicht_ auf TRUE gesetzt. (Nutze ich zum Rausschreiben in eine Datei)
 - wird der Counter-Helfer _akku_voll_ inkementiert. (Ich will damit zählen wie oft der Akku auf 100% geht.)
 - wird _batterie_kritisch_ auf _False_ / _Off_ gesetzt.
 - wird der Wechselrichter auf AN gesetzt. 
 - wird eine Nachricht in die Konsole geschrieben zum Akkustand 100%
 - wird der Kommunikationsflow aufgerufen


Dieser Flow hebt damit eine (mögliche) Einspeisesperre auf, die im FLow 5 "Überprüfung kritischer Werte" und FLow 6 "kritische Zellspannung" gesetzt wird.

### 3. Lade und Update des Helfers _Letzte Kalibrierung_
Dieser FLow wird täglich eine Stunde nach Sonnenaufgang ausgeführt.
Bedeutung: Wieviel Tage sind vergangen seit letzter Ladung auf 100%?
Hier wird der Helfer _Letzte Kalibierung_
- um den Wert 1 erhöht
- der Kommunikationsflow wird aufgerufen

### 4. Kommunikationsflow
In diesem FLow werden folgende Daten zu einer Nachricht zusammengefasst:
 -  _minVol_
 -  _akku_voll_
 -  _electriclevel_
 -  _letzte_Kalibierung_
 -  _ladung_erreicht_

 Es wird eine Mail aufbereitet und versendet. Die Node müsst ihr mit Euren Zugangsdaten konfigurieren. Fragt mal ChatGPT.
 
 Es wird eine Nachricht in die Konsole geschrieben.

 Es wird ein Datensatz (CSV-Datei) erzeugt im Verzeichnis: /addon_configs/a0d7b954_nodered zur externen Weiterverarbeitung.

### 5. Alarm, wenn Zellspannung kritisch (unter 3,05V) und letzte Kalibrierung zu lange her (>21 Tage)

Dieser Flow überprüft die Zellspannung(en) _minVol_ (<3,05V) und die _letzte Kalibrierung_ >21 Tage).
Liegt die Zellspannung unterhalb 3,05V und _letzte Kalibrierung_ >21 Tage
 -  wird der Wechselrichter auf AUS gesetzt
 -  wird _batterie_kritisch_ auf TRUE / ON gesetzt
 -  wird eine Nachricht in die Konsole geschrieben
 -  der Kommunikationsflow aufgerufen

In diesem Flow müsst Ihr ggf. Eure Anpassungen machen zur Überwachung der _min Vol_ oder _letzten Kalibrierung_.
Dieser Flow setzt voraus, dass die Zellspannungsdaten der Akkus im HA verfügbar gemacht wurden !! (siehe Vorbereitungen)

(Bemerkung: Dieser Flow wurde bei mir noch nie ausgelöst!)

### 6. Überprüfung kritischer Werte

Ob dieser Flow (noch) sinnvoll ist, ist fraglich.
Der Wert Wechselrichter AN/AUS scheint flüchtig zu sein (zumindest war er es mal).
Der WR  geht z.B. in den Standby wenn keine Eingangsspannung anliegt. Die Einstellungen sind daher flüchtig. 
Wenn das so wäre, würde der WR aufwachen und wieder Energie einspeisen, 

Um die Funktion sicherzustellen, wird dieser Flow daher alle 120 Minuten aufgerufen und überprüft _batterie_kritisch_== _true_. Sind die Eingangsvoraussetzungen unverändert, werden die Einstellungen (WR AUS) daher aufgefrischt.
   

(Bemerkung: Dieser Flow wurde bei mir noch nie ausgelöst!)
