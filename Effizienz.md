# Effizienzbetrachtung der Hubs - ein Ansatz

Die **zentrale Frage** ist:

Wieviel der eingefangenen Solar PV-Energie landet in meinem Haushalt (AC-Energie).

**Systemwirkungsgrad** = ac / pv

- ac = Einspeiseenergie (Wh) - bei mir eine Shelly-Actor, der direkt die Energie am WR-Ausgang misst 
- pv = PV-Energie der Module - ein Wert aus der Z-HA Integration, die der Hub liefert

Da man den Akku mit berücksichtigen muss:

Systemwirkungsgrad = ac / (pv + entladen - laden)

- laden = Lade-Energie - ein Wert aus der Z-HA Integration, die der Hub liefert
- entladen = Entlade-Energie - ein Wert aus der Z-HA Integration, die der Hub liefert

Diese Methode funktioniert zur Tag- und Nachtzeit.

Es werden Energiewerte benutzt (Wh), keine Powerwerte (W). Letzteres sind nur Momentanwerte und lassen keine zeitliche Betrachtung zu.


# Umsetzung

Für die Umsetzung braucht man diverse Entitäten

- Wir benötigen eine zeitliche Abgrenzung der Energiewerte (Stunde, Tag, Monat....). Home Assistent bietet hierfür sogenannte **Verbrauchssensoren **(utility-meter) an, die diese Abgrenzung ermöglichen

- Auf Basis dieser Verbrauchssensoren lassen sich die Wirkungsgrade berechnen. Hierfür verwenden wir klassische Template-Sensoren

- Für die Darstellung in entsprechenden Diagrammen benötigt man weitere Sensoren, die die jeweiligen Stunden, Tages, Wochenwerte als finale Werte aufnehmen.





## Verbrauchssensoren

## Wirkungsgrad-Entitäten

## Darstellungs-Entitäten (Verlaufsgrafiken)

  