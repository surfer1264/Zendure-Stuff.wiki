## Vier Varianten einer Statistik

Für viele wichtig, aber mindestens informativ: Was liefert meine Anlage eigentlich genau?

Drei Varianten im Vergleich:

- Zendure-App-Statistik (nur Cloud based)
- Shelly-App-Statistik (nur Cloud based)
- Home Assistent Statistik (immer alles lokal)
- Everhome App (nur Cloud based)

### Zendure-App

- sehr "schlank" oder rudimentär
- leider nicht immer zuverlässig verfügbar (Datenlücken)
- nicht übertragbar bei Gerätewechsel
- nicht downloadbar
- kein Gesamtüberblick bezüglich Haushalt
- alte Welt (vor HEMS) und neue Welt (HEMS) auch nich getrennt.
- abhängig von Stabilität der Zendure Cloud
- extra Monatsstatistik und Jahresstatistik (manchmal verzögert, weil sie erst erstellt werden muss)
- leider hin und wieder unerklärliche Ausfälle
- Kosten: zusätzlich keine, die Zendure App ist kostenfrei nutzbar
- Cloud based


<img width="900" alt="image" src="https://github.com/user-attachments/assets/54eceea3-d070-44b2-913b-531232617745" />

### Shelly-App

Viele haben Shelly-Devices im Einsatz

ein **Shelly3EM(Pro)** im Hausanschluss

wenn man sich dann noch **Shelly1PM (Gen3/4)** hinter dem Hub/Wechselrichter gönnt...

... dann kann eine Statistik auch so aussehen, wie im folgenden Bild:

- immer zuverlässig verfügbar (Shelly Devices puffern Daten, Cloud-Ausfälle merkt man gar nicht)
- Daten downloadbar (CSV)
- Gesamtüberblick bezüglich Haushalt verfügbar (Netz-Bezug, Haushalts-Einspeisung von PV und Netzeinspeisung) auf einen Blick
- Energieverteilung a uch im Detail sichtbar und gut konfigurierbar
- Daten bleiben auch erhalten bei Gerätewechsel
- ganz unabhängig von der Zendure Cloud
- nur Geräte der Shelly-Welt, Zendure Hub kann integriert werden
- Zendure Hub einbindbar in die Statistik
- Tages, Monats, Jahresstatistik immer on the fly aktuell
- Kosten: zusätzlich keine, die Shelly App ist kostenfrei nutzbar
- Cloud based

<img width="900" alt="image" src="https://github.com/user-attachments/assets/950262c5-f1a0-4245-92a8-79ef6ef3f3a0" />

### HomeAssistent

liefert ein Energie-Dashboard, dass nur zu konfigurieren ist und alle notwendigen Daten der beteiligten Geräte (Hub, Wechselrichter und Smartmeter, Plugs und Aktoren unter einem Dach vereint (keine Programmierung erforderlich)

- tolle grafische Aufbereitung
- Haushaltsüberblick (insbesondere wenn weitere Energieerfassungsgeräte im Einsatz sind)
- keine Beschränkung auf bestimmte Hersteller (hier trifft sich eigentlich alles)
- Daten downloadbar (CSV)
- Gesamtüberblick bezüglich Haushalt verfügbar (Netz-Bezug, Haushalts-Einspeisung von PV und Netzeinspeisung) auf einen Blick)
- sehr guter Detailblick samt Kennzahlen (Autarkie, Eigenverbrauch.....)
- abhängig von der Verfügbarkeit der Datenlieferungen (bei lokalem Betrieb => 100% zuverlässig, Datenlieferung von der ZendureCloud bei mir zu 99% zuverlässig)
- Viele Details der Energieverteilung können sichtbar gemacht werden
- Tages, Monats, Jahresstatistik immer on the fly aktuell
- Kosten: kommt drauf an: KEINE, wenn HW vorhanden, HA kann virtualisiert auf jeder HW laufen, Beispiel: HA-Green (Einstieg): 140€
- größtes Ökosystem (2500 Hersteller), es gibt nix was es nicht gibt
- Open Source
- alle Daten liegen lokal, Daten werden lokal von den Devices abgerufen

Alle folgenden Darstellungen entstehen NUR durch Konfiguration des Energie-Dashboards.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/8c30b468-c40b-422c-9fbc-cc67e31ddef7" />

<img width="900" alt="image" src="https://github.com/user-attachments/assets/f4084df8-9385-4a5a-831b-76ecb3cfdba3" />

<img width="900" alt="image" src="https://github.com/user-attachments/assets/b2c68ab7-b92c-4409-91bc-808712727b9f" />

### Everhome App
- Kosten: Everhome CloudBox 200€
- supportet sehr viele Hersteller und Integrationen (auch Shelly, auch Zendure)
- großes Ökosystem (160 Hersteller)
- Stärke: Einfachheit
- Cloud based

<img width="200" alt="image" src="https://github.com/user-attachments/assets/c2eb3735-f2d4-4d60-86e4-645edb3fc7eb" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/dd0ae683-c5bf-4e72-88f1-01c5f237e5b8" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/964408d0-cef3-4cd2-ad7f-4b09a4220c50" />


