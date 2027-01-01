<p align="center"><a href="../README.md">English</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <b>Català</b></p>

<p align="center">
  <img src="../logo.png" width="96" alt="Logotip de Network Tools">
</p>

<h1 align="center">Network Tools</h1>

<p align="center"><b>Diagnòstic de xarxa per a Windows, amb estil Material Design 3</b><br>
Versió estable «Sparky»: <a href="https://github.com/Yeroushalaim/Network-Tools-Releases/releases/latest">última Release</a> (GitHub) · Microsoft Store: «Phénix» · 2.4.32: versió anterior, només correccions</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-F16E22?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-F16E22?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design%203-F16E22?style=flat-square" alt="WPF Material Design 3">
  <img src="https://img.shields.io/badge/idiomes-FR%20%7C%20ES%20%7C%20CA%20%7C%20EN-F16E22?style=flat-square" alt="Idiomes">
  <img src="https://img.shields.io/badge/permisos-administrador-5A4C42?style=flat-square" alt="Permisos d'administrador">
</p>

---

## 🟠 D'un cop d'ull

Network Tools comprova la connexió d'un equip Windows i ajuda a reparar-la. El **Tauler** mostra l'estat de cada element en rajoles de colors: verd si tot va bé, groc per vigilar, vermell si hi ha un problema, gris si l'element està inactiu.

| Rajola | Què mostra |
|---|---|
| Ordinador · Internet · Targeta activa | Nom de l'equip, accés a Internet (detecció de portal captiu), targeta que porta la connexió i la seva velocitat |
| IP pública · Velocitat · IP / Passarel·la · Senyal Wi-Fi | Proveïdor, prova de velocitat, adreça i VLAN de l'equip, qualitat del senyal |
| Perfil i llindars · Latència · DNS · VPN | Tipus de connexió (fibra, ADSL, 4G/5G, Starlink, VSAT…), latència, fluctuació i pèrdues comparades amb els llindars, resolució de noms, estat de la VPN |
| Trànsit en directe · Ping continu | Gràfiques en temps real, que es poden separar en una finestra fixable |

Les rajoles Wi-Fi, targetes i VPN porten un interruptor: connectar o desconnectar el Wi-Fi, activar o desactivar una targeta, iniciar o tancar el client VPN.

## 🎨 Aparença

<p>
  <img src="https://img.shields.io/badge/Taronja-F16E22?style=for-the-badge" alt="Taronja">
  <img src="https://img.shields.io/badge/Verd-44841A?style=for-the-badge" alt="Verd">
  <img src="https://img.shields.io/badge/Gerd-E70052?style=for-the-badge" alt="Gerd">
  <img src="https://img.shields.io/badge/Blau-0B9CDA?style=for-the-badge" alt="Blau">
</p>

- Quatre colors dominants, cadascun amb el seu logotip i la seva icona.
- Tema clar, fosc o automàtic (el de Windows).
- Francès, espanyol, català i anglès.
- Icona al costat del rellotge: targeta amb velocitats i ping continu, que es pot fixar on vulgueu, inici amagat amb Windows opcional.

## 🧰 Funcions

| Pestanya | Què fa |
|---|---|
| **Tauler** | Anàlisi completa en iniciar i a petició, anàlisi lleugera automàtica (de 15 s a 1 h) i a cada canvi de xarxa |
| **Diagnòstic** | Prova de connexió guiada, MTU (amb la MTU efectiva i l'ordre per configurar-la), hora, proxy, seguretat, traceroute |
| **Proves de qualitat** | Velocitat (Fast.com, Cloudflare o LibreSpeed), prova sota càrrega amb un barem segons el tipus de connexió, historial de proves |
| **Serveis** | Disponibilitat dels serveis en línia habituals (correu, emmagatzematge, videotrucades…), per vigilar o fora de servei |
| **Wi-Fi** | Punts d'accés visibles, senyal, ocupació dels canals i canals recomanats, activació de la targeta Wi-Fi |
| **Impressores** | Impressores instal·lades (virtuals com a opció), cua d'impressió, reinici de l'spooler |
| **Enllaços útils** | Pàgines de prova en línia, seguiment de satèl·lits i d'avaries, tarifes per país |
| **Eines** | Connexió SSH / Telnet, fabricant d'una adreça MAC, equips del lloc, generador de contrasenyes |
| **Escaneig de xarxa** | Dispositius de la xarxa local: nom, MAC, fabricant, tipus (inclosos els objectes connectats), ports, seguiment dels dispositius nous; cerca en línia dels fabricants desconeguts, com a opció |
| **Reparació** | Buidar la memòria cau DNS, renovar l'adreça IP, restablir Winsock i TCP/IP, reiniciar la targeta de xarxa |
| **Contrasenyes** | Credencials d'accés per defecte dels equips (adreça, usuari, contrasenya), filtrables per marca o model |

- **Perfils de connexió**: llindars de latència, fluctuació i pèrdues per tipus d'enllaç, inclòs un perfil personalitzat.
- **Totes les taules**: copiar una cel·la (Ctrl+C), una fila, tota la taula o només una ordre.
- **Configuració**: exportació i importació (fitxer .json), compartida amb la versió 2.4.
- **Historial de versions**: pàgina amb els colors del tema.

### 🧩 Mòduls

Fitxers `.dll` desats a la carpeta `Modules`. Un mòdul absent no apareix ni a les pestanyes ni a les Opcions.

| Mòdul | Contingut |
|---|---|
| **Apuntament VSAT** | Satèl·lit, posició de l'antena (ciutat, coordenades, llocs desats), declinació magnètica WMM2025, azimut vertader i magnètic, elevació, inclinació del LNB, brúixola |
| **Looking Glass** | Rutes d'Internet vistes des de fora: prefix i origen (RIPEstat), camins AS per col·lector, looking glass públics |
| **Terminal** (mode expert) | Terminal PowerShell integrat, com a administrador o amb el compte de l'usuari connectat, recordatori d'ordres |
| **Servidors** (mode expert) | Servidors temporals TFTP, FTP, SFTP/SCP i receptor de traps SNMP (durada limitada, tallafoc limitat a la xarxa local); clients SNMP, SCP, TFTP i SFTP |

## 📦 Obtenir l'eina

Les versions estables es publiquen a les **[Releases de Network-Tools-Releases](https://github.com/Yeroushalaim/Network-Tools-Releases/releases/latest)**:

- **`Network Tools_vX.Y.Z_Setup.exe`**: instal·la l'eina a `C:\Program Files\Network Tools`, amb una drecera al menú Inici i a l'Escriptori. Tornar a executar el Setup d'una versió més recent l'actualitza conservant els ajustos. Desinstal·lació des de Configuració › Aplicacions.
- **`Network Tools_vX.Y.Z.zip`**: versió portable. Descomprimir i executar `Network-Tools.exe` (autònom, sense instal·lar .NET), amb els seus idiomes i la carpeta `Modules`.

L'exe no està signat: en el primer inici, Windows pot mostrar «Windows ha protegit l'ordinador»; feu clic a «Més informació» i després a «Executa igualment».

**Versió 2.4**: darrera versió 2.4.32 (PowerShell i Windows Forms), publicada a la Release `2.4.32` del dipòsit privat (ZIP, accés restringit). Només rep correccions. Descomprimir el ZIP, copiar la carpeta `Network Tools` a `C:\Program Files` i executar `Network-Tools.lnk` (la drecera apunta a aquesta carpeta).

Els ajustos, registres i informes són a `C:\ProgramData\Network Tools`, comuns a totes les versions.

## 🛠 Per a desenvolupadors

| Carpeta | Contingut |
|---|---|
| `src/NetworkTools.Core` | Nucli comú: camins, ajustos, registre, idiomes, paleta, contracte dels mòduls. Sense interfície: servirà també per a la versió web. |
| `src/NetworkTools.Reseau` | Mesures de xarxa en C#: targetes, IP, DNS, Wi-Fi, VPN, Internet, latència, velocitat, prova sota càrrega, escaneig, VLAN, perfils i l'anàlisi del Tauler. |
| `src/NetworkTools.Interface` | Interfície comuna (WPF, Material Design): tema, botons, targetes, camps, taules, pictogrames, gràfiques. Compartida per l'aplicació i els mòduls. |
| `src/NetworkTools.App` | Aplicació WPF: finestres, pestanyes, Opcions, àrea de notificació, carregador de mòduls. |
| `src/NetworkTools.Module.Vsat` | Mòdul Apuntament VSAT. |
| `src/NetworkTools.Module.LookingGlass` | Mòdul Looking Glass. |
| `src/NetworkTools.Module.Terminal` | Mòdul Terminal (mode expert). |
| `src/NetworkTools.Module.Serveurs` | Mòdul Servidors (mode expert). |
| `installeur` | Script Inno Setup de l'instal·lador (Setup.exe). |
| `tests/NetworkTools.Tests` | Proves automàtiques: rangs de xarxa, llindars dels perfils, detecció del tipus de connexió, càlculs d'apuntament. |
| `.github/workflows` | Compilació automàtica: traduccions verificades, proves, exe únic i autònom amb els seus mòduls, instal·lador; Release publicada per a cada versió estable enviada a `main`. |

Branques: `main` (versió estable), `3.0.x` (correccions), `3.1.0-betaN` (novetats).

Compilar al propi equip, amb l'SDK de .NET 10:

```
dotnet publish src/NetworkTools.App/NetworkTools.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o publie
```
## 📌 Tauler

<img width="1613" height="809" alt="image" src="https://github.com/user-attachments/assets/77b9acb8-afbe-465d-8d76-e6a5e9ccaf97" />

## 📌 Exemples d'altres pestanyes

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

## ⚖ Llicència

Network Tools es publica sota la **Llicència v2**: tots els drets reservats, gratuïta per a qualsevol ús no comercial (particulars, associacions, ONG), descàrrega només des de la font oficial (sense redistribució), atribució obligatòria («Network Tools — Yerou»), sense modificació ni revenda sense consentiment per escrit, només ús adequat (els teus propis equips i xarxes), i reserva davant la mineria de dades i l'entrenament d'IA. Veure [LICENSE](../LICENSE). També en [English](../LICENSE) · [Français](LICENSE.fr.md) · [Español](LICENSE.es.md) — text català: [LICENSE.ca.md](LICENSE.ca.md).

## ⚖ Fonts i llicències

Network Tools utilitza aquests serveis i dades externs, respectant-ne les condicions:
- **IPinfo** (IP pública, proveïdor, ciutat) — IP address data powered by IPinfo.
- **CelesTrak** (òrbites i estats dels satèl·lits) — política d'ús respectada: una mateixa pàgina com a màxim una vegada per hora, baixades aturades davant qualsevol error.
- **OpenStreetMap / Nominatim** (cerca de lloc) — dades © col·laboradors d'OpenStreetMap, ODbL; una sol·licitud per segon com a màxim.
- **RIPEstat** (Looking Glass), **macvendors.com** (opció), **Cloudflare Speed Test**, fonts RSS de la barra de desplaçament.
- Integrats: **SGP.NET** (MIT), **Material Design In XAML Toolkit** (MIT), **.NET** (MIT), **Unicode CLDR** (llicència Unicode V3), **Natural Earth** i **NOAA WMM2025** (domini públic), registre OUI de l'IEEE.

Llista completa i avisos de llicència: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). A l'eina: Opcions › Versió › Fonts i llicències.

## 🔥 Phénix

El nom de la versió ve de Phénix (Fènix), hereu de Sparky. Ha agafat el relleu, en sentit literal, per vetllar per la teva connexió dia i nit. Talls, pèrdues de paquets, DNS capriciosos: tot acaba en cendres, menys el teu ping. [La seva història](https://www.alejandro-nicolas.fr)

## ☕ Donar suport

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
