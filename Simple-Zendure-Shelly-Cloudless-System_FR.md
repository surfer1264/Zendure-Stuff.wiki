# Simple Zendure Shelly Cloudless System

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0267db3d-7941-472e-87de-e134ada66dea" />

* Vous avez **UN** ou **PLUSIEURS** SolarFlow (SF800 ou plus récent, compatible zenSDK) !
* Vous avez un Shelly Pro 3EM ou un compteur intelligent avec API REST (Zendure D0/CT…)
* Une régulation locale, ce serait génial !
* Et vous ne voulez pas y passer trop de temps ! (minimum)
* Vous voulez quelque chose de simple à utiliser ?
* Home Assistant et consorts ne sont pas (encore) une option !

_Principe_ : **Installer** - **Lancer** - **Oublier**

🎉 VOUS Y ÊTES 🎉

## Prérequis

* **deux appareils Shelly** – l'un d'eux idéalement un Shelly Pro 3EM, sinon un compteur intelligent interrogeable via API REST
* un PC/portable/NAS quelconque avec un environnement Python, si vous voulez utiliser le dashboard !!! (c'est le seul cas où Python est nécessaire)
  * https://www.python.org/downloads/
* les adresses IP de vos SolarFlow et de vos appareils Shelly
* idéalement une clé API de Callmebot (facultatif) pour la fonction de notification (Signal ou WhatsApp) – un webhook fonctionne aussi, par ex. vers Home Assistant

**Il vous faut ensuite quatre choses**

1. Le Controller – le moteur de régulation de votre flotte de SolarFlow
2. Dashboard – pour une visualisation simple et pour intervenir dans la régulation
3. Watchdog – module de notification et surveillance d'état (WhatsApp/Signal/webhook)
4. Configurateur – rend l'installation simple comme bonjour.

**Trois fonctions sur deux Shelly** – librement combinables – **sans cloud**

| Shelly | Script | Fonctions |
|---|---|---|
| **Shelly Controller** | `zerooutput_multi_kvs` | Controller (régulation) + KVS pour des réglages modifiables en direct |
| **Shelly Dashboard** | `zendash_watch` | API zenDash (données pour le dashboard) + watchdog – un seul script commun, chaque fonction désactivable séparément |

## 1. Le Controller – la régulation

* régule sur une **consigne**
* avec **hystérésis**
* avec **amortissement**
* **charge & décharge**
* fournit une interface pour l'automatisation (KVS)
* [Documentation – Premiers pas](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-%E2%80%90-SMDC-%E2%80%90-Benutzerdokumentation)
* [Documentation – Tous les détails](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-%E2%80%90-Zendure-%E2%80%90-MultiController)
* [Documentation – Démarrage rapide pour les pressés](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/readme.md)

* fonctionne seul sur le **Shelly Controller** (sur un Pro 3EM, directement sur celui-ci)

## 2. Dashboard – visualisation

* **dashboard en direct** de la régulation
* intervention possible dans la régulation : minSoc, consigne, charge AC, valeur fixe
* **charge manuelle avec arrêt automatique** – dès que la batterie est pleine, le script repasse de lui-même en régulation (même quand le dashboard est fermé)
* [Documentation – Dashboard](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash/readme.md)
* [Documentation – API zenDash + watchdog (script Shelly)](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash_watch_API_ZenSDK/readme.md)

* les données sont fournies par l'**API zenDash** dans le script `zendash_watch` sur le **Shelly Dashboard**
* **Remarque :** la documentation du dashboard mentionne encore l'ancien script séparé `zendash_api_mini.js` comme script Shelly. Il est remplacé par `zendash_watch_mini.js` – l'interface avec le dashboard est inchangée, la page du dashboard et le proxy Python restent tels quels
* plus un proxy Python sur un matériel séparé (n'importe quel PC, NAS, HA Green, Raspberry Pi…)

## 3. Le service de notification et le watchdog des batteries

* deux **rapports quotidiens** (matin/soir)
* notification quand la **batterie est pleine**
* **alertes** quand les tensions des cellules sont trop basses ou la température de l'appareil trop élevée
* notification quand un **SolarFlow est injoignable** – et fin d'alerte dès qu'il est de retour
* envoi via **Signal**, **WhatsApp** ou **webhook**
* [Documentation – Démarrage rapide pour les pressés](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash_watch_API_ZenSDK/readme.md)
* [Contexte – lire les données des batteries](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen)

* fonctionne dans le même script que l'API zenDash sur le **Shelly Dashboard** – réglable pour chaque SolarFlow s'il doit être surveillé

## 4 Installation

Pour les trois fonctions, il faut **toujours deux Shelly** : le Shelly Controller et le Shelly Dashboard. L'API zenDash et le watchdog partagent un même script – cela économise de la mémoire et soulage les SolarFlow, car chaque appareil n'est interrogé qu'une seule fois.

### Un Shelly Pro 3EM est disponible

Le Pro 3EM sert en même temps de Shelly Controller. On y ajoute un second Shelly comme Shelly Dashboard – soit deux Shelly au total (Pro 3EM compris).

<img width="350" alt="IMG_1246" src="https://github.com/user-attachments/assets/c8821089-7e87-437f-ad29-6715f1554cfb" />

### Un compteur intelligent d'un autre fabricant est utilisé

Le Controller fonctionne sur n'importe quel Shelly et lit le compteur intelligent via le réseau. On y ajoute le Shelly Dashboard – là aussi, deux Shelly donc.

<img width="600" alt="IMG_1247" src="https://github.com/user-attachments/assets/4758a842-f361-47d7-8260-c23fc1ae1bde" />

### Dashboard

Alors que le Controller, l'API zenDash et le watchdog sont de simples scripts Shelly, la page du dashboard nécessite en plus un proxy web (réalisé en Python). Il peut être installé sur n'importe quelle plateforme matérielle / système d'exploitation (Raspberry Pi, Windows, Linux, HA Green, divers NAS, Synology).

Python s'installe facilement sur toutes les plateformes.

## 5 Un configurateur pour les trois fonctions

**L'installateur**

Un configurateur aide à adapter proprement les outils à votre infrastructure. L'installateur est particulièrement utile : il vous guide à travers la configuration et charge les scripts Shelly directement sur les deux Shelly cibles.

[Télécharger les différents installateurs ici](https://github.com/surfer1264/Zendure-Stuff/releases/latest) (macOS, Windows, Windows x86 (32 bits))

ou directement l'[exe Windows](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_local_helper-windows.exe).

ou directement l'[exe Windows 32 bits](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_local_helper-windows-x86.exe).

ou directement [macOS](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_local_helper-macos).

L'**installateur** ouvre automatiquement le configurateur web dans le navigateur — **l'import direct et le contrôle de la mémoire sont alors également activés**

**Sinon (sans la fonction d'import sur le Shelly) le configurateur web seul**

[Configurateur multilingue multi-outils sans import sur le Shelly](https://raw.githack.com/surfer1264/Zendure-Stuff/main/shelly_script/Multiconfigurator/zendure-multi-configurator_multilang.html)

**Ce que fait le configurateur :**

* demande les appareils, la source réseau et les notifications **une seule fois** et en crée la configuration pour **les deux Shelly**
* mémorise les **adresses IP des deux Shelly** dans les configurations – lors de la prochaine mise à jour, il suffit d'importer la configuration existante, rien n'est à ressaisir
* affiche les **paramètres de régulation** du Controller (consigne, hystérésis, répartition entre les appareils) préremplis pour vérification
* affiche à la fin les **versions actuelles** du Controller, de l'API zenDash et du watchdog
* charge les scripts terminés en un clic sur le **bon Shelly** (uniquement avec l'installateur)
* [Documentation – Configurateur](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Multiconfigurator/readme.md)

<img width="800" alt="image" src="https://github.com/user-attachments/assets/7f1e6fed-1995-4765-a45f-63fc71d5820d" />

**Attention :** le configurateur ne remplace pas la lecture de la documentation.

**Migration depuis d'anciennes versions :** auparavant, l'API zenDash et le watchdog étaient deux scripts séparés. Après avoir installé le script commun, arrêtez les anciens scripts et désactivez leur démarrage automatique – sinon ils continuent de tourner en parallèle. Détails dans la [documentation API zenDash + watchdog](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash_watch_API_ZenSDK/readme.md).

## Conclusion

* Tout en local
* aucune utilisation du cloud
* plus d'excuses : « Mon système ne marche pas, ou le cloud est encore en panne »
* pour tous les hubs avec zenSDK
