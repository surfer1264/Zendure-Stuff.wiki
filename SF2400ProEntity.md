
## 📟 Gerät
| Entität | Wert |
|---|---|
| `sn` | `SNR` |
| `product` | solarFlow2400Pro |
| `timestamp` | 09.08.2026, 10:02:58 UTC |
| `messageId` | 163 |
| `version` | 3 |

## ⚡ Leistungsfluss (aktueller Snapshot)
| Entität | Rohwert | Umgerechnet / Bedeutung |
|---|---|---|
| `solarInputPower` | 349 | **349 W** PV gesamt |
| `solarPower1` | 349 | PV-Kanal 1 |
| `solarPower2` | 0 | PV-Kanal 2 |
| `solarPower3` | 0 | PV-Kanal 3 |
| `solarPower4` | 0 | PV-Kanal 4 |
| `outputHomePower` | 87 | **87 W** an Haus abgegeben |
| `outputPackPower` | 262 | **262 W** Batterie lädt |
| `packInputPower` | 0 | Batterie entlädt (0 W) |
| `gridInputPower` | 0 | Netzbezug zum Laden |
| `gridOffPower` | 0 | Inselbetrieb-Leistung |



## 🔋 Batterie / SOC
| Entität | Rohwert | Umgerechnet |
|---|---|---|
| `electricLevel` | 83 | **83 %** SOC gesamt |
| `BatVolt` | 5051 | **50,51 V** (0,01 V-Skala) |
| `packState` | 1 | Laden |
| `remainOutTime` | 1735 | ≈ 28,9 h (theoretische Rest-Entladedauer) |
| `hyperTmp` | 3091 | **36,0 °C** Gehäusetemperatur (`(x−2731)/10`) |
| `packNum` | 1 | 1 Pack verbaut |
| `rssi` | -56 | dBm (WLAN-Signalstärke) |

### Pack-Detail (`packData[0]`, sn `SNR`)
| Entität | Rohwert | Umgerechnet |
|---|---|---|
| `packData[0].sn` | `SNR` | Pack-Seriennummer |
| `packData[0].packType` | 500 | (reserviert/Modellcode) |
| `packData[0].socLevel` | 83 | 83 % |
| `packData[0].state` | 1 | Laden |
| `packData[0].power` | 236 | 236 W |
| `packData[0].maxTemp` | 3001 | 27,0 °C |
| `packData[0].totalVol` | 5040 | ~50,40 V |
| `packData[0].maxVol` | 336 | 3,36 V (Zelle) |
| `packData[0].minVol` | 336 | 3,36 V (Zelle) |
| `packData[0].batcur` | 47 | 4,7 A (`/10`) |
| `packData[0].softVersion` | 4355 | Firmware-Code |

## ⚙️ Aktuell gesetzte Sollwerte (RW-Properties)
| Entität | Rohwert | Bedeutung |
|---|---|---|
| `acMode` | 2 | Export/Entladen-Modus |
| `outputLimit` | 88 | 88 W Export-Soll |
| `inputLimit` | 0 | kein Netzlade-Limit |
| `minSoc` | 180 | **18,0 %** (Skala ×10) |
| `socSet` | 1000 | **100,0 %** Ziel-SOC |
| `inverseMaxPower` | 800 | max. WR-Ausgang 800 W |
| `gridStandard` | 0 | Deutschland |
| `gridReverse` | 2 | Netzladen-Steuerung (Stufe) |
| `gridOffMode` | 2 | Closure |
| `smartMode` | 1 | Flash-Schreiben deaktiviert |
| `chargeMaxLimit` | 2400 | max. Ladeleistung 2400 W |
| `batCalTime` | 60 | 60 min |
| `Fanmode` | 0 | Lüfter aus |
| `Fanspeed` | 0 | Lüfterstufe 0 |
| `lampSwitch` | 0 | LED aus |

## 🚦 Status-Flags
| Entität | Wert | Bedeutung |
|---|---|---|
| `socLimit` | 0 | keine SOC-Sperre |
| `faultLevel` | 0 | kein Fehler |
| `is_error` | 0 | kein Fehler |
| `dataReady` | 1 | Daten vollständig |
| `gridState` | 1 | Netz verbunden |
| `dcStatus` | 1 | DC aktiv |
| `acStatus` | 1 | AC aktiv |
| `pvStatus` | 0 | PV-Status 0 |
| `offGridState` | 0 | kein Inselbetrieb |
| `dryNodeState` | 1 | Trockenkontakt „connected" |
| `acCouplingState` | 57344 | Bitfeld, dokumentierte Bits 0–3 alle 0 |
| `bindstate` | 0 | nicht gebunden |
| `factoryModeState` | 0 | kein Werksmodus |
| `OTAState` | 0 | kein OTA-Update aktiv |
| `IOTState` | 2 | IoT-Verbindungsstatus |
| `pass` | 0 | Pass-through-Status |
| `reverseState` | 0 | Reverse-Flow-Status |
| `socStatus` | 0 | SOC-Kalibrierstatus |
| `oldMode` | 0 | Legacy-Modus |
| `VoltWakeup` | 0 | Spannungs-Wakeup |
| `writeRsp` | 0 | letzte Schreib-Antwort |

## 🕐 Sonstiges
| Entität | Rohwert | Bedeutung |
|---|---|---|
| `ts` | 1783698915 | 10.07.2026, 15:55 UTC (interner Zeitstempel, ≠ jetzt) |
| `tsZone` | 14 | Zeitzonen-Offset (Encoding nicht dokumentiert) |
| `phaseSwitch` | 1 | Phasenumschaltung |
| `socCompSwitch` | 0 | SOC-Kompensationsschalter |