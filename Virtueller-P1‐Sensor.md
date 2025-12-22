# Virtueller P1-Sensor mit integriertem Sollwert (Home Assistant)

## Überblick

Dieser virtuelle Sensor dient als **Regelgröße (P1-Sensor)** für eine Regelung,
die **keinen eigenen Sollwert** unterstützt.

Der Sollwert wird direkt im Sensor berücksichtigt.  
Die Regelung „denkt“, sie regelt auf **0 W**, tatsächlich wird jedoch auf einen
beliebigen Sollwert optimiert.

**Grundidee:**

Regelgröße = Istleistung − Sollwert

---

## Eigenschaften

- Dynamischer Sollwert über `input_number`
- Totzone (Hysterese) zur Schwingungsunterdrückung
- Sprungdetektion für schnelle Reaktion
- Glättung zur Beruhigung des Regelverhaltens
- Geeignet für Energie-, PV- und Leistungsregelungen

---

## Funk
