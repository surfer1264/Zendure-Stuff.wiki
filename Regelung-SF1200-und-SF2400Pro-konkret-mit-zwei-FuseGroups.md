<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Zendure Lastaufteilung — SF2400 Pro + SF1200</h1>
<p><strong>Wann startet und stoppt ein Hub?</strong>
Entladelogik für zwei parallele Speicher mit getrennten Fuse-Groups.
Parameter: <code>DISCHARGE_OPTIMAL_DIVISOR = 3</code>, <code>DISCHARGE_START_FACTOR = 2</code>. (siehe <code>const.py</code>)

- um so größer <code>DISCHARGE_OPTIMAL_DIVISOR = 3</code>, um so schneller werden die Hubs zusammengeschaltet
- um so größer <code>DISCHARGE_START_FACTOR = 2</code>, um so später ein Hub wird abgeschaltet

<hr>
<h2>1. Die Beispiel Konstellation</h2>
<p>Zwei Geräte, jedes in einer eigenen Fuse-Group. Die Fuse-Group ist die elektrische Obergrenze (Sicherung/Verkabelung); sie deckelt die nutzbare Leistung <em>unterhalb</em> dessen, was die Hardware könnte.</p>

Gerät | Hardware-Max | Fuse-Group | Akku-Kapazität | pwr_max (effektiv)
-- | -- | -- | -- | --
SF2400 Pro | 2400 W | 1200 W | 2,4 kWh | 1200 W
SF1200 | 800 W | 800 W | 2,88 kWh | 800 W


<blockquote>
<p><strong>Faustregel für diese Konstellation:</strong> Unter rund 480 W Gesamtlast (Anteil je &lt; 240 W) wird ein Gerät stillgelegt und das andere trägt allein — das ist gewollt und effizient. Ab ~540 W laufen beide stabil parallel.</p>
<p>Der frühere Pendel-Effekt entsteht nur, wenn die Stopp-Schwelle fälschlich aus dem <strong>Hardware-Limit</strong> (2400 W → 480 W Schwelle) statt aus der <strong>Fuse-Group</strong> (1200 W → 240 W Schwelle) berechnet wird. Genau das behebt die vorsichtige <code>pwr_max</code>-Deckelung in <code>manager.py</code>.</p>
</blockquote>
<hr>
<p><em>Quelle: Entladelogik <code>manager.py / power_discharge</code>. Alle Werte aus exakter Nachrechnung der Verteilschleife. Die Aufteilung folgt dem Gewicht <code>pwr_max × SoC</code>; reale SoC-Werte können die Anteile leicht verschieben, ändern aber nichts an der Start/Stopp-Logik.</em></p></body></html><!--EndFragment-->
</body>
</html>