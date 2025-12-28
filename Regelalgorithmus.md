flowchart TD
    %% Zeitlicher Takt
    A([Start: Takt alle 5 Sekunden]) --> B[Hole aktuellen Leistungswert vom P1 Sensor]
    
    B --> C[Leistung runden und speichern: flow.set("3em", leistung)]
    C --> D[Abweichung von Sollwert berechnen]
    D --> E{Abweichung > Hysterese?}
    
    E -- Nein --> F[fehler = 0, keine Änderung nötig] --> G[delta = 0]
    E -- Ja --> H[fehler = soll - leistung] --> I{fehler < 0?}
    
    I -- Ja --> J[delta = kp * fehler (gedämpft erhöhen)]
    I -- Nein --> K[delta = fehler (schnell absenken)]
    
    J --> L{|delta| < small?}
    K --> L
    
    L -- Ja --> M[delta = 0, Änderung ignorieren]
    L -- Nein --> N[delta unverändert]
    
    M --> O[neuer Regelwert: neu = vorher - delta] 
    N --> O
    
    O --> P[Auf gültige Grenzen prüfen: wrmin/minimal <= neu <= wrmax]
    P --> Q[Begrenzung: neu <= grenze]
    Q --> R[flow.set("Regelwert", neu)]
    
    R --> S[diff = neu - vorher]
    
    S --> T{diff ≠ 0?}
    T -- Ja --> U[WRRepeat = 0; msg.payload = {einspeisewert: neu}; WR ansprechen]
    T -- Nein --> V[Repeat erhöhen: WRRepeat++]
    
    V --> W[Keine Änderung? Regelung ggf. wiederholen im nächsten Takt]
    U --> W
    
    W --> X([Ende des Zyklus, warte 5 Sekunden bis nächster Aufruf])
