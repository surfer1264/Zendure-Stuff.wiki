# Simple Zendure Shelly Cloudless System

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0267db3d-7941-472e-87de-e134ada66dea" />

* You have **ONE** or **SEVERAL** SolarFlows (SF800 or newer, zenSDK-capable)!
* You have a Shelly Pro 3EM or a smart meter with a REST API (Zendure D0/CT…)
* Local control would be cool!
* You don't want a lot of effort either! (minimal)
* You want something simple to use?
* Home Assistant and the like are not an option (yet)!

_Principle_: **Install** - **Run** - **Forget**

🎉 HERE YOU ARE 🎉

## Requirements

* **two Shelly devices** – ideally one of them a Shelly Pro 3EM, alternatively a smart meter that can be queried via REST API
* any PC/laptop/NAS with a Python environment if you want to use the dashboard !!! (that's the only case where you need Python)
  * https://www.python.org/downloads/
* the IP addresses of your SolarFlows and Shelly devices
* ideally an API key from Callmebot (optional) for the notification feature (Signal or WhatsApp) – alternatively a webhook works too, e.g. to Home Assistant

**You then need four things**

1. The controller – the control engine for your SolarFlow fleet
2. Dashboard – for simple visualization and for intervening in the control
3. Watchdog – notification module and status monitoring (WhatsApp/Signal/webhook)
4. Configurator – makes setup child's play.

**Three functions on two Shellys** – freely combinable – **cloudless**

| Shelly | Script | Functions |
|---|---|---|
| **Controller Shelly** | `zerooutput_multi_kvs` | Controller (control) + KVS for settings that can be changed live |
| **Dashboard Shelly** | `zendash_watch` | zenDash API (data for the dashboard) + watchdog – one shared script, each function can be switched off individually |

## 1. The controller – the control

* controls to a **setpoint**
* with **hysteresis**
* with **damping**
* **charging & discharging**
* provides an interface for automation (KVS)
* [Docs – Getting started](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-%E2%80%90-SMDC-%E2%80%90-Benutzerdokumentation)
* [Docs – All the details](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-%E2%80%90-Zendure-%E2%80%90-MultiController)
* [Docs – Getting started for the impatient](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Controller/readme.md)

* runs on its own on the **controller Shelly** (on a Pro 3EM directly on that device)

## 2. Dashboard – visualization

* **live dashboard** of the control
* you can intervene in the control: minSoc, setpoint, AC charging, fixed value
* **manual charging with auto-stop** – once the battery is full, the script switches back to control on its own (even with the dashboard closed)
* [Docs – Dashboard](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash/readme.md)
* [Docs – zenDash API + watchdog (Shelly script)](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash_watch_API_ZenSDK/readme.md)

* the data is provided by the **zenDash API** in the `zendash_watch` script on the **dashboard Shelly**
* **Note:** The dashboard docs still name the former standalone script `zendash_api_mini.js` as the Shelly script. It is replaced by `zendash_watch_mini.js` – the interface to the dashboard is unchanged, and the dashboard page and Python proxy stay as they are
* plus a Python proxy on separate hardware (any PC, NAS, HA Green, Raspberry Pi…)

## 3. The notification service and battery watchdog

* two **daily reports** (morning/evening)
* notification when the **battery is full**
* **warnings** when cell voltages are too low or the device temperature is too high
* notification when a **SolarFlow is unreachable** – and an all-clear as soon as it is back
* delivery via **Signal**, **WhatsApp** or **webhook**
* [Docs – Getting started for the impatient](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash_watch_API_ZenSDK/readme.md)
* [Background – reading battery data](https://github.com/surfer1264/Zendure-Stuff/wiki/Shelly-Script-Akkudaten-auslesen)

* runs in the same script as the zenDash API on the **dashboard Shelly** – configurable per SolarFlow whether it is monitored

## 4 Setup

For all three functions you **always need two Shellys**: the controller Shelly and the dashboard Shelly. The zenDash API and the watchdog share one script – this saves memory and takes load off the SolarFlows, because each device is queried only once.

### A Shelly Pro 3EM is available

The Pro 3EM is also the controller Shelly. A second Shelly is added as the dashboard Shelly – so two Shellys in total (including the Pro 3EM).

<img width="350" alt="IMG_1246" src="https://github.com/user-attachments/assets/c8821089-7e87-437f-ad29-6715f1554cfb" />

### A smart meter from another manufacturer is used

The controller runs on any Shelly and reads the smart meter over the network. The dashboard Shelly is added – so here too, two Shellys.

<img width="600" alt="IMG_1247" src="https://github.com/user-attachments/assets/4758a842-f361-47d7-8260-c23fc1ae1bde" />

### Dashboard

While the controller, zenDash API and watchdog are pure Shelly scripts, the dashboard page additionally needs a web proxy (written in Python). It can be set up on any hardware / operating system platform (Raspberry Pi, Windows, Linux, HA Green, various NAS systems, Synology).

Python is easy to install on all platforms.

## 5 One configurator for all three functions

**The installer**

A configurator helps tailor the tools cleanly to your infrastructure. The installer is especially helpful: it guides you through the configuration and uploads the Shelly scripts directly to the two target Shellys.

[Download the various installers here](https://github.com/surfer1264/Zendure-Stuff/releases/latest) (macOS, Windows, Windows x86 (32-bit))

or the [Windows exe](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_local_helper-windows.exe) directly.

or the [Windows exe 32-bit](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_local_helper-windows-x86.exe) directly.

or [macOS](https://github.com/surfer1264/Zendure-Stuff/releases/latest/download/zendure_local_helper-macos) directly.

The **installer** opens the web configurator automatically in your browser — **this also unlocks direct upload and the memory check**

**Alternatively (without the Shelly upload function) the plain web configurator**

[Multi-language multi-tool configurator without Shelly upload](https://raw.githack.com/surfer1264/Zendure-Stuff/main/shelly_script/Multiconfigurator/zendure-multi-configurator_multilang.html)

**What the configurator does:**

* asks for devices, grid source and notifications **only once** and creates the configuration for **both Shellys** from them
* stores the **IP addresses of both Shellys** in the configurations – for the next update, simply import the existing configuration, nothing has to be entered again
* shows the controller's **control parameters** (setpoint, hysteresis, distribution across the devices) pre-filled for review
* shows the **current versions** of the controller, zenDash API and watchdog at the end
* uploads the finished scripts to the **right Shelly** with one click (installer only)
* [Docs – Configurator](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/Multiconfigurator/readme.md)

<img width="800" alt="image" src="https://github.com/user-attachments/assets/7f1e6fed-1995-4765-a45f-63fc71d5820d" />

**Attention:** The configurator is no substitute for reading the documentation.

**Upgrading from older versions:** The zenDash API and watchdog used to be two separate scripts. After setting up the shared script, stop the old scripts and disable their autostart – otherwise they keep running in parallel. Details in the [zenDash API + watchdog docs](https://github.com/surfer1264/Zendure-Stuff/blob/main/shelly_script/zendash_watch_API_ZenSDK/readme.md).

## Conclusion

* Everything local
* no cloud use
* no more excuses: "My system isn't working, or the cloud is broken again"
* for all hubs with zenSDK
