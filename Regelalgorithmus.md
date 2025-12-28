https://mermaid-drawing.com

Regelung der WR-Einspeisung anhand des Netzbezugs (P1)
 - Zeittakt verhindert (Flattern)
 - Hysterese verhindert zu häufige Regelaktionen.
 - Negative Abweichung (Netz-Bezug) wird gedämpft (kp) korrigiert, Leistungssteigerung erfolgt langsam nach oben
 - Positive Abweichung (Netz-Einspeisung) wird direkt (nach unten) korrigiert
 - Regelaktion wird nur gesendet, wenn er Änderung vorliegt
 - Regelaktionen werden auf 5W Schritte gerundet

Folgendes Bild gibt abstrakt (nicht in jedem Detail) den Ablauf wieder.

```mermaid
flowchart TD
    A([Start: Takt alle 5 Sekunden]) --> B[Hole aktuellen Leistungswert vom P1 Sensor]
    
    B --> C[letzten Regelwert holen, aktuelle Abweichung vom SOLL ermitteln]
    
    C -- Nein --> E{Abweichung größer als Hysterese?}
    
    E -- Nein --> F[Keine Regelung nötig] --> G[Delta = 0] --> Q
    E -- Ja --> H[Delta = Sollwert minus Leistung] --> I{Energie-Bezug wenn Delta negativ}
    
    I -- Ja --> J[um Delta gedämpft mit kP-Faktor erhöhen]
    I -- Nein --> K[um Delta schnell ohne Dämpfung absenken]
    
    J --> O[Neuen Regelwert aus letztem Regelwert und Delta berechnen]
    K --> O[Neuen Regelwert aus letztem Regelwert und Delta berechnen]
    
    O --> P[Auf WR Grenzwerte prüfen]
    P --> Q[ggf. neue Einspeisebegrenzung beachten]
    Q --> R[Regelwert speichern]
    
    R --> S[Abweichung zur vorherigen Regelaktion berechnen]
    
    S --> T{Diff ungleich 0?}
    T -- Ja --> U[WR ansprechen]
    T -- Nein --> V[keine WR Aktion]
    
    V --> W[Nächster Zyklus nach 5 Sekunden]
    U --> W

    %% Farbliche Markierungen
    class J green
    class K red
    class U,V,W blue

    classDef green fill:#d4f4dd,stroke:#0f9d58,color:#0f9d58,stroke-width:1px;
    classDef red fill:#fddede,stroke:#d93025,color:#d93025,stroke-width:1px;
    classDef blue fill:#ddeeff,stroke:#1a73e8,color:#1a73e8,stroke-width:1px;