## Achtung

Arbeiten an Elektrik und somit Euren Hausanschlusskästen ist von Fachpersonal durchzuführen.

## Einbau des Shellys und worauf es ankommt

Beim Einbau des Shelly3EM Pro (Smartmeter) werden nicht selten Fehler gemacht. Die führen dazu, dass die gemessenen Leistungen (W), in Folge die gemessene Arbeit (Wh) nicht korrekt ist.

Insbesondere trifft das zu, wenn der Shelly 3EMPro in einem 3-Phasennetz eingesetzt wird. Viele Hausanschlüsse verfügen über einen 3-phasigen Anschluß.

Man spricht von Dreiphasen-Wechselstrom, von Drehstrom. Die einzelnen Leiter werden als L1, L2 und L3 bezeichnet (früher R, S und T). Die durchschnittliche Spannung (sog. Effektivwert) zwischen einer Phase und dem Neutralleiter beträgt 230 Volt, zwischen zwei beliebigen Phasen 400 Volt.

<img width="447" height="297" alt="image" src="https://github.com/user-attachments/assets/8856cff2-08d3-4997-842d-ba87c440f1a0" />

### Einbauskizze im 3-Phasensystem

**Wirkungsweise:**

Ausgeliefert wird der Shelly mit drei Stromzangen (Magnetringe). Sie umschließen den Leiter und messen den Stromfluss im Leiter (Prinzip der elektromagnetischen Induktion)

<img height="300" alt="image" src="https://github.com/user-attachments/assets/525e37af-54f8-4e2f-bd76-a8e465e47c75" />


`Elektrische Leistung (P in W) = Spannung (U in V) x Strom (I in A)`

### Fehler Nummer 1


Damit je Phase der korrekte Leistungswert und Arbeit ermittelt wird, müssen Strom und Spannung der **gleichen Phase** verwendet werden. **Genau hier liegt der oft gemachte Fehler.**

Wenn ich den Strom der Phase L1 mit der Spannung der Phase L2 multipliziere kommt "Quark" raus. ( Es fehlt die Phasengleichheit)

Der Fehler passiert, wenn die Stromzange beispielhaft um LA (L1) gelegt wird und auch korrekt am Shelly auf Anschluss IA gesteckt wird, **aber** Anschluss A von LB (L2) versorgt wird. Das kann schnell passieren, wenn in den Anschlusskästen L1, L2, L3 nicht ausgewiesen sind, oder „man“ sich dieses Zusammenhangs nicht bewusst ist. Ausgebildete Elektriker haben diesen Fehler (auch) schon gemacht. **Spannung und Strom werden dann nicht phasengleich ermittelt.** Die ermittelte Leistung ist falsch.

Daher ist das folgende Schaubild bei der Installation unbedingt einzuhalten. Die Farben sollen helfen.

Beispiel (**blau**): Die Zange (CTA), die um LA gelegt wird, **muss** auch an IA angeschlossen werden. **Und** ganz wichtig: Anschluss A **muss** von LA versorgt werden.

<img width="457" height="573" alt="shelly_3Phase" src="https://github.com/user-attachments/assets/dcb11809-6a8e-484d-9629-e10b9ea43293" />

Die Korrektheit der Phasenfolge kann man sich in der Shelly App ebenfalls anzeigen lassen:

<img width="402" height="317" alt="image" src="https://github.com/user-attachments/assets/c19c71eb-4af4-42e4-869e-cea2a9ed17bf" />



### Einbauskizze im 1-Phasensystem

Soll der Shelly in einem Einphasen-System angeschlossen werden (Beispiel: häufig liegt in den Hausanschlusskästen einer Wohnung exakt nur eine Phase an), dann ist der Anschluss mit der Bezeichnung **C / IC** zu verwenden, da über den Anschluss **C** der Shelly Smartmeter gleichzeitig mit Power versorgt wird. Klemme A und Klemme B kann man weglassen und wird nicht benötigt ( oder für das Messen anderer Stromkreise verwendet werden. )


Das folgende Bild zeigt den Shelly3EMPro in einen Setup, in dem 3 verschiedene Stromkreise (der gleichen Phase) überwacht werden. Hier ist es völlig egal an welchem Terminal des Shelly-Devices die Stromklemmen angeschlossen werden.

<img width="458" height="629" alt="shelly_1Phase" src="https://github.com/user-attachments/assets/bf45b364-c622-4f62-bf77-b9cf3eb6ece3" />

### Fehler Nummer 2

Es ist von Bedeutung wie die Stromzangen um die Leiter gelegt werden.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/bac0e4c9-2e91-42c1-8c2f-55275cdf217c" />

* Strombezug ist Positiv
* Stomabgabe ist Negativ

Damit die Shelly-App nachher auch Verbrauch und Stromerzeugung korrekt anzeigt, müssen die Klemmen in der korrekten Richtung angebracht werden. Der Pfeil auf den Klemmen muss in Richtung Hausverteilung zeigen. In der Shelly App kann man für die Shelly3EMPro (und nur bei den Pro) die Stromrichtung mittlerweile (nachträglich) konfigurieren/ anpassen.

<img width="450" height="497" alt="image" src="https://github.com/user-attachments/assets/09d3e297-4b40-4c3a-a2a8-e6f149d953ae" />


### Quelle

[Eine gute Detail-Quelle](https://www.elefacts.de/test-installation_des_shelly_pro_3em_fuer_pv_ueberschussladen_mit_evcc)

## Achtung

Arbeiten an Elektrik und somit Euren Hausanschlusskästen ist von Fachpersonal durchzuführen.
