# 📱 Termux-Dev-Station: La Estación de Desarrollo Nativa Definitiva en Android
**Un Proyecto de Systemic Flow**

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

🌐 **Available Languages / Idiomas disponibles:**

[🇺🇸 English](README.md) | [🇪🇸 Español](README_ES.md) | [🇨🇳 中文](README_ZH.md) | [🇧🇷 Português](README_PT.md)

</div>

¡Bienvenido! Si alguna vez has querido convertir tu dispositivo Android (en modo Samsung DeX, conectado a un monitor externo o directamente en tu teléfono/tablet) en una verdadera estación de ingeniería y desarrollo sin root, capas de emulación pesadas ni scripts mágicos oscuros, estás en el lugar indicado.

Esta guía rompe el mito de que necesitas emular sistemas Linux completos (PRoot/Chroot) para programar software real en un teléfono. Aquí combinamos **ejecución nativa, editores ligeros y aceleración gráfica por hardware** para construir un entorno 100% estable.

---

## 💡 Filosofía del Proyecto y Transparencia

Hemos pasado por tutoriales obsoletos, emuladores lentos y scripts de caja negra que instalan distribuciones Linux pesadas degradando memoria y batería sin explicación. Esta guía es diferente: **corre 100% de forma nativa en NewTermux (Zsh)** sin automatizaciones ciegas.

No hay capas de virtualización intermedias. Aprovechamos el entorno nativo de NewTermux para extraer el máximo rendimiento:
* **Desarrollo Web y Servidores:** Entorno completo con Node.js, Python y automatización visual con Node-RED.
* **GameDev Nativo con Godot 4:** Compila, prueba y exporta APKs de depuración en Android directamente en el dispositivo sin PC.
* **Triple Centro de Conocimiento Offline:** Acceso local instantáneo a documentación técnica (DevDocs, MDN, ArchWiki, Godot Docs) y repositorios locales de GitHub mediante RepoView sin internet.
* **IA Autónoma en la Nube:** Asistencia de código instantánea en terminal con Google Gemini mediante **Antigravity CLI**, consumiendo 0 MB de RAM local en inferencia.
* **Arquitectura Gráfica Híbrida:** Escritorio XFCE estable renderizado por CPU junto con aceleración GPU aislada bajo demanda para cargas 3D pesadas.
* **Huella Ligera:** Selección modular de paquetes más un script de limpieza profunda para mantener el uso base por debajo de 7 GB.

---

## 🖼️ Vista Previa del Entorno

| Escritorio XFCE (Moderno y Optimizado) | Editor de Código (Code OSS) |
| :---: | :---: |
| ![XFCE Moderno](./img/xfce-modern-desktop.png) | ![VS Code](./img/vscode-bienvenida.png) |

| Godot Engine 4 (Exportación Android) | IA Autónoma (Antigravity CLI) |
| :---: | :---: |
| ![Godot](./img/godot-project-manager.png) | ![Antigravity CLI](./img/antigravity-cli.png) |

| Automatización por Eventos (Node-RED) | Navegador Web Optimizado (Firefox) |
| :---: | :---: |
| ![Node-RED](./img/nodered-dashboard.png) | ![Firefox](./img/firefox-navegacion.png) |

---

## 📍 Tabla de Contenidos

1. [⚡ Arquitectura de Aceleración Híbrida (VirGL + Vulkan + ANGLE)](#-arquitectura-de-aceleración-híbrida-virgl--vulkan--angle)
2. [📋 Selección de Entorno y Servidor Gráfico](#-selección-de-entorno-y-servidor-gráfico)
3. [🚀 Paso Preliminar: Preparando NewTermux (Zsh)](#-paso-preliminar-preparando-newtermux-zsh)
4. [🛠️ Guía de Instalación Paso a Paso](#️-guía-de-instalación-paso-a-paso)
   * [Fase 1: Preparación del Sistema Base](#fase-1-preparación-del-sistema-base)
   * [Fase 2: Repositorios, Utilidades y Aceleración VirGL (GPU Mali)](#fase-2-repositorios-utilidades-y-aceleración-virgl-gpu-mali)
   * [Fase 3: Agente IA Autónomo (Antigravity CLI), Claves SSH y Perfil Zsh](#fase-3-agente-ia-autónomo-antigravity-cli-claves-ssh-y-perfil-zsh)
   * [Fase 4: Despliegue de Node-RED](#fase-4-despliegue-de-node-red)
   * [Fase 5: Escritorio XFCE, Servidores Gráficos y Suite de Desarrollo](#fase-5-escritorio-xfce-servidores-gráficos-y-suite-de-desarrollo)
   * [Fase 6: Solución al Phantom Process Killer (Android 12+)](#fase-6-solución-al-phantom-process-killer-android-12)
   * [Fase 7: Configuración de Arranque VNC (`xstartup`)](#fase-7-configuración-de-arranque-vnc-xstartup)
   * [Fase 8: Personalización Visual, Assets y Guía Visual XFCE](#fase-8-personalización-visual-assets-y-guía-visual-xfce)
   * [Fase 9: Activar Aceleración GPU Bajo Demanda en Lanzadores (Opcional)](#fase-9-activar-aceleración-gpu-bajo-demanda-en-lanzadores-opcional)
   * [Fase 10: Suite Godot 4, Estructura Android SDK y Editor Externo Seguro](#fase-10-suite-godot-4-estructura-android-sdk-y-editor-externo-seguro)
   * [Fase 11: Triple Centro de Conocimiento Offline (Kiwix, Web Docs y RepoView)](#fase-11-triple-centro-de-conocimiento-offline-kiwix-web-docs-y-repoview)
5. [🕹️ Scripts de Automatización del Sistema (Zsh)](#️-scripts-de-automatización-del-sistema-zsh)
6. [📜 Licencia](#-licencia)

---

## ⚡ Arquitectura de Aceleración Híbrida (VirGL + Vulkan + ANGLE)

A diferencia de la mayoría de guías móviles limitadas a Qualcomm Snapdragon (Adreno/Turnip), esta configuración habilita **aceleración real por hardware en GPUs ARM Mali** (MediaTek Dimensity/Helio, Exynos, Unisoc) mediante un pipeline nativo de traducción (`VirGL` -> `ANGLE` -> `Vulkan`).

La base de la estabilidad es el **aislamiento bajo demanda**:
1. El escritorio base se renderiza por software (`CPU llvmpipe`) para lograr estabilidad total, eliminando congelamientos y pantallas negras (`BadMatch`).
2. El renderizado 3D se delega a la GPU de forma aislada **únicamente** cuando lo solicitan aplicaciones pesadas (Godot Engine, Blockbench o Firefox).

---

## 📋 Selección de Entorno y Servidor Gráfico

Para maximizar la batería y multitarea en dispositivos con recursos ajustados (ej. 4–8 GB de RAM):

### 1. El Escritorio: XFCE4
* **XFCE:** Ligero, rápido y modular. Combinado con perfiles de panel personalizados y `Xfwm-Gaps`, ofrece un entorno moderno con mínimo consumo de RAM.

### 2. Servidor Gráfico
* **X11 Nativo (`termux-x11-nightly`):** Renderizado directo en la app Termux-X11 (`DISPLAY=:0`). Menor latencia y mejor soporte táctil/stylus. Recomendado para uso diario.
* **Servidor VNC (TigerVNC):** Ideal para acceso remoto por Wi-Fi local (`127.0.0.1:5901`) o pantallas secundarias.

---

## 🚀 Paso Preliminar: Preparando NewTermux (Zsh)

Esta estación está diseñada exclusivamente para **[NewTermux](https://github.com/Neo-Termux)** (`arm64-v8a`), que implementa **Zsh** con predicción/autosugerencias y resaltado de sintaxis:

* **¿Por qué NewTermux?** Interfaz táctil modernizada, barra de teclas extra optimizada para programar, ergonomía Zsh nativa y compatibilidad total con las rutas `/data/data/com.termux/files/...`.

---

## 🛠️ Guía de Instalación Paso a Paso

### Fase 1: Preparación del Sistema Base
Concede permisos de almacenamiento, selecciona opcionalmente un espejo local más rápido y ejecuta `apt full-upgrade` para descargar la versión estable de los paquetes y evitar conflictos futuros:

```zsh
termux-setup-storage
termux-change-repo  # (Opcional: elegir espejos locales más rápidos)
apt update && apt full-upgrade -y
```

---

### Fase 2: Repositorios, Utilidades y Aceleración VirGL (GPU Mali)
Añade repositorios comunitarios (`tur-repo`, `x11-repo`), utilidades base (incluyendo `psmisc` para `fuser` y `p7zip` para extracción sin archivos temporales) y la pila VirGL/ANGLE/Vulkan:

```zsh
pkg install tur-repo x11-repo -y
pkg install git unzip p7zip wget curl ripgrep procps psmisc figlet neofetch kiwix-tools android-tools -y
pkg install virglrenderer virglrenderer-android angle-android vulkan-loader-generic openssl -y

# 1. Eliminar rasterizadores por software en conflicto si existen
pkg remove '*icd-swrast' 2>/dev/null || true

# 2. Instalar wrapper Vulkan Mesa ICD
wget -q --show-progress 'https://github.com/ar37-rs/virgl-angle/releases/download/latest/mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb'
dpkg -i mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb
rm -f mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb

# 3. Instalar utilidad vgl para gestionar el servidor VirGL
wget -q --show-progress 'https://github.com/ar37-rs/virgl-angle/raw/refs/heads/main/vgl'
chmod +x vgl && mv vgl "$PREFIX/bin/"
```

---

### Fase 3: Agente IA Autónomo (Antigravity CLI), Claves SSH y Perfil Zsh

1. **Instalar dependencias glibc y desplegar Antigravity CLI:**
   ```zsh
   pkg install glibc-repo -y
   pkg install glibc ca-certificates resolv-conf -y
   curl -fsSL https://raw.githubusercontent.com/wallentx/antigravity-cli-termux/dev/install.sh | bash
   ```

2. **Generar clave SSH de GitHub y directorio del agente:**
   ```zsh
   ssh-keygen -t ed25519 -C "tu-correo-github@ejemplo.com"
   mkdir -p ~/.ssh/agent && chmod 700 ~/.ssh/agent
   cat ~/.ssh/id_ed25519.pub
   ```

3. **Configurar entorno de inicio (`~/.zshrc`):**
   * **Guardia interactiva:** Evita que `clear`/`figlet`/`neofetch` rompan scripts no interactivos.
   * **Agente SSH único persistente:** Reutiliza un solo socket en `~/.ssh/agent/env` sin duplicar procesos por pestaña.
   * **Locale neutral:** Respeta el idioma que elijas (`es_ES.UTF-8`, `en_US.UTF-8`, `zh_CN.UTF-8`, `pt_BR.UTF-8`, o `C.UTF-8`) sin forzar `LC_ALL=C.UTF-8` (que dejaba menús de XFCE a medio traducir).

```zsh
cat << 'EOF' > ~/.zshrc
# Salir si la shell no es interactiva
[[ $- != *i* ]] && return

# Localización: ajusta a tu idioma preferido (es_ES.UTF-8, en_US.UTF-8, zh_CN.UTF-8, pt_BR.UTF-8)
export LANG="${LANG:-es_ES.UTF-8}"
export LANGUAGE="${LANGUAGE:-$LANG}"
export LC_CTYPE="C.UTF-8"

# Alias GPU bajo demanda para apps 3D pesadas (ej. gpu godot)
alias gpu='env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410'

# Protección global de proceso único en Firefox (evita cierres del LMK de Android)
export MOZ_FORCE_DISABLE_E10S=1

# Limitar memoria heap de Node.js a 512MB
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

clear
echo 'Systemic Flow Dev Station' | figlet 2>/dev/null || echo 'NewTermux Dev Station'
neofetch 2>/dev/null || true

# Plugins Zsh de NewTermux (si están instalados)
[ -f ~/.zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh ] && source ~/.zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh
[ -f ~/.zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh ] && source ~/.zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
EOF
source ~/.zshrc
```

---

### Fase 4: Despliegue de Node-RED
Despliega la plataforma de automatización nativa (Node-RED) y limpia la caché de npm:

```zsh
curl -fsSL -o termux-nodered-native.sh 'https://raw.githubusercontent.com/Yerensoncasares/termux-dev-station/main/termux-nodered-native.sh'
chmod +x termux-nodered-native.sh
bash termux-nodered-native.sh
npm cache clean --force 2>/dev/null || true
```

---

### Fase 5: Escritorio XFCE, Servidores Gráficos y Suite de Desarrollo
Las herramientas base se separan de las aplicaciones gráficas opcionales para mantener el almacenamiento por debajo de 7 GB:

```zsh
# 1. Escritorio XFCE ligero, compositor y servidores gráficos
pkg install xfce4 xfce4-goodies xfce4-panel-profiles thunar htop xfce4-places-plugin picom -y
pkg install tigervnc termux-x11-nightly -y

# 2. Aplicaciones nativas de desarrollo
pkg install python code-oss godot firefox -y

# 3. Instalar RepoView globalmente para navegación GitHub offline
npm install -g repoview

# 4. (Opcional) Aplicaciones gráficas adicionales
# pkg install gimp audacity mtpaint -y

# 5. Limpiar caché DESPUÉS de instalar todos los paquetes pesados
pkg clean && apt autoremove --purge -y
```

---

### Fase 6: Solución al Phantom Process Killer (Android 12+)
Evita que Android cierre servicios en segundo plano al cambiar de app (ejecutar por Depuración Inalámbrica / ADB):

```zsh
adb pair 192.168.xxx.xxx:xxxxx
adb connect 192.168.xxx.xxx:xxxxx
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
adb shell settings put global settings_enable_monitor_phantom_procs false
```

---

### Fase 7: Configuración de Arranque VNC (`xstartup`)
Para sesiones TigerVNC (`vnc-on`), inicializa `~/.vnc/xstartup`:

```zsh
vncserver && vncserver -kill :1

cat << 'EOF' > ~/.vnc/xstartup
#!/data/data/com.termux/files/usr/bin/sh

export localhost="no"

# Forzar renderizado por software para estabilidad base del escritorio
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe
export DISPLAY=:1

xset s off &
xset -dpms &

# Heredar idioma del usuario y rutas de ejecución
export LANG="${LANG:-es_ES.UTF-8}"
export LANGUAGE="${LANGUAGE:-$LANG}"
export LC_CTYPE="C.UTF-8"
export TMPDIR="${TMPDIR:-$PREFIX/tmp}"
export XDG_RUNTIME_DIR="${TMPDIR}"

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"
exec dbus-launch --exit-with-session startxfce4
EOF
chmod +x ~/.vnc/xstartup
```

---

### Fase 8: Personalización Visual, Assets y Guía Visual XFCE

#### 1. Temas Base y Fuentes
```zsh
pkg install arc-gtk-theme papirus-icon-theme lsd fontconfig-utils -y
```

#### 2. Despliegue Automatizado de Assets (v1.0.2)
```zsh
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

# Desactivar compositor nativo de XFCE para que Picom no crashee
XFWM4_XML="$HOME/.config/xfce4/xfconf/xfce-perchannel-xml/xfwm4.xml"
[ -f "$XFWM4_XML" ] && sed -i 's/name="use_compositing" type="bool" value="true"/name="use_compositing" type="bool" value="false"/' "$XFWM4_XML"
xfconf-query -c xfwm4 -p /general/use_compositing -s false 2>/dev/null || true

# Corregir sintaxis :c obsoleta en Picom v12+
[ -f ~/.config/picom/picom.conf ] && sed -i 's/_GTK_FRAME_EXTENTS@:c/_GTK_FRAME_EXTENTS@/' ~/.config/picom/picom.conf
source ~/.zshrc
```

#### 3. Guía Visual de Personalización XFCE (Paso a Paso con Capturas)

<details>
<summary><strong>Etapa A: Apariencia Base — Tema GTK, Iconos y Fuentes (Capturas 01–06)</strong></summary>

1. Desde el escritorio XFCE predeterminado, abre **Aplicaciones > Configuración > Gestor de configuración**:
   ![Escritorio XFCE predeterminado](./img/01-xfce-default-desktop.png)
   ![Abrir Gestor de configuración](./img/02-menu-settings-manager.png)
2. Entra en **Apariencia**:
   ![Icono Apariencia](./img/03-settings-appearance-hover.png)
3. En **Style**, selecciona **Arc-Dark**:
   ![Seleccionar Arc-Dark](./img/04-appearance-style-arc-dark.png)
4. En **Icons**, selecciona **Papirus**:
   ![Seleccionar iconos Papirus](./img/05-appearance-icons-papirus.png)
5. En **Fonts**, elige **Fira Code Regular** (Tamaño `10`, DPI `96`):
   ![Seleccionar fuente Fira Code](./img/06-appearance-fonts-fira-code.png)

</details>

<details>
<summary><strong>Etapa B: Gestor de Ventanas — Xfwm-Gaps y Botones (Capturas 07–09)</strong></summary>

1. Abre **Gestor de ventanas** desde Configuración:
   ![Icono Gestor de ventanas](./img/07-settings-window-manager-hover.png)
   ![Estilo predeterminado](./img/08-window-manager-default-style.png)
2. Selecciona **Xfwm-Gaps**, fuente de título **Fira Code SemiBold (9)** y alineación **Center**:
   ![Estilo Xfwm-Gaps aplicado](./img/09-window-manager-xfwm-gaps.png)

</details>

<details>
<summary><strong>Etapa C: Ajuste del Puntero y Tema de Cursor (Capturas 10–13)</strong></summary>

1. Abre **Ratón y panel táctil**:
   ![Icono Ratón y panel táctil](./img/10-settings-mouse-touchpad-hover.png)
2. En **Lorie mouse**, ajusta **Acceleration** de `2.0` a **`4.0`** y **Sensitivity** de `4 px` a **`1 px`**:
   ![Velocidad predeterminada Lorie mouse](./img/11-mouse-lorie-default-speed.png)
   ![Velocidad ajustada Lorie mouse](./img/12-mouse-lorie-tuned-speed.png)
3. En **Theme**, elige **Moga-Candy-Purple** (tamaño `16`):
   ![Cursor Moga-Candy-Purple](./img/13-mouse-cursor-moga-candy-purple.png)

</details>

<details>
<summary><strong>Etapa D: Importar el Perfil del Panel con Thunar (Capturas 14–29)</strong></summary>

1. Abre **Perfiles de paneles**:
   ![Icono Perfiles de paneles](./img/14-settings-panel-profiles-hover.png)
   ![Lista de perfiles de panel](./img/15-panel-profiles-layouts-list.png)
2. Abre **Home** en Thunar y activa **View > Show Hidden Files** (`Ctrl+H`):
   ![Abrir carpeta Home](./img/16-desktop-open-home-thunar.png)
   ![Mostrar archivos ocultos](./img/17-thunar-show-hidden-files.png)
3. Ve a `~/.config/xfce4/panel/` y copia `panel.tar.bz2` a `$HOME`:
   ![Seleccionar .config](./img/18-thunar-select-dot-config.png)
   ![Seleccionar xfce4](./img/19-thunar-select-xfce4-config.png)
   ![Seleccionar carpeta panel](./img/20-thunar-select-panel-folder.png)
   ![Copiar panel.tar.bz2](./img/21-thunar-copy-panel-archive.png)
   ![Ir a Home](./img/22-thunar-panel-tar-bz2-home-btn.png)
   ![Pegar en Home](./img/23-thunar-paste-panel-in-home.png)
   ![Archivo listo en Home](./img/24-thunar-panel-archive-in-home.png)
4. En **Panel Profiles**, pulsa **Import**, selecciona `panel.tar.bz2`, ponle nombre y pulsa **Apply Configuration**:
   ![Botón Importar](./img/25-panel-profiles-import-button.png)
   ![Seleccionar panel.tar.bz2](./img/26-panel-profiles-select-tar-bz2.png)
   ![Nombrar configuración](./img/27-panel-profiles-save-backup-name.png)
   ![Botón Aplicar](./img/28-panel-profiles-apply-button.png)
   ![Confirmar y ver barra superior](./img/29-panel-profiles-confirm-apply.png)

</details>

<details>
<summary><strong>Etapa E: Áreas de Trabajo y Autostart de Picom (Capturas 30–35)</strong></summary>

1. Abre **Áreas de trabajo** y renombra los 4 escritorios (`1`, `2`, `3`, `4`):
   ![Icono Áreas de trabajo](./img/30-settings-workspaces-hover.png)
   ![Renombrar escritorios](./img/31-workspaces-rename-layout.png)
2. Abre **Sesión e inicio > Application Autostart** y verifica **Picom**, `xfce4-notifyd` y servicios de llaves:
   ![Icono Sesión e inicio](./img/32-settings-session-startup-hover.png)
   ![Pestaña Application Autostart](./img/33-session-startup-autostart-tab.png)
   ![Picom y Notifyd activados](./img/34-session-autostart-picom-notifyd.png)
   ![Servicios en segundo plano](./img/35-session-autostart-services-list.png)

</details>

<details>
<summary><strong>Etapa F: Fondo de Pantalla e Iconos Limpios (Capturas 36–39)</strong></summary>

1. Abre **Escritorio > Background**, cambia **Folder** a **Other...** y elige tu fondo:
   ![Icono Escritorio](./img/36-settings-desktop-hover.png)
   ![Seleccionar carpeta de fondo](./img/37-desktop-background-select-other.png)
   ![Fondo personalizado aplicado](./img/38-desktop-custom-wallpaper-applied.png)
2. En **File/Launcher Icons**, desmarca **Home**, **File System**, **Trash** y **Devices**:
   ![Ocultar iconos del escritorio](./img/39-desktop-hide-default-icons.png)

</details>

#### 4. Escudo de Memoria para Firefox (`user.js`)
```zsh
for profile in ~/.mozilla/firefox/*.default*(N) ~/.mozilla/firefox/*.default-release*(N); do
  if [ -d "$profile" ]; then
    cat << 'EOF' > "$profile/user.js"
// === SYSTEMIC FLOW MEMORY SHIELD ===
user_pref("browser.cache.memory.enable", true);
user_pref("browser.cache.memory.capacity", 32768);
user_pref("browser.sessionhistory.max_total_viewers", 1);
user_pref("browser.sessionhistory.max_entries", 10);
user_pref("browser.tabs.unloadOnLowMemory", true);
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

### Fase 9: Activar Aceleración GPU Bajo Demanda en Lanzadores (Opcional)
Edita los lanzadores desde el Menú Whisker (Clic derecho > **Edit Application**):

* **Code-OSS (Software rendering para estabilidad de Electron):**
  `env LIBGL_ALWAYS_SOFTWARE=1 code-oss %F`
* **Firefox (GPU VirGL bajo demanda + proceso único):**
  `env MOZ_FORCE_DISABLE_E10S=1 -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 firefox --single-process %u`
* **Godot Engine (GPU VirGL bajo demanda):**
  `env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 godot %u`

---

### Fase 10: Suite Godot 4, Estructura Android SDK y Editor Externo Seguro

> **Nota Técnica:** Instalar `apksigner` descarga automáticamente **Java 21 OpenJDK** (`openjdk-21`). `android-tools` ya fue instalado en la Fase 2.

#### 1. Preparar Herramientas y Enlaces Simbólicos
```zsh
pkg install apksigner -y

mkdir -p ~/android-sdk/platform-tools ~/android-sdk/build-tools/36.0.0 ~/.local/share/godot/keystores

ln -sf "$(command -v adb)" ~/android-sdk/platform-tools/adb
ln -sf "$(command -v apksigner)" ~/android-sdk/build-tools/36.0.0/apksigner

if [ ! -f ~/.local/share/godot/keystores/debug.keystore ]; then
  keytool -genkey -v -keystore ~/.local/share/godot/keystores/debug.keystore \
    -storepass android -alias androiddebugkey -keypass android -keyalg RSA \
    -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
fi
```

#### 2. Wrapper Seguro de Code-OSS para Godot
```zsh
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

#### 3. Configurar Rutas en Godot Engine
Abre Godot (`gpu godot`), ve a **Editor > Editor Settings > Export > Android**:
* **Java SDK Path:** `$PREFIX/lib/jvm/java-21-openjdk` (normalmente `/data/data/com.termux/files/usr/lib/jvm/java-21-openjdk`)
* **Android SDK Path:** `$HOME/android-sdk`
* **Debug Keystore:** `$HOME/.local/share/godot/keystores/debug.keystore`
* **Debug Keystore User:** `androiddebugkey`
* **Debug Keystore Password:** `android`

*(Opcional: En **Text Editor > External**, configura Exec Path en `$PREFIX/bin/code-oss-safe` y Exec Flags en `{project} --goto {file}:{line}:{col}`.)*

---

### Fase 11: Triple Centro de Conocimiento Offline (Kiwix, Web Docs y RepoView)

1. **Biblioteca Kiwix (`kiwix.zip.*`, 8 partes):** Archivos `.zim` (ArchWiki, Termux Wiki, FreeCodeCamp, Bootstrap, LibreTexts).
2. **Suite Web y Libros (`python.zip.*`, 3 partes):** MDN Web Docs, Godot Docs, `learn-gdscript` y `librosgratis.dev`.
3. **Repositorios RepoView (`repos.zip.*`, 5 partes):** Navegador offline local estilo GitHub.

#### 1. Descargar Archivos Divididos
```zsh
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

#### 2. Extracción Eficiente sin Archivos Temporales
```zsh
cd ~/storage/downloads

7z x kiwix.zip.001 -o"$HOME/storage/downloads/" && rm -f kiwix.zip.*
7z x python.zip.001 -o"$HOME/storage/downloads/" && rm -f python.zip.*
7z x repos.zip.001 -o"$HOME/storage/downloads/" && rm -f repos.zip.*
```

> **Nota:** No crees subcarpetas manualmente; los archivos se extraen directamente en `kiwix/`, `python/` y `repos/`.

#### 3. Acceso a los Motores Offline
* **Desde el Menú XFCE:** `Kiwix Docs Offline` (`:8080`), `Web & Godot Docs Offline` (`:8081`), o `RepoView Offline` (`:8082`).
* **Desde la Terminal:** `Kw`, `Py`, o `Rp`.

---

## 🕹️ Scripts de Automatización del Sistema (Zsh)

Todos los scripts residen en `$PREFIX/bin/` y se ejecutan con **Zsh**.

### 1. Actualización del Sistema (`up`)
```zsh
cat << 'EOF' > "$PREFIX/bin/up"
#!/data/data/com.termux/files/usr/bin/zsh
set -e
apt update
apt list --upgradable
apt full-upgrade -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold"
EOF
chmod +x "$PREFIX/bin/up"
```

### 2. Arranque Gráfico X11 Nativo (`on`)
```zsh
cat << 'EOF' > "$PREFIX/bin/on"
#!/data/data/com.termux/files/usr/bin/zsh

export TMPDIR="${TMPDIR:-$PREFIX/tmp}"

cleanup_graphics() {
  vgl q 2>/dev/null || true
  pkill -TERM -f virgl 2>/dev/null || true
  pkill -TERM -f picom 2>/dev/null || true
}
trap cleanup_graphics EXIT

termux-wake-lock
am force-stop com.termux.x11 2>/dev/null || true
pkill -TERM -f termux-x11 2>/dev/null || true
cleanup_graphics
sleep 1
pkill -9 -f termux-x11 2>/dev/null || true
pkill -9 -f virgl 2>/dev/null || true

rm -rf "$TMPDIR"/.X11-unix/X* "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$HOME"/.cache/sessions/*

vgl angle=vulkan &
sleep 2

export DISPLAY=:0
termux-x11 :0 -ac &
sleep 2
am start --user 0 -n com.termux.x11/.MainActivity >/dev/null 2>&1 || true

pulseaudio --start --exit-idle-time=-1 2>/dev/null || true
export LANG="${LANG:-es_ES.UTF-8}"
export LANGUAGE="${LANGUAGE:-$LANG}"
export LC_CTYPE="C.UTF-8"
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"

dbus-run-session -- startxfce4
EOF
chmod +x "$PREFIX/bin/on"
```

### 3. Arranque Servidor VNC (`vnc-on`)
```zsh
cat << 'EOF' > "$PREFIX/bin/vnc-on"
#!/data/data/com.termux/files/usr/bin/zsh

termux-wake-lock
export TMPDIR="${TMPDIR:-$PREFIX/tmp}"
export DISPLAY=:1

vncserver -kill :1 >/dev/null 2>&1 || true
rm -rf "$TMPDIR"/.X11-unix/X1 "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log

vgl q 2>/dev/null || true
pkill -TERM -f virgl 2>/dev/null || true
sleep 1
pkill -9 -f virgl 2>/dev/null || true

vgl angle=vulkan &
sleep 2

pulseaudio --start --exit-idle-time=-1 2>/dev/null || true

vncserver :1 -geometry 1280x720 -depth 24 -localhost no
echo -e "\n[✓] Servidor VNC iniciado. Conecta tu visor a: 127.0.0.1:5901"
EOF
chmod +x "$PREFIX/bin/vnc-on"
```

### 4. Lanzador Kiwix Offline (`Kw`)
```zsh
cat << 'EOF' > "$PREFIX/bin/Kw"
#!/data/data/com.termux/files/usr/bin/zsh
setopt local_options nullglob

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

if (( ${#zims} > 0 )); then
  echo "[+] Indexando ${#zims} archivo(s) .zim desde $ZIM_PATH..."
  for zim in "${zims[@]}"; do
    kiwix-manage "$LIBRARY_TMP" add "$zim"
  done
  mv "$LIBRARY_TMP" "$LIBRARY_XML"
  echo "[✓] Archivos indexados correctamente."
else
  echo "[!] No se encontraron archivos .zim en $ZIM_PATH."
  exit 1
fi

echo "[+] Iniciando Kiwix en http://127.0.0.1:$PORT..."
if [ -f "$LIBRARY_DIR/index.html" ]; then
  kiwix-serve --port="$PORT" -c "$LIBRARY_DIR/index.html" --library "$LIBRARY_XML" --daemon
else
  kiwix-serve --port="$PORT" --library "$LIBRARY_XML" --daemon
fi

echo "[✓] Kiwix en ejecución: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Kw"
```

### 5. Lanzador Python UI (`Py`)
```zsh
cat << 'EOF' > "$PREFIX/bin/Py"
#!/data/data/com.termux/files/usr/bin/zsh

PORT=8081
SERVER_PY="$HOME/mi_ui_python/server.py"

if [ ! -f "$SERVER_PY" ]; then
  echo "[!] Error: Archivo no encontrado: $SERVER_PY"
  exit 1
fi

pkill -TERM -f "mi_ui_python/server.py" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true

echo "[+] Iniciando servidor Python en http://localhost:$PORT..."
python3 "$SERVER_PY"
EOF
chmod +x "$PREFIX/bin/Py"
```

### 6. Lanzador RepoView Offline (`Rp`)
```zsh
cat << 'EOF' > "$PREFIX/bin/Rp"
#!/data/data/com.termux/files/usr/bin/zsh
setopt local_options nullglob

PORT=8082
REPOS_DIR="$HOME/storage/downloads/repos"

pkill -TERM -f "repoview" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true
sleep 1

if [ ! -d "$REPOS_DIR" ]; then
  echo "[!] Directorio no encontrado: $REPOS_DIR"
  exit 1
fi

repos=("$REPOS_DIR"/*/)

if (( ${#repos} == 0 )); then
  echo "[!] No se encontraron repositorios en $REPOS_DIR"
  exit 1
fi

echo "[+] Iniciando RepoView en el puerto $PORT (${#repos} repositorios)..."
repoview --repo "${repos[1]}" --port "$PORT" > /dev/null 2>&1 &
SERVER_PID=$!
sleep 2

if ! kill -0 "$SERVER_PID" 2>/dev/null; then
  echo "[!] RepoView falló al iniciar en el puerto $PORT."
  exit 1
fi

for repo in "${repos[@]:1}"; do
  repoview --repo "$repo" --port "$PORT" > /dev/null 2>&1
done

echo "[✓] Repositorios indexados. Sesión lista en: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Rp"
```

### 7. Apagado Limpio (`off`)
```zsh
cat << 'EOF' > "$PREFIX/bin/off"
#!/data/data/com.termux/files/usr/bin/zsh

termux-wake-unlock
export TMPDIR="${TMPDIR:-$PREFIX/tmp}"

echo "Deteniendo estación de desarrollo de forma ordenada..."

DISPLAY=:0 xfce4-session-logout --logout --fast 2>/dev/null || true
pkill -TERM -f "xfce4-session|startxfce4|xfwm4|xfdesktop|xfce4-panel|picom" 2>/dev/null || true
pkill -TERM -f "kiwix-serve|mi_ui_python/server.py|repoview" 2>/dev/null || true
vncserver -kill :1 >/dev/null 2>&1 || true
vgl q 2>/dev/null || true
pulseaudio --kill 2>/dev/null || true

sleep 2

pkill -9 -f "xfce4-session|startxfce4|xfwm4|xfdesktop|xfce4-panel|picom" 2>/dev/null || true
pkill -9 Xvnc 2>/dev/null || true
am force-stop com.termux.x11 2>/dev/null || true
pkill -9 -f termux-x11 2>/dev/null || true
pkill -9 -f virgl 2>/dev/null || true
pkill -9 dbus-daemon 2>/dev/null || true

if command -v fuser >/dev/null 2>&1; then
  fuser -k 8080/tcp 8081/tcp 8082/tcp 2>/dev/null || true
fi

rm -rf "$TMPDIR"/.X11-unix/X* "$TMPDIR"/dbus-* "$TMPDIR"/pulse-*
rm -rf "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log "$HOME"/.cache/sessions/*

echo "[✓] Estación detenida correctamente. RAM liberada."
EOF
chmod +x "$PREFIX/bin/off"
```

### 8. Limpieza Profunda (`clean`)
```zsh
cat << 'EOF' > "$PREFIX/bin/clean"
#!/data/data/com.termux/files/usr/bin/zsh

export TMPDIR="${TMPDIR:-$PREFIX/tmp}"
echo "Iniciando limpieza profunda Systemic Flow..."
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
Este proyecto está bajo la **Licencia MIT**. Creado por **Systemic Flow**.
