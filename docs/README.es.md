<p align="center"><a href="../README.md">English</a> · <a href="README.fr.md">Français</a> · <b>Español</b> · <a href="README.ca.md">Català</a></p>

<p align="center">
  <img src="../logo.png" width="96" alt="Logotipo de Network Tools">
</p>

<h1 align="center">Network Tools</h1>

<p align="center"><b>Diagnóstico de red para Windows, con estilo Material Design 3</b><br>
Versión estable «Sparky»: <a href="https://github.com/Yeroushalaim/Network-Tools-Releases/releases/latest">última Release</a> (GitHub) · Microsoft Store: «Phénix» · 2.4.32: versión anterior, solo correcciones</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-F16E22?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-F16E22?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design%203-F16E22?style=flat-square" alt="WPF Material Design 3">
  <img src="https://img.shields.io/badge/idiomas-FR%20%7C%20ES%20%7C%20CA%20%7C%20EN-F16E22?style=flat-square" alt="Idiomas">
  <img src="https://img.shields.io/badge/permisos-administrador-5A4C42?style=flat-square" alt="Permisos de administrador">
</p>

---

## 🟠 De un vistazo

Network Tools comprueba la conexión de un equipo Windows y ayuda a repararla. El **Panel** muestra el estado de cada elemento en mosaicos de colores: verde si todo va bien, amarillo para vigilar, rojo si hay un problema, gris si el elemento está inactivo.

| Mosaico | Qué muestra |
|---|---|
| Ordenador · Internet · Tarjeta activa | Nombre del equipo, acceso a Internet (detección de portal cautivo), tarjeta que lleva la conexión y su velocidad |
| IP pública · Velocidad · IP / Puerta de enlace · Señal Wi-Fi | Proveedor, prueba de velocidad, dirección y VLAN del equipo, calidad de la señal |
| Perfil y umbrales · Latencia · DNS · VPN | Tipo de conexión (fibra, ADSL, 4G/5G, Starlink, VSAT…), latencia, jitter y pérdidas comparados con los umbrales, resolución de nombres, estado de la VPN |
| Tráfico en directo · Ping continuo | Gráficas en tiempo real, que se pueden separar en una ventana fijable |

Los mosaicos Wi-Fi, tarjetas y VPN llevan un interruptor: conectar o desconectar el Wi-Fi, activar o desactivar una tarjeta, iniciar o cerrar el cliente VPN.

## 🎨 Apariencia

<p>
  <img src="https://img.shields.io/badge/Naranja-F16E22?style=for-the-badge" alt="Naranja">
  <img src="https://img.shields.io/badge/Verde-44841A?style=for-the-badge" alt="Verde">
  <img src="https://img.shields.io/badge/Frambuesa-E70052?style=for-the-badge" alt="Frambuesa">
  <img src="https://img.shields.io/badge/Azul-0B9CDA?style=for-the-badge" alt="Azul">
</p>

- Cuatro colores dominantes, cada uno con su logotipo y su icono.
- Tema claro, oscuro o automático (el de Windows).
- Francés, español, catalán e inglés.
- Icono junto al reloj: tarjeta con velocidades y ping continuo, que se puede fijar donde quiera, inicio oculto con Windows opcional.

## 🧰 Funciones

| Pestaña | Qué hace |
|---|---|
| **Panel** | Análisis completo al iniciar y a petición, análisis ligero automático (de 15 s a 1 h) y en cada cambio de red |
| **Diagnóstico** | Prueba de conexión guiada, MTU (con la MTU efectiva y el comando para configurarla), hora, proxy, seguridad, traceroute |
| **Pruebas de calidad** | Velocidad (Fast.com, Cloudflare o LibreSpeed), prueba bajo carga con un baremo según el tipo de conexión, historial de pruebas |
| **Servicios** | Disponibilidad de los servicios en línea habituales (correo, almacenamiento, videollamadas…), para vigilar o fuera de servicio |
| **Wi-Fi** | Puntos de acceso visibles, señal, ocupación de los canales y canales recomendados, activación de la tarjeta Wi-Fi |
| **Impresoras** | Impresoras instaladas (virtuales como opción), cola de impresión, reinicio del spooler |
| **Enlaces útiles** | Páginas de prueba en línea, seguimiento de satélites y de averías, tarifas por país |
| **Herramientas** | Conexión SSH / Telnet, fabricante de una dirección MAC, equipos del sitio, generador de contraseñas |
| **Escaneo de red** | Dispositivos de la red local: nombre, MAC, fabricante, tipo (incluidos los objetos conectados), puertos, seguimiento de los dispositivos nuevos; búsqueda en línea de fabricantes desconocidos, como opción |
| **Reparación** | Vaciar la caché DNS, renovar la dirección IP, restablecer Winsock y TCP/IP, reiniciar la tarjeta de red |
| **Contraseñas** | Credenciales de acceso por defecto de los equipos (dirección, usuario, contraseña), filtrables por marca o modelo |

- **Perfiles de conexión**: umbrales de latencia, jitter y pérdidas por tipo de enlace, incluido un perfil personalizado.
- **Todas las tablas**: copiar una celda (Ctrl+C), una fila, toda la tabla o solo un comando.
- **Configuración**: exportación e importación (archivo .json), compartida con la versión 2.4.
- **Historial de versiones**: página con los colores del tema.

### 🧩 Módulos

Archivos `.dll` colocados en la carpeta `Modules`. Un módulo ausente no aparece ni en las pestañas ni en las Opciones.

| Módulo | Contenido |
|---|---|
| **Apuntamiento VSAT** | Satélite, posición de la antena (ciudad, coordenadas, sitios guardados), declinación magnética WMM2025, acimut verdadero y magnético, elevación, inclinación del LNB, brújula |
| **Looking Glass** | Rutas de Internet vistas desde fuera: prefijo y origen (RIPEstat), rutas AS por colector, looking glass públicos |
| **Terminal** (modo experto) | Terminal PowerShell integrado, como administrador o con la cuenta del usuario conectado, chuleta de comandos |
| **Servidores** (modo experto) | Servidores temporales TFTP, FTP, SFTP/SCP y receptor de traps SNMP (duración limitada, cortafuegos limitado a la red local); clientes SNMP, SCP, TFTP y SFTP |

## 📦 Obtener la herramienta

Las versiones estables se publican en las **[Releases de Network-Tools-Releases](https://github.com/Yeroushalaim/Network-Tools-Releases/releases/latest)**:

- **`Network Tools_vX.Y.Z_Setup.exe`**: instala la herramienta en `C:\Program Files\Network Tools`, con un acceso directo en el menú Inicio y en el Escritorio. Volver a ejecutar el Setup de una versión más reciente la actualiza conservando los ajustes. Desinstalación desde Configuración › Aplicaciones.
- **`Network Tools_vX.Y.Z.zip`**: versión portátil. Descomprimir y ejecutar `Network-Tools.exe` (autónomo, sin instalar .NET), con sus idiomas y la carpeta `Modules`.

El exe no está firmado: en el primer inicio, Windows puede mostrar «Windows protegió su PC»; hacer clic en «Más información» y luego en «Ejecutar de todas formas».

**Versión 2.4**: última versión 2.4.32 (PowerShell y Windows Forms), publicada en la Release `2.4.32` del repositorio privado (ZIP, acceso restringido). Solo recibe correcciones. Descomprimir el ZIP, copiar la carpeta `Network Tools` en `C:\Program Files` y ejecutar `Network-Tools.lnk` (el acceso directo apunta a esa carpeta).

Los ajustes, registros e informes están en `C:\ProgramData\Network Tools`, comunes a todas las versiones.

## 🛠 Para desarrolladores

| Carpeta | Contenido |
|---|---|
| `src/NetworkTools.Core` | Núcleo común: rutas, ajustes, registro, idiomas, paleta, contrato de los módulos. Sin interfaz: servirá también para la versión web. |
| `src/NetworkTools.Reseau` | Medidas de red en C#: tarjetas, IP, DNS, Wi-Fi, VPN, Internet, latencia, velocidad, prueba bajo carga, escaneo, VLAN, perfiles y el análisis del Panel. |
| `src/NetworkTools.Interface` | Interfaz común (WPF, Material Design): tema, botones, tarjetas, campos, tablas, pictogramas, gráficas. Compartida por la aplicación y los módulos. |
| `src/NetworkTools.App` | Aplicación WPF: ventanas, pestañas, Opciones, área de notificación, cargador de módulos. |
| `src/NetworkTools.Module.Vsat` | Módulo Apuntamiento VSAT. |
| `src/NetworkTools.Module.LookingGlass` | Módulo Looking Glass. |
| `src/NetworkTools.Module.Terminal` | Módulo Terminal (modo experto). |
| `src/NetworkTools.Module.Serveurs` | Módulo Servidores (modo experto). |
| `installeur` | Script Inno Setup del instalador (Setup.exe). |
| `tests/NetworkTools.Tests` | Pruebas automáticas: rangos de red, umbrales de los perfiles, detección del tipo de conexión, cálculos de apuntamiento. |
| `.github/workflows` | Compilación automática: traducciones verificadas, pruebas, exe único y autónomo con sus módulos, instalador; Release publicada para cada versión estable enviada a `main`. |

Ramas: `main` (versión estable), `3.0.x` (correcciones), `3.1.0-betaN` (novedades).

Compilar en el propio equipo, con el SDK de .NET 10:

```
dotnet publish src/NetworkTools.App/NetworkTools.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o publie
```
## 📌 Panel

<img width="1613" height="809" alt="image" src="https://github.com/user-attachments/assets/77b9acb8-afbe-465d-8d76-e6a5e9ccaf97" />

## 📌 Ejemplos de otras pestañas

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

## ⚖ Licencia

Network Tools se publica bajo la **Licencia v2**: todos los derechos reservados, gratuita para cualquier uso no comercial (particulares, asociaciones, ONG), descarga solo desde la fuente oficial (sin redistribución), atribución obligatoria («Network Tools — Yerou»), sin modificación ni reventa sin consentimiento por escrito, solo uso adecuado (tus propios equipos y redes), y reserva frente a la minería de datos y el entrenamiento de IA. Ver [LICENSE](../LICENSE). También en [English](../LICENSE) · [Français](LICENSE.fr.md) · [Català](LICENSE.ca.md) — texto español: [LICENSE.es.md](LICENSE.es.md).

## ⚖ Fuentes y licencias

Network Tools utiliza estos servicios y datos externos, respetando sus condiciones:
- **IPinfo** (IP pública, proveedor, ciudad) — IP address data powered by IPinfo.
- **CelesTrak** (órbitas y estados de los satélites) — política de uso respetada: una misma página como máximo una vez por hora, descargas detenidas ante cualquier error.
- **OpenStreetMap / Nominatim** (búsqueda de lugar) — datos © colaboradores de OpenStreetMap, ODbL; una solicitud por segundo como máximo.
- **RIPEstat** (Looking Glass), **macvendors.com** (opción), **Cloudflare Speed Test**, fuentes RSS de la barra de desplazamiento.
- Integrados: **SGP.NET** (MIT), **Material Design In XAML Toolkit** (MIT), **.NET** (MIT), **Unicode CLDR** (licencia Unicode V3), **Natural Earth** y **NOAA WMM2025** (dominio público), registro OUI del IEEE.

Lista completa y avisos de licencia: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). En la herramienta: Opciones › Versión › Fuentes y licencias.

## 🔥 Phénix

El nombre de la versión viene de Phénix (Fénix), heredero de Sparky. Ha tomado el relevo, en sentido literal, para velar por tu conexión día y noche. Cortes, pérdidas de paquetes, DNS caprichosos: todo acaba en cenizas, menos tu ping. [Su historia](https://www.alejandro-nicolas.fr)

## ☕ Apoyar

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
