<p align="center"><b>English</b> · <a href="docs/README.fr.md">Français</a> · <a href="docs/README.es.md">Español</a> · <a href="docs/README.ca.md">Català</a></p>

<p align="center">
  <img src="logo.png" width="96" alt="Network Tools logo">
</p>

<h1 align="center">Network Tools</h1>

<p align="center"><b>Network diagnostics for Windows, in Material Design 3 style</b><br>
Stable version "Sparky": <a href="https://github.com/Yeroushalaim/Network-Tools-Releases/releases/latest">latest Release</a> (GitHub) · Microsoft Store : "Phénix" · 2.4.32: previous version, fixes only</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-F16E22?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-F16E22?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design%203-F16E22?style=flat-square" alt="WPF Material Design 3">
  <img src="https://img.shields.io/badge/languages-FR%20%7C%20ES%20%7C%20CA%20%7C%20EN-F16E22?style=flat-square" alt="Languages">
  <img src="https://img.shields.io/badge/rights-administrator-5A4C42?style=flat-square" alt="Administrator rights">
</p>

---

## 🟠 At a glance

Network Tools checks the connection of a Windows computer and helps fix it. The **Dashboard** shows the state of each element as coloured tiles: green when all is well, yellow to keep an eye on, red when there is a problem, grey when the element is inactive.

| Tile | What it shows |
|---|---|
| Computer · Internet · Active adapter | Computer name, Internet access (captive portal detected), adapter carrying the connection and its speed |
| Public IP · Throughput · IP / Gateway · Wi-Fi signal | Provider, speed test, address and VLAN of the computer, signal quality |
| Profile and thresholds · Latency · DNS · VPN | Connection type (fibre, ADSL, 4G/5G, Starlink, VSAT…), latency, jitter and loss compared with the thresholds, name resolution, VPN state |
| Live traffic · Continuous ping | Real-time charts, detachable into a pinnable window |

The Wi-Fi, adapter and VPN tiles have a switch: connect or disconnect Wi-Fi, enable or disable an adapter, start or close the VPN client.

## 🎨 Appearance

<p>
  <img src="https://img.shields.io/badge/Orange-F16E22?style=for-the-badge" alt="Orange">
  <img src="https://img.shields.io/badge/Green-44841A?style=for-the-badge" alt="Green">
  <img src="https://img.shields.io/badge/Raspberry-E70052?style=for-the-badge" alt="Raspberry">
  <img src="https://img.shields.io/badge/Blue-0B9CDA?style=for-the-badge" alt="Blue">
</p>

- Four main colours, each with a matching logo and icon.
- Light, dark or automatic theme (Windows' own).
- French, Spanish, Catalan and English.
- Icon next to the clock: card with throughput and continuous ping that you can pin anywhere, optional hidden start with Windows.

## 🧰 Features

| Tab | What it does |
|---|---|
| **Dashboard** | Full analysis at startup and on demand, automatic light analysis (from 15 s to 1 h) and on every network change |
| **Diagnostics** | Guided connection test, MTU (with the effective MTU and the command to set it), time, proxy, security, traceroute |
| **Quality tests** | Throughput (Fast.com, Cloudflare or LibreSpeed), load test with a scale based on the connection type, test history |
| **Services** | Availability of common online services (mail, storage, video calls…), to watch or down |
| **Wi-Fi** | Visible access points, signal, channel usage and recommended channels, Wi-Fi adapter activation |
| **Printers** | Installed printers (virtual ones optional), print queue, spooler restart |
| **Useful links** | Online test pages, satellite and outage tracking, plans by country |
| **Tools** | SSH / Telnet connection, vendor of a MAC address, site equipment, password generator |
| **Network scan** | Local network devices: name, MAC, vendor, type (including connected devices), ports, tracking of new devices; optional online lookup of unknown vendors |
| **Repair** | Flush the DNS cache, renew the IP address, reset Winsock and TCP/IP, restart the network adapter |
| **Passwords** | Default access credentials of equipment (address, user, password), filterable by brand or model |

- **Connection profiles**: latency, jitter and loss thresholds per link type, including a custom profile.
- **All tables**: copy a cell (Ctrl+C), a row, the whole table, or just a command.
- **Configuration**: export and import (.json file), shared with version 2.4.
- **Version history**: page in the theme colours.

### 🧩 Modules

`.dll` files placed in the `Modules` folder. A missing module appears neither in the tabs nor in the Options.

| Module | Content |
|---|---|
| **VSAT pointing** | Satellite, antenna position (city, coordinates, saved sites), WMM2025 magnetic declination, true and magnetic azimuth, elevation, LNB skew, compass |
| **Looking Glass** | Internet routes seen from outside: prefix and origin (RIPEstat), AS paths per collector, public looking glasses |
| **Terminal** (expert mode) | Built-in PowerShell terminal, as administrator or with the signed-in user's account, command cheat sheet |
| **Servers** (expert mode) | Temporary TFTP, FTP, SFTP/SCP servers and SNMP trap receiver (limited duration, firewall limited to the local network); SNMP, SCP, TFTP and SFTP clients |

## 📦 Getting the tool

Stable versions are published in the **[Network-Tools-Releases Releases](https://github.com/Yeroushalaim/Network-Tools-Releases/releases/latest)**:

- **`Network Tools_vX.Y.Z_Setup.exe`**: installs the tool in `C:\Program Files\Network Tools`, with a shortcut in the Start menu and on the Desktop. Running the Setup of a newer version updates it and keeps the settings. Uninstall from Settings › Apps.
- **`Network Tools_vX.Y.Z.zip`**: portable version. Unzip, then run `Network-Tools.exe` (self-contained, no .NET installation needed), with its languages and the `Modules` folder.

The exe is not signed: on first launch, Windows may show "Windows protected your PC"; click "More info" then "Run anyway".

**Version 2.4**: latest version 2.4.32 (PowerShell and Windows Forms), published as the `2.4.32` Release of the private repository (ZIP, restricted access). It only receives fixes. Unzip, copy the `Network Tools` folder to `C:\Program Files`, then run `Network-Tools.lnk` (the shortcut points to that folder).

Settings, logs and reports are in `C:\ProgramData\Network Tools`, shared by all versions.

## 🛠 For developers

| Folder | Content |
|---|---|
| `src/NetworkTools.Core` | Shared core: paths, settings, log, languages, palette, module contract. No user interface: it will also serve the web version. |
| `src/NetworkTools.Reseau` | Network measurements in C#: adapters, IP, DNS, Wi-Fi, VPN, Internet, latency, throughput, load test, scan, VLAN, profiles, and the Dashboard analysis. |
| `src/NetworkTools.Interface` | Shared user interface (WPF, Material Design): theme, buttons, cards, fields, tables, icons, charts. Shared by the application and the modules. |
| `src/NetworkTools.App` | WPF application: windows, tabs, Options, notification area, module loader. |
| `src/NetworkTools.Module.Vsat` | VSAT pointing module. |
| `src/NetworkTools.Module.LookingGlass` | Looking Glass module. |
| `src/NetworkTools.Module.Terminal` | Terminal module (expert mode). |
| `src/NetworkTools.Module.Serveurs` | Servers module (expert mode). |
| `installeur` | Inno Setup script for the installer (Setup.exe). |
| `tests/NetworkTools.Tests` | Automated tests: network ranges, profile thresholds, connection type detection, pointing calculations. |
| `.github/workflows` | Automated build: translations checked, tests, single self-contained exe with its modules, installer; Release published for every stable version pushed to `main`. |

Branches: `main` (stable version), `3.0.x` (fixes), `3.1.0-betaN` (new features).

Build on your own computer, with the .NET 10 SDK:

```
dotnet publish src/NetworkTools.App/NetworkTools.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o publie
```
## 📌 Dashboard

<img width="1613" height="809" alt="image" src="https://github.com/user-attachments/assets/77b9acb8-afbe-465d-8d76-e6a5e9ccaf97" />

## 📌 Examples of other tabs

<img width="1621" height="805" alt="image" src="https://github.com/user-attachments/assets/90ea7a42-703e-4c74-82e9-e6d1c608020a" />

<img width="1624" height="810" alt="image" src="https://github.com/user-attachments/assets/4ae5489a-6e62-4f69-8ada-1de17fecad09" />

<img width="1625" height="808" alt="image" src="https://github.com/user-attachments/assets/a50ba543-033d-4444-802b-7dad93d7bed4" />

<img width="1621" height="821" alt="image" src="https://github.com/user-attachments/assets/5ec6667d-538f-4c6d-86a5-5e53ee1bf3eb" />

<img width="1621" height="814" alt="image" src="https://github.com/user-attachments/assets/e2da7b7e-5271-48c3-aafb-1490df9753af" />

<img width="1622" height="805" alt="image" src="https://github.com/user-attachments/assets/11739361-61ff-4750-9baf-22ecd0d2ef78" />

<img width="1621" height="810" alt="image" src="https://github.com/user-attachments/assets/ccfcb1d0-55e2-4818-934e-5af94e7750b0" />

<img width="1621" height="810" alt="image" src="https://github.com/user-attachments/assets/cd84297b-ae5b-41b5-aac6-35657fa8e96f" />

<img width="1621" height="807" alt="image" src="https://github.com/user-attachments/assets/74f9ff47-d86d-45a9-b9c5-a548df4b3b0d" />

<img width="1624" height="812" alt="image" src="https://github.com/user-attachments/assets/daf00d4c-762a-4398-b0fd-5aace17f9b6f" />

<img width="862" height="687" alt="image" src="https://github.com/user-attachments/assets/c962fb88-624d-4c18-a392-3ef7a0b53e96" />

## ⚖ Licence

Network Tools is released under **License v2**: all rights reserved, free for any non-commercial use (individuals, associations, NGOs), downloads only from the official source (no redistribution), mandatory attribution ("Network Tools — Yerou"), no modification or resale without written consent, appropriate use only (your own devices and networks), and text and data mining and AI training are reserved. See [LICENSE](LICENSE). Also in [Français](docs/LICENSE.fr.md) · [Español](docs/LICENSE.es.md) · [Català](docs/LICENSE.ca.md).

## ⚖ Sources and licences

Network Tools uses these external services and data, in line with their terms:
- **IPinfo** (public IP, provider, city) — IP address data powered by IPinfo.
- **CelesTrak** (satellite orbits and status) — usage policy respected: the same page at most once per hour, downloads stopped on any error.
- **OpenStreetMap / Nominatim** (place search) — data © OpenStreetMap contributors, ODbL; at most one request per second.
- **RIPEstat** (Looking Glass), **macvendors.com** (optional), **Cloudflare Speed Test**, RSS feeds of the scrolling bar.
- Built in: **SGP.NET** (MIT), **Material Design In XAML Toolkit** (MIT), **.NET** (MIT), **Unicode CLDR** (Unicode License V3), **Natural Earth** and **NOAA WMM2025** (public domain), IEEE OUI listing.

Full list and licence notices: [docs/THIRD-PARTY-NOTICES.md](docs/THIRD-PARTY-NOTICES.md). In the tool: Options › Version › Sources and licences.

## 🔥 Phénix

The version name comes from Phénix (Phoenix), Sparky's heir. He has taken up the torch, quite literally, to watch over your connection day and night. Outages, packet loss, sulky DNS: everything turns to ashes, except your ping. [Read his story](https://www.alejandro-nicolas.fr)

## ☕ Support

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
