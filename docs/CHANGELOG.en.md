<p align="center"><a href="CHANGELOG.md">Français</a> · <a href="CHANGELOG.es.md">Español</a> · <a href="CHANGELOG.ca.md">Català</a> · <b>English</b></p>

# Network Tools — Version history

Contact: admin-network-tools@alejandro-nicolas.fr

## 4.10.0 “Sparky” — 02/01/2027

- Options › Updates: a single block for the tool and its modules, with the time of the last check and a single button, “Update all” or “Restart now”. A single option, “Install updates automatically”, replaces the previous two; the tool always asks for your consent before closing.
- Icon next to the clock: the right-click menu now has the colours of the tool and rounded corners. New entries: analyze now, copy my public IP, pin the card, check for updates, options.
- New category Options › Tabs: each page of the Tools group and each module can be shown or hidden. The pages of the Home group, Traffic included, are always shown.
- Tools group in a new order: Network scan, Passwords, Tools, Useful links, Repair.

## 4.9.0 “Sparky” — 01/01/2027

- Icon next to the clock: the information card can be pinned. It then stays displayed, can be moved with the mouse and returns to its place the next time the tool opens. Right-click the card to move it back near the clock or open the tool.
- New option “Information card near the clock” (Options › Appearance). When off, the Windows tooltip gives the name of the tool and its version.
- The small empty rectangle shown by Windows when hovering over the icon displays the name of the tool again.
- Desktop and Start menu shortcuts: if the tool is already open, its window is shown, without another Windows authorization.
- Options › Modules: a module's buttons fit on a single line, as icons with tooltips; “Install” and “Uninstall” keep their text.
- “Detach the tab” becomes “Detach the module”.

## 4.8.0 “Sparky” — 27/12/2026

- Display size (Options › Appearance): Auto, 100, 90, 80 or 70%. In Auto, the tool gets smaller by itself when the screen is too small (for example a 1920 × 1080 laptop set to 175%), and the text stays sharp. Nothing changes when everything fits on the screen.
- Color, light or dark theme, additional themes, logo and animation: applied right away, without closing the tool or the Options. A running test or download continues.
- Language, layout and title bar: the Options reopen by themselves in the same place.
- “Hide the Windows title bar” is now in Options › Appearance.
- Torrent, Vulnerabilities and VSAT Pointing modules: small windows placed correctly when the tool is reduced.

## 4.7.1 “Sparky” — 27/12/2026

- Torrent module 1.3.1: in the “Trackers” tile, a line separates the filters from the servers, and a “Servers” row folds or unfolds their list. When folded, the chosen server stays visible.
- Torrent module: the text below the tile no longer exceeds its width, and a sentence in the settings is aligned.
- Modules: up to three modules at the top (side menu) or pinned as tabs, instead of two.

## 4.7.0 “Sparky” — 27/12/2026

- Torrent module 1.3.0: new “Trackers” tile below the filters. It shows each tracker, its number of torrents and whether it answers. A click keeps only its torrents, on top of the filter above. The same arrow folds both tiles.
- Torrent module: a torrent with several files moved to another folder is always found when the tool is reopened; before, its folder was sometimes wrong.

## 4.6.0 “Sparky” — 26/12/2026

- Torrent module 1.2.0: open magnet links and .torrent files from Chrome, Edge or File Explorer (module settings, option to turn on). Nothing is added without your confirmation, and your default app only changes if you change it in Windows.
- Question about online services: “Accept” and “Refuse” do not respond during the first second, so that an accidental click does not count as consent; the log records how the answer was given.

## 4.5.1 “Sparky” — 26/12/2026

- Tables: the colour bar on the left of each row (green, yellow, red, grey) is visible again, without shifting the rows.
- Options window: page detached from the edges, larger help texts and switches, texts and buttons aligned.
- Options › Updates: the new version number is no longer repeated next to the “Install” button.

## 4.5.0 “Sparky” — 26/12/2026

- Torrent module 1.1.0: filters on the left with their number of torrents, coloured statuses, actions on several rows at once, Start and Pause filled when the action is possible.
- Torrent, right-click: move, rename, download in order, speed limits, trackers, look for more peers, check the files, copy the name or info hash, export the .torrent file.
- Torrent: small monitor window always visible, button to open the module in its own window, running downloads shown when hovering the icon near the clock.
- Torrent: a .torrent file can be dropped into the tool even when it runs as administrator; “Also delete the downloaded files” check box when removing; opening no longer blocks the tool.
- Scrolling bar: same speed on every tab, whatever the display rate of the screen (60, 120 or 240 Hz).
- Icon near the clock: grey outline, closes immediately, paused measurements not shown.
- Aluminium theme in Segoe UI (Themes 1.1.6).
- Tool opening: modules read at the same time instead of one after another.
- Tables: a right-click selects the row or keeps the rows already selected.

## 4.4.13 “Sparky” — 26/12/2026

- Screen too small (for example a 1920 × 1080 laptop set to 175%): no window is larger than the free space, excluding the taskbar. If space is short, the content scrolls and the bottom buttons stay visible; the side menu switches to icons without changing your choice.
- Nothing changes when everything fits on the screen.
- Scrolling bar: correct speed right from opening, even when startup is busy.

## 4.4.12 “Sparky” — 26/12/2026

- Sharper text in Options, messages, tooltips and modules opened in a window; text and cards aligned to the screen's pixels.
- Dashboard tiles: letters without colored fringes, titles very slightly smaller.
- Scrolling bar: it no longer speeds up to catch up on a missed frame.
- Matrix and Green Code themes: the character rain is much lighter to display.

## 4.4.11 “Sparky” — 26/12/2026

- Scrolling bar: the text stays sharp while moving and no longer seems to vibrate; speeds are slightly adjusted to suit the screen.
- Options window: “Minimize” button removed.
- “© 2026-2036 Yerou” at the bottom of the window and in the pages created by the tool (Terminal 1.1.7).

## 4.4.10 « Sparky » — 25/12/2026

- Dashboard: “Live traffic” and “Continuous ping” only redraw what changes; the small stutter of the scrolling bar, about once a second, is reduced.
- The tool closes faster: the Servers module no longer looks for firewall rules to remove when no server was started (Servers 1.1.14).

## 4.4.9 “Sparky” — 25/12/2026

- Smoother dashboard: “Live throughput” is much lighter to display and follows the screen's pace; the scrolling bar and tooltips are no longer slowed down.
- “Live throughput” turned off with its switch: the animation really stops.

## 4.4.8 “Sparky” — 25/12/2026

- Scrolling bar: the text no longer moves in one-pixel jumps.
- Icon near the clock: the hover window appears at once, with smaller text and without the Windows title box.
- After an update, the tool no longer restarts by itself for the modules: they are used the next time it opens (unless an installed module cannot load).
- Faster restart; opening time written to the log.

## 4.4.7 “Sparky” — 25/12/2026

- Dashboard: a network adapter no longer appears several times (“QoS Packet Scheduler”, “WFP…”): these internal Windows filters are ignored everywhere, including in the Options.
- Scrolling bar: smooth, steady movement.
- Options › Updates: the search runs as soon as the page opens, so it is no longer empty; the installed version number is shown and the “Update the modules” button is on the right.
- New option “Automatic update” (off by default): the new version is downloaded as soon as it is found; installing always asks for confirmation.
- Gaming module 1.0.26: traffic is no longer counted several times.

## 4.4.6 “Sparky” — 24/12/2026

- Left menu: the “Network” group is now called “Home”, with a house icon.

## 4.4.5 “Sparky” — 24/12/2026

- Header: the icon that signals an update is aligned with the version number again.

## 4.4.4 “Sparky” — 24/12/2026

- Options › Updates: modules have their own line, with their status and an “Update the modules” button; they update without the tool.
- New option “Update the modules automatically” (off by default): downloaded during the search, used at the next start.
- New option “Receive beta versions” (off by default): betas of the tool and of the modules; a newer stable version is still offered.

## 4.4.3.0 “Phénix” (Microsoft Store) — 23/12/2026

- No visible change: updates come from the Store. Number aligned with Sparky 4.4.3.

## 4.4.3 “Sparky” — 23/12/2026

- Options › Updates: the status and the download progress are shown next to the buttons.
- Update: the tool asks for your agreement once the file is downloaded and verified, before closing. If you answer No, it stays open and the file is kept until it closes.
- The installer is now visible during the update, in the language of the tool.
- Installer: the “Create a Start menu shortcut” and “Create a desktop shortcut” boxes keep your choice for later updates; unticking a box removes the shortcut.

## 4.4.2.0 “Phénix” (Microsoft Store) — 23/12/2026

- Same change as Sparky 4.4.2.

## 4.4.2 “Sparky” — 23/12/2026

- Left menu: group titles in the theme colour, with an icon and the arrow right after; pages indented behind a vertical line.

## 4.4.1.0 “Phénix” (Microsoft Store) — 23/12/2026

- Same changes as Sparky 4.4.1.

## 4.4.1 “Sparky” — 23/12/2026

- Search: rounded field with a magnifier and the text inside, and a cross to clear it, in the left menu and on the dashboard. Ctrl + F puts the cursor in it from any page.
- Left menu: click a group title (Network, Tools, Modules) to collapse or expand it; the state is kept. When collapsed, it shows the total of its alerts; opening one of its pages expands it.
- Left menu: the arrow that collapses the menu is visible again in the dark theme.
- Damaged settings: once recovered, the file is repaired right away.

## 4.4.0.0 “Phénix” (Microsoft Store) — 23/12/2026

- Online services: your consent is requested before anything is sent, as in Sparky 4.4.0.
- Gaming mode: the tool no longer changes Windows notifications; buttons open Settings instead. Windows game settings that belong to your account are marked “set it in Windows Settings”.
- Includes the changes of Sparky 4.2.2 to 4.3.1: full backup, IPv6, Monitoring module, Material Design 5.4, reviewed translations.

## 4.4.0 “Sparky” — 23/12/2026

- Online services: the tool asks for your consent before contacting any external service (public IP address, speed, news, maps, updates…). The list shows who receives what and when. With no answer or a refusal, nothing is sent and local features still work.
- Options › Data: “Online services” switch to give or withdraw consent at any time, and “Show the list”.
- Dashboard, “tabs” layout: “Search…” field on the right, before “Connection OK” (pages, modules, tools, settings). “wifi” also finds “Wi-Fi”.
- Privacy policy completed: every service contacted is listed.
- Modules Connections 1.3.6, DNS/WHOIS 1.0.6, Gaming 1.0.25, Firewall 1.0.13, VSAT pointing 1.0.9, Satellites 1.4.8, Monitoring 1.0.1, Tor 1.0.19, Traceroute 1.2.1 and Vulnerabilities 1.0.14 respect this consent (base 3.10).

## 4.3.1 “Sparky” — 22/12/2026

- Updates: the “Install” button always reads the latest list again; a list found earlier could be out of date and make the modules fail.
- Updates: automatic check every 6 hours instead of once a day.
- Options › Updates: the list is shown below the buttons, at full width.

## 4.3.0 “Sparky” — 22/12/2026

- New Monitoring module: websites, servers and devices tested continuously (ping, port, web page), even with the tool minimized. Alert on outage and on recovery, availability over 24 h, 7 and 30 days, certificate expiry, exportable history.
- New Torrent module: .torrent files and magnet links, file selection, speed limits, sharing stops at the chosen ratio. By default, traffic only goes through the VPN and stops if it drops.
- Full backup (Options › Data): settings, services, SSH hosts, histories and monitoring in a single file, without any password; restore on the same PC or another one.
- One-step update: after the tool is updated, the modules that were waiting for it follow by themselves.
- IPv6: step in the connection test, full diagnosis, IPv6 addresses of the devices in the Network scan, IPv4 or IPv6 choice in Traceroute.
- Interface: Material Design 5.4. All modules are rebuilt (base 3.9) and updated with the tool.

## 4.2.2 “Sparky” — 22/12/2026

- Translations: English, Spanish and Catalan reviewed. Spanish and Catalan now address you the same way everywhere, and quotation marks and punctuation follow each language's usage.
- Ticker: a feed that is temporarily unreachable (Zataz) keeps its latest headlines instead of disappearing.
- WebView2 updated (built-in browser of the Tor module).
- Modules Gaming 1.0.23, Shares 1.0.8, Routers 1.0.7 and Tor 1.0.17.

## 4.2.1 “Sparky” — 22/12/2026

- Menu: number perfectly centered in its circle.
- Scheduled tasks: also prepared for the Microsoft Store version (standard rights, stable path).

## 4.2.0.0 “Phénix” (Microsoft Store) — 22/12/2026

- Brings the improvements of Sparky 4.0.4 to 4.2.1: .NET 10 engine supported until November 2028, settings written without risk of loss, checked repairs, more accurate network adapters and scan, exact upload speed, single instance, “Auto” theme that follows Windows, completed translations.
- Included modules up to date; the scheduled vulnerability scan works without administrator rights.
- Gaming mode, Tor and updates: Store-specific behavior unchanged (nothing is downloaded, Windows Update is never disabled).

## 4.2.0 “Sparky” — 22/12/2026

- Move to .NET 10, supported by Microsoft until November 2028: the tool again ships with an engine that receives security fixes (.NET 8 has received none since 10 November 2026).
- All modules are rebuilt with .NET 10 and need 4.2.0 or later (core 3.8). Update the tool first, then the modules: modules already installed keep working in the meantime.
- Microsoft libraries (System.Management, ProtectedData) in version 10; no known vulnerability in the libraries used.

## 4.0.5 “Sparky” — 21/12/2026

- Only one tool open at a time: opening it again shows the window that is already open.
- Menu: number centered in its circle and clear tooltip (“1 problem found: Gateway”, “3 traffic alerts”).
- “Auto” theme: the tool follows Windows switching to light or dark without being reopened.
- Updates: “up to date” is no longer shown when GitHub did not answer; settings saved when Windows shuts down.
- Copied passwords: kept out of the clipboard history (Windows + V) and of the synced clipboard.
- Links and browsers open with the user's standard rights, no longer as administrator.
- Services: eight tests at a time; a server in error (5xx) is “to watch”, no longer green.
- Wi-Fi: security read in all Windows languages; a protected network is no longer reported as “open”.
- Main adapter: removing the choice restores the automatic Windows priority; IPv6 follows the same choice.
- Diagnostics: in automatic mode, the thresholds of the detected connection type are used.
- VPN switch: the window no longer freezes. Memory: no more leak when changing theme, traffic of closed applications forgotten after one hour.
- Application signature: a file in the Windows folder is no longer considered signed without a check.
- Ticker: read again every 30 minutes, without duplicates; logs older than 90 days deleted.
- Translations: module names and descriptions, advice, messages and units (MB, GB) in English, Spanish and Catalan; same word, same translation everywhere.
- Modules: Tor 1.0.15 (browsing profiles deleted, browser identity up to date), SSL/TLS 1.1.2 (revocation checked), Terminal 1.1.4 (command arguments never written to the log), DNS/WHOIS 1.0.3 (system servers read again for each query), Traceroute 1.1.2 (stops when the theme changes), Vulnerabilities 1.0.11 (double NAT and CGNAT recognized), Connections 1.3.3, Gaming 1.0.21, Firewall 1.0.10, Shares 1.0.6, Routers 1.0.5, Satellites 1.4.5, Servers 1.1.11.
- Core 3.7: these modules need 4.0.5 or later.

## 4.0.4 “Sparky” — 21/12/2026

- Security: the data folder (C:\ProgramData\Network Tools) can now only be changed by administrators, except for the reports; Windows programs are started by their full path; the Setup of an update is checked again just before it runs.
- Settings: safe writing (never a half-written file); an unreadable file is kept aside and the last readable settings are used.
- Repair: “Forget and rejoin the Wi-Fi” checks each step and keeps the profile if it could not be restored; each repair now reports a failure when Windows refuses it.
- Network adapters: a “Realtek” or “2.5GbE” adapter is no longer taken for a mobile adapter; “PCI Express” is no longer taken for ExpressVPN.
- Network scan: devices that do not answer ping are found too; an HP PC is no longer listed as a printer.
- Upload speed: measured while sending, so also right on a slow line; an upload refused by the server is no longer counted.
- Start with Windows: also works on battery, without stopping after 72 hours.
- Uninstall: Windows is put back as it was (firewall, Windows Update, scheduled tasks in all languages).
- Tor module 1.0.14: Tor Project signature checked before installing; kill-switch: the firewall backup is only deleted once everything is restored.
- Gaming module 1.0.20: the state of Windows is saved before each change; Windows Update can no longer stay disabled after a sudden stop; service state read in all Windows languages.
- Vulnerabilities module 1.0.10: the scheduled scan really starts the tool (administrator rights), hidden in the notification area, and also runs when the tool stays open.
- Core 3.6: these modules, and Terminal 1.1.3, Servers 1.1.10, Firewall 1.0.9 and Shares 1.0.5, need 4.0.4 or later.

## 4.0.3 “Sparky” — 20/12/2026

- Brings the shared improvements of 4.1.0.0 (Microsoft Store); the GitHub version still starts as administrator.
- New installation: first start in the Windows language (English if it is not offered); a choice made in the Options is never changed.
- Reopen on the last tab at startup (Options › Startup and access, on by default); new order of the Options sections.
- Tables: right-click only offers the actions possible for the line, each with its icon; site, domain and e-mail lists without a header line.
- Windows without a title bar: no more double frame.
- Core 3.5: the Gaming 1.0.19, Firewall 1.0.8, Shares 1.0.4, Servers 1.1.9, Terminal 1.1.2, Tor 1.0.13 and Vulnerabilities 1.0.9 modules need 4.0.3 or later.
- Vulnerabilities module: “Apply the fix” and “Copy the command” also in Priority actions; winget updates followed in a small progress window; PC, Local network, Exposure, Sites and Domains tabs up to date after a Dashboard scan.
- Servers module: switch the network between Public and Private.
- Terminal module: two-line prompt.
- Tor module: relay countries, circuit map and country choice also with the tor.exe of Tor Browser (GeoIP files).
- Licences and acknowledgements completed: Microsoft WebView2, flag-icons, Microsoft.Xaml.Behaviors, winget.

## 4.1.0.0 “Phénix” (Microsoft Store) — 20/12/2026

- Microsoft Store version: the tool opens without administrator rights (no more User Account Control prompt at startup). An action that changes the system (repair, network adapters, firewall, modules…) asks for Windows consent when you click it; “Restart as administrator” for per-application traffic and the firewall; “Administrator” badge next to the version when the tool was restarted that way.
- Version number of its own for the Store version (4.1.0.0); the GitHub version keeps its own.
- First start in the Windows language (English if it is not offered); a choice made in the Options is never changed.
- Reopen on the last tab at startup (Options › Startup and access, on by default); new order of the Options sections.
- Modules (Store version): enabled immediately, without restart; “Enable all” and “Disable all”; a single “Restart now” banner after disabling.
- Tables: right-click only offers the actions possible for the line, each with its icon.
- Vulnerabilities module: “Apply the fix” and “Copy the command” also in Priority actions; winget updates followed in a small progress window; site and domain lists without a header.
- Servers module: Public / Private switch for the network of the listening adapter.
- Terminal module: shorter input line, session and folder on a line above; “Logged-on user” session fixed in the Store version.
- Tor module (Store version): connection fixed (Tor could not find its configuration file).

## 4.0.2 “Sparky” — 19/12/2026

- GitHub version: named “Sparky”, with Sparky's description. The Microsoft Store version keeps the name “Phénix”.
- Setup: product name “Sparky”.

## 4.0.1 “Phénix” — 19/12/2026

- Options › Version reorganized in three blocks: identity (version, installed, portable or Microsoft Store edition, build, “His story” link), information (history, sources and licences, new Privacy button) and contact and support (Contact, Buy me a coffee; QR code outside the Store version).
- Servers module 1.1.8: two build warnings fixed.

## 4.0.0 “Phénix” — 19/12/2026

- New version name: Phénix (Phoenix), Sparky's heir.
- Attached modules: no more limit of 8 in the side menu and in the drop-down “Modules” tab (3 at most as separate tabs).
- Microsoft Store version (MSIX package): modules included in the package and disabled by default (enable them in Options › Modules), updates through the Store, start with Windows set in Settings › Apps › Startup, desktop shortcut with the tool's icon, no Start menu option, real data folder shown in Options › Data; no QR code (the Buy me a coffee button stays).
- Gaming module 1.0.18 (Store version): Windows Update is no longer paused by the tool; banner at the bottom of the Gaming Mode tab with an “Open Windows Update” button.
- Tor module 1.0.12 (Store version): Tor is no longer downloaded; the installed Tor Browser is detected (or its folder set in the module settings), otherwise a window explains it.

## 3.8.5 “Sparky” — 19/12/2026

- Icon next to the clock: the bubble appears after a short hover (the icon stays easy to grab) and shows at the far right, above the clock; speeds with icons (download in blue, upload in green), ping in colour (green, yellow, red by latency), Gaming Mode ON in green and OFF in red.
- Options: window slightly taller when opened; Options › Version shows “Microsoft Store” for the Store version.
- Firewall module 1.0.7: Firewall profiles, “Result” and the grade in a small coloured tile, right of the button row.

## 3.8.4 “Sparky” — 18/12/2026

- Microsoft Store version (MSIX): data in the user's folder (%LOCALAPPDATA%\Network Tools); the version installed with the Setup is unchanged.

## 3.8.3 “Sparky” — 18/12/2026

- Icon near the clock: the bubble shows higher, without a title (the small Windows box shows “Network Tools” below it); speeds, ping and Gaming Mode easy to read.
- Quality tests › Load test: Waveform aligned to the right again.
- Gaming module 1.0.17: Windows Update blocked during Gaming Mode even when clicking “Check for updates” (Windows Update access suspended in Settings, service disabled again if restarted); everything restored on stop.
- Firewall module 1.0.6: HTML report, letter in a coloured badge, result row vertically centred.

## 3.8.2 “Sparky” — 18/12/2026

- Icon near the clock: on hover, a simple bubble in the theme colours (no window or title bar); speeds and ping large and bold.
- Taskbar: the tool icon no longer disappears.
- Quality tests › Load test: Waveform right after Stop; smaller minimum window width.
- Gaming module 1.0.16: during Gaming Mode, the Windows Update service is disabled (a search can no longer restart it), then restored on stop.
- Firewall module 1.0.5: HTML report, “Result” before the letter, vertically aligned; summary centred.

## 3.8.1 “Sparky” — 18/12/2026

- Icon near the clock: on hover, a card in the theme colours (Gaming Mode On in green).
- Options › Data: “Anonymize exports” (PC name, account, Wi-Fi, end of MAC addresses and public IPs replaced in Scan, Traffic, load test, Firewall and Gaming reports).
- Window: minimum width that keeps the Diagnostic buttons and the Quality tests › Commands and Load test rows on one line; Commands: 2nd row aligned with the Ping button.
- Gaming module 1.0.15: Windows Update really paused during Gaming Mode (Windows pause, lifted on stop); no more UI freeze during monitoring.
- Firewall module 1.0.4: risky port linked to the right rule (Wi-Fi Direct rules no longer count); history without empty rows (network profile, setting and value readable); log written only when the rule count changes.
- Tor module 1.0.11: .onion shortcuts: SecureDrop before the news sites, BBC Mundo (ES), Mediapart (FR) and The New York Times added, ProPublica and Debian removed.

## 3.8.0 “Sparky” — 18/12/2026

- Icon near the clock: on hover, “Gaming Mode: On/Off” replaces the application using the most bandwidth; right-click › Gaming Mode to turn it on or off (Gaming module 1.0.14 installed).
- Traffic: game mode removed from the tab (it is controlled from the Gaming module).
- Gaming module 1.0.14: the “In game” tab becomes “Gaming Mode”; when started from the icon, it reuses the last server and settings.

## 3.7.9 “Sparky” — 13/12/2026

- Installer: “License agreement” page (License v2) before installation, in the chosen language.
- License v2: the contact is under Options › Version.

## 3.7.8 “Sparky” — 13/12/2026

- Status bar: each page keeps its own message (the scan result no longer stays shown elsewhere).

## 3.7.7 “Sparky” — 13/12/2026

- Network scan: routers, access points and powerline adapters recognised (vendor and model), even with a shared USB drive.
- Notification area icon recreated when the taskbar starts (it disappeared at session start).
- Network drives: new attempts after 30 s and 2 min at session start.
- Log: sleep is no longer counted as slowness.

## 3.7.6 “Sparky” — 12/12/2026

- Tables: natural sorting (IP addresses in order, numbers by value, empty cells last), including the network scan.
- Live throughput, Flames: taller, slimmer tongues that flicker up and down; base above the bar.

## 3.7.5 “Sparky” — 12/12/2026

- Live throughput, Flames: real flickering tongues of fire in gradients, glow at the base, sparks; natural fire by default.
- Live throughput, Explosions: bigger, streaking fragments, central flash.

## 3.7.4 “Sparky” — 12/12/2026

- Update icon aligned with the version text; a click opens Options › Updates.
- Options › Updates: “Install version” button when an update is available.

## 3.7.3 “Sparky” — 12/12/2026

- Live throughput, Flames and Explosions: logarithmic scale, the gap between download and upload shows; nothing moves without traffic; real tongues of fire.
- Latency · Jitter · Loss tile: “min 9 ms / max 9 ms”.

## 3.7.2 “Sparky” — 12/12/2026

- Services: Cancel and Save go back to the service list.
- Modules in alphabetical order: Options › Modules, tabs, Modules menu and left menu (pinned ones stay first).

## 3.7.1 “Sparky” — 12/12/2026

- Expert mode removed: everything is always visible; Network scan, Repair and Passwords keep their place, the Servers module joins the other modules.
- Update: no more pop-up; a small icon blinks to the right of the version, a click opens the update.
- Tools: new Wake-on-LAN tile (wake-up by MAC address, known devices, ping check); “Folders and documents” and “Contact” tiles removed; last row of tiles across the whole width.
- Options: Reports button in Data and configuration; Contact button in Version.
- Left menu: banner across the whole width; search in the whole tool (pages, modules, tiles, Options settings, content of opened pages), a click opens the place.
- Fix: settings sometimes not saved when two parts of the tool saved them at the same time.

## 3.7.0 “Sparky” — 12/12/2026

- New layout to choose (Options › Appearance › Layout): tabs at the top, or a left menu.
- Left menu: entries grouped (Network, Tools, Modules, Expert mode) with icons, active entry highlighted, search, collapse to icons only (arrow at the top), right-click on a module (window, detach, put at the top).
- Badges: number of red tiles on the Dashboard, number of traffic alerts (when enabled).

## 3.6.5 “Sparky” — 12/12/2026

- Texts vertically centred in every single-line field (text boxes, passwords, lists), tool and modules.
- Password eye: fixed place on the right of the field; the shown password looks the same as the hidden one (no more red line).
- Servers module 1.1.5: Connect / Disconnect filled when the action is available; folders, links and files distinct (icon, colour, folders first); links (etc, home…) open like folders.
- Gaming module 1.0.11: rounded tiles and small centred grip to set the height, like the other tabs.

## 3.6.4 “Sparky” — 12/12/2026

- Scrolling banner: it scrolls again (frozen in 3.6.3).
- Eye on the right of every password field (tool and modules): show or hide the password; hidden again when leaving the field.
- Traffic tab: every tile fits in the visible area (the last one went below the window, with no end or rounded corners).
- Texts vertically centred in buttons whose text changes (Game mode, Combine / Split, Block, selected application) and in lists.
- Tools › Passwords: external links removed (Proton, LastPass, dCode, Weakpass), the generator remains.
- Pinned modules: the pin acts on release (the banner link underneath no longer opens).
- Log: exact name of the tasks blocking the display; an open window is no longer counted as slowness.
- Satellites module 1.4.4: orbits read off the interface thread (no more freeze while loading Starlink).
- Servers module 1.1.4: in SCP, remote folder listing (through SFTP, otherwise ls over SSH), navigation, new folder, rename and delete; messages across the whole pane.

## 3.6.3 “Sparky” — 12/12/2026

- Traffic tab, Detail: Connections and Destinations show again (they stayed empty in 3.6.2); “Open map” at the height of the sections, the line no longer moves.
- Traffic charts: Download and Upload titles centred above, figures centred below, curves smoothed over 3 s; the selected application is shown in the title, ✕ (or another double-click on its line) goes back to all applications; state and signature aligned right.
- Modules: with the Modules tab, up to two modules can be pinned as normal tabs, right after Modules (pin or right-click).
- Smoothness: lighter charts (fixed part drawn once, no more points than pixels), scrolling banner synced with the display, tasks blocking the display written to the log.
- Satellites module 1.4.3: the globe shows with an animated theme (Rainbow…).

## 3.6.2 “Sparky” — 11/12/2026

- Traffic tab, connections: direction of each connection (outgoing → or incoming ←, yellow if it comes from the Internet), local address, and ↓ Received from / ↑ Sent to columns; Destinations and Network adapters also show ↓ / ↑. Fix: remote addresses are no longer taken for local ones (“Unknown” adapters).
- Destinations map: wheel zoom, drag to move, double-click for the whole view, country names, city-level points when the Connections city database is present, light blue or red (flagged address) with a legend, tooltip (place, addresses, ↓ / ↑, applications). “Open map” button on the right of the section line.
- Charts: “Combine / Split” button (download and upload in one chart or side by side); smoothed curves.
- Tiles: the whole title line collapses the tile, on press; tables updated in place (no more rebuild every second), single-line rows, tighter columns.
- Traffic alerts: off by default; switch and “Alert settings…” link in the Alerts section.
- Tools: File comparer and Folders and documents swapped, as are Wireshark and Subnet calculator.
- Options: new Traffic category (Measurement, Alerts, Daily report, Game mode, Address reputation); with alerts off, their settings are greyed out; one line per added reputation source.
- Dashboard, Live traffic: rate computed over the last 3 seconds, no more spikes with adapters that update their counters only every 2 s (USB adapters).

## 3.6.1 “Sparky” — 11/12/2026

- Traffic alerts: no more flood of notifications (an alert is identified by the application and its type, at most one notification every 30 s), no repeated alert without traffic, default threshold 500 MB per minute. Each alert type can be a notification, alerts list only, or disabled; right-click an alert to stop alerting for an application (list in Options › Network).
- Signatures: the tool no longer alerts about itself, Microsoft Store apps are recognised, tor.exe is shown “unsigned (Tor Project)” without an alert.
- Traffic tab: right after Wi-Fi; two charts side by side (Download and Upload), each collapsible to its side; tiles collapsible (click the title), adjustable height, reorderable, all remembered; the application list keeps its height and has a filter; columns no longer move; the “Application” list is filled again.
- Destinations: table of countries (flagged addresses included); the map opens in its own window (with the Connections module), which follows the title bar setting.
- Address reputation: Emerging Threats (Proofpoint, compromised addresses) as a 3rd optional source.
- Mouse-selectable text (drag, double-click, Ctrl+C) in the tables and texts of the tool and its modules.
- Wi-Fi: country of the allowed channels in brackets after the recommended channel.
- Tools › Passwords: password generator (length, uppercase, lowercase, digits, special characters, no ambiguous characters) and passphrase generator (random words in the tool's language, digit after each word, hyphen between words); the last one stays shown after closing, kept encrypted for your account.
- Acknowledgements: Proofpoint Emerging Threats.

## 3.6.0 “Sparky” — 11/12/2026

- New Traffic tab: choice of application (or all), chart over 1 min, 5 min, 1 h or the session (top 5 consumers stacked, or the application's download and upload), peak, average, total and share of the line in use (from the last speed test), and the traffic per application list with each program's signature.
- Traffic tab details: usage (today, 7 and 30 days, kept between sessions), connections (host name, country, latency and retransmissions measured by Windows), DNS names requested, destinations map, network adapters used (warning if traffic goes outside the VPN), listening ports, TCP/UDP and IPv4/IPv6 breakdown, alerts, traffic while you were away.
- Traffic tab, application actions: block or unblock in the firewall, limit upload, end the process, open the file location, see in Connections; CSV export of the period.
- Game mode: the upload of every application is limited except the allowed ones (Discord…), chosen in a small window; Windows only limits uploads. Also in the Gaming module (1.0.10, “In game” section).
- Traffic alerts (Windows notification): first connection of an application, threshold exceeded, abnormal upload, unusual traffic, unsigned application, connection to a flagged address. Address reputation: Spamhaus DROP by default, IPsum as an option (Options › Network), lists read on the PC.
- Continuous traffic measurement (usage, alerts, away), optional daily report, top consumer in the tray icon tooltip. Settings in Options › Network.
- Wi-Fi: read through the Windows API, in every language: real network scan on each refresh, BSSID shown, real RSSI of neighbours, channel width, unit on both rates. Recommended channels by country (Windows region, or country chosen in Options › Network).
- Traffic per application: application name only, rates and totals in the same units, margins for the title and bottom text (windows without the Windows title bar keep their margin).
- Options › Appearance: Traffic, Useful links, Repair and Passwords tabs can be hidden.
- Acknowledgements: The Spamhaus Project and IPsum (Miroslav Štampar).

## 3.5.7 “Sparky” — 11/12/2026

- VPN tile: switch off = the tunnel is cut (the client's services are stopped; Proton otherwise keeps them running) and the client is closed; on = services started again and client opened. The tile turns “Inactive”.
- Ticker: it scrolls again (safer start, late frames caught up, pause on hover based on the real mouse position). Zero Day Initiative: published vulnerabilities instead of upcoming ones; with no recent alert, the last 5 titles are shown with their date.
- Traffic per application: left margin.
- Dashboard: no more “VPN tunnel” tile in the first row; the VPN state is in the VPN tile.
- Update: a failing module is skipped (message in the bottom bar), the others and the tool are updated. Catalog: the Tor archive is published (404 error fixed).
- Dashboard: tile switches have a color different from the tile; in Rainbow, their color changes offset (opposite to the tile's cycle).
- Options › Updates: number of downloads of each version (installer and ZIP) and of the modules, read from GitHub on demand.

## 3.5.6 “Sparky” — 11/12/2026

- Data in English, as if the tool were in English by default: Settings.json keys and the last files (last scan, updates, pending modules) renamed automatically at first start, without losing anything. Reports, exports and scheduled tasks are named in the chosen language.
- Log (.log) in English, for the tool and its modules.
- Traffic per application: Pin button (window on top); with the Windows title bar hidden, no extra strip any more, the window buttons are in the top row.
- VPN tile: MEGAsync is no longer taken for a VPN (MEGA VPN is still recognised). Closing the client also closes its helper programs (ProtonVPN.Client for Proton), so the tunnel really goes down.
- Buttons: “Stop” is outlined while nothing runs and fills during the action.
- Multi-file modules installed from the catalog: Tor (with its built-in WebView2 browser) is back in the catalog.

## 3.5.5 “Sparky” — 11/12/2026

- New: traffic by application. The button on the Live traffic tile opens a window with each program's download and upload rate, its volumes since opening, and whether it is active or inactive (open connection without traffic). Real-time Windows measurement, like Task Manager.
- Modules: three modules can be attached as tabs (two before). New "Modules tab" mode in Options › Modules: attached modules (up to eight) are grouped in a tab that drops down vertically when the mouse hovers over it.
- Options › Modules: accordion list, only one module expanded at a time (description and actions); clicking another one closes the previous one.
- VPN tile: choose the client shown in Options › Dashboard when several are installed (Mega, Proton…); the tile updates straight away.
- Live traffic: it no longer stays empty when the chosen adapter is no longer connected (switching from Wi-Fi to Ethernet, for example); the tool falls back to the active adapter.
- Start with Windows: the switch follows the real state of the scheduled task; a task deleted by hand no longer blocks turning it off ("file not found" error).
- Scroll bars: one thin, rounded style in the theme colours throughout the tool.
- Taskbar: short "Network Tools" title, no longer cut off. The e-mail address is no longer shown at the bottom of the tool (it remains in Tools › Contact).
- Module catalogue: a second attempt if GitHub does not answer straight away.
- Data (ProgramData): folders and files renamed in English (Reports, Icons, Fonts, Settings.json, LoadTests.json, SshHosts.json…), moved automatically on first launch, with nothing lost.
- License v2: downloads only from the official source (no redistribution), mandatory attribution "Network Tools — Yerou", appropriate use (your own devices and networks), free for any non-commercial use.

## 3.5.4 “Sparky” — 05/12/2026

- Live throughput: the tool remembers your connection's maximum throughput, separately for ↓ and ↑ (speed tests and live traffic, capped by the adapter speed). Gauges and Rings are full at maximum speed and readjust immediately if it is exceeded; “Relearn” button in Options › Dashboard.
- Flames: the fire spreads over the whole half-tile at full speed and rises to the top.
- Explosions: from about one per second when browsing to about twenty per second at full speed, based on the connection maximum.

## 3.5.3 “Sparky” — 05/12/2026

- Dashboard: Live traffic and Continuous ping can take a double height, with the new button on their tiles or Options › Dashboard (Automatic by default: double height when the window is tall enough, e.g. full screen). When space is short, nothing changes.
- Scrolling bar: smooth scrolling, even full screen and on monitors above 60 Hz.
- Live throughput: new models Gauges (redesigned, graduated, with the one-minute peak), Rings, Big numbers, Heat map, Flames and Explosions, always ↓ on the left and ↑ on the right, in the theme colours (natural fire as an option for Flames). Curve and Wave are removed (old Gauges become Gauges, the others switch to Packets).

## 3.5.2 "Sparky" — 05/12/2026

- Modules: a personal theme module (such as Matrix) is loaded again; 3.5.1 silently ignored it.
- Options › Appearance: new "Personal themes" row for the themes of your personal modules, under "Additional themes".
- Theme change: windows already open (circuit map, module windows…) also get the new icon; a window with its own icon (Tor module browser) keeps it.
- Update check blocked by the firewall (Tor module kill switch): the log now says so clearly.

## 3.5.1 "Sparky" — 05/12/2026

- Sharper text everywhere: the shadows of cards, Dashboard tiles, menus and tooltips are drawn separately, under the content (they made text blurry, especially with Aluminium and small fonts).
- Selectors (Light / Dark / Auto, language, colour, sub-tabs): the active choice sits on an accent-coloured pill, with contrasted text, no shadow or bold, and a light background on hover, in every theme.
- Less bold on small text (score, printer states, infographic).
- Modules: libraries shipped with a module (for example the Tor module's WebView2) are no longer reported as "Unreadable module" at start-up; a module whose secondary type fails to load is still loaded.

## 3.5.0 "Sparky" — 04/12/2026

- Network scanner: identifies devices that do not give their name, with new options: mDNS / Bonjour (iPhone, Mac, Chromecast, printers), UPnP / SSDP (name, maker and model of TVs, speakers, cameras and routers); the Common ports option also reads the web page title and certificate name, and recognises iPhones, Google Cast and cameras.
- Matrix and Code Green themes: a white rabbit runs smoothly during the network scan, at the bottom of the page, until the scan ends (in place of the warning banner, removed).
- Scanner: listens to mDNS announcements (Xiaomi, Dyson, HomeKit devices…), Google Home name of Chromecasts and Google Nest, certificate IDs ignored, ".local" removed.
- Wi-Fi signal tile: "Signal hidden by Windows" when Windows location is off (Windows 11 24H2 and later), instead of "Not connected".
- Connection profile names translated ("Standard (unknown type)"…).
- Builds: test files kept for 7 days on GitHub.
- Log: no more false "theme not found" warning at startup with a module theme (Matrix, Code Green…); result of the scan's mDNS listening.
- Satellites: the mouse wheel zooms the globe without turning it (the axis no longer tilts).
- Satellite constellations module renamed "Satellites" (file NetworkTools.Module.Satellites.dll): delete the old NetworkTools.Module.Starlink.dll from the Modules folder if it is there.

## 3.4.1 "Sparky" — 30/11/2026

- Desktop and Start menu shortcuts: after an installation, they take the chosen theme's icon as soon as the tool starts (before: orange icon until the next theme change).
- Action buttons: while an action runs, the theme's action colour, dimmed (before: olive yellow or brown depending on the theme); unavailable buttons dimmed, in every theme.
- Sources and licences: DB-IP Lite, RDAP, WHOIS and public DNS resolvers added, plus an Acknowledgements section for all the projects and services used.
- Descriptions of the DNS/WHOIS, SSL/TLS, Connections and Traceroute ♾️ modules translated in Options › Modules.

## 3.4.0 "Sparky" — 30/11/2026

- Themes module 1.1.2 (requires 3.4): full Aluminium (grey buttons, action in blue, Close and Clear in red, links as text; underlined tabs; inset selectors; white tiles with state dot and edge; soft shadows; header without line), multicolour Rainbow icon, Green Code with phosphor-green action buttons and electric-blue, phosphor-green, electric yellow and red tiles.
- Detached tiles: the top bar only appears on mouse hover; the content uses the full height.
- The user's mapped network drives are available in the tool (Import, Export…), even though it runs as administrator.
- Live throughput: smoother character rain in full screen; the tool stays responsive.
- Question and input windows: the bottom is no longer cut off when the Windows title bar is hidden.
- Internet speed tile: unit shown for both directions ("↓ … Mb/s · ↑ … Mb/s").

## 3.3.0 "Sparky" — 30/11/2026

- Additional themes provided by a module: Options › Appearance, “Additional themes” row (“Install themes” button when no theme module is installed), “Colour animation” and “Theme logo” depending on the theme. Module removed: automatic return to the Orange colour.
- Themes module 1.0.2 (Options › Modules): Black and white (monochrome logo, black-and-white icon), Aluminium (Inter typeface), Green Code (phosphor green, dark mode enforced, character rain in Live throughput, phosphor logo of your choice) and Rainbow (animated colours offset for buttons and tiles according to their state, gradient logo).
- Theme that enforces dark mode: the Light / Dark / Auto choice in the header is replaced by the theme name, animated; it is greyed out in Options.
- Installer: “Create a Start menu shortcut” checkbox, as for the Desktop.
- Sources and licences: Network Tools licence (Licence v1) and Inter typeface (SIL OFL 1.1).
- Dashboard: the “Profile and thresholds to watch” card no longer shows “(chosen)” after a manually chosen profile.

## 3.2.0 "Sparky" — 29/11/2026

- Toggles: smaller knob, surrounded by the track colour (same toggle size).
- Diagnostics: “Sign-in page” on its own line, aligned under “MTU test”.
- Options › Version: “Meet Sparky” and “Version history” centred.
- Shortcuts: a single “Network Tools” shortcut, without version number, shared by the installer and Options › Startup and access. Unticking removes it, ticking recreates it; an update no longer recreates a removed shortcut; the old “Network Tools 3.0” is renamed; uninstalling removes the shortcuts.
- Licence: LICENSE files (French, English, Spanish, Catalan).

## 3.1.2 "Sparky" — 29/11/2026

- VSAT pointing module 1.0.5 (catalogue, 29/11): “Calculate” aligned with “Search” and “Save this place”, Google Maps level with the fields; declination field to the right of its label; more spacious cards.
- VSAT pointing module 1.0.4 (catalogue, 29/11): labels next to their field, site list as wide as the search field; minimum height without scroll bar; the Result card grows with the window and the compass ends level with the last card.
- VSAT pointing module 1.0.3 (catalogue, 29/11): search field, site list and latitude aligned; OpenStreetMap credit under the field without shifting it; minimum window 1260 × 745; compass in a proportional column, centred, never lower than the last card.
- VSAT pointing 1.0.2: the tool no longer freezes when resizing the window; compass always on the right, shrinking with the window and vertically centred on the cards.
- “© OpenStreetMap contributors” aligned under the search field (VSAT pointing, Satellite constellations 1.2.6).
- Options › Modules: “Refresh” button at the top of the list.

## 3.1.1 "Sparky" — 29/11/2026

- Sources and licences: list of external services and data with their terms in Options › Version, in the settings of the Satellites, VSAT pointing and Looking Glass modules, in the READMEs and in `THIRD-PARTY-NOTICES.md` (full licence notices). “© OpenStreetMap contributors” shown under place searches.
- Satellite constellations module 1.2.5: CelesTrak policy respected (“Refresh orbits” at most once per hour, downloads stopped on any non-200 response until restart).
- Place search (VSAT pointing 1.0.1, Satellites): at most one request per second to Nominatim, application identified with a contact address. Looking Glass 1.0.1: RIPEstat requests identified.

## 3.1.0 "Sparky" — 29/11/2026

- Dashboard: 2nd adapter depending on the computer (WWAN mobile adapter with operator and signal, otherwise Bluetooth; with an Ethernet adapter, Ethernet and Wi-Fi; grey tile if there is none). Bluetooth: Windows Bluetooth state and switch. Primary / Backup switch right after the title. Public IP tile in green once the address is obtained.
- Continuous ping: a local network target (gateway by default, or a private address with a display name, for example “Switch”) and an Internet target (8.8.8.8 by default, optional display name).
- Windows: detached Live traffic and Continuous ping with a centred 2nd line; module windows and detached tiles in the taskbar, without the Windows title bar when the option is on; minimum width calculated so nothing is cut off; rounded themed tooltips; build number in Options › Version.
- Satellite constellations module 1.2.4: approximate position from the IP address until a city is searched, CelesTrak limit (one download every 2 hours per IP address) explained with automatic retry, + / − zoom in a vertical tile.
- Options languages in the order English, French, Spanish, Catalan; README in English by default on GitHub.
- Update from the tool: checks GitHub for the latest version at startup and on demand (Options › Updates), verified download (SHA-256 hash), silent installation then restart. Optional automatic update (off by default), with confirmation. Portable version: link to the download page.
- Module catalogue (Options › Modules): install, update or uninstall a single module without reinstalling the tool; incompatible modules flagged. Modules are no longer shipped in the installer or the ZIP.
- New Satellite constellations module (Satellites tab): Starlink, Amazon Leo, OneWeb, Guowang, Qianfan, Iridium and Inmarsat, each with its own colour; 3D globe or map in real time (mouse rotation and zoom, borders, country names, capitals and major cities when zooming), satellite status (operational by default, filters), place search, satellites visible from your position (elevation, direction, distance, visibility time).
- Version history on GitHub, in all four languages (Version history button).

## 3.0.1 "Sparky" — 28/11/2026

- Installer: installs in Program Files, Start menu, Desktop shortcut, in-place update keeping the settings, uninstall from Settings › Apps (with an option to delete the settings). Portable version (ZIP) still available.
- Public download of stable versions.

## 3.0.0 "Sparky" — 28/11/2026

- First stable release of 3.0 (C#, WPF, Material Design).

## 3.0.0 beta 8 "Sparky" — 28/11/2026

- Load test: scale based on the connection type, test history with deletion, Waveform link. Fast.com by default for throughput.
- Servers module (TFTP, FTP, SFTP, SNMP trap receiver, SNMP, SCP, TFTP and SFTP clients) and Terminal module (PowerShell), in expert mode.
- Network scan: aligned columns, connected devices (IoT), optional online lookup of unknown vendors.
- All tables: copy a cell, a row, the whole table or just a command. MTU diagnostics: effective MTU and the command to set it.
- Always starts on the Dashboard.

## 3.0.0 beta 7 « Sparky » — 21/11/2026

- Network scan: quick scan by default (ping, ARP, vendor, DNS names); NetBIOS and common ports as options at the top centre; devices shown as they are found; rows to check marked with a thin bar on the left in the theme colour. Live: on / off switches on the 3 cards; Live throughput visible with at least two packet lanes. Wi-Fi channel legend: theme colour name, items spaced and centred. Personal links: a single + button. Dialogs: OK button always filled and readable, title bar matching the theme.
- Scrolling bar « Bottom »: always just above the Ready / Close line, at start-up and after a change.
- Wi-Fi channels: in the legend, colour words are written in their colour.
- Tabs: discreet grey outline on inactive tabs; small key in front of expert-mode tabs and functions (buttons, links, Options). Expert mode at the bottom of Start-up and access, apart from the other options. Secondary adapters: green if connected, blue if enabled but disconnected, no colour if disabled. Scrolling bar: in the right place from start-up.
- Wi-Fi: Connect first enables the Wi-Fi adapter if it is disabled; Disconnect leaves the adapter alone. Personal links always at the top of the Useful links tab. Default text 3: FortiGuard Outbreak Alerts, Microsoft Security Response Center, Zataz.
- Options › Useful links as an accordion: only card titles at first, one card expanded at a time, Personal links at the top; small expert-mode key, names readable in full.
- Settings: fixed a defect that sometimes prevented saving them (« TypeInfoResolver »).
- Scrolling bar: text 3 as up to 5 lines (RSS feed or free text), 3 default feeds (FortiGuard, Microsoft, Zataz), « Last week » period, message when a feed has nothing in the period; compact Options section, feeds edited in a window.
- Options › Dashboard: automatic refresh, Live traffic, Continuous ping and Live throughput cards can be shown or hidden (free space is reused), Live throughput animation. Options lines more spaced out.
- Friendly names (from 2.4): column in the Network scan, double-click or right-click « Rename », Excel export and import in the 2.4 format in Data and configuration.
- Tool files unblocked at each start-up (« from the Internet » mark), button in Data and configuration. 2.4 history translated into Catalan and English.
- Scrolling bar: at the top under the tabs or at the bottom above the address; three texts that can be switched on or off (description of the version name, national CERT alerts CERT-FR / INCIBE-CERT / CISA, free text or a feed of your choice, FortiGuard, Microsoft, Zataz by default), one after another or alternating, in the tool's language; stops on mouse-over, click to read the article; settings in Options › Scrolling bar, applied right away.
- Tabs: a little space under the tab bar, no more selection rectangle in the clicked tab. Version history also in Catalan and English.
- Header: Infographic button as an icon just before Options, button to hide or show the Windows title bar just before the pin.
- Modules: in Options › Modules, each module has « Open in a window » and the Attach / Detach pair; the Modules tab is removed; tabs of attached modules can be moved with the mouse (Dashboard stays first), order kept.
- Network and tests: the thresholds shown are those of the chosen connection type (Auto: detected type), read only except Custom; default thresholds revised (fibre, ADSL / VDSL, 4G / 5G, Starlink).
- Fields: readable text and small titles on the real background (no more grey rectangle).
- Buttons: Add, Edit, Restart and Test page in green; Clear, Stop and Restart the spooler on the right of the first line; Stop of the scan in red.
- Dashboard: the automatic refresh interval is set only in the Options.
- Live: Start / Stop buttons on Live traffic, Continuous ping and Live throughput (pause kept); Live throughput without duplicated values; graph hidden under 60 px instead of a squashed curve; 5 animations to choose for Live throughput (Packets, Curve, Bars, Gauges, Wave) in Options › Dashboard.
- Wi-Fi: Connect and Disconnect above the network list. Printers: better laid-out cards under the buttons, Properties after Test page.

## 3.0.0 beta 6 « Sparky » — 21/11/2026

- Modules: one-level list when clicking « Modules », themed (module name then its two choices); Modules page as a 3-column grid with each module's description.
- Module buttons: « Open in a window » in filled green, « Attach as a tab » (green) / « Detach the tab » (red) pair depending on the state; after « Attach », the new tab is shown; module mark aligned with the tab name.
- Looking Glass becomes a module: it opens in a window or is attached as a tab from the Modules tab.
- Rounded fields (text boxes, lists, passwords), like cards and buttons.
- VSAT pointing: place search with a choice when several places share the same name, real place shown for saved coordinates; visible location button.
- VSAT pointing: cards across the full width, compass on the right aligned at the top with the Satellite card and as tall as the cards (below the cards in a narrow window); arrows no longer hide the graduations, thinner compass needle.
- Module window: centred on the main window the first time, then position and size kept.

## 3.0.0 beta 5 « Sparky » — 21/11/2026

- Graphs (Traffic, Ping, Monitoring, Adapter throughput): Y axis labelled on each grid line with the unit, one value in two when the curve is short, only 0 and the maximum when it is very short; scale on round values.
- Small window: Traffic, Ping and Live throughput share the remaining height; Live throughput has priority, Traffic and Ping shrink down to their title line (values visible) and get their graph back as soon as there is room.
- Right-click menus in the tool's theme: card background, rounded corners, light shadow, icons in the main colour.
- Tables: margin on the left of the first column.
- Progress bar at a fixed place in the middle of the bottom bar; the status text stops before it (full text on mouse-over).

## 3.0.0 beta 4 « Sparky » — 21/11/2026

- Tool infographic: blue « Infographic » button at the bottom of the window, before the contact address. It opens in a tool window without a title bar (Close button, Esc to close), in the current colour, theme and language: tabs, troubleshooting in 4 steps, modules, reading the colours, good to know.
- Print / PDF: the infographic prints on one page (or PDF with « Microsoft Print to PDF »).
- Modules: each module provides its description and icon, picked up automatically by the infographic.

## 3.0.0 beta 3 « Sparky » — 21/11/2026

- Buttons following the theme rule: filled green for actions, filled red for Close, Clear, Stop and Disconnect, chosen automatically from the verb; two-state pairs (Connect / Disconnect, Start / Stop, Start the scan / Stop) according to the real state.
- Tool dialog boxes instead of the Windows ones; all windows get the updated icon, Windows 11 rounded corners and the no-title-bar option.
- Pill selectors readable in dark mode, smaller switches, fields as tall as buttons, tabs on a single line.
- Table columns can be reordered, order and width kept immediately; « Reset columns » on right-click in the header and in the Options.
- Dashboard: header as in 2.4 (Analyse, refresh, last analysis on the left, verdict on the right); Traffic and Ping side by side, Live throughput below across the full width; full card titles; tile texts on one line with « … »; bigger tile titles; clearer IP / Gateway tile; tiles stuck to the top when the window is maximised.
- Modules tab: each module opens in its own window or is attached as a tab (two at most, small module mark, right-click to detach it).
- Diagnostic: connection test targets can be edited (Options and right-click), back to Gmail by default.
- Wi-Fi: adjustable splitter between the two tables; Quality tests: Start on the left and aligned fields.
- Services: Digi on digimobil.es; Okta, CrowdStrike and Intune removed; « Microsoft » category with Windows Update; computer list updated once at start-up.
- Useful links: editable links in each card, Personal links card (export and import), back to default links in the Options; Consoles card removed.
- Options: the last open section is kept while the tool is open. New contact address: admin-network-tools@alejandro-nicolas.fr.

## 3.0.0 beta 2 « Sparky » — 21/11/2026

- Bottom bar: text of the running action instead of « Ready » and a thin progress bar next to it; green action buttons that change colour during the action; Stop and Close in filled colour, same icon everywhere.
- Tables: resizable columns (widths kept), copyable rows (Ctrl+C, Copy, Copy all); right-click « Copy » on displayed texts; readable selected row.
- Tab names and pill selectors (theme, language, colour, sub-pages) fully visible; version aligned with the tool name; minimum window size.
- Correct accents in the results of Windows commands (proxy, Wi-Fi…).
- Icon in the theme colour everywhere: windows, notification area, Desktop and Start menu shortcuts.
- Dashboard: results placed at the bottom of the tiles, automatic refresh set in the header, « Live throughput » card (2.4 packet animation), live row that adapts to the height with values at the top centre, no more duplicated « Disabled » Wi-Fi adapter, Computer tile without repeated name, position of detached tiles kept.
- Diagnostic: connection test, network security and traceroute show their results (they stayed stuck); Login page opens google.com.
- Quality tests: monitoring scale fitted to the measurements; commands on fixed lines, Stop on the right; throughput cards across the full width.
- Wi-Fi, Services, Looking Glass (readable dates), Printers (address of WSD printers), Links on three columns, Tools, VSAT pointing (alignments, compass centred on the left part).
- Options: Modules section, menu without double highlight, aligned thresholds, hints for the VLAN fields, option to hide the Windows title bar (main window, Options and detached tiles).

## 3.0.0 beta 1 « Sparky » — 21/11/2026

- First beta: all the tabs of 2.4.32 are included, for testing on Windows.
- Options › Start-up and access: « Network Tools 3.0 » shortcuts on the Desktop and in the Start menu (for all users), next to the 2.4 ones.
- Not included yet: full HTML report, Manual and Infographic documents.

## 3.0.0 alpha 10 « Sparky » — 21/11/2026

- Expert mode: switch in Options › Start-up and access, no secret phrase. It shows the Network scan, Repair and Passwords tabs, and the advanced functions of the other tabs (expert links, spooler restart, Telnet client activation, hosts file, ARP table flush).
- Network scan tab: ranges of the computer and of the VLANs, devices (name, MAC, manufacturer, type, ports), tracking against the previous scan, web page, Wake-on-LAN, DHCP servers, HTML export.
- Repair tab: nine troubleshooting actions, each one confirmed, steps shown and written to the log.
- Passwords tab: factory credentials of the main manufacturers, filterable; a password containing « ; » no longer shifts the columns.
- Full manufacturer database (OUI) shipped with the program.

## 3.0.0 alpha 9 « Sparky » — 21/11/2026

- Printers tab: one card per printer (TCP/IP, WSD or USB connection, address, ports 9100 / IPP / web, queue, status), web page, queue, properties, test page.
- Looking Glass tab: routes seen by the RIPE RIS collectors for a domain, an IP or a prefix (public IP by default), links to public looking glasses.
- Useful links tab: link cards in an adaptive grid.
- Tools tab: SSH / Telnet with saved hosts (encrypted passwords, plink), manufacturer of a MAC address (IEEE database), site equipment, passwords, folders, Wireshark, subnet calculator, file comparer (WinMerge or built-in), contact.

## 3.0.0 alpha 8 « Sparky » — 20/11/2026

- Position, size and state of windows kept from one session to the next: main window, Options, detached Dashboard tiles and services editor (fix of a 2.4.32 defect: a reattached tile lost its geometry).
- Quality tests: Monitoring sub-page (one or two targets every second, curves with profile thresholds, average, jitter, loss, duration from 1 to 60 min or continuous).
- Quality tests: Throughput and suitability sub-page (speedtest from 5 to 50 MB with latency, real-time adapter throughput, Teams and Zoom suitability).
- Quality tests: Commands sub-page (ping, traceroute, DNS, TCP port, ARP table, listening ports, DHCP, routes, hosts, HTTPS certificate).
- Wi-Fi tab: adapter and network status, neighbouring networks, channel use and recommended channels, connection to the chosen saved network, disconnection, Windows Wi-Fi report, location access.

## 3.0.0 alpha 7 « Sparky » — 20/11/2026

- Diagnostic tab taken over from 2.4: guided connection test (adapter, IP address, gateway, DNS, Internet, quality, Gmail), MTU, time (NTP), proxy, Windows indicator, network security, ping and traceroute to 8.8.8.8, login page.
- Services tab taken over from 2.4: service tests and editor (enable or disable, add, delete), saved in Config\Services.json.
- Options › Data and configuration: editor of the tested services.
- Original list with a Supprimable flag per category. An unreadable file is set aside, never overwritten.
- Detached windows: no more taskbar entry, attached to the main window.

## 3.0.0 alpha 6 « Sparky » — 20/11/2026

- First module: VSAT pointing (NetworkTools.Module.Vsat.dll file in the Modules folder; without it, the tab and its options do not appear).
- Pointing: satellite, antenna position (my position, search for a city or coordinates, saved sites), WMM2025 magnetic declination, true and magnetic azimuth, elevation, LNB skew, compass.
- Options › VSAT pointing: saved sites, shared with version 2.4.

## 3.0.0 alpha 5 « Sparky » — 20/11/2026

- Code review and restructuring, no change on screen: common interface (shared with modules), measurements split by subject, Dashboard analysis separated from display, one part of the Options per file, setting names grouped.
- Reliability: errors of background actions written to the log; automatic tests and translation check at every build.

## 3.0.0 alpha 4 « Sparky » — 20/11/2026

- Options › Network and tests: connection type, custom profile (name and thresholds), analysed adapter, speed test provider (Cloudflare or LibreSpeed), automatic Dashboard refresh.
- Options › VLAN and network ranges: name + range list (with neutral examples); the computer's VLAN is shown in the IP / Gateway tile.
- Options › Data and configuration: configuration export and import (.json file).
- Options › Version: « Version history » button next to « Meet Sparky ».

## 3.0.0 alpha 3 « Sparky » — 20/11/2026

- Dashboard: live traffic and continuous ping (curves), detachable in a window that can be pinned.
- Tile switches: Wi-Fi connection, adapter activation, VPN client; disabled adapters shown.
- Drawn Wi-Fi and VPN pictograms; tooltip of the icon near the clock (throughput and continuous ping).

## 3.0.0 alpha 2 « Sparky » — 20/11/2026

- Dashboard: 2.4 tiles in the same order, status colours, verdict, full and light analysis, measurements rewritten in C#.
- Options: « Buy me a coffee » under the navigation, above Close.

## 3.0.0 alpha 1 « Sparky » — 20/11/2026

- Rewrite in C# (.NET 8, WPF, Material Design): base, tabs, Options, notification area, modules.

## 2.4.32 « Sparky » — 20/11/2026

- Version history: the page title takes the theme's complementary colour and the version number the theme colour; in the presentation tile, «Sparky:» gets the text colour back.

## 2.4.31 « Sparky » — 20/11/2026

- Options: «Buy me a coffee» moves to the bottom bar, on the left, level with the Close button.
- Options › Version: «Meet Sparky» and «Version history» side by side, aligned on the left.

## 2.4.30 « Sparky » — 20/11/2026

- Options › Version: «Meet Sparky» on its own line; on the line below, «Buy me a coffee» on the left and «Version history» on the right.

## 2.4.29 « Sparky » — 20/11/2026

- Version history: the version name presentation tile has a border in the theme colour on a tinted background, and its title takes the complementary colour (blue for orange, raspberry for green, green for raspberry, orange for blue), readable in light and dark themes.

## 2.4.28 « Sparky » — 20/11/2026

- Version history: a first tile presents the version name («Sparky: …») with the link to his photos; the latest version is marked «(current)».

## 2.4.27 « Sparky » — 20/11/2026

- Tiles: «Latency · Jitter · Loss» and «IP / Gateway» swap places.

## 2.4.26 « Sparky » — 20/11/2026

- Tiles: «Profile and thresholds to watch» moves to the start of the third row, before «IP / Gateway».

## 2.4.25 « Sparky » — 20/11/2026

- Tooltip of the icon near the clock: the continuous ping line is aligned on the left like the others (pictogram removed).

## 2.4.24 « Sparky » — 20/11/2026

- VPN tile: grey when the VPN client is closed (like the Wi-Fi signal tile without a connection), yellow when it is open but not connected, green when the tunnel is up.
- Tiles: «Profile and thresholds to watch» moves before the VPN tile.
- Options › Version: the «Write to the administrator» button is replaced by a yellow «Buy me a coffee» button; the card title is no longer cut off.

## 2.4.23 « Sparky » — 20/11/2026

- Start-up: the colours and pictograms of the last analysis are shown right away, while the new one arrives.
- Wi-Fi signal tile: its switch connects or disconnects Wi-Fi (grey when the adapter is disabled).
- Adapter tiles: their switch enables or disables the adapter; title «Secondary adapter», or «Wi-Fi adapter», «Ethernet adapter»… from three adapters on; the status (connected, disconnected, disabled) moves to the start of the first line.
- Putting continuous ping or live traffic back: no more scroll bar, live traffic gets all the free space back.

## 2.4.22 « Sparky » — 20/11/2026

- Wi-Fi signal tile: a single switch, without text, to enable or disable the Wi-Fi adapter (connecting is done from the adapter tile).
- Detached continuous ping: the title is aligned with the buttons.
- Continuous ping put back: the tile gets its full height back if there is room, otherwise half height.

## 2.4.21 « Sparky » — 20/11/2026

- Wi-Fi signal tile: a disabled adapter is easy to recognise; the adapter switch follows its real state and re-enables it. «ON / OFF» is written bigger.
- VPN tile: a single switch, without text, to start or close the VPN client.
- Pictograms: sharper lines.
- Detached continuous ping: only the title and buttons; the curve fills all the space.
- Notification area: «Start continuous ping» / «Stop continuous ping» in the icon menu; the tooltip follows the result.
- Live traffic: throughput written a little bigger on the Dashboard.
- «Continuous ping», «Adapter», «Target», «Connection» and «Auto refresh» labels aligned with their fields.

## 2.4.20 « Sparky » — 20/11/2026

- Wi-Fi signal tile: the Wi-Fi adapter is found even when Windows does not classify it as a physical adapter; its two switches and pictograms appear.
- Tiles: switches that are off or greyed and the Edit button readable on every background, including yellow and orange ones.
- After a change of theme, colour or language, the tile colours and pictograms are shown right away.
- Options: «Write to Yerou» becomes «Write to the administrator».
- Detached continuous ping: the window always keeps enough height to see the curve.
- Icon-only buttons: icon properly centred.
- New Pin button left of Options: keeps the main window on top.

## 2.4.19 « Sparky » — 20/11/2026

- Options: the window opens without delay.
- Start with Windows: the tool starts hidden, only in the notification area.
- The Network scan, Repair and Passwords tabs are placed on the right of the tab bar.
- Profile and thresholds tile: the Edit button keeps its small size in every language and is readable in the light theme.
- Wi-Fi signal tile: two switches, the adapter (ON / OFF) then the connection; «adapter disabled» and «not connected» pictograms.
- VPN tile: two switches, the client (ON / OFF, start or close the application) then the tunnel (connect or disconnect); shield pictogram for each state. A single client: MEGA VPN if installed, otherwise the client found. NordVPN is controlled directly; for the others, connecting opens the client window and disconnecting briefly cuts the tunnel adapter.
- These four switches are visible from start-up, with their real state, in every theme, colour and language.
- Detached windows: no more bar at the top; Pin and Put back are in the tile, instead of the detach button.

## 2.4.18 « Sparky » — 20/11/2026

- Update: the program folder can be deleted or replaced again after closing the tool. An application started by the tool (the VPN application, for example) kept the Scripts folder open while it was still running.
- Closing: with the Close button or the icon's «Exit», background tests stop and PowerShell ends completely. The cross keeps the behaviour chosen in the Options.
- Options, Shortcuts: «Start with Windows (user session)» switch, with no Windows confirmation prompt when the session opens.

## 2.4.17 « Sparky » — 20/11/2026

- Notification area: the icon tooltip shows the name, throughput and continuous ping (it showed «System.Collections.Hashtable»).
- Dashboard: tile text selection removed.
- Tiles: switches and buttons at the same distance from the right edge as from the top edge; the Edit button no longer appears cut off.
- Continuous ping and Live traffic: identical detach buttons. Detached windows: two small buttons on the right, Pin on top and Put back, and a minimum size where nothing is cut off.
- Continuous ping: when width is short, the buttons stay on the title line and the adapter, target and shrink switch move to the second line.
- Continuous ping: only two sizes. If height is short, the tile switches to half height and disappears if there is no room even for half.
- Live traffic: when width is short, the throughput labels then the adapter name disappear, instead of overlapping.

## 2.4.16 « Sparky » — 20/11/2026

- Adapter tiles: the VPN adapter no longer appears at all, neither connected nor disabled.
- VPN tile: the switch is in the right position as soon as the tool opens.
- Refresh buttons removed from the tiles; a click on the Speed tile starts the measurement again. The Edit button of the Profile tile is smaller.
- Pictograms: smaller, as tall as the two result lines; the title line stays free for switches and buttons.
- Notification area: the tool icon is always there; its tooltip gives real-time download and upload throughput, and the continuous ping result if it is running.
- Version history: shown as an HTML page in the tool's colours; button in the Version card of the Options.
- Dashboard: the text of a tile can be selected by dragging the mouse over its lines and copied (right-click or Ctrl+C).
- Continuous ping: switch after the target to shrink the tile to half height.
- Continuous ping and Live traffic: button to detach the tile in its own window, which can be pinned on top; when the window closes, the tile goes back to its place.

## 2.4.15 « Sparky » — 20/11/2026

- The first tab is now called «Dashboard».
- Internet, Internet speed, Latency, IP / Gateway and DNS tiles: small Refresh button at the top right, which refreshes only that tile. A click on the Speed tile no longer restarts the measurement.
- Profile and thresholds to watch tile: Edit button at the top right instead of clicking the tile; the tile takes the colour of the latest measurements compared with the thresholds.
- Wi-Fi signal tile: switch to connect to the last network used (or the first saved network) and to disconnect.
- VPN tile: the switch follows the real VPN state; turning it off disconnects the VPN.
- Adapter tiles: the VPN adapter no longer appears (it has its own tile); the word «Adapter» is removed from adapter names.
- Services tab: the list of services and the VPN status are shown when the tab opens, before any test.
- VSAT pointing: the compass no longer appears small at the top left first.
- Fields and lists: the outline is coloured only on mouse-over (or with the list open) and no longer stays coloured after leaving the field.
- Continuous ping: graduations 5 and 15 added; the «Average» text is placed further right.

## 2.4.14 « Sparky » — 20/11/2026

- Services: the list no longer empties and the test no longer fails («Cannot convert System.Object[] to System.Int32»). The saved list is read service by service; an unusable file is set aside and the original list is restored. An error during the test is reported without an exception window.
- Summary: status pictogram on the right of the Wi-Fi signal (bars, padlock if the network is secured), Internet (globe ✓ / ✕), Internet speed (meter), Latency (wave), IP / Gateway (computer linked to the gateway) and DNS (magnifier over a globe) tiles. It takes the tile text colour; texts are shortened to its width.
- Network scan: the comparison with the previous scan reads the saved file correctly again.

## 2.4.13 « Sparky » — 18/11/2026

- Live traffic: the animation is now drawn by the interface itself. In its own thread, it blocked the full report from its first step. It may pause briefly during the heavy steps of a report, but no longer blocks anything.
- Live traffic: fine style, one lane every 12 pixels with a one-pixel line, thin packets with a halo; density and speed on an exponential curve from 0 to 1 Gb/s, giving nearly the whole range to throughput from 0 to 50 Mb/s; at least 2 packets visible per free row, even without traffic.
- Live traffic: the animation starts when the tool opens, without waiting for a refresh, and finds the adapter carrying the connection on its own.
- Editable lists (ping target, for example) have the same outline as other lists: coloured on mouse-over, when focused or open, with the arrow in the same colour.

## 2.4.12 « Sparky » — 18/11/2026

- Full report: possible again. Since 2.4.7, the logo spinning in its own thread blocked the report from its start until the window was closed. The logo is now static; the animation can be turned back on with a variable at the top of the script (LogoAnime).
- Full report: only the HTML report is generated; the Excel file is no longer produced.
- Full report: closing the window cleanly stops a running report, instead of letting it finish without an interface. Each step is written to the log.
- Live traffic: the grey edge at the top and left is removed; all four corners are rounded. A variable at the top of the script (AnimTrafic) turns the animation off.

## 2.4.11 « Sparky » — 18/11/2026

- Summary: network adapters no longer appear at the bottom of the grid, under the animation, when the tool opens. The adapter order is checked at every layout and restored immediately if it was changed; an unused adapter is hidden in place instead of being removed from the grid.
- Summary: the « s » after the automatic refresh box is removed.
- Live traffic: throughput slightly bigger and more readable, still in a thin font; lanes more visible in the dark theme; the light edge at the top and left is removed.

## 2.4.10 « Sparky » — 18/11/2026

- Adapters: enabling or disabling an adapter no longer blocks the tool. Windows can take several minutes to re-enable some USB adapters; meanwhile, a refresh or a report that had been started froze. The operation now runs separately: the card shows « Enabling… » then « Windows is not responding for this adapter yet… » after 30 seconds; the wait stops after 5 minutes.
- An analysis no longer starts inside another: Refresh and the full report wait for the running analysis or operation to finish, with a message.
- The Summary refreshes on its own two seconds after a network change (adapter connected or disconnected, Wi-Fi reconnected, cable unplugged).
- After disabling the active adapter, the card shows « Looking for another connection… » for 30 seconds, the time Windows takes to switch to another adapter.
- Logo: the break-up and rebuild are finally shown (the image was passed in a way the drawing function rejected).
- Adapters: the same adapter can no longer appear in two boxes.
- Live traffic: new style, that of the cards (background, corners, title with the adapter name), rounded lanes, capsule packets with a halo; download in the main colour, upload in a secondary colour; throughput small, in a thin font, above its lane; nothing moves without an active adapter.

## 2.4.9 « Sparky » — 18/11/2026

- Summary: traffic animation in the free space below the cards, across the four columns and the whole remaining height. Packets travel along cables, downstream and upstream; their number and speed follow the real throughput of the active adapter, shown alongside. The number of cables follows the window height; the area disappears if there is less room than one card. The animation runs in its own thread and stays smooth during analyses.
- Adapters: disabling the adapter carrying the connection asks for confirmation first (Yes / No).
- Adapters: without an active adapter, the card shows « No active adapter · Internet cut » and disabled adapters move right next to it, so they can be re-enabled. At equal state, Ethernet comes before Wi-Fi.
- Adapters: an adapter that is no longer used is not left empty in the grid.
- Log: list of adapters seen, kept or discarded with the reason, written when it changes.
- Summary: the « s » of the automatic refresh is realigned and the switch adjusted.

## 2.4.8 « Sparky » — 18/11/2026

- Network adapters: changing an adapter's switch no longer causes a loop. During the operation, the refresh recreated the switch as « enabled » then adjusted it to the real state by restarting the operation: it flickered and the adapter kept switching on and off. Now the switch is greyed during the operation, only one operation is possible at a time, the automatic analysis waits and the real state is read again once at the end, without restarting anything.
- Disabling the active adapter is shown right away (« No active adapter ») until the analysis finds the adapter taking over.

## 2.4.7 « Sparky » — 18/11/2026

- Logo: the break-up at the start of an analysis or report and the rebuild at the end are shown again. A drawing function was called in a way that does not exist: every frame failed and the logo stayed an empty square.
- Logo: during an analysis or report, the three dots spin in their own thread. The rotation stays smooth even when the interface is busy with the work.
- Continuous ping: Enter, or choosing a target in the list, starts the ping. A running ping restarts with the new target instead of stopping.

## 2.4.6 « Sparky » — 18/11/2026

- Continuous ping: the target is chosen in the list or typed by hand, IP address or host name, then Enter. The format is checked and a name must resolve before being accepted; otherwise the previous target comes back and the reason appears in the status bar. An accepted target moves to the top of the list and stays there, eight addresses at most. Addresses added by hand have a cross that removes them from the list; 8.8.8.8, 1.1.1.1 and the gateway are always offered. The list in the Options follows the same changes.
- Summary: the « Auto refresh » label is placed before the switch.

## 2.4.5 « Sparky » — 18/11/2026

- Summary: automatic refresh set in the header line, right of Custom thresholds: an « Auto » switch and the interval in seconds, from 15 to 3600 (one hour), 120 by default, on by default. The analysis only starts again if the Summary is visible and no analysis or report is running; when coming back to the tab, it starts right away if the interval has already passed. The setting is kept. It replaces the restart on return after ten seconds of 2.4.1. Continuous ping is not affected.
- Help bubbles are drawn in the theme colours, on several lines, instead of the yellow Windows bubble.
- At the end of the full report the HTML report opens; the Excel file stays in the Reports folder.

## 2.4.4 « Sparky » — 18/11/2026

- SSH hosts: saved hosts are read again at start-up. From two hosts on, reading the file failed entirely: the tool started without hosts, asked for the password again and the next save overwrote the file. Entries are now read one by one, a damaged entry is just ignored, and an unreadable file is set aside before being written again.
- Wi-Fi tab: the list and the channel graph share the tab half and half. The 2.4.3 fix shrank the list to its minimum width; the split is now applied again at every resize, as long as the splitter has not been moved by hand.
- Drop-down lists in the dark theme: the corners no longer show the border and the light grey arrow box that Windows draws under the list.
- After a change of theme, language or colour, the timers of the previous interface stop. They could keep firing on the new one and cause errors in the log.
- Options: the paragraph about Yerou is removed; Sparky's replaces it.
- Summary: the status pill at the top and the Close button at the bottom end at the right edge of the cards and not of the window.
- Full report: an HTML report is created next to the Excel report, with the same sheets, an index, a row filter and the tool's colours; it opens in any browser, light or dark depending on the browser.

## 2.4.3 « Sparky » — 18/11/2026

- Drop-down lists: the two right corners are rounded like the left ones. The arrow box was filled with a rectangle reaching the edge and hiding the rounding; the defect was barely visible on the interface background, but clearly on a coloured card. The fix applies to every list in the tool.
- Filled buttons: the text colour is chosen for each button, between white and near black, for the best contrast with its colour. A single text colour, designed for the main colour, made Stop and Start unreadable with two main colours out of four, in both dark and light themes. These buttons are now part of the automatic contrast check.
- Passwords tab: the names in the Brand column are shown in blue.
- Wi-Fi tab: the channel graph really takes half of the tab when it opens. The split was computed at start-up, when the still-hidden tab did not have its final width, and then taken as done. It is now applied when the tab is shown for the first time; the same goes for every splitter.
- The Printers tab comes right after the Wi-Fi tab.

## 2.4.2 « Sparky » — 18/11/2026

- The Summary grid is correct from start-up, after a change of theme or language and after Refresh. The width computation gave the shared width only to network cards already placed in the grid: those created just before got a whole column and the third card moved to the next line. A check meant to avoid useless recomputations then blocked any correction; it has been removed.
- Results saved by an earlier version, which do not state their language, are discarded like those of another language. They kept showing English after switching back to French.
- After a language change, the continuous ping adapter list is rebuilt (« Automatique (route par défaut) » stayed in French), the Options button is translated and the VPN card country is shown in the tool's language with its code, « Spain (ES) », instead of the Windows language.
- Continuous ping card: the Start, Pause and Stop buttons are placed directly on the card and centred on the same axis as the title, labels and lists. Inside a container they got a top margin from the general layout that put them six pixels lower. The position of each element of the line is written to the log.
- Services tab: an Edit button, on the right and centred on the line, opens a window where each service has its switch, and each category too. A disabled service is no longer tested and disappears from the results, but stays in the list. A service can be added by hand; only those, and the ones in the CrowdStrike and Intune categories, can be deleted. The same editor opens from the Options.
- Services tab: the VPN status is shown whatever VPN is installed, as in the Summary. The label only mentioned FortiClient.
- All secondary windows have the tool icon and no longer appear as a separate application in the taskbar. Five of them lacked it, including the saved Wi-Fi profiles; two did not have the dark title bar and the Wi-Fi key window did not follow the theme colours.
- Commands: Start and Stop form a block and move together to the next line when the window shrinks, Start always first.

## 2.4.1 « Sparky » — 18/11/2026

- Folders follow a naming common to all the tools: « Network Tools », with a space and no hyphen, in both Program Files and ProgramData. At first start-up, the contents of the old data folder — settings, saved hosts, thresholds, logs and reports — are taken over as they are, without deleting the old one. The name shown in the window, logs and reports follows the same spelling.
- When coming back to the first tab, the analysis resumes in the background so values and colours are up to date. It only starts if the previous one is more than ten seconds old: a quick back-and-forth between tabs triggers nothing. Continuous ping is not interrupted.
- Saved results are discarded after a language change. They kept the texts in the language they were produced in: the screen stayed in English after switching back to French.
- Bluetooth always comes after the Ethernet and Wi-Fi adapters, whatever its state.
- Card height no longer changes with the window width. Each result line fits on a single line and the rest is cut with an ellipsis. Lines used to wrap onto up to three lines: cards grew when the window shrank, and those with a single line of text were hollow in the middle.
- The « (Personal Area Network) » mention is removed from adapter descriptions: it adds nothing and takes the whole line.
- The ping card title is shortened to « Continuous ping », without the target, which is already shown in its selector.
- The ping card correctly goes back to two lines when the window shrinks. The computation used the width of the button bar, not yet known at that point: it is now deduced from the buttons themselves.
- Card widths are recomputed every time the first tab is shown again, not only on resize: no need to stretch the window any more for the grid to settle.
- Options: the version card presents Sparky, and a « Meet Sparky » button opens the site with his photos, next to the e-mail button.

## 2.4.0 « Sparky » — 18/11/2026

This version is named after Sparky, Yerou's faithful dog, whose photos can be seen at www.arantxa.fr.
- Only physical network adapters are shown. Hidden adapters and virtual adapters installed by a VPN, a hypervisor or Wi-Fi Direct are discarded on three criteria read in the registry: hidden adapter, virtual endpoint, purely logical instance. Virtual adapters are still used, but only to detect the VPN.
- Adapter names and models are shown in full, and only what does not fit is cut with an ellipsis. The shortened text with three adapters is dropped: it removed the useful information.
- The active adapter takes the green colour of its state, like the other cards. It was the only uncoloured card of the first line, despite carrying the most important information.
- The scroll button now changes only the last card. The second stays on the next one in priority order, and its tooltip says which adapter is shown and how many there are. The button is redesigned as tall as the switch and separated from its background.
- Continuous ping card rebuilt. Title, selectors and buttons fit on a single line, and go back to two when width is short. Results are drawn in the top part of the graph, on one line and in small print. The curve fills everything else and now has ticks on the horizontal axis, in elapsed seconds.
- Analysis bar centred between the buttons on the left and the status label, instead of stuck to the last button.
- The logo and progress bar animations follow elapsed time and not the number of timer ticks. While a report is being generated, ticks are spaced out then caught up all at once: the animation slowed down then sped up. It now keeps its pace.
- The Wi-Fi signal graph takes half of the tab from start-up. A previously saved position is forgotten once and for all.
- Automatic SSH connection when plink, included with PuTTY, is installed: the saved password is passed through a file deleted right away, and not on the command line, which any program listing processes could read. Without plink, the Windows SSH client accepts no password as a parameter: the tool says so clearly and copies it to the clipboard for thirty seconds.
- Wireshark: a button downloads the latest published version, left of the open button. The address is permanent, there is no version number to maintain.
- Thirty new services checked: Google and Gmail (web, IMAP, SMTP), Drive, Calendar, Photos, Meet, YouTube, Play and accounts; Google DNS under Cloudflare DNS; Call of Duty and The Division 2; MEGA, storage and VPN; Digi Spain, fibre and mobile; Dropbox and Box; Claude; WhatsApp; Free TV and Canal+.
- Card title contrast fixed. In the light theme it fell below the readability threshold with the four main colours: titles looked washed out. Contrasts of both themes and the four colours are now checked at every version.

## 2.3.6 « Yerou » — 17/11/2026

- First line of the Summary: the network adapter area always takes the last two columns, shared equally between the cards. One card takes both columns, two take one column each, three take a third of the two columns each. The grid thus keeps four columns on three lines, whatever the number of adapters.
- Only the connections Windows itself shows in « Network connections » are listed now. Hidden adapters (Wi-Fi Direct, WAN miniports, virtual adapters installed by a VPN), which appeared with useless names like « Local Area Connection* 2 », are discarded.
- Adapters are named by their type: Ethernet, Wi-Fi, Bluetooth, VPN. The connection name follows, and the hardware model moves to the second line. When room is short, only the type is kept.
- A card's title shows its real state: « Connected », « Disconnected » for an adapter enabled but without a link, « Disabled » for an adapter turned off. Before, an enabled adapter without a link was shown as inactive, contradicting its own switch.
- At most three adapters shown, including the active one. Connected ones come first, then disconnected ones and finally disabled ones.
- Bluetooth is shown while there is room, and gives it up as soon as there are three real network adapters.
- Small scroll button, just before the switch of the last card, to reach the next ones. It only appears if there are more, and its tooltip gives the total.
- Clicking a card opens the properties of that specific connection, and no longer just the list of network connections. Secondary cards had stopped responding to clicks.
- Continuous ping card: the Start, Pause and Stop buttons are aligned with the adapter and target selectors, centred on the same baseline. The curve rises just below that line, and the two result lines show the « stopped » state from start-up instead of leaving a gap.
- Catalan and English translations completed. In addition, seven texts were built with a variable value before being translated: the sentence looked up in the dictionary contained that value, was never found and stayed in French. They have been split and translated.

## 2.3.5 « Yerou » — 17/11/2026

- Cards no longer empty when an analysis starts. Previous values stay visible until the new ones arrive, instead of showing « - » for several seconds.
- Network cards rewritten in place: they are no longer created or destroyed when their state changes. Nothing flickers and no neighbouring card moves.
- Roles recomputed at each pass from the adapter carrying the default route. Active, secondary and inactive are states, not fixed labels: the screen can no longer contradict itself.
- After using a switch, only the network cards change right away. The rest of the Summary refreshes three seconds later, without emptying anything. Several changes in a row cause a single refresh.
- The number of cards never goes down during a session. A removed adapter keeps its card, with an empty title and results.
- Network adapters listed through the .NET interface, in a single call of a few milliseconds. Disabled adapters, invisible that way, are then retrieved in the background.
- Options: the Desktop and Start menu shortcuts become switches, whose position reflects the shortcut's real presence. Turning them off deletes it.
- Options: the three columns end at the same height, sharing the free space between the sections of each column.

## 2.3.4 « Yerou » — 17/11/2026

- Summary grid stabilised: while no network card exists, an empty cell takes its place. The following cards no longer move up one position and the grid stops shifting in the meantime.
- Adapter and target selectors placed in the Continuous ping card, between the title and the buttons. The selection card disappears. In a narrow window, the two lists move under the title.
- Continuous ping: the average becomes the main value, steadier to read. The last ping stays on the detail line, with the minimum, maximum and loss.
- After using a switch, the Summary analysis starts again: cutting an adapter changes the route, the address and sometimes connectivity, so all affected cards are refreshed, including the active adapter's switch.
- A switch's state is read again from Windows after the operation. If Windows refuses the change, the switch goes back to its real position by itself.
- Card hierarchy: results one and a half points smaller than titles, and titles brought a third closer to their background. The setting stays correct in every card colour and in both themes.
- Quality tests, Commands sub-page: the two areas are shown as cards, with the same format as those of the first tab and the title inside. The two-column layout is kept, and with it side-by-side comparison and internal scrolling.

## 2.3.3 « Yerou » — 17/11/2026

- Internet speed card: cause found and fixed. Label height was computed on the string « Ag », where no character sticks out. The throughput arrows are taller and the text was not drawn. Height is now measured on the characters actually used, with a two-pixel margin. The fix applies to every card.
- Network card switches: the call parameter that prevented enabling or disabling is fixed.
- Switches of the Active adapter and VPN cards placed in every case, even when reusing saved results.
- Adapter listing and address reading fully in the background: cards appear without waiting.
- Continuous speedtest card removed, along with its network adapter selector.
- Continuous ping card from two to four columns depending on the window width; its selector stays on two columns and is centred.
- Continuous ping target chosen in the first tab. The address list is edited in Options, and the connection's gateway is added automatically.
- Drop-down lists of the blue cards in the blue tone, instead of an orange border.
- Live test buttons: dimmed buttons keep a discreet border, so they stay identifiable.

## 2.3.2 « Yerou » — 17/11/2026

- Speed card: cause of the display failure found and fixed. The rounded panel repainted its background without repainting its labels, whose text disappeared. Labels are now repainted with their panel.
- Speed card: a click starts a real measurement. The live speedtest result is only reused for automatic refreshes.
- Network cards (active, secondary, inactive, VPN) shown at start-up, without waiting for local information to be gathered.
- Switch at the top right of network cards, to enable or disable the adapter in Windows.
- Switch on the VPN card: any installed VPN application is detected, and a themed window asks which one to open if there are several. The card action no longer targets a specific product.
- Graphs: time markers removed, the scale stays implicit.
- No more dash on live cards before a test starts.
- Network adapter choice cards in blue, titled « Active adapter of Continuous ping » and « Active adapter of Continuous speedtest ».
- Live tests paused by a tab change resume when coming back to the Summary. A test stopped by hand stays stopped.
- Options: the version card is renamed « Version » and placed in the least full column.
- Continuous speedtest window: themed field and two round buttons in 30-second steps, and rounded corners.

## 2.3.1 « Yerou » — 17/11/2026

- Speed card: the card always ends in a defined state. An unexpected exit from the test left the progress indicator frozen and the card looked empty. The written value is logged.
- Network cards (inactive, secondary, VPN) shown at start-up, without a second gathering of local information.
- Live test graphs: three graduations instead of five, rounded values, dimmed text, unit removed from the graph. Numbers no longer overlap.
- One network adapter selector per test, each on two columns, instead of a single selector on four columns.
- Live test buttons: all three stay visible and stuck to the right edge. The button of the possible action is in filled colour, the others take the card background tone.
- Options: the window was three pixels too narrow, which sent the third column to the next line. Width is now computed on the real columns, including the scroll bar.
- VSAT pointing: the compass goes back to 35 % of the tab width, forgetting a saved manual move once.
- Full report: long Windows readings (network connections, printers) move to the background, the tool no longer freezes during generation.
- Minimum window width reduced from 1380 to 1100 pixels, for small screens.

## 2.3.0 « Yerou » — 17/11/2026

- Summary: the live test adapter selector takes the four columns and fits on a single line; the live Ping and Speedtest cards are placed right below.
- Network cards (inactive, secondary, VPN) are created at start-up, without waiting for a full analysis.
- The window opens with the height needed to show the whole Summary without a scroll bar (within the screen limit). If you resize it yourself, the size is saved and reused at the following start-ups.
- Speed card: leftover labels removed from the panel (they were drawn over the updated text and the card looked empty). Full trace of the card content in the log, on every path.
- Speed card: when the provider limits the IP address, the message becomes « Provider saturated · try again in a few minutes » instead of « Measurement impossible ».
- Options: three columns at start-up; columns rearrange when the window is resized and sections keep their width.
- Log: trace of the card layout (coordinates of each element in the area).

## 2.2.9 « Yerou » — 17/11/2026

- Compiled launcher without a console: no more PowerShell window flashing at start-up, and the elevation window shows the tool's name and icon. The VBScript launcher stays as a fallback.
- Shortcut icons fixed (icon format compatible with Explorer); folder shortcut delivered with its icon.
- Network cards (inactive, secondary, VPN) recreated from the cache at start-up: the grid is complete right away.
- Speed card: a label separated from its panel is detected, logged and attached again; full trace in the log.
- Speed card: when the live speedtest is running, its last result is reused instead of starting a second test.
- Live speedtest: « back-to-back tests » option removed, minimum interval of 30 seconds and progressive wait when the provider limits the IP address (error 429).
- Speed test provider chosen in Options: Cloudflare by default, or an internal LibreSpeed server without limits.
- Single network adapter selector for the live ping and speedtest (ping bound by source address, HTTP requests bound to the adapter).
- Live cards redesigned: button strip in the card tone, graph with a rounded background, numbered graduations on both axes.
- Interval choice window rebuilt with the tool's theme.

## 2.2.8 « Yerou » — 17/11/2026

- Logo: display error (DrawImage) fixed with an exact-signature call; the white squares break up and re-form without errors in the log.
- Desktop, Start menu and folder shortcuts recreated at start-up without asking for elevation (UAC); the script asks for elevation by itself when needed.
- Internet speed: card labels named and checked; diagnostic trace kept in the log.
- Live cards: Start, Pause/Resume and Stop buttons at the top right; graph enlarged.
- Continuous speedtest: choice before starting, « Continuous » or « One test every X minutes » (X from 1 to 1440, 5 by default).

## 2.2.7 « Yerou » — 17/11/2026

- Logo: display error fixed (the white squares break up again); the three dots spin around the centre of the square, on the X, Y and Z axes.
- « Continuous ping (8.8.8.8) » and « Continuous speedtest » cards below the others, on the same row, twice as wide. Start, Pause/Resume and Stop buttons; they do not start with Refresh. Ping every second with a live graph; speedtest every 5 minutes, after confirmation.
- Live card colours based on the Options thresholds, changing only after several results in a row (3 pings, 2 tests).
- When leaving the Summary tab, live cards pause.
- At start-up, if the computer, local IP and public IP have not changed, the last saved results are shown (with their date); Refresh runs the full analysis again.
- Internet speed: longer test (10 MB ↓ / 5 MB ↑); diagnostic trace of the card in the log.
- Full report: the logo stays smooth between steps; some long Windows readings remain on the interface thread (for a later version).
- Minimum window width increased to 1380 px (estimate to be checked).

## 2.2.6 « Yerou » — 17/11/2026

- Refresh: the logo no longer changes.
- Generate full report: the orange square stays, the white logo breaks up, then the three white dots spin throughout the generation; at the end the logo is rebuilt.
- At start-up, no more introduction: the analysis starts directly.
- Summary progress bar: 50 % longer (360 px), percentage computed at each step (100 % only at the end of the Summary).
- Elevation: the script elevates itself; the UAC window shows « Windows PowerShell ». The shortcut no longer has the « Run as administrator » flag.

## 2.2.5 « Yerou » — 16/11/2026

- Original logo restored at rest; at start-up and at the end of the analysis it breaks up, and the three dots leave the circles and spin during the analysis.
- « Logo dots » option removed (the dots are white).
- Summary progress bar: « Analysis · 3/8 » and percentage, on the « Custom thresholds » line; it disappears at the end of the analysis.
- Three dots removed after « Generate full report », along with their space.
- Local information (active adapter, addresses, system, Wi-Fi, adapters) is read off the interface thread: the animation no longer freezes during these readings.
- Network measurements (ping, DNS, HTTP) already waited without freezing the interface; the rest of the logic is unchanged.

## 2.2.4 « Yerou » — 16/11/2026

- Logo redesigned: rounded orange background, white triangle and three nodes as dots (same size as the old circles).
- At first start-up, the triangle breaks up; during the analysis, the three dots spin on its corners then the triangle re-forms.
- Summary progress bar: thin, 180 px at most, no dots in front, on the same line, right of « Custom thresholds ».
- Logo flicker fixed (double-buffered drawing).
- Summary measurements still run on the interface thread: jerks persist during a measurement (background measurements planned for a later version).

## 2.2.3 « Yerou » — 16/11/2026

- Permanently animated logo: three dots orbiting in the header; white by default, or the colour that best contrasts with the theme (Options › Logo dots).
- Start-up window removed: the tool opens directly.
- Three-dot indicator moved after « Custom thresholds », and removed in front of Refresh.
- Summary progress bar (8 measurements) on the same line, right of the dots; minimum window width increased to keep that line.
- Protected timers: an animation or loading error is logged instead of stopping the tool.

## 2.2.2 « Yerou » — 16/11/2026

- Start-up window in its own thread: shown from launch and closed as soon as the main window appears.
- Three-dot indicator on three orbits, without visible lines, in the main colour; placed between Refresh and Connection.
- Indicator next to « Generate full report » (button colour), visible while the report is generated; space reserved.

## 2.2.1 « Yerou » — 16/11/2026

- Three-dot indicator in front of Refresh (Summary), space reserved so nothing moves; start-up window during the first load.
- Author and copyright « © 2026 Nicolas AKA Yerou »; references to other projects removed.
- Shortcuts and taskbar named « Network Tools » (the « Networks Tools » shortcuts are replaced).
- Bigger icon and logo (square without margin, bigger symbol), in the 4 colours; bigger Intune icon.
- Version history and installation log opened with the user's default application (new Notepad).
- Options: window shown directly in the centre (a first window no longer appears and disappears).
- Wi-Fi: « Allow location » grants permission to the account opening the tool (device, applications, desktop applications); Settings opened only if Windows still refuses; blocking policy reported.
- VSAT pointing: « Locate (Windows / IP) » button removed (replaced by the small button in front of « Choose your city »).
- Summary: tile order always restored when an inactive, secondary or VPN adapter tile appears; Adapter tile between 20 and 100 Mb/s in ochre (and not in the main colour).
- Fix: error when opening Options (number of VLAN ranges).

## 2.2 « Yerou » — 16/11/2026

- Main colour chosen in Options: orange (default), green, raspberry or blue, with the Network-Tools colours; icon and logo in each colour; Desktop, Start menu and folder shortcuts updated automatically; white text on green and raspberry, dark text on orange and blue; with raspberry, darker alert colour.
- Header: language selector removed (still in Options); Light / Dark / Auto selector centred vertically and horizontally.
- Options: new layout (on the left shortcuts, notification area, language, theme, colour, network adapter, long tests; on the right the rest); window title without version number.
- Links and documents in blue: SSID (Wi-Fi), service names (Services), « Open the web page » (Printers), Manual and Infographic (Tools), « Login page » (Diagnostic, placed after Traceroute).
- Tools: Contact card in last position.
- Wi-Fi: « Allow location » explains where to enable access for desktop applications (the tool does not appear in the list).
- VSAT pointing: compass at 35 % of the width applied when the tab is shown and kept on resize (as long as the splitter is not moved by hand); small button in front of « Choose your city »: current position, city and coordinates filled in.
- Fixes: Quality tests and Services tabs (table context menu with a single action); opening Options; CA and EN languages visible again; log without false warnings (FortiClient, WinMerge); quick speed test result written to the log.

## 2.1.3 « Yerou » — 16/11/2026

- Long tests (speedtest, Internet queries, Windows commands) run in the background with an adjustable time limit (Options, 60 s by default): the interface no longer freezes, neither at start-up nor during the report; partial result if the connection is slow.
- Always opens on the computer's Summary tab.
- Summary: tile order kept, title slightly bigger than results, space under the title, a single font, full text in the tile (height increased only if one more line is needed).
- Quality tests: left part at the right width (full Suitability card); adapter throughput graph in Material style (smoothed curves, shaded areas, minimal grid, bullet legend).
- Report progress bar rebuilt: step, percentage, estimated time left, thin animated bar.
- Tools › SSH / Telnet as first card: saved hosts (« Add a host », « Saved hosts »), encrypted passwords (DPAPI) copied for 30 s when connecting; « Refresh the list » reads the system ARP table, the scan and the friendly names.
- Tools: file comparer (WinMerge if installed, otherwise built-in comparer).
- Options: choice of the setting types to export / import; tested services editable, exported and imported; configuration file saved in …\Config (old files moved from Reports).
- Network scan and tables: numeric order of IP addresses; friendly names in blue; Wi-Fi column widths kept.
- Copy and paste in all texts (right-click › Copy or Copy the card, Ctrl+C); Excel headers in brown text on orange.
- « Create a ticket » button removed; contact: admin@arantxa.fr.
- Fixes: Quality tests and Services tabs fully built; the full report continues if a step fails; opening without hourglass; VSAT pointing (compass at 35 % of the width as long as the splitter is not moved, fields as wide as the cards, no default city: help texts « Choose your city », « Latitude », « Longitude »); Wi-Fi: number of access points in blue pills with a white figure.

## 2.1.2 « Yerou » — 15/11/2026

- « VPN » tile: installed VPNs detected (MEGA VPN, NordVPN, Proton VPN, ExpressVPN, Surfshark, WireGuard…), active / inactive state, location country and WAN IP.
- Internet tile: WAN IP and city. Faster start-up (tabs built in the background), tables without jerks.
- Tabs on several lines when the window is narrow; shortcuts and taskbar named « Networks Tools ».
- VSAT pointing: VSAT sites editable and importable, satellites worldwide, Barcelona by default, compass graduated to the degree with N (blue) and E / S / W (green) on the circle.
- Useful links reorganised; Material 3 progress bar; network adapter at the bottom left in Options; closing animation removed.

## 2.1.1 « Yerou » — 15/11/2026

Nicolas AKA Yerou: the IT engineer who imagined Network-Tools to fix a network anywhere,
from the office to the field camp, from fibre to VSAT.
- Network diagnostic tool for Windows: summary, diagnostic, quality tests, services, Wi-Fi, VSAT pointing, Looking Glass, printers, network scan, repairs, manufacturer passwords, links and tools.
- All functions accessible (no expert mode).
- No predefined sites or VLANs: VLANs and network ranges defined in Options (name, CIDR range, to scan), offered in the network scan and exported / imported with the configuration.
- Material 3 style (orange), Roboto fonts, light / dark / auto themes, FR, ES, CA, EN languages.
