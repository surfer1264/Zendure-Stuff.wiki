```mermaid
flowchart TD
    A([Start: Takt alle 5 Sekunden]) --> B[Hole aktuellen Leistungswert vom P1 Sensor]
    
    B --> C[Runde Leistung und speichern]
    
    C --> D{Abweichung kleiner als small?}
    D -- Ja --> X[Keine Aktion, nächster Zyklus]
    D -- Nein --> E{Abweichung größer als Hysterese?}
    
    E -- Nein --> F[Keine Regelung nötig] --> G[delta = 0]
    E -- Ja --> H[fehler = Sollwert minus Leistung] --> I{Energie-Bezug (fehler negativ)?}
    
    I -- Ja --> J[delta gedämpft erhöhen]
    I -- Nein --> K[delta schnell absenken]
    
    J --> O[Neuen Regelwert berechnen]
    K --> O[Neuen Regelwert berechnen]
    
    O --> P[Auf WR Grenzwerte prüfen]
    P --> Q[Einspeisebegrenzung beachten]
    Q --> R[Regelwert speichern]
    
    R --> S[Diff berechnen: neuer Wert minus vorheriger Wert]
    
    S --> T{Diff ungleich 0?}
    T -- Ja --> U[WR ansprechen]
    T -- Nein --> V[keine WR Aktion]
    
    V --> W[Nächster Zyklus nach 5 Sekunden]
    U --> W
    X --> W
