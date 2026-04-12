
Das Problem der Leistumgsverteilung und Nutzung mit HEMS über mehrere Anlagen ist bekannt , verärgert, frustriert ...

Eindrucksvoll hier auch beschrieben, und auch nichts Neues: 

https://forum.zendure.com/d/24599/2

-----
Ich zitiere hier nur aus der Doku eines sehr aktiven Benutzers und Supporters von Z-HA ( KieftC)

**Zendure Manager - Smart - Strategie der Leistungsverteilung (bei mehr als einem Gerät)**

Verwendet ein Gerät so lange wie möglich und wechselt nicht zu häufig zwischen den Geräten.

Für die Verteilung wird der relative SOC für alle Geräte berechnet => kWh * (electricLevel-minsoc). Dieser SOC wird in Schritten von 0,5 kWh berechnet, um häufiges Umschalten zu vermeiden. Wenn ein Gerät den SOC-Min-Grenzwert erreicht hat, wird es nicht mehr für die Verteilung verwendet.

Zum Entladen der Geräte wird in der Reihenfolge des größten relativen SOC gearbeitet. Zum Laden der Geräte wird in der Reihenfolge des kleinsten relativen SOC gearbeitet.

Auf diese Weise bleibt die maximale „Spitzenleistung“ so lange wie möglich verfügbar.
-----

Z-HA verfolgt eine intelligente Strategie der Leistungsverteilung, die sie sich an den folgenden drei Beispielen ablesen lässt.

Ein SF1200 und ein SF2400 Pro teilen sich artig die Arbeit. Alt und Neu in bester Harmonie.

**Beispiel Niedriglast** - immer im Wechsel

<img width="2248" height="883" alt="image" src="https://github.com/user-attachments/assets/c7139a67-a930-48f7-8cbc-180d25a5a815" />


**Beispiel gemeinsam** 

Beide Systeme sind beteiligt im Verhältnis ihrer Akkukapazitäten , bzw. Restladestände, beide Systeme sind nicht mit der gleichen Entladegrenze konfiguriert. Das System weiß also welcher Hub wieviel Restenergie übrig hat.

<img width="2257" height="870" alt="image" src="https://github.com/user-attachments/assets/5cead34d-89cf-4b91-bc42-28d815c111b8" />

**Beispiel Ladezustand**

Z-HA versucht den gleichen Ladezustand herzustellen (hier wenig Sonne, daher wenig Leistung), ein System lädt, das andere entlädt.

<img width="723" height="311" alt="image" src="https://github.com/user-attachments/assets/15d481ed-dd5e-4f48-bb3e-0f423b28ee12" />


Wer mehr wissen will ………
https://github.com/surfer1264/Zendure-Stuff/wiki/Zendure-HA-Basics


**1.2.5 funktioniert bei mir fehlerfrei**, wenn auch mit einer privaten Anpassung an die neuesten Gerätegenerationen, die Integration ist nämlich noch nicht offiziell in ZHA freigegeben. Läuft bei mir aber trotzdem schon. 

https://github.com/surfer1264/Zendure-SF2400Pro/wiki/Z%E2%80%90HA-Hack


Am Ende ein Impuls für **alle Interessierten**


HEMS2.0 soll am 30.4. kommen ...hieß es mal

https://forum.zendure.com/d/22597

Lets see and wait
Lets wait and see




