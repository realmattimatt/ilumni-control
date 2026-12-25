## **Table of Contents**
- [**Table of Contents**](#table-of-contents)
- [**Project Overview**](#project-overview)
  - [**Objective**](#objective)
  - [**The implementation involves:**](#the-implementation-involves)
- [**Results**](#results)
  - [**Key Features:**](#key-features)
  - [**Key Findings**](#key-findings)
- [**Summary**](#summary)
- [**Technologies / Dependencies Needed and Used**](#technologies--dependencies-needed-and-used)
- [**How to Run the Application**](#how-to-run-the-application)
- [**Sample Visualizations**](#sample-visualizations)
- [**Protocol \& Hardware Reference**](#protocol--hardware-reference)
- [**Sources**](#sources)
- [**License**](#license)
- [**Project By**](#project-by)
- [**Contact**](#contact)
- [**Other Links**](#other-links)

## **Project Overview**
### **Objective**
The primary objective of this project is to build a lightweight, cloud-free web application capable of controlling ilumi Bluetooth Low Energy (BLE) smart bulbs after the shutdown of ilumi's backend authentication servers. By leveraging the browser's Web Bluetooth API and reverse-engineered MeshTek GATT packet structures, the application provides direct local control over power, RGBW colors, brightness, and lighting presets from an Android device.

### **The implementation involves:**
* **BLE Service & Characteristic Discovery**: Connecting directly to ilumi MeshTek bulbs (`NRDIC...`) via primary service UUID `f000f0c0-0451-4000-b000-000000000000` and control characteristic UUID `f000f0c1-0451-4000-b000-000000000000`.
* **Protocol Framing & Authentication**: Constructing Little-Endian byte frames (`gatt_api_base` headers) containing a persistent 32-bit network key, rolling even sequence numbers, and exact `IlumiApiCmdType` command opcodes (`HEARTBEAT`, `TURN_ON`, `TURN_OFF`, `SET_COLOR`, and `COMMISSION_WITH_ID`).
* **Multi-Bulb Synchronization**: Managing an array of concurrent Web Bluetooth GATT connections so power commands, custom RGBW colors, and preset scenes execute across multiple bulbs simultaneously.
* **Persistent Configuration & Sharing**: Storing the 32-bit network key in `localStorage` and supporting URL query parameters (`?key=`) so additional authorized phones can load the shared key automatically without hardcoding secrets in the repository.

## **Results**
- **Live Web App**: Deployed via GitHub Pages at [https://github.io](https://github.io)
- **Supported Hardware**: Tested and verified on two ilumi A19 BLE smart bulbs (`Nrdic1BB8EB` and `NrdicE8D42A`) controlled from a Samsung Galaxy S24 FE.

### **Key Features:**
- **Multi-Bulb Control:** 
  - Connects to multiple commissioned bulbs (`+ Add Bulb`) and broadcasts `ON`, `OFF`, RGBW color, and brightness updates simultaneously.
  - Includes a one-tap **Disconnect** button to release active BLE connections when switching between phones.
- **One-Tap Lighting Presets:** 
  - Instant presets for **Warm**, **Daylight**, **Nightlight**, and **Red** alongside manual RGB color picker, dedicated white LED, and master brightness sliders.
- **Zero-Backend Persistence:** 
  - Automatically saves the 8-character hexadecimal network key in browser `localStorage` and supports `?key=<8-HEX-KEY>` URL auto-fill.

### **Key Findings**
- Standard Android emulators on Windows do not pass host BLE radios through to virtualized apps, making native mobile Chrome Web Bluetooth over HTTPS (GitHub Pages) a cleaner, zero-install solution.
- ilumi's MeshTek firmware enforces an immediate idle connection timeout unless an authenticated `HEARTBEAT` (`0x27`) packet signed with the bulb's 32-bit Little-Endian network key is sent right after GATT connection.
- Web Bluetooth on Android Chrome enforces a 20-byte ATT MTU limit on these TI CC254x/CC26xx stacks, making parallel direct GATT connections (`10–13` bytes per command) more reliable than multi-byte mesh proxy packets (`22+` bytes).

## **Summary**
This project successfully restored full local control over discontinued ilumi smart bulbs without relying on cloud servers or sideloaded legacy APKs. While direct multi-bulb connections work reliably across devices, **future improvements** could include adding live slider throttling (auto-send on drag) and custom user-saved preset slots in `localStorage`.

## **Technologies / Dependencies Needed and Used**
- **HTML5 & CSS3**: Used to build a responsive, dark-mode mobile interface sized for single-screen phone control.
- **Vanilla JavaScript (ES6+)**: Used for `ArrayBuffer` / `DataView` Little-Endian binary packet construction, `localStorage` persistence, and async GATT queue handling.
- **Web Bluetooth API (`navigator.bluetooth`)**: Used in Chrome on Android for scanning, connecting, subscribing to GATT notifications, and writing command byte arrays.
- **GitHub Pages**: Used for free HTTPS static hosting (required by Web Bluetooth security policies).

## **How to Run the Application**
1. **Enable Bluetooth & Location**: Ensure Bluetooth and Location services are turned on on your Android phone (required by Android for BLE scanning).
2. **Open the Live Web App**: Open the hosted controller in **Google Chrome** on Android (or pass your 8-character network key via URL):  
   - [**ilumi Smart Light Controller**](https://github.io)
3. **Connect & Control**:
   - Tap **`+ Add Bulb`** and select your bulb (`NRDIC...`) from the Chrome Bluetooth prompt (repeat for each bulb).
   - Use **`ON`**, **`OFF`**, the **Preset buttons**, or **`Set Color`** to control all connected bulbs together.
   - Tap **`Disconnect`** (or close the tab) when finished so another phone can connect.

## **Sample Visualizations**
![App Interface - Multi-Bulb Connected](Images/app_connected.png)

![App Interface - Single Bulb & Presets](Images/app_presets.png)

## **Protocol & Hardware Reference**
The BLE GATT UUIDs (`f000f0c0-...` / `f000f0c1-...`) and MeshTek binary packet structures were referenced from community reverse-engineering documentation and decompiled APK protocol notes: [chaip56/ilumi-2026](https://github.com).

## **Sources**
* [chaip56/ilumi-2026 GitHub Repository](https://github.com)
* [ciphernaut/ilumi-sdk GitHub Repository](https://github.com)
* [openHAB Community - Integration for ilumi lights](https://openhab.org)
* [MDN Web Docs - Web Bluetooth API](https://mozilla.org)
* [Nordic Semiconductor - nRF Connect for Mobile](https://nordicsemi.com)
* Google / AI Assistant

## **License**
This project is licensed under the [MIT License](./LICENSE) - see the LICENSE file for details.

## **Project By**
**Matthew Matti**

## **Contact**
For any questions or feedback, feel free to reach out to me at [mattimatt@hotmail.com](mailto:mattimatt@hotmail.com).

## **Other Links**
[Live GitHub Pages Controller](https://github.io)

[index.html Source Code](./index.html)
