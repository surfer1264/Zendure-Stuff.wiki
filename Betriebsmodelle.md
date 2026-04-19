### Betrieb mit Home Assistent, installierter Z-HA-Integration und Zendure Cloud

- Z-HA fungiert als Monitor, Regel-Maschine, Daten werden weiterhin über Cloud ausgetauscht, 
- es werden keine intelligenten Energiepläne der Cloud benutzt

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/1c43b23c-bcd7-4ea2-9032-e6ba0580e59d" />


### Betrieb mit Home Assistent, installierter Z-HA-Integration ohne Zendure Cloud

- Z-HA fungiert als Monitor, Regel-Maschine, Daten werden nur lokal ausgetauscht
- es werden keine intelligenten Energiepläne der Cloud benutzt
- SF1200/2000/Hyper können über einen Umschaltmechanismus der Bluetooth erfordert lokal betrieben werden (MQTT basiert)
- alle Generationen ab SF800 und später können lokal über zenSDK betrieben werden, die Cloud wird weiterhin mit Daten versorgt , die App ist als Monitor weiter nutzbar

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/5f6a0b9f-227b-4b70-8c15-609e97934681" />



### Betrieb mit Home Assistent, installierter Z-HA-Integration ohne Zendure Cloud (Sonderbetrieb über Wechselrichter)

- eine Alternative, die so nur mit SF1200/2000 möglich ist, ist die Implementierung einer Wechselrichtersteuerung

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/08e3d72a-e844-45f4-83c7-07e249e3e735" />
