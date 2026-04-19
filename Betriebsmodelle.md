### Betrieb mit Home Assistent, installierter Z-HA-Integration und Zendure Cloud

- Z-HA fungiert als Monitor, Regel-Maschine, Daten werden weiterhin über Cloud ausgetauscht, 
- es werden keine intelligenten Energiepläne der Cloud benutzt (und dürfen auch nicht)
- Zendure APP ist weiterhin benutzbar (Grundeinstellungen, Monitoring, Statistik)

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/1c43b23c-bcd7-4ea2-9032-e6ba0580e59d" />


### Betrieb mit Home Assistent, installierter Z-HA-Integration ohne Zendure Cloud

- Z-HA fungiert als Monitor, Regel-Maschine, Daten werden **nur lokal** ausgetauscht
- es werden keine intelligenten Energiepläne der Cloud benutzt (und dürfen auch nicht)
- SF1200/2000/Hyper können über einen Umschaltmechanismus der Bluetooth erfordert lokal betrieben werden (MQTT basiert); hierdurch wird die Zendure APp unbrauchbar
- alle Generationen ab SF800 und später können lokal über zenSDK betrieben werden, die Cloud wird weiterhin mit Daten versorgt , die App ist als Monitor weiterhin nutzbar (Grundeinstellungen, Fallback, Statistik)

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/5f6a0b9f-227b-4b70-8c15-609e97934681" />


