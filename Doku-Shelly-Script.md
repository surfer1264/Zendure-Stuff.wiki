

# 🔋 AkkuVoltCheck — MQTT Akku-Überwachungsskript

## ⚠️ Warnhinweis

> **VORSICHT!**
> Dieses Skript **beobachtet nur** den Zustand deines Akkus.
> Es greift **nicht aktiv ein**, wenn du falsche Ladestrategien oder Spannungen einsetzt.
> Verwende es also **auf eigene Verantwortung!**

---

## 📜 Übersicht

Das Skript **AkkuVoltCheck** liest über **MQTT** kontinuierlich den Status mehrerer Akkupacks aus.
Es überwacht folgende Werte:

* **Ladezustand (`SoC`)**
* **Minimal- und Maximalspannung**
* **Maximale Temperatur**
* **Betriebsmodus (Laden, Entladen, Standby)**
* **Gesamtladezustand aller Packs**

Wenn der Gesamtladestand **≥ 99 %** erreicht, sendet das Skript **einmalig eine Signal-Benachrichtigung** über den Dienst **[[CallMeBot](https://www.callmebot.com/)](https://www.callmebot.com/)**. Der Dienst ist kostenfrei.
Sinkt der Ladezustand wieder **unter 95 %**, kann beim nächsten Ladevorgang erneut eine Nachricht verschickt werden.

---

## ⚙️ Initialisierung

```js
let Zen = 0;             // Gesamt-Ladezustand (in Prozent)
let bat = 9;             // Aktueller Akku-Arbeitsmodus
let modus = "OPEN ";     // Textdarstellung des Modus (Standardwert)
let packs = {};          // Datenstruktur für alle Akkupacks, key = Seriennummer
```

---

## 🧩 Datenstruktur

Jedes Akkupack wird in `packs` als Objekt gespeichert:

```js
packs = {
  "<sn>": {
    soc: <State of Charge>,     // Ladezustand in %
    minV: <Minimale Spannung>,  // in Volt
    maxV: <Maximale Spannung>,  // in Volt
    maxT: <Maximale Temperatur> // in °C
  },
  ...
}
```

Zusätzlich wird ein globales Flag `packs.messageSent` genutzt, um Mehrfachbenachrichtigungen zu verhindern.

---

## 🖨️ Ausgabe-Funktionen

### `Druck(sn)`

Gibt die Werte **eines Akkupacks** im Log aus.
Format:

```
<Modus> <Seriennummer>: <SoC>% <minV>V .. <maxV>V <maxT>°
```

### `DruckAlle()`

Iteriert über alle vorhandenen Akkupacks in `packs` und ruft `Druck(sn)` auf.

---

## 📡 MQTT Listener

Das Skript abonniert alle Nachrichten unter dem Topic:

```js
MQTT.subscribe("MYAppKEY/#", function (topic, msg) { ... });
```

### Empfangene Datentypen:

| Datentyp        | Bedeutung                    | Beispielinhalt                       |
| --------------- | ---------------------------- | ------------------------------------ |
| `packData`      | Daten zu einzelnen Akkupacks | Spannungen, Temperaturen, SoC        |
| `packState`     | Aktueller Betriebsmodus      | 0 = Standby, 1 = Laden, 2 = Entladen |
| `electricLevel` | Gesamtladezustand            | Prozentwert (0–100)                  |

---

## 🔁 Ablauf der Datenverarbeitung

### 1️⃣ **Packdaten (`data.packData`)**

* Neue Packs werden automatisch in `packs` angelegt.
* Werte werden nur überschrieben, wenn sie im MQTT-Paket vorhanden sind.
* Temperatur wird von **Kelvin in °C** umgerechnet (`-273.1`).
* Nach jedem Update wird das Pack per `Druck(sn)` ausgegeben.

---

### 2️⃣ **Packzustand (`data.packState`)**

Betriebsmodus wird aus `data.packState` abgeleitet:

| Wert | Modus  | Bedeutung |
| ---- | ------ | --------- |
| 0    | `STBY` | Standby   |
| 1    | `LOAD` | Laden     |
| 2    | `UNLD` | Entladen  |

Wenn sich der Modus ändert → `DruckAlle()` zur Aktualisierung.

---

### 3️⃣ **Gesamtladezustand (`data.electricLevel`)**

Wenn sich der Wert ändert:

* `Zen` wird aktualisiert (electriclevel)
* `DruckAlle()` erneut aufgerufen

Ab einem Ladezustand von **≥ 99 %**:

* Eine **Signal-Nachricht** wird einmalig versendet
* Enthält Text:

  ```
  Akku_ist_jetzt_voll_<Prozent>_Prozent
  ```

Wenn `Zen < 95 %`, wird der Sendeschutz wieder aufgehoben (`packs.messageSent = false`).

---

## 📲 Signal-Benachrichtigung

Verwendet **[CallMeBot](https://www.callmebot.com/) API**:

```text
https://api.callmebot.com/signal/send.php
    ?phone=PHONE-STRING
    &apikey=YOUR_API_KEY
    &text=Akku_ist_jetzt_voll_<Prozent>_Prozent
```

Erfordert:

* Ein Signal-Konto
* Registrierung bei [CallMeBot](https://www.callmebot.com/) - kostenfrei

Erfolgs- oder Fehlermeldungen werden über `print()` ausgegeben.

---

## 🧠 Beispielausgabe

```
OPEN 1234567890: 88% 3.45V .. 3.68V 24.5°
STBY 1234567890: 99% 3.60V .. 3.69V 25.0°
✅ Signal-Nachricht erfolgreich gesendet.
```

---

## 💡 Tipps & Erweiterungen

* **Sicherheit:** API-Key und Telefonnummer nicht im Klartext speichern.
* **Grenzwerte:** Schwellen für „voll“ oder „leer“ anpassbar.
* **Alternative Messenger:** CallMeBot unterstützt auch Telegram und WhatsApp.
* **Logging:** Optional Speicherung in Datei oder MQTT-Retain-Topic möglich.

---

## 🧾 Lizenzhinweis

Dieses Skript ist für private Nutzung gedacht.
Keine Garantie auf Richtigkeit oder Funktionsfähigkeit.

---
