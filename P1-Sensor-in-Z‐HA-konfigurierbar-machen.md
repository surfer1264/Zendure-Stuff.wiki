**Problem**: Der P1 Sensor wird bei Installation von Z-HA einmalig konfiguriert, er lässt sich zwar nachträglich anpassen , erforderte oft Neustart der Integration( war früher so). Aber schon gar nicht geht das mal **so on the fly**. 

Durch einige wenige **Anpassungen an Z-HA-Code** kann der P1-Sensor in der Zendure-Manager-Seite **sichtbar und editierbar** gemacht werden.

Es existiert nach dem Update eine neuer **Select-Sensor**: `select.zendure_manager_p1_meter`.
Dieser bietet ein Select-Feld mit allen gültigen und verfügbaren Power-Sensoren der HA-Instanz an und **kann sogar in jedes Dashboard** integriert werden.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/169e99d0-b864-4695-b8e0-a3fdc96437a6" />

**Achtung**: Anpassung bezieht sich auf Release 1.2.5

## Lösung: Anpassung manager.py

1️⃣ Ergänze (ca. Zeile 101 hinter `self.power...`)

        self.power = ZendureSensor(self, "power", None, "W", "power", "measurement", 0)

        # NEU Leeres Select – wird gleich mit Sensoren befüllt
        self.p1meter = ZendureRestoreSelect(self, "p1_meter", {0: "sensor.power_actual"},self.update_p1meter_entity)


2️⃣ Ergänze (ca. Zeile 147 hinter `_LOGGER.info...`)

        _LOGGER.info(f"Loaded {len(self.devices)} devices")

        # NEU  Alle HA-Sensoren als Liste holen und sortieren
        sensor_list = sorted(
            state.entity_id
            for state in self.hass.states.async_all("sensor")
            if state.attributes.get("unit_of_measurement") in ("W", "kW", "watt", "kilowatt")
        )
        self.p1meter.setList(sensor_list)

        # NEU Startwert aus Konfiguration setzen
        p1 = self.config_entry.data.get(CONF_P1METER, "sensor.power_actual")
        if p1 in sensor_list:
            self.p1meter._attr_current_option = p1
        self.update_p1meter(p1)

3️⃣ Ergänze Funktion `async def update_p1meter_entity`  (ca. ab Zeile 269 hinter function `async def update_operation...`)

    # NEU 
    async def update_p1meter_entity(self, entity: ZendureSelect, _value: Any) -> None:
        """Update p1 meter from select entity change."""
        value = str(entity.current_option)
        _LOGGER.info(f"P1 meter changed to: {value}")
        self.update_p1meter(value)
        self.hass.config_entries.async_update_entry(
            self.config_entry,
            data=self.config_entry.data | {CONF_P1METER: value}

## Restart HA

use at your own risk