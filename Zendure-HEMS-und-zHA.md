<html>
<body>

<h2>1. Der Verbindungsstatus (<code>connectionStatus</code>)</h2>
<p>Definiert in <code>device.py</code>, gesetzt durch die Methode <code>setStatus()</code> (Zeile 168-187). Es gibt <strong>acht</strong> Zustände, :</p>

Wert | Bedeutung | Bedingung
-- | -- | --
0 | Offline / nie gesehen | lastseen == datetime.min (oder Exception)
1 | SoC-Status leer | socStatus.asInt == 1 (SOCEMPTY)
2 | HEMS aktiv | hemsState.is_on
3 | Fuse-Group „unused" | fuseGroup.value == 0
10 | Cloud verbunden | Standardfall (else)
11 | Lokal verbunden | mqtt.host == localServer
12 | ZenSDK verbunden | connection.value == ZENSDK


<p>Die Werte <strong>≥ 10</strong> (<code>SmartMode.CONNECTED = 10</code>) gelten als „verbunden/steuerbar". Genau das prüft die <code>online</code>-Property (Zeile 520-522):</p>
<pre><code class="language-python">@property
def online(self) -&gt; bool:
    return self.connectionStatus.asInt &gt;= SmartMode.CONNECTED
</code></pre>
<p>Ein Gerät mit Status 0, 1, 2 oder 3 ist also <strong>nicht</strong> <code>online</code> — und das hat direkte Folgen für die Steuerung.</p>
<h2>2. HEMS-Status (<code>hemsState</code>)</h2>
<p>Ein binärer Sensor (<code>device.py</code> Zeile 138). Der Lebenszyklus:</p>
<p><strong>Gesetzt (an):</strong> Wenn eine MQTT-Nachricht auf dem Topic <code>properties/energy</code> eintrifft (<code>device.py</code> Zeile 336-338):</p>
<pre><code class="language-python">case "properties/energy":
    self.hemsState.update_value(1)
    self.hemsStateUpdated = datetime.now()
</code></pre>
<p>Diese Nachricht kommt, wenn das <strong>Zendure-eigene HEMS</strong> (Home Energy Management System) aktiv ist und das Gerät selbst steuert.</p>
<p><strong>Zurückgesetzt (aus):</strong> Im Manager-Refresh (<code>manager.py</code> Zeile 307-308), wenn seit dem letzten <code>properties/energy</code> mehr als <code>HEMSOFF_TIMEOUT = 60</code> Sekunden vergangen sind:</p>
<pre><code class="language-python">if device.hemsState.is_on and (time - device.hemsStateUpdated).total_seconds() &gt; HEMSOFF_TIMEOUT:
    device.hemsState.update_value(0)
</code></pre>
<p>Also: Solange Zendures HEMS regelmäßig Energie-Reports sendet, bleibt <code>hemsState</code> an; bleiben sie 60 s aus, gilt HEMS als beendet.</p>
<h2>3. Wie die Smart-Steuerung auf HEMS reagiert</h2>

<p>Wenn <code>hemsState.is_on</code>, setzt <code>setStatus()</code> den <code>connectionStatus</code> auf <strong>2</strong> (Zeile 176-177). Der Wert 2 liegt <strong>unter</strong> <code>CONNECTED = 10</code>. Damit wird <code>online</code> = <strong>False</strong>.</p>
<p>Und ein nicht-<code>online</code>-Gerät wird von der Steuerung ausgeschlossen:</p>
<p><strong>a) Kein Start der Operation</strong>, wenn <em>alle</em> Geräte HEMS-aktiv (oder sonst offline) sind (<code>manager.py</code> Zeile 259):</p>
<pre><code class="language-python">if operation != ManagerMode.OFF and all(not d.online for d in self.devices):
    _LOGGER.warning("No devices online, not possible to start the operation")
    return
</code></pre>
<p><strong>b) Kein Setpoint-Schreiben</strong> in den Geräte-Methoden. <code>device.py</code> Zeile 472:</p>
<pre><code class="language-python">if not self.online or self.socSet.asNumber == 0 or self.kWh == 0:
    ...   # Gerät wird nicht angesteuert
</code></pre>
<h2>Die Logik dahinter</h2>
<p>Der Mechanismus ist eine <strong>Übergabe-/Rückzugslogik</strong>: Wenn Zendures eigenes HEMS das Gerät steuert (erkennbar an den <code>properties/energy</code>-Nachrichten), zieht sich die HA-Integration bewusst zurück. Sie markiert das Gerät über <code>connectionStatus = 2</code> als „nicht durch mich steuerbar" und lässt es in Ruhe, um nicht gegen das HEMS zu regeln. Erst wenn 60 s keine HEMS-Reports mehr kommen, fällt <code>hemsState</code> auf 0, <code>connectionStatus</code> springt zurück auf 10/11/12, <code>online</code> wird wieder True — und die HA-Steuerung übernimmt wieder.</p>
<h2>Zusammengefasst</h2>
<ul>
<li><strong>Verbindungsstatus:</strong> 8 Zustände (0,1,2,3,10,11,12), Schwelle <code>CONNECTED = 10</code> trennt „steuerbar" von „nicht steuerbar".</li>
<li><strong>HEMS-Status:</strong> existiert als binärer Sensor, an durch <code>properties/energy</code>, aus durch 60-s-Timeout.</li>
<li><strong>Reaktion der Steuerung:</strong> HEMS-aktiv → <code>connectionStatus = 2</code> → <code>online = False</code> → Gerät wird weder gestartet noch angesteuert. Die Integration überlässt Zendures HEMS die Kontrolle und übernimmt erst nach dem Timeout wieder.</li>
</ul>

<!--StartFragment--><html><head></head><body><p>Gute, präzise Frage. Lass mich den Code für den SF1200 (Hub1200 → ZendureLegacy) genau durchgehen, denn seine Anbindung unterscheidet sich grundlegend vom ZenSDK-Pfad.Das ist der Schlüssel. Die beiden Geräteklassen haben <strong>unterschiedliche <code>connection</code>-Optionen</strong>:</p>
<ul>
<li><strong>ZendureLegacy</strong> (SF1200): <code>{0: "cloud", 1: "local"}</code> — kein ZenSDK</li>
<li><strong>ZendureZenSdk</strong> (SF2400Pro): <code>{0: "cloud", 2: "zenSDK"}</code> — kein „local"</li>
</ul>
<p>Lass mich prüfen, wie sich das über <code>setStatus()</code> auf den <code>connectionStatus</code> des SF1200 auswirkt.Jetzt habe ich das vollständige Bild. Lass mich noch verifizieren, ob der SF1200 (Legacy) überhaupt <code>properties/energy</code>-Nachrichten empfangen kann — das entscheidet, ob HEMS bei ihm je aktiv wird.Jetzt habe ich alle Fakten. Hier ist die vollständige Analyse für deinen SF1200.</p>
<h2>Was der Verbindungsstatus für den SF1200 bedeutet</h2>
<p>Der SF1200 ist ein <code>ZendureLegacy</code>-Gerät. Seine <code>connection</code>-Optionen sind <code>{0: "cloud", 1: "local"}</code> — <strong>ZenSDK (Wert 2) existiert für ihn gar nicht</strong> als Auswahl.</p>
<p>Wenn <code>setStatus()</code> (device.py 168-187) den Status durchprüft, landet der SF1200 bei einer der folgenden Stufen:</p>
<ul>
<li><strong>Status 11</strong> („local"), wenn er per lokalem MQTT-Broker versorgt wird (<code>mqtt.host == localServer</code>)</li>
<li><strong>Status 10</strong> („cloud"), im Standardfall über Cloud-MQTT</li>
</ul>
<p>Beide Werte sind <strong>≥ 10 = CONNECTED</strong>, also ist der SF1200 <strong><code>online</code> = True</strong> und wird von der Steuerung normal angesteuert. Das ist genau, was du willst.</p>
<p>Der ZenSDK-Zweig (<code>connectionStatus = 12</code>, Zeile 180-181) wird beim SF1200 <strong>nie</strong> erreicht, weil <code>self.connection.value</code> bei ihm nur 0 oder 1 sein kann, nie 2 (<code>ZENSDK</code>). Für ihn gilt also immer die MQTT-Anbindung.</p>
<h2>Was HEMS für den SF1200 bedeutet</h2>
<p>Hier ist der entscheidende Punkt, den du korrekt vermutet hast: <strong>HEMS wird beim SF1200 praktisch nie aktiv.</strong></p>
<p>Der Grund liegt in der Mechanik: <code>hemsState</code> wird nur gesetzt, wenn eine MQTT-Nachricht auf dem Topic <code>properties/energy</code> eintrifft (device.py 336-338). Diese Nachricht wird vom Zendure-<strong>HEMS</strong> gesendet — also dem System, das ZenSDK-fähige Geräte (wie den SF2400Pro) eigenständig steuert.</p>
<p>Der SF1200 als Legacy-Gerät:</p>
<ul>
<li>kann <strong>nicht</strong> in ein Zendure-HEMS aufgenommen werden (wie du sagst),</li>
<li>sendet daher keine <code>properties/energy</code>-Nachrichten,</li>
<li>also bleibt <code>hemsState</code> bei ihm dauerhaft <strong>aus</strong>.</li>
</ul>
<p>Damit wird der <code>connectionStatus = 2</code>-Zweig (device.py 176-177) beim SF1200 <strong>nie</strong> durchlaufen. Der SF1200 kann also nie durch HEMS auf „nicht steuerbar" gesetzt werden.</p>
<h2>Die praktische Konsequenz</h2>
<p>Für dein Zwei-Geräte-Setup ergibt sich ein <strong>asymmetrisches Verhalten</strong> — und das ist wichtig zu verstehen:</p>

  | SF1200 (Legacy/MQTT) | SF2400Pro (ZenSDK-fähig)
-- | -- | --
Kann in HEMS? | Nein | Ja
hemsState je aktiv? | Nein (dauerhaft aus) | Ja, wenn HEMS läuft
Status bei HEMS-Betrieb | bleibt 10/11 (steuerbar) | wird 2 (nicht steuerbar)
Von HA-Steuerung angesteuert | immer | nur wenn HEMS aus


<p>Das heißt konkret: Falls beim SF2400Pro das Zendure-HEMS aktiv wird (er sendet <code>properties/energy</code>), zieht sich die HA-Integration von <strong>ihm</strong> zurück (<code>online = False</code>), steuert aber den <strong>SF1200 weiterhin normal</strong> weiter.</p>
<h2>Was das für die Verteillogik bedeutet</h2>
<p>Das hat eine direkte Folge, die du im Blick behalten solltest. In <code>powerChanged</code> (manager.py 440ff.) werden nur Geräte in die <code>charge</code>/<code>discharge</code>/<code>idle</code>-Listen aufgenommen, die tatsächlich Werte liefern. Ein Gerät, das wegen HEMS <code>online = False</code> ist, wird von der HA-Steuerung nicht angesteuert (device.py 472: <code>if not self.online: ...</code>).</p>
<p>Wenn also der SF2400Pro ins HEMS wechselt:</p>
<ul>
<li>Er regelt sich selbst über Zendures HEMS.</li>
<li>Die HA-Integration sieht ihn als „nicht steuerbar" und rechnet ihn aus ihrer eigenen Verteilung heraus.</li>
<li>Der SF1200 trägt dann die von der HA-Steuerung verwaltete Last <strong>allein</strong> — aber die tatsächliche Gesamtbilanz am Hausanschluss hängt jetzt von zwei unabhängigen Reglern ab (HA für SF1200, Zendure-HEMS für SF2400Pro).</li>
</ul>
<p>Das ist ein potenzieller Konfliktpunkt: Zwei Regler, die beide auf dasselbe P1-Signal reagieren könnten, ohne voneinander zu wissen. In der Praxis ist das meist unkritisch, weil HEMS beim SF2400Pro nur in bestimmten Betriebsmodi aktiv wird — aber falls du je unerwartetes Regelverhalten sieht (z. B. Gegenregeln der beiden Geräte), wäre das die erste Stelle, die ich prüfen würde.</p>
<h2>Zusammengefasst</h2>
<p>Für den SF1200 gilt: Er ist über MQTT (cloud oder local) angebunden, immer <code>online</code> und steuerbar, und der gesamte HEMS-Mechanismus ist für ihn <strong>wirkungslos</strong> — er kann gar nicht in den HEMS-Zustand geraten. Deine Beschreibung war also exakt richtig: kein ZenSDK, kein HEMS, reine MQTT-Steuerung. Die HA-Integration steuert ihn durchgehend selbst.</p></body></html><!--EndFragment-->
</body>
</html>

