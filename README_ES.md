# 📱 Termux-Dev-Station: La Estación de Desarrollo Nativa Definitiva en Android
**Un proyecto de Systemic Flow**

![NewTermux](https://img.shields.io/badge/NewTermux-000000?style=for-the-badge&logo=termux&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?style=for-the-badge&logo=android&logoColor=white)
![XFCE](https://img.shields.io/badge/XFCE-CC0000?style=for-the-badge&logo=xfce&logoColor=white)
![Vulkan](https://img.shields.io/badge/Vulkan-AC1820?style=for-the-badge&logo=vulkan&logoColor=white)
![Code - OSS](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Godot Engine](https://img.shields.io/badge/Godot_Engine-478CBF?style=for-the-badge&logo=godot-engine&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=node.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?style=for-the-badge&logo=node-red&logoColor=white)
![Kiwix](https://img.shields.io/badge/Kiwix_Offline-002B49?style=for-the-badge&logo=wikipedia&logoColor=white)
![RepoView](https://img.shields.io/badge/RepoView-181717?style=for-the-badge&logo=github&logoColor=white)
![Antigravity CLI](https://img.shields.io/badge/Antigravity_CLI-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Open Source](https://img.shields.io/badge/Open_Source-Success?style=for-the-badge)

<div align="center">

🌐 **Idiomas disponibles / Available Languages:**

[🇺🇸 English](README.md) | [🇪🇸 Español](README_ES.md) | [🇨🇳 中文](README_ZH.md) | [🇧🇷 Português](README_PT.md)

</div>

¡Bienvenido! Si alguna vez has querido transformar tu dispositivo Android (en modo DeX, conectado a un monitor externo o directamente en tu tablet/móvil) en una auténtica computadora de desarrollo sin necesidad de root, pesadas capas de emulación, ni scripts mágicos y oscuros, estás en el lugar correcto.

Esta guía rompe con el mito de que necesitas emular sistemas operativos enteros (PRoot/Chroot) para programar de verdad en un teléfono. Aquí combinamos **rendimiento nativo, editores ligeros y aceleración gráfica directa** para construir un entorno 100% estable.

Este proyecto entrega lo mejor de dos mundos: una **explicación transparente y paso a paso acompañada de recorridos visuales completos** para que comprendas cada cambio realizado en el sistema, junto con **comandos precisos y scripts de automatización en Bash probados en batalla** listos para exprimir tu hardware al máximo.

---

## 💡 Filosofía del Proyecto y Transparencia

Hemos recorrido el camino de probar tutoriales desactualizados, emuladores lentos y scripts de caja negra que instalan distribuciones de Linux infladas, degradando la memoria y la batería del dispositivo sin explicación. Esta guía es diferente: **corre 100% nativa sobre NewTermux / Termux** sin automatizaciones a ciegas ni hacks externos inestables de GPU.

No hay capas intermedias de virtualización. Aprovechamos el entorno directo de Termux para extraer el rendimiento máximo:
* **Desarrollo Web y Servidores:** Entorno completo con Node.js, Python y automatizaciones visuales con Node-RED.
* **Gamedev Nativo con Godot 4:** Creación de proyectos y exportación de paquetes APK de depuración directamente en el teléfono sin necesidad de una PC.
* **Tríada de Conocimiento Offline:** Acceso local instantáneo a documentación técnica (DevDocs, MDN, ArchWiki, Godot Docs) y repositorios locales de GitHub mediante RepoView sin internet.
* **IA Autónoma Respaldada en la Nube:** Asistencia de código en terminal impulsada por Google Gemini mediante **Antigravity CLI**, consumiendo 0 MB de memoria RAM local en inferencia.
* **Aceleración Gráfica Híbrida:** Escritorio XFCE seguro por CPU combinado con aceleración GPU aislada bajo demanda (`virglrenderer-android`) para tareas 3D pesadas.
* **Ocupación Menor a 7 GB:** Selección modular de paquetes junto a un script de limpieza profunda integrado para mantener el almacenamiento base por debajo de los 7 GB.

---

## 🖼️ Vista Previa del Entorno

| Escritorio XFCE (Optimizado y Moderno) | Editor de código (Code OSS) |
| :---: | :---: |
| ![Modern XFCE](./img/xfce-modern-desktop.png) | ![VS Code](./img/vscode-bienvenida.png) |

| Godot Engine 4 (Exportación Android) | IA Autónoma (Antigravity CLI) |
| :---: | :---: |
| ![Godot](./img/godot-project-manager.png) | ![Antigravity CLI](./img/antigravity-cli.png) |

| Automatización con Node-RED | Navegación Web Blindada (Firefox) |
| :---: | :---: |
| ![Node-RED](./img/nodered-dashboard.png) | ![Firefox](./img/firefox-navegacion.png) |

---

## 📍 Índice de Contenidos

1. [⚡ Arquitectura Híbrida de Aceleración (VirGL-Android Nativo)](#-arquitectura-híbrida-de-aceleración-virgl-android-nativo)
2. [📋 Entorno y Servidor Gráfico](#-entorno-y-servidor-gráfico)
3. [🚀 Paso Previo: Preparando NewTermux](#-paso-previo-preparando-newtermux)
4. [🛠️ Guía de Instalación Paso a Paso (Manual)](#️-guía-de-instalación-paso-a-paso-manual)
   * [Fase 1: Preparación del Sistema Base](#fase-1-preparación-del-sistema-base)
   * [Fase 2: Repositorios, Utilidades del Sistema y Aceleración GPU Nativa](#fase-2-repositorios-utilidades-del-sistema-y-aceleración-gpu-nativa)
   * [Fase 3: Asistente de IA Autónomo (Antigravity CLI), Claves SSH y Diseño del Shell](#fase-3-asistente-de-ia-autónomo-antigravity-cli-claves-ssh-y-diseño-del-shell)
   * [Fase 4: Despliegue de Node-RED y Limpieza de Espacio](#fase-4-despliegue-de-node-red-y-limpieza-de-espacio)
   * [Fase 5: Instalación del Escritorio XFCE, Servidores Gráficos y Suite de Desarrollo](#fase-5-instalación-del-escritorio-xfce-servidores-gráficos-y-suite-de-desarrollo)
   * [Fase 6: Solución al Bloqueo de Procesos Fantasma (Android 12+)](#fase-6-solución-al-bloqueo-de-procesos-fantasma-android-12)
   * [Fase 7: Configuración de Arranque (`xstartup` para VNC)](#fase-7-configuración-de-arranque-xstartup-para-vnc)
   * [Fase 8: Personalización Visual, Assets y Recorrido Visual de XFCE](#fase-8-personalización-visual-assets-y-recorrido-visual-de-xfce)
   * [Fase 9: Habilitar Aceleración GPU en Lanzadores (Opcional)](#fase-9-habilitar-aceleración-gpu-en-lanzadores-opcional)
   * [Fase 10: Suite Godot 4, Estructura Android SDK y Editor Externo Seguro](#fase-10-suite-godot-4-estructura-android-sdk-y-editor-externo-seguro)
   * [Fase 11: Tríada de Conocimiento Offline (Kiwix, Web Docs y RepoView)](#fase-11-tríada-de-conocimiento-offline-kiwix-web-docs-y-repoview)
5. [🕹️ Scripts de Automatización del Sistema (Bash)](#️-scripts-de-automatización-del-sistema-bash)
6. [📜 Licencia](#-licencia)

---

## ⚡ Arquitectura Híbrida de Aceleración (VirGL-Android Nativo)

A diferencia de la mayoría de guías limitadas estrictamente a procesadores Qualcomm Snapdragon (Adreno/Turnip), esta configuración habilita la **aceleración gráfica por GPU real en procesadores con GPU ARM Mali** (MediaTek Dimensity/Helio, Exynos, Unisoc) directamente mediante el servidor oficial `virglrenderer-android` de Termux, sin depender de wrappers externos propensos a fallos.

El pilar del rendimiento de Systemic Flow radica en el **aislamiento bajo demanda**:
1. El entorno de escritorio base se renderiza por software (CPU `llvmpipe`) para garantizar una estabilidad absoluta, eliminando bloqueos y pantallas negras (errores `BadMatch`).
2. El proceso `virgl_test_server_android` corre limpio en segundo plano (libre de variables de cliente de Mesa) y atiende llamadas 3D **únicamente** cuando lo solicitan aplicaciones pesadas (como Godot Engine, Blockbench o Firefox).

Este enfoque mantiene altos fotogramas por segundo cuando es necesario, mientras conserva tu dispositivo fresco (~36 °C) bajo cargas de trabajo continuas.

---

## 📋 Entorno y Servidor Gráfico

Para maximizar la duración de la batería y la multitarea en dispositivos con recursos medidos (ej. 4 a 8 GB de RAM):

### 1. El Escritorio: XFCE4
* **XFCE:** Ligero, rápido y modular. Combinado con perfiles de panel personalizados y `Xfwm-Gaps`, ofrece un espacio de trabajo moderno con un consumo mínimo de memoria RAM.

### 2. Elección del Servidor Gráfico (Display Server)
* **X11 Nativo (`termux-x11-nightly`):** Renderizado directo en pantalla a través de la aplicación Android Termux-X11 (`DISPLAY=:0`). Ofrece la menor latencia de entrada y la mejor integración con pantalla táctil y lápiz óptico. Recomendado para uso diario.
* **Servidor VNC (TigerVNC):** Ideal para acceso remoto desde monitores externos sobre la red Wi-Fi local (`127.0.0.1:5901`) o pantallas secundarias.

---

## 🚀 Paso Previo: Preparando NewTermux

Recomendamos **[NewTermux](https://github.com/Neo-Termux)** (`arm64-v8a`), el cual viene preconfigurado con un prompt Zsh moderno, predicción de comandos en tiempo real, botones integrados de copia de seguridad/restauración y controles táctiles optimizados:

* **¿Por qué NewTermux?** Interfaz táctil modernizada, barra de herramientas con teclas extendidas optimizada para programar, renderizado de fuentes nativo, prompt Zsh con autosugerencias de fábrica y compatibilidad binaria total con las rutas `/data/data/com.termux/files/...`.
* **Compatibilidad de Scripts:** Todos los scripts del sistema de esta guía están escritos en **Bash** estándar (`#!/data/data/com.termux/files/usr/bin/bash`), garantizando compatibilidad del 100% tanto en NewTermux (Zsh) como en Termux clásico y los lanzadores gráficos de XFCE.

---

## 🛠️ Guía de Instalación Paso a Paso (Manual)

### Fase 1: Preparación del Sistema Base
Concede permisos de almacenamiento, selecciona opcionalmente un espejo local rápido y actualiza por completo los paquetes del sistema:

```bash
termux-setup-storage
termux-change-repo  # (Opcional: selecciona espejos más rápidos)
apt update && apt full-upgrade -y
```

---

### Fase 2: Repositorios, Utilidades del Sistema y Aceleración GPU Nativa
Añade los repositorios comunitarios esenciales (`tur-repo`, `x11-repo`), herramientas de desarrollo (incluyendo `p7zip` para extracción de archivos divididos sin archivos temporales y `psmisc` para `fuser`), decoraciones de terminal (`figlet`, `neofetch`), el servidor Kiwix y el servidor gráfico oficial `virglrenderer-android`:

```bash
pkg install tur-repo x11-repo -y
pkg install git unzip p7zip wget curl ripgrep procps psmisc figlet neofetch kiwix-tools android-tools -y
pkg install virglrenderer-android openssl -y
```

---

### Fase 3: Asistente de IA Autónomo (Antigravity CLI), Claves SSH y Diseño del Shell

1. **Instalar dependencias glibc y desplegar Antigravity CLI:**
   ```bash
   pkg install glibc-repo -y
   pkg install glibc ca-certificates resolv-conf -y
   curl -fsSL https://raw.githubusercontent.com/wallentx/antigravity-cli-termux/dev/install.sh | bash
   ```

2. **Generar Clave SSH para GitHub:**
   ```bash
   ssh-keygen -t ed25519 -C "tu-correo-de-github@ejemplo.com"
   mkdir -p ~/.ssh/agent && chmod 700 ~/.ssh/agent
   cat ~/.ssh/id_ed25519.pub
   ```

3. **Configurar Entorno de Inicio (`~/.bashrc` y Sincronización Visual en `~/.zshrc`):**
   Configuramos la localización explícita en español (`es_ES.UTF-8`), el alias de GPU bajo demanda, la desactivación del bus de accesibilidad (`NO_AT_BRIDGE=1`), el agente SSH persistente, los límites de Firefox y el banner visual de Systemic Flow dentro de **ambos** archivos (`~/.bashrc` para XFCE/Bash y agregado limpiamente al final de `~/.zshrc` para que NewTermux mantenga su diseño y predicciones nativas junto con nuestro banner y alias):

```bash
# 1. Configurar ~/.bashrc (Usado por la terminal gráfica de XFCE y scripts Bash)
cat << 'EOF' > ~/.bashrc
# Localización: Idioma español explícito para que el sistema y menús estén en español
export LANG=es_ES.UTF-8
export LANGUAGE=es_ES.UTF-8
export LC_ALL=C.UTF-8

# Alias para habilitar GPU bajo demanda en apps 3D (ej: gpu godot)
alias gpu='env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410'

# Evitar congelamientos de 30s por bus de accesibilidad en Godot/GTK
export NO_AT_BRIDGE=1

# Red de seguridad monoproceso para Firefox (evita cierres por falta de RAM)
export MOZ_FORCE_DISABLE_E10S=1

# Limitar memoria máxima del recolector de basura de Node.js a 512 MB
export NODE_OPTIONS="--max-old-space-size=512"

# Agente SSH persistente único
mkdir -p "$HOME/.ssh/agent" && chmod 700 "$HOME/.ssh/agent"
SSH_ENV="$HOME/.ssh/agent/env"
start_ssh_agent() {
  ssh-agent -s | sed 's/^echo/#echo/' > "$SSH_ENV"
  chmod 600 "$SSH_ENV"
  . "$SSH_ENV" >/dev/null
  ssh-add "$HOME/.ssh/id_ed25519" >/dev/null 2>&1
}
if [ -f "$SSH_ENV" ]; then
  . "$SSH_ENV" >/dev/null
  kill -0 "$SSH_AGENT_PID" 2>/dev/null || start_ssh_agent
else
  start_ssh_agent
fi

# Soporte True Color de 24 bits
export COLORTERM=truecolor
export TERM=xterm-256color

command -v lsd >/dev/null 2>&1 && alias ls="lsd"

if [[ $- == *i* ]]; then
  clear
  echo 'Systemic Flow Dev Station' | figlet 2>/dev/null || echo 'NewTermux Dev Station'
  neofetch 2>/dev/null || true
fi
EOF

# 2. Agregar el banner de Systemic Flow y variables clave al ~/.zshrc de NewTermux sin borrar su prompt ni predicciones
if [ -f ~/.zshrc ] && ! grep -q "SYSTEMIC FLOW DEV STATION" ~/.zshrc; then
cat << 'EOF' >> ~/.zshrc

# === SYSTEMIC FLOW DEV STATION ===
export LANG=es_ES.UTF-8
export LANGUAGE=es_ES.UTF-8
export LC_ALL=C.UTF-8

alias gpu='env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410'
export NO_AT_BRIDGE=1
export MOZ_FORCE_DISABLE_E10S=1
export NODE_OPTIONS="--max-old-space-size=512"
export COLORTERM=truecolor
export TERM=xterm-256color

mkdir -p "$HOME/.ssh/agent" && chmod 700 "$HOME/.ssh/agent"
SSH_ENV="$HOME/.ssh/agent/env"
if [ -f "$SSH_ENV" ]; then
  . "$SSH_ENV" >/dev/null
  kill -0 "$SSH_AGENT_PID" 2>/dev/null || { ssh-agent -s | sed 's/^echo/#echo/' > "$SSH_ENV"; chmod 600 "$SSH_ENV"; . "$SSH_ENV" >/dev/null; ssh-add "$HOME/.ssh/id_ed25519" >/dev/null 2>&1; }
else
  ssh-agent -s | sed 's/^echo/#echo/' > "$SSH_ENV"; chmod 600 "$SSH_ENV"; . "$SSH_ENV" >/dev/null; ssh-add "$HOME/.ssh/id_ed25519" >/dev/null 2>&1
fi

command -v lsd >/dev/null 2>&1 && alias ls="lsd"

if [[ -o interactive ]]; then
  clear
  echo 'Systemic Flow Dev Station' | figlet 2>/dev/null || echo 'NewTermux Dev Station'
  neofetch 2>/dev/null || true
fi
EOF
fi

source ~/.bashrc 2>/dev/null || true
```

---

### Fase 4: Despliegue de Node-RED y Limpieza de Espacio
Despliega la plataforma nativa de automatización basada en eventos (Node-RED) y limpia la caché de npm:

```bash
curl -fsSL -o termux-nodered-native.sh 'https://raw.githubusercontent.com/Yerensoncasares/termux-dev-station/main/termux-nodered-native.sh'
chmod +x termux-nodered-native.sh
bash termux-nodered-native.sh
npm cache clean --force 2>/dev/null || true
```

---

### Fase 5: Instalación del Escritorio XFCE, Servidores Gráficos y Suite de Desarrollo
Instalamos los paquetes esenciales del entorno gráfico XFCE4, servidores de visualización (`TigerVNC` y `termux-x11-nightly`), RepoView y la suite de desarrollo nativa (PulseAudio es resuelto automáticamente por XFCE):

```bash
# 1. Escritorio XFCE ligero, compositor y servidores gráficos
pkg install xfce4 xfce4-goodies xfce4-panel-profiles thunar htop xfce4-places-plugin picom -y
pkg install tigervnc termux-x11-nightly -y

# 2. Aplicaciones de desarrollo nativas (Node.js ya fue instalado por Node-RED)
pkg install python code-oss godot firefox -y

# 3. Instalar RepoView globalmente para navegación offline de GitHub
npm install -g repoview

# 4. Limpiar cachés de paquetes después de completar las descargas
pkg clean && apt autoremove --purge -y
```

---

### Fase 6: Solución al Bloqueo de Procesos Fantasma (Android 12+)
Evita que Android mate tus procesos en segundo plano al cambiar de app (ejecuta esto mediante Depuración Inalámbrica / ADB):

```bash
adb pair 192.168.xxx.xxx:xxxxx
adb connect 192.168.xxx.xxx:xxxxx
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
adb shell settings put global settings_enable_monitor_phantom_procs false
```

---

### Fase 7: Configuración de Arranque (`xstartup` para VNC)
Para sesiones con TigerVNC (`vnc-on`), inicializa tu archivo de configuración en `~/.vnc/xstartup`:

```bash
vncserver && vncserver -kill :1

cat << 'EOF' > ~/.vnc/xstartup
#!/data/data/com.termux/files/usr/bin/sh

export localhost="no"

# Forzar renderizado por software para estabilidad del escritorio
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe
export DISPLAY=:1

xset s off &
xset -dpms &

# Localización en español, desactivación de AT-Bridge y rutas de ejecución
export NO_AT_BRIDGE=1
export LANG=es_ES.UTF-8
export LANGUAGE=es_ES.UTF-8
export LC_ALL=C.UTF-8
export TMPDIR=/data/data/com.termux/files/usr/tmp
export XDG_RUNTIME_DIR=${TMPDIR}

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"
dbus-launch --exit-with-session startxfce4
EOF
chmod +x ~/.vnc/xstartup
```

---

### Fase 8: Personalización Visual, Assets y Recorrido Visual de XFCE

#### 1. Temas Base, Fuentes y Soporte SVG (`librsvg`)
Instalamos los temas visuales junto con `librsvg` y actualizamos la caché de `gdk-pixbuf` para evitar errores de carga de iconos en GTK:

```bash
pkg install arc-gtk-theme papirus-icon-theme lsd fontconfig-utils librsvg -y
gdk-pixbuf-query-loaders --update-cache
```

#### 2. Despliegue Automatizado de Assets (v1.0.2)
Descarga el paquete oficial de Systemic Flow v1.0.2, aplica las configuraciones completas (paneles XFCE, Picom, temas GTK e iconos personalizados) y elimina los temporales:

```bash
rm -rf ~/.fonts ~/.themes ~/.icons ~/assets.zip.001 ~/assets
curl -fL -o ~/assets.zip.001 "https://github.com/Yerensoncasares/termux-dev-station/releases/download/V1.0.2/assets.zip.001"
unzip -qo ~/assets.zip.001 -d ~/ && rm -f ~/assets.zip.001

cp -rf ~/assets/.icons ~/assets/.themes ~/assets/.fonts ~/
fc-cache -fv

mkdir -p ~/.local/share/icons ~/.config ~/.local/share/applications
cp -rf ~/assets/icons/* ~/.local/share/icons/ 2>/dev/null || true
cp -rf ~/assets/config/* ~/.config/
cp -rf ~/assets/applications/* ~/.local/share/applications/ 2>/dev/null || true
update-desktop-database ~/.local/share/applications/ 2>/dev/null || true

cp -rf ~/assets/docs/mi_kiwix_ui ~/assets/docs/mi_ui_python ~/ 2>/dev/null || true
rm -rf ~/assets

# Desactivar compositor nativo de XFCE para que Picom tome el control sin conflictos
xfconf-query -c xfwm4 -p /general/use_compositing -s false 2>/dev/null || true

source ~/.bashrc 2>/dev/null || true
```

#### 3. Recorrido Visual de Personalización de XFCE (Capturas Paso a Paso)

<details>
<summary><strong>Etapa A: Apariencia Base — Tema GTK, Iconos y Fuentes (Capturas 01–06)</strong></summary>

1. Empieza desde el escritorio XFCE por defecto y abre **Aplicaciones > Configuración > Administrador de configuración**:
   ![Default XFCE Desktop](./img/01-xfce-default-desktop.png)
   ![Open Settings Manager](./img/02-menu-settings-manager.png)
2. Abre **Apariencia**:
   ![Appearance Icon](./img/03-settings-appearance-hover.png)
3. En la pestaña **Estilo**, selecciona **Arc-Dark**:
   ![Select Arc-Dark](./img/04-appearance-style-arc-dark.png)
4. En la pestaña **Iconos**, selecciona **Papirus**:
   ![Select Papirus Icons](./img/05-appearance-icons-papirus.png)
5. En la pestaña **Tipografías**, selecciona **Fira Code Regular** (Tamaño `10`, PPP `96`):
   ![Select Fira Code Font](./img/06-appearance-fonts-fira-code.png)

</details>

<details>
<summary><strong>Etapa B: Estilo del Gestor de Ventanas — Xfwm-Gaps y Botones estilo macOS (Capturas 07–09)</strong></summary>

1. Abre **Gestor de ventanas** desde el Administrador de configuración:
   ![Window Manager Icon](./img/07-settings-window-manager-hover.png)
   ![Default Window Style](./img/08-window-manager-default-style.png)
2. Selecciona **Xfwm-Gaps**, define la fuente del título como **Fira Code SemiBold (9)** y la alineación en **Centro**:
   ![Xfwm-Gaps Style Applied](./img/09-window-manager-xfwm-gaps.png)

</details>

<details>
<summary><strong>Etapa C: Ajuste del Puntero Táctil/Ratón y Tema del Cursor (Capturas 10–13)</strong></summary>

1. Abre **Ratón y panel táctil**:
   ![Mouse and Touchpad Icon](./img/10-settings-mouse-touchpad-hover.png)
2. En el dispositivo **Lorie mouse** (puntero de Termux-X11), ajusta la **Aceleración** de `2.0` a **`4.0`** y la **Sensibilidad** de `4 px` a **`1 px`**:
   ![Default Lorie Mouse Speed](./img/11-mouse-lorie-default-speed.png)
   ![Tuned Lorie Mouse Speed](./img/12-mouse-lorie-tuned-speed.png)
3. En la pestaña **Tema**, elige **Moga-Candy-Purple** (Tamaño de cursor `16`):
   ![Moga-Candy-Purple Cursor](./img/13-mouse-cursor-moga-candy-purple.png)

</details>

<details>
<summary><strong>Etapa D: Importación del Perfil de Panel Personalizado vía Thunar (Capturas 14–29)</strong></summary>

1. Abre **Perfiles de panel** desde el Administrador de configuración:
   ![Panel Profiles Icon](./img/14-settings-panel-profiles-hover.png)
   ![Panel Profiles Layouts](./img/15-panel-profiles-layouts-list.png)
2. Abre la carpeta **Personal** en Thunar y activa **Ver > Mostrar archivos ocultos** (`Ctrl+H`):
   ![Open Home Folder](./img/16-desktop-open-home-thunar.png)
   ![Show Hidden Files](./img/17-thunar-show-hidden-files.png)
3. Navega hasta `~/.config/xfce4/panel/` y copia el archivo `panel.tar.bz2` a `$HOME`:
   ![Select .config](./img/18-thunar-select-dot-config.png)
   ![Select xfce4](./img/19-thunar-select-xfce4-config.png)
   ![Select panel folder](./img/20-thunar-select-panel-folder.png)
   ![Copy panel.tar.bz2](./img/21-thunar-copy-panel-archive.png)
   ![Navigate Home](./img/22-thunar-panel-tar-bz2-home-btn.png)
   ![Paste in Home](./img/23-thunar-paste-panel-in-home.png)
   ![Archive Ready in Home](./img/24-thunar-panel-archive-in-home.png)
4. De vuelta en **Perfiles de panel**, haz clic en **Importar**, selecciona `panel.tar.bz2`, ponle nombre y pulsa **Aplicar configuración**:
   ![Import Panel Profile](./img/25-panel-profiles-import-button.png)
   ![Select panel.tar.bz2](./img/26-panel-profiles-select-tar-bz2.png)
   ![Name Imported Panel](./img/27-panel-profiles-save-backup-name.png)
   ![Apply Configuration](./img/28-panel-profiles-apply-button.png)
   ![Confirm Apply New Top Panel](./img/29-panel-profiles-confirm-apply.png)

</details>

<details>
<summary><strong>Etapa E: Espacios de Trabajo Compactos e Inicio Automático de Picom (Capturas 30–35)</strong></summary>

1. Abre **Áreas de trabajo** y renombra las 4 áreas limpiamente (`1`, `2`, `3`, `4`):
   ![Workspaces Icon](./img/30-settings-workspaces-hover.png)
   ![Rename Workspaces](./img/31-workspaces-rename-layout.png)
2. Abre **Sesión e inicio > Autoarranque de aplicaciones** y verifica que **Picom**, `xfce4-notifyd` y los servicios de depósitos de claves estén activados:
   ![Session and Startup Icon](./img/32-settings-session-startup-hover.png)
   ![Application Autostart Tab](./img/33-session-startup-autostart-tab.png)
   ![Picom and Notifyd Enabled](./img/34-session-autostart-picom-notifyd.png)
   ![Background Services List](./img/35-session-autostart-services-list.png)

</details>

<details>
<summary><strong>Etapa F: Fondo de Pantalla Personalizado e Iconos Minimalistas de Escritorio (Capturas 36–39)</strong></summary>

1. Abre **Escritorio > Fondo**, cambia la **Carpeta** a **Otra...**, y selecciona tu fondo personalizado:
   ![Desktop Settings Icon](./img/36-settings-desktop-hover.png)
   ![Select Wallpaper Folder](./img/37-desktop-background-select-other.png)
   ![Custom Wallpaper Applied](./img/38-desktop-custom-wallpaper-applied.png)
2. Abre la pestaña **Iconos** y desmarca **Carpeta personal**, **Sistema de archivos**, **Papelera** y **Dispositivos**:
   ![Hide Default Desktop Icons](./img/39-desktop-hide-default-icons.png)

</details>

#### 4. Perfil de Blindaje de Memoria para Firefox (`user.js`)
```bash
for profile in ~/.mozilla/firefox/*.default* ~/.mozilla/firefox/*.default-release*; do
  if [ -d "$profile" ]; then
    cat << 'EOF' > "$profile/user.js"
// === BLINDAJE DE MEMORIA SYSTEMIC FLOW ===
user_pref("browser.cache.memory.enable", true);
user_pref("browser.cache.memory.capacity", 32768); // Limitar caché en RAM a 32MB
user_pref("browser.sessionhistory.max_total_viewers", 1); // Desactivar bfcache
user_pref("browser.sessionhistory.max_entries", 10);
user_pref("browser.tabs.unloadOnLowMemory", true); // Suspender pestañas inactivas
user_pref("media.memory_cache_max_size", 16384);
user_pref("extensions.pocket.enabled", false);
user_pref("toolkit.telemetry.enabled", false);
user_pref("dom.ipc.processCount", 1);
user_pref("browser.tabs.remote.autostart", false);
EOF
  fi
done
```

---

### Fase 9: Habilitar Aceleración GPU en Lanzadores (Opcional)
Edita los lanzadores en el Menú Whisker (clic derecho > **Editar aplicación**):

* **Code-OSS (Renderizado por software para estabilidad de Electron):**
  `env LIBGL_ALWAYS_SOFTWARE=1 code-oss %F`
* **Firefox (GPU VirGL bajo demanda + monoproceso):**
  `env MOZ_FORCE_DISABLE_E10S=1 -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 firefox --single-process %u`
* **Godot Engine (GPU VirGL bajo demanda):**
  `env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 godot %f`

---

### Fase 10: Suite Godot 4, Estructura Android SDK y Editor Externo Seguro

> **Nota Técnica:** Instalar `apksigner` instala automáticamente **Java 21 OpenJDK** (`openjdk-21`). `android-tools` ya fue instalado en la Fase 2. Godot genera su clave de depuración (`debug.keystore`) automáticamente al exportar.

#### 1. Preparar Herramientas y Enlaces Simbólicos
```bash
pkg install apksigner -y

mkdir -p ~/android-sdk/platform-tools ~/android-sdk/build-tools/36.0.0

ln -sf "$(command -v adb)" ~/android-sdk/platform-tools/adb
ln -sf "$(command -v apksigner)" ~/android-sdk/build-tools/36.0.0/apksigner
```

#### 2. Crear Wrapper Seguro para Code-OSS en Godot
Como Godot corre con GPU activa (`GALLIUM_DRIVER=virpipe`), cualquier subproceso hijo hereda esta variable. Las aplicaciones Electron (Code-OSS) crashean al heredar VirGL. Creamos un wrapper permanente:

```bash
cat << 'EOF' > "$PREFIX/bin/code-oss-safe"
#!/data/data/com.termux/files/usr/bin/sh
unset GALLIUM_DRIVER
unset MESA_GL_VERSION_OVERRIDE
unset MESA_GLSL_VERSION_OVERRIDE
export LIBGL_ALWAYS_SOFTWARE=1
exec "$PREFIX/bin/code-oss" "$@"
EOF
chmod +x "$PREFIX/bin/code-oss-safe"
```

#### 3. Configurar Rutas en el Editor de Godot
Abre Godot (`gpu godot`), ve a **Editor > Configuración del Editor > Exportar > Android**:
* **Java SDK Path:** `$PREFIX/lib/jvm/java-21-openjdk` (típicamente `/data/data/com.termux/files/usr/lib/jvm/java-21-openjdk`)
* **Android SDK Path:** `$HOME/android-sdk`

*(Opcional: En **Editor de Texto > Externo**, define la ruta en `$PREFIX/bin/code-oss-safe` y las banderas en `{project} --goto {file}:{line}:{col}`).*

---

### Fase 11: Tríada de Conocimiento Offline (Kiwix, Web Docs y RepoView)

1. **Biblioteca Kiwix (`kiwix.zip.*`, 8 partes):** Archivos `.zim` (ArchWiki, Termux Wiki, FreeCodeCamp, Bootstrap, LibreTexts).
2. **Suite Web y Libros (`python.zip.*`, 3 partes):** Réplicas offline de MDN Web Docs, Godot Docs, `learn-gdscript` y `librosgratis.dev`.
3. **Repositorios Locales RepoView (`repos.zip.*`, 5 partes):** Navegador de repositorios local tipo GitHub sin conexión.

#### 1. Descargar Archivos Divididos
```bash
cd ~/storage/downloads
BASE_URL="https://github.com/Yerensoncasares/termux-dev-station/releases/download/V1.0.2"

for p in 001 002 003; do
  wget -c --show-progress "$BASE_URL/python.zip.$p"
done

for r in 001 002 003 004 005; do
  wget -c --show-progress "$BASE_URL/repos.zip.$r"
done

for k in 001 002 003 004 005 006 007 008; do
  wget -c --show-progress "$BASE_URL/kiwix.zip.$k"
done
```

#### 2. Reconstrucción y Extracción Eficiente (Cero Archivos Temporales con 7z)
```bash
cd ~/storage/downloads

# Extracción directa usando p7zip
7z x kiwix.zip.001 -o"$HOME/storage/downloads/" && rm -f kiwix.zip.*
7z x python.zip.001 -o"$HOME/storage/downloads/" && rm -f python.zip.*
7z x repos.zip.001 -o"$HOME/storage/downloads/" && rm -f repos.zip.*
```

> **Nota:** No crees carpetas anidadas manualmente; los archivos se descomprimen directamente en `kiwix/`, `python/` y `repos/`.

#### 3. Acceso a los Motores Offline
* **Desde el Menú XFCE:** Inicia `Kiwix Docs Offline` (`:8080`), `Web & Godot Docs Offline` (`:8081`) o `RepoView Offline` (`:8082`).
* **Desde la Terminal:** Ejecuta `Kw`, `Py` o `Rp`.

---

## 🕹️ Scripts de Automatización del Sistema (Bash)

Todos los scripts residen en `$PREFIX/bin/` y se ejecutan en **Bash** estándar para garantizar máxima compatibilidad entre Termux, NewTermux y XFCE.

### 1. Script de Actualización del Sistema (`up`)
```bash
cat << 'EOF' > "$PREFIX/bin/up"
#!/data/data/com.termux/files/usr/bin/bash
set -e
apt update
apt list --upgradable
apt full-upgrade -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold"
EOF
chmod +x "$PREFIX/bin/up"
```

### 2. Script de Encendido Gráfico X11 Nativo (`on`)
```bash
cat << 'EOF' > "$PREFIX/bin/on"
#!/data/data/com.termux/files/usr/bin/bash

termux-wake-lock
am force-stop com.termux.x11 2>/dev/null
pkill -9 -f termux-x11 2>/dev/null
pkill -9 -f virgl 2>/dev/null
pkill -9 -f picom 2>/dev/null
sleep 1

TMPDIR=/data/data/com.termux/files/usr/tmp
rm -rf "$TMPDIR"/.X11-unix/X* "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$HOME"/.cache/sessions/*
rm -rf "$TMPDIR"/.virgl_test*

# Levantar VirGL nativo de Android con entorno 100% limpio (sin variables de cliente Mesa)
env -u LIBGL_ALWAYS_SOFTWARE -u GALLIUM_DRIVER -u MESA_GL_VERSION_OVERRIDE -u MESA_EXTENSION_OVERRIDE -u LD_LIBRARY_PATH virgl_test_server_android &
sleep 2

# Iniciar Termux-X11 y la aplicación Android
export DISPLAY=:0
termux-x11 :0 -ac >/dev/null 2>&1 &
sleep 2
am start --user 0 -n com.termux.x11/.MainActivity >/dev/null 2>&1

# Servidor de sonido, solución a bloqueo de accesibilidad y variables de entorno
pulseaudio --start --exit-idle-time=-1 2>/dev/null
export NO_AT_BRIDGE=1
export LANG=es_ES.UTF-8
export LANGUAGE=es_ES.UTF-8
export LC_ALL=C.UTF-8
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"

# Arranque limpio de XFCE (Picom se levantará vía autostart)
dbus-run-session -- startxfce4
EOF
chmod +x "$PREFIX/bin/on"
```

### 3. Script de Encendido VNC (`vnc-on`)
```bash
cat << 'EOF' > "$PREFIX/bin/vnc-on"
#!/data/data/com.termux/files/usr/bin/bash

termux-wake-lock
export TMPDIR=/data/data/com.termux/files/usr/tmp
export DISPLAY=:1

# 1. Limpieza de sockets previos
vncserver -kill :1 >/dev/null 2>&1
rm -rf "$TMPDIR"/.X11-unix/X1 "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log
rm -rf "$TMPDIR"/.virgl_test*

# 2. Levantar servidor gráfico nativo VirGL-Android con entorno limpio
pkill -9 -f virgl 2>/dev/null
env -u LIBGL_ALWAYS_SOFTWARE -u GALLIUM_DRIVER -u MESA_GL_VERSION_OVERRIDE -u MESA_EXTENSION_OVERRIDE -u LD_LIBRARY_PATH virgl_test_server_android &
sleep 2
sync

# 3. Audio
pulseaudio --start --exit-idle-time=-1 2>/dev/null

# 4. Iniciar servidor VNC
vncserver :1 -geometry 1280x720 -depth 24 -localhost no
echo -e "\n[✓] Servidor VNC iniciado. Conéctate con tu visor en: 127.0.0.1:5901"
renice -n -10 -p $(pgrep -f vncserver) 2>/dev/null
EOF
chmod +x "$PREFIX/bin/vnc-on"
```

### 4. Servidor de Documentación Offline Kiwix (`Kw`)
```bash
cat << 'EOF' > "$PREFIX/bin/Kw"
#!/data/data/com.termux/files/usr/bin/bash
shopt -s nullglob

LIBRARY_DIR="$HOME/mi_kiwix_ui"
LIBRARY_XML="$LIBRARY_DIR/cursos_library.xml"
LIBRARY_TMP="${LIBRARY_XML}.tmp"
ZIM_PATH="$HOME/storage/downloads/kiwix"
PORT=8080

mkdir -p "$LIBRARY_DIR"

pkill -TERM -f "kiwix-serve" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true

rm -f "$LIBRARY_TMP"
zims=("$ZIM_PATH"/*.zim)

if [ ${#zims[@]} -gt 0 ]; then
  echo "[+] Indexando ${#zims[@]} archivo(s) .zim desde $ZIM_PATH..."
  for zim in "${zims[@]}"; do
    kiwix-manage "$LIBRARY_TMP" add "$zim"
  done
  mv "$LIBRARY_TMP" "$LIBRARY_XML"
  echo "[✓] Documentos indexados limpiamente."
else
  echo "[!] No se encontraron archivos .zim en $ZIM_PATH."
  exit 1
fi

echo "[+] Levantando servidor Kiwix en http://127.0.0.1:$PORT..."
if [ -f "$LIBRARY_DIR/index.html" ]; then
  kiwix-serve --port="$PORT" -c "$LIBRARY_DIR/index.html" --library "$LIBRARY_XML" --daemon
else
  kiwix-serve --port="$PORT" --library "$LIBRARY_XML" --daemon
fi

echo "[✓] Kiwix ejecutándose en segundo plano: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Kw"
```

### 5. Lanzador Servidor UI Python (`Py`)
```bash
cat << 'EOF' > "$PREFIX/bin/Py"
#!/data/data/com.termux/files/usr/bin/bash

PORT=8081
SERVER_PY="$HOME/mi_ui_python/server.py"

if [ ! -f "$SERVER_PY" ]; then
  echo "[!] Error: No se encontró el archivo: $SERVER_PY"
  exit 1
fi

pkill -TERM -f "mi_ui_python/server.py" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true

echo "[+] Iniciando servidor local Python en http://localhost:$PORT..."
python3 "$SERVER_PY"
EOF
chmod +x "$PREFIX/bin/Py"
```

### 6. Lanzador de Sesión de Repositorios RepoView (`Rp`)
```bash
cat << 'EOF' > "$PREFIX/bin/Rp"
#!/data/data/com.termux/files/usr/bin/bash
shopt -s nullglob

PORT=8082
REPOS_DIR="$HOME/storage/downloads/repos"

pkill -TERM -f "repoview" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true
sleep 1

if [ ! -d "$REPOS_DIR" ]; then
  echo "[!] No se encontró el directorio: $REPOS_DIR"
  exit 1
fi

repos=("$REPOS_DIR"/*/)

if [ ${#repos[@]} -eq 0 ]; then
  echo "[!] No se encontraron repositorios en $REPOS_DIR"
  exit 1
fi

echo "[+] Iniciando servidor RepoView en puerto $PORT (${#repos[@]} repositorios)..."
repoview --repo "${repos[0]}" --port "$PORT" > /dev/null 2>&1 &
SERVER_PID=$!
sleep 2

if ! kill -0 "$SERVER_PID" 2>/dev/null; then
  echo "[!] Falló al iniciar RepoView en puerto $PORT."
  exit 1
fi

for repo in "${repos[@]:1}"; do
  repoview --repo "$repo" --port "$PORT" > /dev/null 2>&1
done

echo "[✓] Todos los repositorios indexados. Sesión lista en: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Rp"
```

### 7. Script de Apagado Limpio (`off`)
```bash
cat << 'EOF' > "$PREFIX/bin/off"
#!/data/data/com.termux/files/usr/bin/bash

termux-wake-unlock
export TMPDIR=/data/data/com.termux/files/usr/tmp

echo "Apagando estación de desarrollo..."

# 1. Matar entorno XFCE y Compositor
killall -9 xfce4-session startxfce4 xfwm4 xfdesktop xfce4-panel picom 2>/dev/null
pkill -9 -f picom 2>/dev/null

# 2. Detener Servidores Gráficos (VNC, X11 y VirGL)
vncserver -kill :1 >/dev/null 2>&1
pkill -9 Xvnc 2>/dev/null
am force-stop com.termux.x11 2>/dev/null
pkill -9 -f termux-x11 2>/dev/null
pkill -9 -f virgl 2>/dev/null

# 3. Detener demonios de soporte y servidores locales
killall -9 dbus-daemon 2>/dev/null
pulseaudio --kill 2>/dev/null
pkill -9 -f "kiwix-serve" 2>/dev/null
pkill -9 -f "mi_ui_python/server.py" 2>/dev/null
pkill -9 -f "repoview" 2>/dev/null

# 4. Liberar puertos de red
command -v fuser >/dev/null 2>&1 && fuser -k 8080/tcp 8081/tcp 8082/tcp 2>/dev/null

# 5. Limpieza de temporales y caché
rm -rf "$TMPDIR"/.X11-unix/X* "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$TMPDIR"/.virgl_test*
rm -rf "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log "$HOME"/.cache/sessions/*

echo "[✓] Todo apagado y limpio. Memoria RAM liberada."
EOF
chmod +x "$PREFIX/bin/off"
```

### 8. Script de Limpieza Profunda del Sistema (`clean`)
```bash
cat << 'EOF' > "$PREFIX/bin/clean"
#!/data/data/com.termux/files/usr/bin/bash

export TMPDIR="${TMPDIR:-$PREFIX/tmp}"
echo "Iniciando limpieza profunda de Systemic Flow..."
df -h "$PREFIX" | awk 'NR==2 {print "Antes:   " $3 " usado / " $4 " disponible"}'

apt clean && pkg clean && apt autoremove --purge -y
command -v npm >/dev/null 2>&1 && npm cache clean --force 2>/dev/null || true
command -v pip >/dev/null 2>&1 && pip cache purge 2>/dev/null || true

rm -rf ~/.cache/thumbnails/* ~/.cache/fontconfig/* 2>/dev/null || true
rm -rf ~/.mozilla/firefox/*.default*/cache2/* ~/.mozilla/firefox/*.default*/startupCache/* 2>/dev/null || true
rm -rf "$TMPDIR"/* ~/.vnc/*.log 2>/dev/null || true
[ -d "$HOME/.ollama" ] && rm -rf "$HOME/.ollama"

df -h "$PREFIX" | awk 'NR==2 {print "Después: " $3 " usado / " $4 " disponible"}'
echo "[✓] Limpieza profunda completada."
EOF
chmod +x "$PREFIX/bin/clean"
```

---

## 📜 Licencia
Este proyecto se distribuye bajo la licencia **MIT**. Desarrollado por **Systemic Flow**.