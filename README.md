# PS4 [5.05] 7.00 - 14.02 FW GoldHEN Host
### Matrix Theme Edition by **The Bunny (`^w^`)**

> *"Wake up, Neo... Follow the white rabbit."*

---

## Overview

A custom **PS4 GoldHEN WebKit Exploit Host** designed with a dark **Matrix** visual identity, smooth rift transition effects, optional **4s Auto-Start Timer**, and firmware-aware routing for **5.05** and **7.00 – 14.02**.

* **Live Host:** `https://kenanz46.github.io/14.02/`
* **Core Experience:** Clean Matrix interface, `Red Pill` entry flow, and `GodMode` multi-firmware payload execution.
* **Offline Support:** Dedicated per-firmware cache pages and `.manifest` files for offline browser usage.

---

## Supported Firmware & Cache Routing

| Firmware Range | Cache Page | Manifest | Exploit Entry Point |
| :--- | :--- | :--- | :--- |
| **5.05 – 5.07** | `cache505.html` | `505.manifest` | `505/exploit.js` |
| **7.00 – 8.52** | `cache700.html` | `700.manifest` | `700/alert.js` |
| **9.00 – 9.60** | `cache900.html` | `900.manifest` | `900/alert.js` |
| **10.00 – 11.02** | `cachecss.html` | `css.manifest` | `css/main.js` (`doJb()`) |
| **11.50 – 11.52** | `cacheslopkit.html` | `slopkit.manifest` | `slopkit/chain_lapse.js` |
| **12.00 – 14.02** | `cacheslopkit.html` | `slopkit.manifest` | `slopkit/jb.js` |

---

## Key Features

* **Matrix Rift & Purge Transition:** Animated Matrix streams, crosshair rift effect, and clean purge cooldown before executing payloads.
* **Manual & Auto-Start Control:** Trigger manually with **Start Exploit** or toggle the **4s Auto-Start Timer** (persisted via `localStorage` and cookie).
* **Lightweight Assets:** Stripped of unnecessary clutter to keep loading fast and focused on exploit execution.

---

## Usage Notes

1. Open the host URL in the **PS4 Browser**.
2. Launch **GoldHEN Multi FW**, pick your preferred start mode.
3. Install the offline cache for your firmware if prompted, then close and reopen the browser when instructed.
4. Wait for payload execution to complete.

> **Disclaimer:** Provided for educational, research, and personal console maintenance purposes. Use responsibly at your own discretion.

---

## Credits & Special Thanks

* **Designed & Customized by:** [@The Bunny] — **E-store**
* **Scene & Exploit Contributors:** `@Kameleonre_`, `SiSTR0`, and all PS4 scene developers.
