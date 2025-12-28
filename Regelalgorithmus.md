```mermaid
flowchart TD
    A([Start: Takt alle 5 Sekunden]) --> B[Hole aktuellen Leistungswert vom P1 Sensor]
    
    B --> C[letzten Regelwert holen, aktuelle Abweichung vom SOLL ermitteln]
    
    C --> D{Abweichung kleiner als 5W?}
    D -- Ja --> X[Keine Aktion, nächster Zyklus]
    D -- Nein --> E{Abweichung größer als Hysterese?}
    
    E -- Nein --> F[Keine Regelung nötig] --> G[Delta = 0] --> O
    E -- Ja --> H[Delta = Sollwert minus Leistung] --> I{Energie-Bezug wenn Delta negativ}
    
    I -- Ja --> J[um Delta gedämpft mit kP-Faktor erhöhen]
    I -- Nein --> K[um Delta schnell absenken]
    
    J --> O[Neuen Regelwert berechnen]
    K --> O[Neuen Regelwert berechnen]
    
    O --> P[Auf WR Grenzwerte prüfen]
    P --> Q[ggf. neue Einspeisebegrenzung beachten]
    Q --> R[Regelwert speichern]
    
    R --> S[Diff zum vorherigen Regelwert berechnen]
    
    S --> T{Diff ungleich 0?}
    T -- Ja --> U[WR ansprechen]
    T -- Nein --> V[keine WR Aktion]
    
    V --> W[Nächster Zyklus nach 5 Sekunden]
    U --> W
    X --> W
