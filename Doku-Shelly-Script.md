<head></head><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Sehr gerne 😊<br>Hier ist eine vollständige, sauber formatierte<span class="Apple-converted-space"> </span><strong>Markdown-Dokumentation (<code inline="">README.md</code>-Stil)</strong><span class="Apple-converted-space"> </span>zu deinem Script<span class="Apple-converted-space"> </span><strong>„AkkuVoltCheck“</strong>, mit Funktionsbeschreibung, Datenfluss und Beispielerläuterung.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🔋 AkkuVoltCheck — MQTT Akku-Überwachungsskript</h1><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">⚠️ Warnhinweis</h2><blockquote style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><p><strong>VORSICHT!</strong><br>Dieses Skript<span class="Apple-converted-space"> </span><strong>beobachtet nur</strong><span class="Apple-converted-space"> </span>den Zustand deines Akkus.<br>Es greift<span class="Apple-converted-space"> </span><strong>nicht aktiv ein</strong>, wenn du falsche Ladestrategien oder Spannungen einsetzt.<br>Verwende es also<span class="Apple-converted-space"> </span><strong>auf eigene Verantwortung!</strong></p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📜 Übersicht</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Das Skript<span class="Apple-converted-space"> </span><strong>AkkuVoltCheck</strong><span class="Apple-converted-space"> </span>liest über<span class="Apple-converted-space"> </span><strong>MQTT</strong><span class="Apple-converted-space"> </span>kontinuierlich den Status mehrerer Akkupacks aus.<br>Es überwacht folgende Werte:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>Ladezustand (<code inline="">SoC</code>)</strong></p></li><li><p><strong>Minimal- und Maximalspannung</strong></p></li><li><p><strong>Maximale Temperatur</strong></p></li><li><p><strong>Betriebsmodus (Laden, Entladen, Standby)</strong></p></li><li><p><strong>Gesamtladezustand aller Packs</strong></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Wenn der Gesamtladestand<span class="Apple-converted-space"> </span><strong>≥ 99 %</strong><span class="Apple-converted-space"> </span>erreicht, sendet das Skript<span class="Apple-converted-space"> </span><strong>einmalig eine Signal-Benachrichtigung</strong><span class="Apple-converted-space"> </span>über den Dienst<span class="Apple-converted-space"> </span><strong><a href="https://www.callmebot.com/">CallMeBot</a></strong>.<br>Sinkt der Ladezustand wieder<span class="Apple-converted-space"> </span><strong>unter 95 %</strong>, kann beim nächsten Ladevorgang erneut eine Nachricht verschickt werden.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">⚙️ Initialisierung</h2><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-js">let Zen = 0;             // Gesamt-Ladezustand (in Prozent)
let bat = 9;             // Aktueller Akku-Arbeitsmodus
let modus = "OPEN ";     // Textdarstellung des Modus (Standardwert)
let packs = {};          // Datenstruktur für alle Akkupacks, key = Seriennummer
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🧩 Datenstruktur</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Jedes Akkupack wird in<span class="Apple-converted-space"> </span><code inline="">packs</code><span class="Apple-converted-space"> </span>als Objekt gespeichert:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-js">packs = {
  "&lt;sn&gt;": {
    soc: &lt;State of Charge&gt;,     // Ladezustand in %
    minV: &lt;Minimale Spannung&gt;,  // in Volt
    maxV: &lt;Maximale Spannung&gt;,  // in Volt
    maxT: &lt;Maximale Temperatur&gt; // in °C
  },
  ...
}
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Zusätzlich wird ein globales Flag<span class="Apple-converted-space"> </span><code inline="">packs.messageSent</code><span class="Apple-converted-space"> </span>genutzt, um Mehrfachbenachrichtigungen zu verhindern.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🖨️ Ausgabe-Funktionen</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code inline="">Druck(sn)</code></h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Gibt die Werte<span class="Apple-converted-space"> </span><strong>eines Akkupacks</strong><span class="Apple-converted-space"> </span>im Log aus.<br>Format:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>&lt;Modus&gt; &lt;Seriennummer&gt;: &lt;SoC&gt;% &lt;minV&gt;V .. &lt;maxV&gt;V &lt;maxT&gt;°
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code inline="">DruckAlle()</code></h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Iteriert über alle vorhandenen Akkupacks in<span class="Apple-converted-space"> </span><code inline="">packs</code><span class="Apple-converted-space"> </span>und ruft<span class="Apple-converted-space"> </span><code inline="">Druck(sn)</code><span class="Apple-converted-space"> </span>auf.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📡 MQTT Listener</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Das Skript abonniert alle Nachrichten unter dem Topic:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-js">MQTT.subscribe("MYAppKEY/#", function (topic, msg) { ... });
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Empfangene Datentypen:</h3>
Datentyp | Bedeutung | Beispielinhalt
-- | -- | --
packData | Daten zu einzelnen Akkupacks | Spannungen, Temperaturen, SoC
packState | Aktueller Betriebsmodus | 0 = Standby, 1 = Laden, 2 = Entladen
electricLevel | Gesamtladezustand | Prozentwert (0–100)

<p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Wenn sich der Modus ändert →<span class="Apple-converted-space"> </span><code inline="">DruckAlle()</code><span class="Apple-converted-space"> </span>zur Aktualisierung.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">3️⃣<span class="Apple-converted-space"> </span><strong>Gesamtladezustand (<code inline="">data.electricLevel</code>)</strong></h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Wenn sich der Wert ändert:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><code inline="">Zen</code><span class="Apple-converted-space"> </span>wird aktualisiert</p></li><li><p><code inline="">DruckAlle()</code><span class="Apple-converted-space"> </span>erneut aufgerufen</p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Ab einem Ladezustand von<span class="Apple-converted-space"> </span><strong>≥ 99 %</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p>Eine<span class="Apple-converted-space"> </span><strong>Signal-Nachricht</strong><span class="Apple-converted-space"> </span>wird einmalig versendet</p></li><li><p>Enthält Text:</p><pre><code>Akku_ist_jetzt_voll_&lt;Prozent&gt;_Prozent
</code></pre></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Wenn<span class="Apple-converted-space"> </span><code inline="">Zen &lt; 95 %</code>, wird der Sendeschutz wieder aufgehoben (<code inline="">packs.messageSent = false</code>).</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📲 Signal-Benachrichtigung</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Verwendet<span class="Apple-converted-space"> </span><strong>CallMeBot API</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-text">https://api.callmebot.com/signal/send.php
    ?phone=PHONE-STRING
    &amp;apikey=YOUR_API_KEY
    &amp;text=Akku_ist_jetzt_voll_&lt;Prozent&gt;_Prozent
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Erfordert:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p>Ein Signal-Konto</p></li><li><p>Registrierung bei<span class="Apple-converted-space"> </span><a href="https://www.callmebot.com/">CallMeBot</a></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Erfolgs- oder Fehlermeldungen werden über<span class="Apple-converted-space"> </span><code inline="">print()</code><span class="Apple-converted-space"> </span>ausgegeben.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🧠 Beispielausgabe</h2><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>OPEN 1234567890: 88% 3.45V .. 3.68V 24.5°
STBY 1234567890: 99% 3.60V .. 3.69V 25.0°
✅ Signal-Nachricht erfolgreich gesendet.
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">💡 Tipps &amp; Erweiterungen</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>Sicherheit:</strong><span class="Apple-converted-space"> </span>API-Key und Telefonnummer nicht im Klartext speichern.</p></li><li><p><strong>Grenzwerte:</strong><span class="Apple-converted-space"> </span>Schwellen für „voll“ oder „leer“ anpassbar.</p></li><li><p><strong>Alternative Messenger:</strong><span class="Apple-converted-space"> </span>CallMeBot unterstützt auch Telegram und WhatsApp.</p></li><li><p><strong>Logging:</strong><span class="Apple-converted-space"> </span>Optional Speicherung in Datei oder MQTT-Retain-Topic möglich.</p></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🧾 Lizenzhinweis</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Dieses Skript ist für private Nutzung gedacht.<br>Keine Garantie auf Richtigkeit oder Funktionsfähigkeit.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Möchtest du, dass ich daraus direkt eine<span class="Apple-converted-space"> </span><code inline="">.md</code>-Datei (z. B.<span class="Apple-converted-space"> </span><code inline="">AkkuVoltCheck.md</code>) erstelle, die du herunterladen kannst?</p>Sehr gerne 😊
Hier ist eine vollständige, sauber formatierte **Markdown-Dokumentation (`README.md`-Stil)** zu deinem Script **„AkkuVoltCheck“**, mit Funktionsbeschreibung, Datenfluss und Beispielerläuterung.

---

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

Wenn der Gesamtladestand **≥ 99 %** erreicht, sendet das Skript **einmalig eine Signal-Benachrichtigung** über den Dienst **[[CallMeBot](https://www.callmebot.com/)](https://www.callmebot.com/)**.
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

* `Zen` wird aktualisiert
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
* Registrierung bei [CallMeBot](https://www.callmebot.com/)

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
