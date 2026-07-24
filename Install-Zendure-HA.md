Noch ausführlicher:

https://github.com/Kieft-C/Zendure-BKW-PV/wiki/Installation-Zendure-Home-Assistant-integration-%E2%80%93-Tutorial

In kurz hier als bebilderte Short Story

**INFO**
- ab HA Core 2026.2.0 funktioniert nur Z-HA ab Version 1.2.5

## Alten Kram loswerden (Achtung: nicht immer erforderlich)
**Entferne alte Installation** ansonsten überspringe diesen Step
* Es wird manchmal empfohlen alte Installationen zu entfernen, falls solche bei Euch laufen (insbesondere sehr alte Stände)
* Schaut also auf die Releasenotes in GitHub
* Einstellungen => Geräte & Dienste 

<img height="300" alt="image" src="https://github.com/user-attachments/assets/76885cf9-6aef-4165-a565-c5ca46407e6d" />

-----

**Entferne altes Installationspaket aus HACS**
* damit werden die alten Installationsdateien entfernt

<img  height="300" alt="image" src="https://github.com/user-attachments/assets/ff72f821-fba2-4c70-b646-2ffa479523db" />

-----
## Installation

**Suche das neue Paket Zendure HA Integration im HACS Store**

* Navigate to HACS -> Integrations
* Search for "Zendure".

<img  height="300" alt="image" src="https://github.com/user-attachments/assets/e9628e3b-5cab-43e9-aaf6-5f79ce21a98f" />

-----

**Lade das neue Paket Zendure HA Integration aus dem HACS Store**

* Click on the result and select "Download this Repository with HACS".
* Refresh your browser (due to a known HA bug that may not update the integration list immediately).

<img  height="300" alt="image" src="https://github.com/user-attachments/assets/26d6bbae-f0f5-40f1-9e88-b73c5a155db6" />

-----

<img  height="300" alt="image" src="https://github.com/user-attachments/assets/fb3daad3-55de-45e1-8b40-b02e3e02949e" />

-----

**Restart HA**

<img height="300" alt="image" src="https://github.com/user-attachments/assets/b7ecaaa8-5229-4b39-b033-ba95f6b81bc4" />

-----

**Zendure HA Integration Hinzufügen**

* Einstellungen => Geräte & Dienste
* Integration hinzufügen anklicken
* Zendure suchen 

<img height="300" alt="image" src="https://github.com/user-attachments/assets/9fa60fce-4483-4689-acf0-925505ffb3f3" />
<img height="300" alt="image" src="https://github.com/user-attachments/assets/7082cde8-3ab7-44e3-8b00-8eb751aa7a50" />

-----

**Konfigurieren**

* Zendure Token eingeben (zu finden in der Zendure App unter Profil)
* **ACHTUNG:** Es sollte der Token des "Ersten" Accounts (Konto-Anmeldung) sein
* P1 Sensor hinzufügen: z.B: Shelley 3EMPro: sensor.shellypro3em_power_actual_total
<img height="300" alt="image" src="https://github.com/user-attachments/assets/a41ad98b-f043-401c-bd1c-b8bbeaae2f00" />
<img height="300" alt="image" src="https://github.com/user-attachments/assets/8e8e0779-43cf-4a49-87bf-48ca50101609" />


-----

**Einem Raum hinzufügen**

<img height="300" alt="image" src="https://github.com/user-attachments/assets/1afff0b6-663f-48d2-a467-e8688639a9dd" />

-----

**Ergebnis**

<img height="300" alt="image" src="https://github.com/user-attachments/assets/1ed0b93e-bf27-43aa-9927-1bd95bd86be1" />

**Die Akkus fehlen**

**Ein paar Entitäten fehlen auch noch** 

**Geduld**

-----

**WARTEN**

Das Hinzufügen der Akkus kann dauern .........

-----

**ggf. mal Restart HA**

-----

**WARTEN**

kann schon mal ein paar Minuten dauern
Kaffee trinken

-----

**WARTEN**

-----

**Ergebnis**

Aha die Akkus sind nun auch angekommen.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/9727435a-f15f-4ba4-beee-6d10cd28b718" />

-----
## Konfiguration

**Dont forget to add**

Unbedingt **eine Sicherungsgruppe** auswählen, da **sonst keine Steuerungsmechanismen** funktionieren (wenn man diese nutzen möchte)

<img height="300" alt="image" src="https://github.com/user-attachments/assets/b8998e93-772e-4614-9827-3f3c41a8bc5d" />

[Erweiterte Doku zu Sicherungsgruppen](https://github.com/Zendure/Zendure-HA/wiki/Fuse-Group)

[Attribute und Entitäten SF1200](https://github.com/surfer1264/Zendure-Stuff/wiki/SF1200-Entit%C3%A4ten-der-Zendure%E2%80%90HA-Integration)

-----

**Fertig**

---- 

**Troubleshooting**

Bei manchen Usern werden nach der Installation die Geräte ausgegraut dargestellt (mit einer Konfigurationsfehlermeldung)

<img height="300" alt="image" src="https://github.com/user-attachments/assets/6db09332-edcc-44af-b245-35a3a976dbcd" />

Hier hilft ein **Deaktivieren** und **Aktivieren** der Integration im HA (ggf. Restart des HA danach)

<img height="300" alt="image" src="https://github.com/user-attachments/assets/648932b6-980e-41cc-9907-3ce2ef1e8f0c" />


**Wichtig**

Wenn ihr Z-Ha zum Regeln einsetzen wollt, dann muss man HEMS&Co und Smart CT deaktivieren, unbedingt.

Es kann nur EINEN geben.



