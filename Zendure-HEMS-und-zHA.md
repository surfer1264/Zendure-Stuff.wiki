# 1. Der Verbindungsstatus (`connectionStatus`)

Definiert in `device.py`, gesetzt durch die Methode `setStatus()`. Es gibt **acht** Zustände :

| Wert | Bedeutung | Bedingung |
|---|---|---|
| 0 | Offline / nie gesehen | lastseen == datetime.min (oder Exception) |
| 1 | SoC-Status leer | socStatus.asInt == 1 (SOCEMPTY) |
| 2 | HEMS aktiv | hemsState.is_on |
| 3 | Fuse-Group „unused" | fuseGroup.value == 0 |
| 10 | Cloud verbunden | Standardfall (else) |
| 11 | Lokal verbunden | mqtt.host == localServer |
| 12 | ZenSDK verbunden | connection.value == ZENSDK |

Die Werte **≥ 10** (`SmartMode.CONNECTED = 10`) gelten als „verbunden/steuerbar". Genau das prüft die `online`-Property:

```python
@property
def online(self) -> bool:
    return self.connectionStatus.asInt >= SmartMode.CONNECTED
```

Ein Gerät mit Status 0, 1, 2 oder 3 ist also **nicht** `online` — und das hat direkte Folgen für die Steuerung.

# 2. HEMS-Status (`hemsState`)

Ein binärer Sensor (`device.py`). Der Lebenszyklus:

**Gesetzt (an):** Wenn eine Nachricht auf dem Topic `properties/energy` eintrifft (`device.py`):

```python
case "properties/energy":
    self.hemsState.update_value(1)
    self.hemsStateUpdated = datetime.now()
```

Diese Nachricht kommt, wenn das **Zendure-eigene HEMS** (Home Energy Management System) aktiv ist und das Gerät selbst steuert.

**Zurückgesetzt (aus):** Im Manager-Refresh (`manager.py`), wenn seit dem letzten `properties/energy` mehr als `HEMSOFF_TIMEOUT = 60` Sekunden vergangen sind:

```python
if device.hemsState.is_on and (time - device.hemsStateUpdated).total_seconds() > HEMSOFF_TIMEOUT:
    device.hemsState.update_value(0)
```

Also: Solange Zendures HEMS regelmäßig Energie-Reports sendet, bleibt `hemsState` an; bleiben sie 60 s aus, gilt HEMS als beendet.

# 3. Wie die Smart-Steuerung auf HEMS reagiert

Wenn `hemsState.is_on`, setzt `setStatus()` den `connectionStatus` auf **2** . Der Wert 2 liegt **unter** `CONNECTED = 10`. Damit wird `online` = **False**.

Und ein nicht-`online`-Gerät wird von der Steuerung ausgeschlossen:

**a) Kein Start der Operation**, wenn *alle* Geräte HEMS-aktiv (oder sonst offline) sind (`manager.py`):

```python
if operation != ManagerMode.OFF and all(not d.online for d in self.devices):
    _LOGGER.warning("No devices online, not possible to start the operation")
    return
```

**b) Kein Setpoint-Schreiben** in den Geräte-Methoden. `device.py`:

```python
if not self.online or self.socSet.asNumber == 0 or self.kWh == 0:
    ...   # Gerät wird nicht angesteuert
```

# 4. Die Logik dahinter

Der Mechanismus ist eine **Übergabe-/Rückzugslogik**: Wenn Zendures eigenes HEMS das Gerät steuert (erkennbar an den `properties/energy`-Nachrichten), zieht sich die HA-Integration bewusst zurück. Sie markiert das Gerät über `connectionStatus = 2` als „nicht durch mich steuerbar" und lässt es in Ruhe, um nicht gegen das HEMS zu regeln. Erst wenn 60 s keine HEMS-Reports mehr kommen, fällt `hemsState` auf 0, `connectionStatus` springt zurück auf 10/11/12, `online` wird wieder True — und die HA-Steuerung übernimmt wieder.

# 5. Zusammengefasst

- **Verbindungsstatus:** 8 Zustände (0,1,2,3,10,11,12), Schwelle `CONNECTED = 10` trennt „steuerbar" von „nicht steuerbar".
- **HEMS-Status:** existiert als binärer Sensor, 60-s-Timeout.
- **Reaktion der Steuerung:** HEMS-aktiv → `connectionStatus = 2` → `online = False` → Gerät wird weder gestartet noch angesteuert. Die Integration überlässt Zendures HEMS die Kontrolle und übernimmt erst nach dem Timeout wieder.

# 6. Was der Verbindungsstatus für ein Legacy-Device (z.B. SF1200) bedeutet

Die beiden Geräteklassen haben **unterschiedliche `connection`-Optionen**:

- **ZendureLegacy** (Beispiel: SF1200): `{0: "cloud", 1: "local"}` — kein ZenSDK
- **ZendureZenSdk** (Beispiel: SF2400Pro): `{0: "cloud", 2: "zenSDK"}` — kein „local"

Der SF1200 ist ein `ZendureLegacy`-Gerät. Seine `connection`-Optionen sind `{0: "cloud", 1: "local"}` — **ZenSDK (Wert 2) existiert für ihn gar nicht** als Auswahl.

Wenn `setStatus()` (device.py) den Status durchprüft, landet der SF1200 bei einer der folgenden Stufen:

- **Status 11** („local"), wenn er per lokalem MQTT-Broker versorgt wird (`mqtt.host == localServer`)
- **Status 10** („cloud"), im Standardfall über Cloud-MQTT

Beide Werte sind **≥ 10 = CONNECTED**, also ist der SF1200 **`online` = True** und wird von der Steuerung normal angesteuert.

Der ZenSDK-Zweig (`connectionStatus = 12`) wird beim SF1200 **nie** erreicht, weil `self.connection.value` bei ihm nur 0 oder 1 sein kann, nie 2 (`ZENSDK`). Für ihn gilt also immer die MQTT-Anbindung.

# 7. Was HEMS für ein Legacy-Device (SF1200) bedeutet

**HEMS wird beim SF1200 praktisch nie wirksam.**

Der Grund liegt in der Mechanik: `hemsState` wird nur gesetzt, wenn eine Nachricht auf dem Topic `properties/energy` eintrifft (device.py). Diese Nachricht wird vom Zendure-**HEMS** gesendet — also dem System, das ZenSDK-fähige Geräte (wie den SF2400Pro) eigenständig steuert.

Der SF1200 als Legacy-Gerät:

- kann **nicht** in ein Zendure-HEMS aufgenommen werden,
- also bleibt `hemsState` bei ihm dauerhaft **aus**.

Damit wird der `connectionStatus = 2`-Zweig (device.py) beim SF1200 **nie** durchlaufen. Der SF1200 kann also nie durch HEMS auf „nicht steuerbar" gesetzt werden.

# 8. Die praktische Konsequenz

Für ein Zwei-Geräte-Setup ergibt sich ein **asymmetrisches Verhalten**:

| | SF1200 (Legacy/MQTT) | SF2400Pro (ZenSDK-fähig) |
|---|---|---|
| Kann in HEMS? | Nein | Ja |
| hemsState je aktiv? | Nein (dauerhaft aus) | Ja, wenn HEMS läuft |
| Status bei HEMS-Betrieb | bleibt 10/11 (steuerbar) | wird 2 (nicht steuerbar) |
| Von HA-Steuerung angesteuert | immer | nur wenn HEMS aus |

Das heißt konkret: Falls beim SF2400Pro das Zendure-HEMS aktiv wird (er sendet `properties/energy`), zieht sich die HA-Integration von **ihm** zurück (`online = False`), steuert aber den **SF1200 weiterhin normal** weiter.

# 9. Was das für die Verteillogik bedeutet

In `powerChanged` (manager.py 440ff.) werden nur Geräte in die `charge`/`discharge`/`idle`-Listen aufgenommen, die tatsächlich Werte liefern. Ein Gerät, das wegen HEMS `online = False` ist, wird von der HA-Steuerung nicht angesteuert (device.py: `if not self.online: ...`).

Wenn also ein SF2400Pro ins HEMS wechselt:

- Er regelt sich selbst über Zendures HEMS.
- Die HA-Integration sieht ihn als „nicht steuerbar" und rechnet ihn aus ihrer eigenen Verteilung heraus.
- Der SF1200 trägt dann die von der HA-Steuerung verwaltete Last **allein** — aber die tatsächliche Gesamtbilanz am Hausanschluss hängt jetzt von zwei unabhängigen Reglern ab (HA für SF1200, Zendure-HEMS für SF2400Pro).

Das kann ein potenzieller Konfliktpunkt sein: Zwei Regler, die beide auf dasselbe P1-Signal reagieren könnten, ohne voneinander zu wissen. In der Praxis kann das unkritisch sein (der SF1200 hat ein um Faktor 10 langsameres Regelverhalten — aber falls man ein unerwartetes Regelverhalten sieht (z. B. Gegenregeln der beiden Geräte), wäre das die erste Stelle, die man prüfen würde.

# Zusammengefasst

Für ein Legacy-Device gilt: Es ist über MQTT (cloud oder local) angebunden, immer `online` und steuerbar. Der gesamte HEMS-Mechanismus ist  **wirkungslos** — das Device kann nicht in den HEMS-Zustand geraten. Die HA-Integration steuert das Device durchgehend selbst.

**User muss daher sicherstellen,** dass keine intelligenten Cloudservices (SmartCT, intelligenter Abgleich, Terminservice) aktiv sind, **da zHA dies nicht erkennen kann**. User ist zuständig dafür sicherzustellen, dass **nur ein Regelmechanismus aktiv ist**.

Für HEMS-fähige Devices (z.B. SF2400Pro) gilt: zHA kann in HEMS zugeordnete Devices ignorieren. Das *„Es kann nur Einen geben Prinzip"* wird durch Abprüfung des HEMS Status immer sichergestellt.
