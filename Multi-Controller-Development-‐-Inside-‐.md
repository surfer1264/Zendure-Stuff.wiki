Der **Shelly-Multi-Controller**
* hat die beste Regelgüte unter dem Planeten
* sorgt für den effizientesten Betrieb der Geräte
* ist am Besten [dokumentiert](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-%E2%80%90-Zendure-%E2%80%90-MultiController)
* kommt mit den wenigsten Ressourcen aus ([EIN Shelly-Device](https://github.com/surfer1264/Zendure-Stuff/discussions/61))
* ist in [10 Minuten](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Zendure-Muli-Device-Controller-%E2%80%90-Getting-Started) einsatzbereit
* hat eine extrem hohe Transparenz in dem **WAS** er tut.
* lokal - lokal - lokal
* konfigurierbar bis zum Abwinken - höchste Flexibilität.

**Warum ist das so? Weil:**
* Der „*Shelly-Multi-Controller** wird mit KI-Support entwickelt. (_Claude_ von Antropic), aber unter höchster **Kontrolle** und KnowHow

**Mein Skill**
* gelernter Elektromonteur
* Regelungstechnik studiert (vor 30 Jahren)
* Produktmanager für digitale Produkte
* seit 30 Jahren der SW-Entwicklung für hoch komplexe Systeme (als Projektmanager) verbunden.
* meine letzte Programmiererfahrung (1990 - Atari 800XE)

Hier gebe ich Euch **Einblick in meine Produktentwicklung** des **Shelly-Multi-Controllers**
* _Antropic Claude_ ist dabei mein KI-Copartner.
* Warum mache ich das? Antwort: Transparenz für alle, die das Produkt nutzen.

# Architektur
Ich bin der Architekt für den Controller.
In einigen Sessions habe ich mit _Claude_ ein grundlegendes Design überlegt und die Leitplanken festgelegt.
Das Prinzip „entweder EINER“ oder „ALLE zusammen“ ist in der Diskussion entstanden, weil meine Vorgabe war „Einfachheit des gesamten Algorithmus." 
Ich habe Anforderungen formuliert, _Claude_ hat Vorschläge gemacht.
Erst dann hat _Claude_ iterativ entwickelt.

# Test
1️⃣ 
Da ich nur einen SF2400Pro besitze, stand die Frage im Raum, wie kann ich denn den Multi-Controller entwickeln und testen?
Meine Idee: Baue eine Simulation ein.
So entstand das "dryRun" Feature...
Ich kann 10 Geräte konfigurieren, obwohl ich nur eins habe und die Lastverteilung testen.

2️⃣ 
Ich defiere Skills in _Claude_. Das sind in einfacher Sprache formulierte Testanweisungen, vordefinierte Konfigurationen, Testszenarien und Erwartungen.
Diese Tests werden mit jedem Feature, aber auch jedem Bug erweitert.
Diese Tests sind **einmal definiert** und in _Claude_ hinterlegt.
Jeder neue Codestand läuft gegen diese Testfälle und Minuten später gibt es ein Ergebnis.

3️⃣ 
Was _Claude_ gut kann, ist statische Codeanalyse.
Was _Claude_ nicht gut konnte, ist das Laufzeitverhalten, ohne spezifische Anweisungen von mir zu analysieren. Laufzeitfehler sind die schwersten in asynchronen Systemen. Hier muss man selbst einen Erfahrungsraum mitbringen: "Was kann schiefgehen?“. Bestimmte Fehler hätte Claude allein nicht gefunden.

# Dokumentation
Ich definiere die Struktur, den Detailgrad und Tiefe der Dokumentation.
Den Rest erledigt _Claude_ auf Basis des aktuellen Codestandes für mich. Ich gehe redaktionell rüber. Fertig

So entsteht auch das aktuelle [Changelog](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/ChangLog%20MultiDevice.md) zum Controller.

# Performance Report
Analog zu den Test-Skills defiere ich exakt die Auswertelogik und hinterlege sie bei _Claude_
Die Struktur und Details des Logfiles sind von mir vorgegeben.
Wenn Large Language Modelle (LLM) etwas gut können, auf Basis strukturierter Daten arbeiten 
Der Code, das Logfile und die konkrete Konfiguration sind genau dieses Basis.
Ich nehme eine 10h Logfile und werfe die _Claude_ über den Zaun, 5 Minuten später liegt der [Report](https://github.com/surfer1264/Zendure-Stuff/discussions/70) auf dem Tisch.

# Fazit
Entwicklung kann heute so einfach sein.
Auf dieser Basis ist es ziemlich einfach, weitere Features zu entwickeln, Bugs zu analysieren oder den Betrieb von mehreren Systemen zu bewerten.
Genau das macht Geschwindigkeit aus.

Deshalb ist der **Shelly-Multi-Device-Controller** aktuell **das beste Produkt für die Soalrflows**. **Open Source at its best**

Schauen wir auf zHA (und ich liebe zHA eigentlich, weil ich die Intiative sehr wertgeschätzt habe von FireSon vor über einem Jahr):
* bis heute nicht dokumentiert
* keine Transparenz
* keine guten Logfiles
* nicht konfigurierbar
* extrem lange Releasezyklen
* Verbesserungsvorschläge werden nicht angenommen
* ineffizienter Betrieb von Multisystemen
* sehr komplizierte Logik ohne wirklichen Mehrwert

Schauen wir auf HEMS:
* Das möchte ich nicht bewerten.




