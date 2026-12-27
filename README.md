<img src="icono.png" width="96" alt="Nexora Setup logo">

# Nexora Setup

**English** | [Español](#español)

Just reinstalled Windows? Pick your apps, let it find your drivers and install everything from one window, instead of going website by website.

**[Download nexora-setup-setup.exe](https://github.com/JaviM01/nexora-setup/releases/latest/download/nexora-setup-setup.exe)** (under 1 MB, for 64-bit Windows 10 and 11)

![Choosing apps in Nexora Setup](apps-en.png)

- **The usual apps, ready to tick:** browsers, Steam, Epic Games, Discord, Spotify, VLC, OBS Studio, WinRAR and more.
- **What games need:** Visual C++, DirectX and .NET.
- **Finds your drivers:** NVIDIA and AMD graphics, AMD chipset, network, Bluetooth and other devices, whether missing or out of date.
- **Official sources only:** drivers come from NVIDIA, AMD and Microsoft's catalog, and only when they match your exact device.
- **Careful with your PC:** it checks each driver's signature or fingerprint and asks Windows for a restore point first.
- **Nothing runs in the background:** close the window and it's gone.
- English and Spanish. Updates itself. Written in Rust, with no browser inside.

![Drivers found by Nexora Setup](drivers-en.png)

### Good to know

- You need an internet connection. If Windows doesn't recognize your network card, install that driver first.
- Apps are installed with winget, which comes with Windows. If it's missing, update **App Installer** from the Microsoft Store. Arke comes from its GitHub page.
- AMD drivers open AMD's own installer: follow its steps and Nexora Setup waits for it.
- It never touches the BIOS.
- It's a new app and has been tested on few PCs. AMD graphics in particular haven't been tested yet.

### If Windows shows a warning when installing

You may see "Windows protected your PC", because the app does not have a paid certificate. Click **More info**, then **Run anyway**.

### What data it sends

No telemetry and no account. To find drivers, it looks up your device models and identifiers on the NVIDIA, AMD and Microsoft websites. It connects to GitHub to check for a new version, once a day at most, and to download Arke if you pick it.

Product names and logos belong to their owners. Nexora is not affiliated with them.

---

## Español

¿Acabas de formatear? Elige tus programas, deja que encuentre tus drivers e instálalo todo desde una sola ventana, sin ir web por web.

**[Descargar nexora-setup-setup.exe](https://github.com/JaviM01/nexora-setup/releases/latest/download/nexora-setup-setup.exe)** (menos de 1 MB, para Windows 10 y 11 de 64 bits)

![Elegir programas en Nexora Setup](apps-es.png)

- **Los programas de siempre, listos para marcar:** navegadores, Steam, Epic Games, Discord, Spotify, VLC, OBS Studio, WinRAR y más.
- **Lo que piden los juegos:** Visual C++, DirectX y .NET.
- **Encuentra tus drivers:** gráficas NVIDIA y AMD, chipset AMD, red, Bluetooth y otros dispositivos, tanto si faltan como si hay versión nueva.
- **Solo sitios oficiales:** los drivers vienen de NVIDIA, AMD y el catálogo de Microsoft, y solo si son para tu dispositivo exacto.
- **Con cuidado:** comprueba la firma o la huella de cada driver y antes pide a Windows un punto de restauración.
- **No deja nada en segundo plano:** al cerrar la ventana, se acaba.
- En español y en inglés. Se actualiza sola. Escrita en Rust, sin navegador dentro.

![Drivers encontrados por Nexora Setup](drivers-es.png)

### Conviene saber

- Hace falta conexión a internet. Si Windows no reconoce tu tarjeta de red, instala antes ese driver.
- Los programas se instalan con winget, que viene con Windows. Si falta, actualiza **Instalador de aplicación** desde Microsoft Store. Arke viene de su página de GitHub.
- Los drivers de AMD abren el instalador de AMD: sigue sus pasos y Nexora Setup lo espera.
- La BIOS no la toca nunca.
- Es una aplicación nueva y se ha probado en pocos PC. Las gráficas AMD, en concreto, aún no se han probado.

### Si Windows muestra un aviso al instalar

Puede salir «Windows protegió su PC», porque la aplicación no tiene un certificado de pago. Pulsa **Más información** y luego **Ejecutar de todas formas**.

### Qué datos envía

Ni telemetría ni cuentas. Para encontrar drivers, consulta los modelos e identificadores de tus dispositivos en las webs de NVIDIA, AMD y Microsoft. Se conecta a GitHub para mirar si hay versión nueva, como mucho una vez al día, y para descargar Arke si lo eliges.

Los nombres y logos de los programas son de sus dueños. Nexora no tiene relación con ellos.
