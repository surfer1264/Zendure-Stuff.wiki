**Output Home Power** wird auch nicht sauber genullt

Im Vergleich zu den beiden Akkusensoren lässt sich hier nicht ganz easy anhand von Pack_State der Null-Zustand ableiten, denn auch im Standby produzieren die Panels weiter und schieben im Zweifel Energie ins Haus.

Wann kann OutputHomePower NULL werden?
* wenn der Hub im Standby ist oder nur den Akku lädt (also pack_state in [0,1]) 

und
* wenn die Differenz aus solar_input_power und output_pack_power kleiner ist als der geringste Einspeisewert des Hubs. Beim SF1200 sind das 30W

dann
* kann es keine **Output Home Power** geben.





- name: "SF Output Home Power Filtered" => abgeleitet von "SF Output Home Power"
