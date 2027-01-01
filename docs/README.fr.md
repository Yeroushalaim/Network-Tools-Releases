<p align="center"><a href="../README.md">English</a> · <b>Français</b> · <a href="README.es.md">Español</a> · <a href="README.ca.md">Català</a></p>

<p align="center">
  <img src="../logo.png" width="96" alt="Logo Network Tools">
</p>

<h1 align="center">Network Tools</h1>

<p align="center"><b>Diagnostic réseau pour Windows, au style Material Design 3</b><br>
Version stable « Sparky » : <a href="https://github.com/Yeroushalaim/Network-Tools-Releases/releases/latest">dernière Release</a> (GitHub) · Microsoft Store : « Phénix » · 2.4.32 : ancienne version, corrections uniquement</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-F16E22?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-F16E22?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design%203-F16E22?style=flat-square" alt="WPF Material Design 3">
  <img src="https://img.shields.io/badge/langues-FR%20%7C%20ES%20%7C%20CA%20%7C%20EN-F16E22?style=flat-square" alt="Langues">
  <img src="https://img.shields.io/badge/droits-administrateur-5A4C42?style=flat-square" alt="Droits administrateur">
</p>

---

## 🟠 En un coup d'œil

Network Tools vérifie la connexion d'un poste Windows et aide à la réparer. Le **Tableau de bord** affiche l'état de chaque élément sous forme de tuiles colorées : vert si tout va bien, jaune à surveiller, rouge en cas de problème, gris si l'élément est inactif.

| Tuile | Ce qu'elle montre |
|---|---|
| Ordinateur · Internet · Carte active | Nom du poste, accès à Internet (portail captif détecté), carte qui porte la connexion et sa vitesse |
| IP publique · Débit · IP / Passerelle · Signal Wi-Fi | Fournisseur, test de débit, adresse et VLAN du poste, qualité du signal |
| Profil et seuils · Latence · DNS · VPN | Type de connexion (fibre, ADSL, 4G/5G, Starlink, VSAT…), latence, gigue et pertes comparées aux seuils, résolution des noms, état du VPN |
| Trafic en direct · Ping continu | Courbes en temps réel, détachables dans une fenêtre épinglable |

Les tuiles Wi-Fi, cartes et VPN portent un interrupteur : connecter ou déconnecter le Wi-Fi, activer ou désactiver une carte, démarrer ou fermer le client VPN.

## 🎨 Apparence

<p>
  <img src="https://img.shields.io/badge/Orange-F16E22?style=for-the-badge" alt="Orange">
  <img src="https://img.shields.io/badge/Vert-44841A?style=for-the-badge" alt="Vert">
  <img src="https://img.shields.io/badge/Framboise-E70052?style=for-the-badge" alt="Framboise">
  <img src="https://img.shields.io/badge/Bleu-0B9CDA?style=for-the-badge" alt="Bleu">
</p>

- Quatre couleurs dominantes, avec un logo et une icône assortis à chacune.
- Thème clair, sombre, ou automatique (celui de Windows).
- Français, espagnol, catalan et anglais.
- Icône près de l'horloge : carte avec débits et ping continu, à épingler où vous voulez, démarrage caché avec Windows possible.

## 🧰 Fonctions

| Onglet | Ce qu'il fait |
|---|---|
| **Tableau de bord** | Analyse complète au démarrage et sur demande, analyse légère automatique (de 15 s à 1 h) et à chaque changement de réseau |
| **Diagnostic** | Test de connexion guidé, MTU (avec la MTU efficace et la commande pour la régler), heure, proxy, sécurité, traceroute |
| **Tests qualité** | Débit (Fast.com, Cloudflare ou LibreSpeed), test sous charge avec un barème selon le type de connexion, historique des tests |
| **Services** | Disponibilité des services en ligne courants (messagerie, stockage, visio…), à surveiller ou hors service |
| **Wi-Fi** | Points d'accès visibles, signal, occupation des canaux et canaux conseillés, activation de la carte Wi-Fi |
| **Imprimantes** | Imprimantes installées (virtuelles en option), file d'impression, redémarrage du spouleur |
| **Liens utiles** | Pages de test en ligne, suivi des satellites et des pannes, forfaits par pays |
| **Outils** | Connexion SSH / Telnet, fabricant d'une adresse MAC, équipements du site, générateur de mots de passe |
| **Scan réseau** | Appareils du réseau local : nom, MAC, fabricant, type (dont les objets connectés), ports, suivi des nouveaux appareils ; recherche des fabricants inconnus en ligne, en option |
| **Réparation** | Vider le cache DNS, renouveler l'adresse IP, réinitialiser Winsock et TCP/IP, redémarrer la carte réseau |
| **Mots de passe** | Identifiants d'accès par défaut des équipements (adresse, utilisateur, mot de passe), filtrables par marque ou modèle |

- **Profils de connexion** : seuils de latence, gigue et pertes par type de lien, dont un profil personnalisé.
- **Tous les tableaux** : copier une cellule (Ctrl+C), une ligne, tout le tableau, ou seulement une commande.
- **Configuration** : export et import (fichier .json), partagée avec la version 2.4.
- **Historique des versions** : page aux couleurs du thème.

### 🧩 Modules

Des fichiers `.dll` déposés dans le dossier `Modules`. Un module absent n'apparaît ni dans les onglets ni dans les Options.

| Module | Contenu |
|---|---|
| **Pointage VSAT** | Satellite, position de l'antenne (ville, coordonnées, sites enregistrés), déclinaison magnétique WMM2025, azimut vrai et magnétique, élévation, inclinaison du LNB, boussole |
| **Looking Glass** | Routes Internet vues de l'extérieur : préfixe et origine (RIPEstat), chemins AS par collecteur, looking glass publics |
| **Terminal** (mode expert) | Terminal PowerShell intégré, en administrateur ou avec le compte de l'utilisateur connecté, aide-mémoire des commandes |
| **Serveurs** (mode expert) | Serveurs temporaires TFTP, FTP, SFTP/SCP et récepteur de traps SNMP (durée limitée, pare-feu limité au réseau local) ; clients SNMP, SCP, TFTP et SFTP |

## 📦 Récupérer l'outil

Les versions stables sont publiées dans les **[Releases de Network-Tools-Releases](https://github.com/Yeroushalaim/Network-Tools-Releases/releases/latest)** :

- **`Network Tools_vX.Y.Z_Setup.exe`** : installe l'outil dans `C:\Program Files\Network Tools`, avec un raccourci dans le menu Démarrer et sur le Bureau. Relancer le Setup d'une version plus récente met à jour en gardant les réglages. Désinstallation depuis Paramètres › Applications.
- **`Network Tools_vX.Y.Z.zip`** : version portable. Décompresser, puis lancer `Network-Tools.exe` (autonome, sans installation de .NET), avec ses langues et le dossier `Modules`.

L'exe n'est pas signé : au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur » ; cliquer sur « Informations complémentaires » puis « Exécuter quand même ».

**Version 2.4** : dernière version 2.4.32 (PowerShell et Windows Forms), publiée en Release `2.4.32` du dépôt privé (ZIP, accès réservé). Elle ne reçoit plus que des corrections. Extraire le ZIP, copier le dossier `Network Tools` dans `C:\Program Files`, puis lancer `Network-Tools.lnk` (le raccourci vise ce dossier).

Les réglages, journaux et rapports sont dans `C:\ProgramData\Network Tools`, communs à toutes les versions.

## 🛠 Pour les développeurs

| Dossier | Contenu |
|---|---|
| `src/NetworkTools.Core` | Cœur commun : chemins, réglages, journal, langues, palette, contrat des modules. Sans interface : il servira aussi à la version web. |
| `src/NetworkTools.Reseau` | Mesures réseau en C# : cartes, IP, DNS, Wi-Fi, VPN, Internet, latence, débit, test sous charge, scan, VLAN, profils, et l'analyse du Tableau de bord. |
| `src/NetworkTools.Interface` | Interface commune (WPF, Material Design) : thème, boutons, cartes, champs, tableaux, pictogrammes, courbes. Partagée par l'application et les modules. |
| `src/NetworkTools.App` | Application WPF : fenêtres, onglets, Options, zone de notification, chargeur de modules. |
| `src/NetworkTools.Module.Vsat` | Module Pointage VSAT. |
| `src/NetworkTools.Module.LookingGlass` | Module Looking Glass. |
| `src/NetworkTools.Module.Terminal` | Module Terminal (mode expert). |
| `src/NetworkTools.Module.Serveurs` | Module Serveurs (mode expert). |
| `installeur` | Script Inno Setup de l'installateur (Setup.exe). |
| `tests/NetworkTools.Tests` | Tests automatiques : plages réseau, seuils des profils, détection du type de connexion, calculs de pointage. |
| `.github/workflows` | Compilation automatique : traductions vérifiées, tests, exe unique et autonome avec ses modules, installateur ; Release publiée pour chaque version stable envoyée sur `main`. |

Branches : `main` (version stable), `3.0.x` (corrections), `3.1.0-betaN` (nouveautés).

Compiler sur son poste, avec le SDK .NET 10 :

```
dotnet publish src/NetworkTools.App/NetworkTools.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o publie
```
## 📌 Tableau de bord

<img width="1613" height="809" alt="image" src="https://github.com/user-attachments/assets/77b9acb8-afbe-465d-8d76-e6a5e9ccaf97" />

## 📌 Exemples autres onglets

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

<img width="860" height="683" alt="image" src="https://github.com/user-attachments/assets/bc31e77f-b622-424d-a7ac-6f1c0c3a30dc" />


## ⚖ Licence

Network Tools est publié sous la **Licence v2** : tous droits réservés, gratuit pour tout usage non commercial (particuliers, associations, ONG), téléchargement uniquement depuis la source officielle (pas de redistribution), attribution obligatoire (« Network Tools — Yerou »), sans modification ni revente sans accord écrit, usage approprié uniquement (vos propres équipements et réseaux), et réserve contre la fouille de données et l'entraînement d'IA. Voir [LICENSE](../LICENSE). Aussi en [English](../LICENSE) · [Español](LICENSE.es.md) · [Català](LICENSE.ca.md) — texte français : [LICENSE.fr.md](LICENSE.fr.md).

## ⚖ Sources et licences

Network Tools utilise ces services et données externes, dans le respect de leurs conditions :
- **IPinfo** (IP publique, fournisseur, ville) — IP address data powered by IPinfo.
- **CelesTrak** (orbites et statuts des satellites) — politique d'utilisation respectée : une même page au plus une fois par heure, téléchargements arrêtés sur toute erreur.
- **OpenStreetMap / Nominatim** (recherche de lieu) — données © OpenStreetMap contributors, ODbL ; une requête par seconde au plus.
- **RIPEstat** (Looking Glass), **macvendors.com** (option), **Cloudflare Speed Test**, flux RSS de la barre défilante.
- Intégrés : **SGP.NET** (MIT), **Material Design In XAML Toolkit** (MIT), **.NET** (MIT), **Unicode CLDR** (licence Unicode V3), **Natural Earth** et **NOAA WMM2025** (domaine public), registre OUI de l'IEEE.

Liste complète et avis de licence : [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Dans l'outil : Options › Version › Sources et licences.

## 🔥 Phénix

Le nom de la version vient de Phénix, héritier de Sparky. Il a repris le flambeau, au sens propre, pour veiller sur votre connexion jour et nuit. Coupures, pertes de paquets, DNS boudeurs : tout finit en cendres, sauf votre ping. [Son histoire](https://www.alejandro-nicolas.fr)

## ☕ Soutenir

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
