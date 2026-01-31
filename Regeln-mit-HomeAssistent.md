

## Meine  Konfiguration

Ich habe mit HA auf Basis der Z-HA Integration ein eigenes Reglersystem erstellt:

![image](https://github.com/user-attachments/assets/d2eb6f8b-3f55-464b-98dd-d3b3cc12ae11)

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/4a79f00d-73a2-4cd7-9543-6edfeffd441f" />


### Grundlage

- Home Assistent mit [Z-HA Integration](https://github.com/Zendure/Zendure-HA) liefert alle Sensoren und Schalter des Hubs
- PV Forecast mit [Solcast](https://solcast.com) liefert Forecast des Tages und Folgetages mit 30 minütiger Aktualisierung
- Nachrichtenkomponente [CallmeBot](https://www.callmebot.com) und [Whatsigram](https://github.com/microteq/whatsigram_messenger), wählt den Messenger Eurer Wahl für die Benachrichtigung.
- [NodeRed](https://github.com/hassio-addons/addon-node-red) (als HA-Paket nachinstallieren)

### Geeignet für

|Ihr habt folgendes Environment....| dann sind folgende Regler-Modis geeignet:|
|---|---|
|SF1200 / SF2000 / separater Wechselrichter absolut angesteuert | Modus 1 (EZ1) und 4 (MAN) und 5 (SMT)|
|SF1200 / SF2000 / separater Wechselrichter relativ angesteuert | Modus 2 (HMS) und 4 (MAN) und 5 (SMT)|
|Hyper, SF800, SF800 Pro, Hubs mit integriertem WR | Modus 4 (MAN) und 5 (SMT)|


### Ziel
- Vollautomat
- Nulleinspeisung oder Nullbezug im Rahmen der technischen Möglichkeiten, ausgerichtet am Wetter
- optimale Nutzung der Akkukapazität

### Reglermodi
- effektiver (proportional) **P- Regler**
- **Sollwert frei wählbar** (mehr Nulleinspeisung oder mehr Nullbezug zw. -20W und +20W)
- **Hysterese** (Regelbereich) frei wählbar (5W bis 35W) 
- **minimale und maximale Einspeisegrenze** dynamisch frei wählbar (quasi **Akkupriomodus UND Regelung in Kooperation**)
- Einspeisegrenze zu drei Tageszeiten verschieden einstellbar (**dynamische Akkupriorisierung**)

### Konfigurierbar
- zentraler Konfigurationsknoten 
- alle Parameter im Dashboard "on-the-fly" änderbar.....wirken sofort 
- Beispiel-Dashboard wird ausgeliefert
- **jahreszeitliche Konfiguration** (monatsgenau) einstellen (`Sollwert`, `minimale Entladegrenze der Akkus` und `Einspeisebegrenzung`)
- Sollwert gemäß Akkufüllstand verschieben (konfigurierbar). (Gleitender Sollwert)
- Nutzung **PV Forecast** zur Anpassung Entladegrenze Akku 🔋 für optimierte Depth of Charge (DoC)
- **Nachrichtenmodul** (Signal, Whatsapp, Telegram), informiert über wichtige Ereignisse (HA-Komponente **Whatsigram** installieren)
- **Low-Batterie-Warnmodul**

<img width="2000" alt="image" src="https://github.com/user-attachments/assets/18f6469d-04a1-48e7-9bef-47206ee6b969" />


### Reglerausgänge/-aktoren
konfigurierbar für User mit HA tauglichen Wechselrichtern und vorbereitet für:

- APSystem EZ1 (absolute Ansteuerung in Watt) geeignet für SF1200/2000
- Hoymiles HMS/HM (relative Ansteuerung in Prozent) geeignet für SF1200/2000

oder Nutzung der Z-HA Integration
- Anbindung der **Manuellen Leistungssteuerung** als Reglerausgang: auch geeignet für Hubs ohne separaten WR wie Hyper&Co

oder einfach nur Nutzung der
- **Smarten Leistungssteuerung** der Z-HA-Integration  (disabled alle meine Modi)

Zwischen den Modis kann im Dashboard einfach umgeschaltet werden.

### Voraussetzung
Hubs arbeiten im Basismodus ohne jegliche smarten Energiepläne, HEMS & Co.

## Start?

[HA Green](https://www.home-assistant.io/green)

[Home Assistant Green: Die perfekte Lösung für Einsteiger?](https://alkly.de/home-assistant-green-die-perfekte-loesung-fuer-einsteiger/)

oder [HA in Virtual Box](https://www.home-assistant.io/installation/alternative)

## Doku

* [meine HA Regelung, Kurzvorstellung](https://github.com/surfer1264/Zendure-Stuff/wiki/Regeln-mit-HomeAssistent)
  * [Reglerfunktion](https://github.com/surfer1264/Zendure-Stuff/wiki/Reglerfunktion)
  * [Regelalgorithmus](https://github.com/surfer1264/Zendure-Stuff/wiki/Regelalgorithmus)
  * [Installation, Vorbereitung](https://github.com/surfer1264/Zendure-Stuff/wiki/Regelung-zur-Nulleinspeisung-Nullbezug)
  * [Installation, Details](https://github.com/surfer1264/Zendure-Stuff/wiki/Installationshinweise-zur-HA‐Regelung)
  * [Lademanagement mit HA](https://github.com/surfer1264/Zendure-Stuff/wiki/Lademanagement-mit-HA)


Ergänzend

[Monitoring der Zellspannungen und Signalisierung als eigenständiges Projekt](https://github.com/surfer1264/Zendure-Stuff/wiki/Das-Node-Red-Projekt)

## Geeignet für

- ambitionierte Bastler
- Menschen mit Lust und Freude an IT-Lösungen
- Menschen mit Home Assistent Erfahrung
- Solarfreunde, die sich von den smarten Zendure-Diensten befreien möchten
- Solarfreunde, die Steuerung und Regelung individuell auf ihr eigenes Setup abstimmen wollen  


## Aufwand
- Wer in HA UND NodeRed schon zu Hause ist....1..x Stunden (je nachdem, was ihr selbst noch anpassen wollt und müsst)
- Wer noch keine NodeRed Erfahrung hat....Tage (sollte erst mal mit ein paar einfachen NodeRed-Flows starten, Wechselrichter lesen/schreiben, Shelly lesen....[Beispielflows](https://github.com/surfer1264/Zendure-Stuff/blob/main/testflows-nodered) sind Teil meiner CodeBase)
- Wer mit HA beginnt, sollte eine HA Lernkurve von 1..4 Wochen einplanen (je nach Zeit, die ihr habt) und dann mit der Integration beginnen. 

### Vorlage
…für jeden, der daran weiter bauen will. 
Der Anfang ist gemacht.