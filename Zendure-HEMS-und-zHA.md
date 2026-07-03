<html>
<body>
<!--StartFragment--><html><head></head><body><p>Ich analysiere den Code zu Verbindungsstatus und HEMS. Lass mich systematisch suchen.Jetzt habe ich die States. Lass mich HEMS genau untersuchen — wo es gesetzt wird und wie die Steuerung darauf reagiert.Jetzt muss ich die zentrale Frage klären: <strong>Wie reagiert die Smart-Steuerung auf den HEMS-Status?</strong> Ich prüfe, ob <code>hemsState</code> in der Regelschleife (<code>powerChanged</code>, <code>power_discharge</code>) abgefragt wird.Jetzt prüfe ich, wo <code>online</code> in der Regelung verwendet wird — das ist die Brücke zwischen Verbindungsstatus und Steuerung.Jetzt habe ich alle Puzzleteile. Lass mich noch prüfen, wo <code>powerChanged</code> überhaupt aufgerufen wird und ob es eine <code>online</code>-Vorbedingung gibt, sowie die Stelle bei Zeile 259.Ich habe jetzt das vollständige Bild. Hier ist die Analyse.</p>
<h2>1. Der Verbindungsstatus (<code>connectionStatus</code>)</h2>
<p>Definiert in <code>device.py</code>, gesetzt durch die Methode <code>setStatus()</code> (Zeile 168-187). Es gibt <strong>acht</strong> Zustände, in Prioritätsreihenfolge geprüft:</p>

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
<h2>2. Ja, es gibt einen HEMS-Status (<code>hemsState</code>)</h2>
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
<p>Hier ist der entscheidende Punkt — und die Reaktion ist <strong>indirekt, aber wirkungsvoll</strong>:</p>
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
<p>Ein Hinweis am Rande: Es gibt eine kleine Inkonsistenz im Code — an Zeile 338 wird <code>self.hemsStateUpdated</code> gesetzt (in <code>mqttMessage</code>), aber in <code>create_entities</code> Zeile 139 heißt das Attribut <code>self.hemsStateUpdate</code> (ohne „d"). Der Manager liest <code>hemsStateUpdated</code> (Zeile 307). Das funktioniert nur, weil <code>hemsStateUpdated</code> beim ersten <code>properties/energy</code> dynamisch angelegt wird — der Initialwert <code>hemsStateUpdate</code> in Zeile 139 wird nie genutzt. Falls du magst, kann ich das genauer prüfen, aber es ist eher ein kosmetischer Fehler als ein funktionaler.</p></body></html><!--EndFragment-->
</body>
</html>