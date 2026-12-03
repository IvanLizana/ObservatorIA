<div align="center">
  <img src="imagenes/astroremoto.png" width="360" alt="AstroRemoto" />
  <br><br>
  <img src="https://img.shields.io/badge/ASTROREMOTO-Precision_Software-blue?style=for-the-badge" alt="AstroRemoto" />
  <br>
  <p>
    <strong>
      <a href="#-español-documentación-oficial">🇪🇸 ESPAÑOL (LEER PRIMERO)</a>
      &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
      <a href="#-english-official-documentation">🇬🇧 ENGLISH (READ BELOW)</a>
    </strong>
  </p>
</div>

---

<a name="-español-documentación-oficial"></a>
# 🔭 ObservatorIA - Habla con tu observatorio (v0.6.6)

![Versión](https://img.shields.io/badge/Versión-v0.6.6-brightgreen)
![Plataforma](https://img.shields.io/badge/Plataforma-Windows_10%2F11_x64-blue)
![Funciona con](https://img.shields.io/badge/Funciona_con-N.I.N.A._·_PHD2_·_ASCOM-cyan)
![Idiomas](https://img.shields.io/badge/Idiomas-ES_EN-orange)
![Licencia](https://img.shields.io/badge/Licencia-MIT-green)

<div align="center">
  <h3>Elige objetivos, arma secuencias y afina el guiado conversando con Claude</h3>
  <p><em>Tú preguntas en lenguaje normal; ObservatorIA consulta N.I.N.A., PHD2 y tus equipos ASCOM. Nada se mueve sin que lo aceptes en una ventana.</em></p>

  <a href="https://github.com/IvanLizana/ObservatorIA/releases">
    <img src="https://img.shields.io/badge/DESCARGAR_INSTALADOR_v0.6.6-Clic_Aquí-success?style=for-the-badge&logo=windows&logoColor=white" alt="Descargar el instalador" />
  </a>
  &nbsp;
  <a href="https://github.com/IvanLizana/ObservatorIA/releases/latest/download/Manual_ObservatorIA.pdf">
    <img src="https://img.shields.io/badge/MANUAL_DE_USUARIO-PDF-informational?style=for-the-badge" alt="Descargar el manual de usuario en PDF" />
  </a>
</div>

> # ⚠️ ANTES DE USARLO
> * Se probó en un observatorio real y con simuladores, pero cada observatorio es distinto: pruébalo de día antes de confiar en él de noche.
> * **No es un sistema de seguridad** y no lo reemplaza. Para una urgencia usa el control propio de tu observatorio o N.I.N.A.
> * Todas las acciones vienen **apagadas**. Enciéndelas de a una, de día y vigilando el equipo.
> * Se entrega **tal cual, sin garantía** (licencia MIT): se usa bajo tu responsabilidad.

> # 📋 REQUISITOS
> 1.  **Windows 10 (1809 o posterior) u 11, de 64 bits.**
> 2.  **[N.I.N.A.](https://nighttime-imaging.eu/) 3.2 o posterior**, con el complemento **Advanced API 2.2.15.x**.
> 3.  **[Claude Desktop](https://claude.ai/download)** con tu cuenta de Claude, o **[Antigravity](https://antigravity.google)** de Google.
> 4.  *Opcionales:* **[PHD2](https://openphdguiding.org/)**, **[ASCOM Platform 7](https://ascom-standards.org/)**, cúpula o techo, estación meteorológica, monitor de seguridad, interruptores, tapa y panel.
>
> *Nada de esto viene incluido.*

---

## 📄 Descripción General

**ObservatorIA** conecta tu observatorio con **Claude** para que puedas conversar con él:

> *"¿Qué objetivos me convienen esta noche?"* · *"Arma una secuencia de M 42 hasta las 2"* · *"¿Cómo va el guiado?"* · *"Propón un cambio y compáralo"* · *"¿Está abierto el techo?"*

Funciona con lo que tengas. Si no tienes cúpula, estación o monitor de seguridad, sigue funcionando y te dice qué **no puede garantizar** sin ellos.

---

## ⚡ Qué hace

### 1. Objetivos para esta noche 🌌
* Candidatos según tu equipo, sitio, fecha, Luna y pronóstico, en hora local.
* Cámaras mono o color, filtros de banda ancha, estrecha, **dual, tri o quad**, o sin filtro (RGB).

### 2. Secuencias de N.I.N.A. 📋
* Genera una secuencia avanzada a partir de **tu propia plantilla**, la valida y la carga solo si la aceptas. **Tú la inicias.**

### 3. Guiado con PHD2 🎯
* Analiza el seguimiento: RMS por eje, picos, estrellas perdidas, **antes y después**.
* Propone **un** cambio por vez, dentro de límites. Lo aceptas, se comprueba y se puede **deshacer**.

### 4. Tu observatorio 🏠
* Estado de cúpula o techo, montura, salidas, tapa, estación y monitor de seguridad, por N.I.N.A., ASCOM Alpaca o COM.
* Acciones opcionales: abrir, cerrar, aparcar o detener la cúpula; aparcar la montura; salidas que tú autorices; tapa y panel.

### 5. Siempre decides tú ✅
* Cada acción muestra una **ventana que explica exactamente qué se hará**: estado actual y final, efectos, bloqueos, lo que no se puede garantizar y cómo revertir.
* Si no respondes, **cuenta como rechazo**. Cada orden se envía **una sola vez**.
* **No** apunta, no expone, no enfoca, no inicia secuencias ni guiado, y nunca actúa por su cuenta.

---

## 📥 Instrucciones de Instalación y Uso

El instalador **no pide permisos de administrador** y se instala en tu carpeta de usuario.

1.  **Descargar:** ve a **[Releases](../../releases)** y baja `ObservatorIA_Setup_0.6.6.exe`.
2.  **Instalar:** ejecútalo, lee el aviso, acepta la licencia y abre la pantalla de configuración.
3.  **Configurar:** la pantalla muestra qué se tomó de N.I.N.A., qué se dedujo y qué falta. Completa y guarda.
4.  **Iniciar:** pulsa **Iniciar** para arrancar el agente.
5.  **Conectar con tu asistente:** pulsa **Registrar en Claude Desktop…** o **Registrar en Antigravity…** en la pantalla y reinicia ese programa por completo.
6.  **Probar:** en una conversación nueva, pide *"con astro2, dame astro_info"*.

> **⚠️ Nota sobre Windows Defender / SmartScreen:**
> Al ser software gratuito, sin certificado de firma de código, Windows puede mostrar una advertencia de "Editor desconocido".
> * Haz clic en **"Más información"** y luego en **"Ejecutar de todas formas"**, solo si lo descargaste de este repositorio.
> * Verifica el instalador con el **SHA-256** publicado en las notas de cada versión.

---

## 🔒 Privacidad y red

* Lo que Claude consulta en tu conversación (estado, objetivos, guiado) **se envía a Claude**, como cualquier mensaje. La ubicación del sitio va redondeada.
* El pronóstico consulta **[Open-Meteo](https://open-meteo.com/)** y **[7Timer!](https://www.7timer.info/)** con las coordenadas redondeadas a dos decimales. Es gratuito **solo para uso no comercial**.
* Sin telemetría ni actualizaciones automáticas. El agente escucha solo en tu PC, salvo que tú lo cambies.
* La Advanced API, PHD2 y Alpaca **no tienen contraseña**: no expongas sus puertos a Internet.

---

## 🤝 Comunidad

* **¿Encontraste un fallo o tienes una idea?** Abre un **[Issue](../../issues/new/choose)**. **No pegues** tus coordenadas, claves ni direcciones de red.
* Antes de participar, lee el **[Código de Conducta](CODE_OF_CONDUCT.md)** y **[Cómo Colaborar](CONTRIBUTING.md)**.
* Problemas de seguridad: en privado, según **[SECURITY.md](SECURITY.md)**. Accesibilidad: **[ACCESSIBILITY.md](ACCESSIBILITY.md)**.

---
---

<a name="-english-official-documentation"></a>
# 🔭 ObservatorIA - Talk to your observatory (v0.6.6)

![Version](https://img.shields.io/badge/Version-v0.6.6-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Windows_10%2F11_x64-blue)
![Works with](https://img.shields.io/badge/Works_with-N.I.N.A._·_PHD2_·_ASCOM-cyan)
![Languages](https://img.shields.io/badge/Languages-ES_EN-orange)
![License](https://img.shields.io/badge/License-MIT-green)

<div align="center">
  <h3>Pick targets, build sequences and tune your guiding by chatting with Claude</h3>
  <p><em>You ask in plain language; ObservatorIA talks to N.I.N.A., PHD2 and your ASCOM devices. Nothing moves unless you accept it in a window.</em></p>

  <a href="https://github.com/IvanLizana/ObservatorIA/releases">
    <img src="https://img.shields.io/badge/DOWNLOAD_INSTALLER_v0.6.6-Click_Here-success?style=for-the-badge&logo=windows&logoColor=white" alt="Download the installer" />
  </a>
  &nbsp;
  <a href="https://github.com/IvanLizana/ObservatorIA/releases/latest/download/Manual_ObservatorIA.pdf">
    <img src="https://img.shields.io/badge/USER_MANUAL-PDF_(Spanish)-informational?style=for-the-badge" alt="Download the user manual (Spanish, PDF)" />
  </a>
</div>

> # ⚠️ BEFORE YOU USE IT
> * It was tested at a real observatory and with simulators, but every observatory is different: try it in daylight before relying on it at night.
> * It is **not a safety system** and does not replace one. In an emergency use the control of your own observatory or N.I.N.A.
> * Every action is **off** by default. Turn them on one by one, in daylight and watching the equipment.
> * Provided **as is, without warranty** (MIT license): use it at your own risk.

> # 📋 REQUIREMENTS
> 1.  **Windows 10 (1809 or later) or 11, 64-bit.**
> 2.  **[N.I.N.A.](https://nighttime-imaging.eu/) 3.2 or later**, with the **Advanced API 2.2.15.x** plugin.
> 3.  **[Claude Desktop](https://claude.ai/download)** with your Claude account, or Google **[Antigravity](https://antigravity.google)**.
> 4.  *Optional:* **[PHD2](https://openphdguiding.org/)**, **[ASCOM Platform 7](https://ascom-standards.org/)**, dome or roof, weather station, safety monitor, switches, cover and panel.
>
> *None of these is included.*

---

## 📄 Overview

**ObservatorIA** connects your observatory with **Claude** so you can talk to it:

> *"Which targets suit me tonight?"* · *"Build a sequence for M 42 until 2 am"* · *"How is guiding going?"* · *"Suggest one change and compare"* · *"Is the roof open?"*

It works with what you have. Without a dome, weather station or safety monitor it keeps working and tells you what it **cannot guarantee**.

---

## ⚡ What it does

### 1. Targets for tonight 🌌
* Candidates for your equipment, site, date, Moon and forecast, in local time.
* Mono or color cameras; broadband, narrowband, **dual, tri or quad band** filters, or no filter (RGB).

### 2. N.I.N.A. sequences 📋
* Builds an advanced sequence from **your own template**, validates it and loads it only if you accept. **You start it.**

### 3. Guiding with PHD2 🎯
* Analyses guiding: RMS per axis, peaks, lost stars, **before and after**.
* Suggests **one** change at a time, within limits. You accept it, it is verified, and it can be **undone**.

### 4. Your observatory 🏠
* Status of dome or roof, mount, switches, cover, weather station and safety monitor, through N.I.N.A., ASCOM Alpaca or COM.
* Optional actions: open, close, park or stop the dome; park the mount; switches you allow; cover and panel.

### 5. You always decide ✅
* Every action shows a **window that explains exactly what will be done**: current and final state, effects, interlocks, what cannot be guaranteed and how to revert.
* No answer **counts as a rejection**. Each order is sent **only once**.
* It does **not** slew, expose, focus, or start sequences or guiding, and never acts on its own.

---

## 📥 Installation & Usage Instructions

The installer **does not need admin rights** and installs in your user folder.

1.  **Download:** go to **[Releases](../../releases)** and get `ObservatorIA_Setup_0.6.6.exe`.
2.  **Install:** run it, read the notice, accept the license and open the settings screen.
3.  **Configure:** the screen shows what came from N.I.N.A., what was deduced and what is missing. Complete and save.
4.  **Start:** press **Start** to run the agent.
5.  **Connect your assistant:** click **Register in Claude Desktop…** or **Register in Antigravity…** on the screen and fully restart that program.
6.  **Try it:** in a new conversation ask *"with astro2, give me astro_info"*.

> **⚠️ Note on Windows Defender / SmartScreen:**
> Since this is free software without a code-signing certificate, Windows might show an "Unknown Publisher" warning.
> * Click **"More info"** and then **"Run anyway"**, only if you downloaded it from this repository.
> * Verify the installer with the **SHA-256** published in the notes of each release.

---

## 🔒 Privacy and network

* Whatever Claude looks up in your conversation (status, targets, guiding) **is sent to Claude**, like any message. The site location is rounded.
* The forecast queries **[Open-Meteo](https://open-meteo.com/)** and **[7Timer!](https://www.7timer.info/)** with coordinates rounded to two decimals. Free for **non-commercial use only**.
* No telemetry and no automatic updates. The agent listens only on your PC unless you change it.
* The Advanced API, PHD2 and Alpaca **have no password**: do not expose their ports to the Internet.

---

## 🤝 Community

* **Found a bug or have an idea?** Open an **[Issue](../../issues/new/choose)** (English is welcome). **Do not paste** your coordinates, keys or network addresses.
* Before taking part, read the **[Code of Conduct](CODE_OF_CONDUCT.md)** and **[Contributing](CONTRIBUTING.md)** (in Spanish).
* Security issues: privately, as described in **[SECURITY.md](SECURITY.md)**. Accessibility: **[ACCESSIBILITY.md](ACCESSIBILITY.md)**.

---

## 📜 License / Licencia
The executable is distributed under the **MIT** license (see `LICENSE`); the source code is not published. The **AstroRemoto name and logo are not covered** by that license. Third-party components and their licenses: `TERCEROS.md`.
*El ejecutable se distribuye bajo la licencia **MIT** (ver `LICENSE`); el código fuente no se publica. El **nombre y el logotipo de AstroRemoto no están incluidos** en esa licencia. Componentes de terceros y sus licencias: `TERCEROS.md`.*

N.I.N.A., PHD2, ASCOM and Claude belong to their respective owners. This project is independent and is not affiliated with or endorsed by them.
*N.I.N.A., PHD2, ASCOM y Claude pertenecen a sus respectivos dueños. Este proyecto es independiente: no está afiliado a ellos ni cuenta con su respaldo.*

## 🤝 Credits / Créditos
* **Developer:** Iván Lizana (ASTROREMOTO powered by FourIndustry).
* **Tech Stack:** C# · .NET 10 · Model Context Protocol · ASCOM Library.
* **Support:** [GitHub Issues](../../issues).
