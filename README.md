# 📱 Termux-Dev-Station: The Ultimate Native Android Development Station
**A Systemic Flow Project**

![Termux](https://img.shields.io/badge/NewTermux-000000?style=for-the-badge&logo=termux&logoColor=white)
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

Welcome! If you've ever wanted to turn your Android device (in Samsung DeX mode, connected to an external monitor, or directly on your phone/tablet) into a real engineering and development workstation without root, heavy emulation layers, or obscure magic scripts, you're in the right place.

This guide shatters the myth that you need to emulate full Linux operating systems (PRoot/Chroot) to write real software on a phone. Here we combine **native execution, lightweight editors, and direct hardware graphics acceleration** to build a stable, transparent environment.

---

## 💡 Project Philosophy and Transparency

We have navigated through outdated tutorials, sluggish emulators, and black-box scripts that install bloated Linux distributions, degrading system memory and battery without explanation. This guide is different: **it runs 100% natively on Termux/NewTermux** with transparent commands.

There are no intermediate virtualization layers. We leverage Termux's native environment to extract peak performance:
* **Web and Server Development:** Full-stack runtime with Node.js, Python, and visual automation with Node-RED.
* **Native GameDev with Godot 4:** Build, test, and export Android debug APKs entirely on-device without needing a PC.
* **Triple Offline Knowledge Hub:** Instant local access to technical documentation (DevDocs, MDN, ArchWiki, Godot Docs) and local offline GitHub repositories via RepoView without internet.
* **Cloud-Powered Autonomous AI:** Instant terminal coding assistance powered by Google Gemini via **Antigravity CLI**, offloading LLM inference from local RAM.
* **Hybrid Graphics Architecture:** Stable CPU-rendered XFCE desktop paired with isolated on-demand GPU acceleration for heavy 3D workloads.
* **Lean Storage Footprint:** Modular package selection (separating core IDE/runtime from heavy optional GUI tools) plus a built-in deep cleaner script to keep baseline usage under 7 GB.

---

## 🖼️ Environment Transformation Preview

From stock XFCE out of the box to a customized, clean desktop with `Arc-Dark`, `Xfwm-Gaps`, custom top panel, and hidden desktop clutter:

| Stock XFCE (Before) | Custom Theme & Window Manager |
| :---: | :---: |
| ![Stock XFCE](./img/01-xfce-default-desktop.png) | ![Xfwm Gaps Theme](./img/09-window-manager-xfwm-gaps.png) |

| Custom Panel Profile Applied | Final Clean Workstation Desktop |
| :---: | :---: |
| ![Custom Panel Applied](./img/29-panel-profiles-confirm-apply.png) | ![Final Clean Desktop](./img/39-desktop-hide-default-icons.png) |

### Workstation & Tools Showcase

| XFCE Desktop (Arc-Dark) | Code-OSS (VS Code) |
| :---: | :---: |
| ![XFCE Desktop](./img/xfce-modern-desktop.png) | ![VS Code](./img/vscode-bienvenida.png) |

| Godot Engine 4 | Autonomous AI Assistant |
| :---: | :---: |
| ![Godot 4](./img/godot-project-manager.png) | ![AI Assistant](./img/opencode-asistente.png) |

| Event Automation (Node-RED) | Hardened Web Browser (Firefox) |
| :---: | :---: |
| ![Node-RED](./img/nodered-dashboard.png) | ![Firefox](./img/firefox-navegacion.png) |

---

## 📍 Table of Contents

1. [⚡ Hybrid Acceleration Architecture (VirGL + Vulkan + ANGLE)](#-hybrid-acceleration-architecture-virgl--vulkan--angle)
2. [📋 Environment and Display Server Selection](#-environment-and-display-server-selection)
3. [🚀 Preliminary Step: Preparing the Terminal (NewTermux Recommended)](#-preliminary-step-preparing-the-terminal-newtermux-recommended)
4. [🛠️ Step-by-Step Installation Guide](#️-step-by-step-installation-guide)
   * [Phase 1: Base System Preparation](#phase-1-base-system-preparation)
   * [Phase 2: Repositories, System Utilities, and VirGL Acceleration (Mali GPU)](#phase-2-repositories-system-utilities-and-virgl-acceleration-mali-gpu)
   * [Phase 3: Autonomous AI Agent (Antigravity CLI), SSH Keys & Shell Profile](#phase-3-autonomous-ai-agent-antigravity-cli-ssh-keys--shell-profile)
   * [Phase 4: Node-RED Deployment](#phase-4-node-red-deployment)
   * [Phase 5: XFCE Desktop, Display Servers, and Core Dev Suite](#phase-5-xfce-desktop-display-servers-and-core-dev-suite)
   * [Phase 6: Phantom Process Killer Fix (Android 12+)](#phase-6-phantom-process-killer-fix-android-12)
   * [Phase 7: VNC Startup Configuration (`xstartup`)](#phase-7-vnc-startup-configuration-xstartup)
   * [Phase 8: Visual Customization, Assets & Visual XFCE Walkthrough](#phase-8-visual-customization-assets--visual-xfce-walkthrough)
   * [Phase 9: Enable On-Demand GPU Acceleration in Launchers (Optional)](#phase-9-enable-on-demand-gpu-acceleration-in-launchers-optional)
   * [Phase 10: Godot 4 Suite, Android SDK Structure & Safe External Editor](#phase-10-godot-4-suite-android-sdk-structure--safe-external-editor)
   * [Phase 11: Triple Offline Knowledge Hub (Kiwix, Web Docs & RepoView)](#phase-11-triple-offline-knowledge-hub-kiwix-web-docs--repoview)
5. [🕹️ Optimized System Automation Scripts](#️-optimized-system-automation-scripts)
6. [📜 License](#-license)

---

## ⚡ Hybrid Acceleration Architecture (VirGL + Vulkan + ANGLE)

Unlike most mobile guides restricted strictly to Qualcomm Snapdragon (Adreno/Turnip), this setup enables **GPU hardware acceleration on ARM Mali GPUs** (MediaTek Dimensity/Helio, Exynos, Unisoc) via a native translation pipeline (`VirGL` -> `ANGLE` -> `Vulkan`).

The cornerstone of this setup's stability is **on-demand isolation**:
1. The base desktop environment renders via software (`CPU llvmpipe`) for rock-solid stability, eliminating compositor freezes and black-screen crashes (`BadMatch` errors).
2. 3D rendering is delegated to the GPU in isolation **only** when requested by heavy applications (such as Godot Engine, Blockbench, or Firefox).

---

## 📋 Environment and Display Server Selection

To maximize battery life and multitasking on resource-constrained devices (e.g., 4–8 GB RAM):

### 1. The Desktop: XFCE4
* **XFCE:** Lightweight, fast, and modular. Paired with custom panel profiles and `Xfwm-Gaps`, it delivers a modern workspace with minimal RAM overhead.

### 2. Display Server Selection
* **Native X11 (`termux-x11-nightly`):** Directly rendered via the Termux-X11 Android app (`DISPLAY=:0`). Lowest input latency and best touchscreen/stylus integration. Recommended for daily use.
* **VNC Server (TigerVNC):** Ideal for remote desktop access over local Wi-Fi (`127.0.0.1:5901`) or secondary displays.

---

## 🚀 Preliminary Step: Preparing the Terminal (NewTermux Recommended)

We recommend **[NewTermux](https://github.com/Neo-Termux)** (or the official Termux `arm64-v8a` APK from GitHub Releases — never the outdated Google Play Store build):

* **Why NewTermux?** Modernized touch interface, enhanced extra-keys toolbar for coding, and smooth font rendering.
* **Portability:** All scripts in this optimized guide use `$PREFIX` and `$TMPDIR` rather than hardcoded `/data/data/...` paths wherever possible, improving compatibility across Termux builds.

---

## 🛠️ Step-by-Step Installation Guide

### Phase 1: Base System Preparation
Grant storage permissions, optionally choose a faster local mirror, and update package indexes before upgrading:

```bash
termux-setup-storage
termux-change-repo  # (Optional: select faster local mirrors)
pkg update -y && pkg upgrade -y
```

> **Fix Applied:** Always run `pkg update` before upgrading; calling `apt full-upgrade` alone uses stale package indexes.

---

### Phase 2: Repositories, System Utilities, and VirGL Acceleration (Mali GPU)
Add community repositories (`tur-repo`, `x11-repo`), core CLI tools (including `psmisc` for `fuser` and `p7zip` for zero-temp split archive extraction), and the VirGL/ANGLE/Vulkan stack:

```bash
pkg install tur-repo x11-repo -y
pkg install git unzip p7zip wget curl ripgrep procps psmisc figlet neofetch kiwix-tools android-tools -y
pkg install virglrenderer virglrenderer-android angle-android vulkan-loader-generic openssl -y

# 1. Remove conflicting software rasterizers if present
pkg remove '*icd-swrast' 2>/dev/null || true

# 2. Install Vulkan Mesa ICD wrapper (verify latest release tag if needed)
wget -q --show-progress 'https://github.com/ar37-rs/virgl-angle/releases/download/latest/mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb'
dpkg -i mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb
rm -f mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb

# 3. Install vgl utility for VirGL server management
wget -q --show-progress 'https://github.com/ar37-rs/virgl-angle/raw/refs/heads/main/vgl'
chmod +x vgl && mv vgl "$PREFIX/bin/"
```

---

### Phase 3: Autonomous AI Agent (Antigravity CLI), SSH Keys & Shell Profile

1. **Install glibc Dependencies and Deploy Antigravity CLI:**
   ```bash
   pkg install glibc-repo -y
   pkg install glibc ca-certificates resolv-conf -y
   curl -fsSL https://raw.githubusercontent.com/wallentx/antigravity-cli-termux/dev/install.sh | bash
   ```

2. **Generate GitHub SSH Key & Agent Socket Directory:**
   ```bash
   ssh-keygen -t ed25519 -C "your-github-email@example.com"
   mkdir -p ~/.ssh/agent && chmod 700 ~/.ssh/agent
   cat ~/.ssh/id_ed25519.pub
   ```

3. **Configure Startup Environment (`~/.bashrc`):**
   This optimized `~/.bashrc` fixes three common issues:
   * **Interactive guard:** Prevents `clear`/`figlet`/`neofetch` from breaking non-interactive scripts or SCP.
   * **Single persistent `ssh-agent`:** Reuses one agent socket inside `~/.ssh/agent/env` (safe from `clean` tmp wipes) instead of spawning a leaked daemon on every terminal tab.
   * **Language-neutral locale:** Respects whichever language the user selects (`en_US.UTF-8`, `es_ES.UTF-8`, `zh_CN.UTF-8`, `pt_BR.UTF-8`, or `C.UTF-8`) without setting `LC_ALL=C.UTF-8` (which previously caused half-translated XFCE menus).

```bash
cat << 'EOF' > ~/.bashrc
# Exit early if shell is non-interactive
case $- in
  *i*) ;;
  *) return ;;
esac

# Localization: change to your preferred language (en_US.UTF-8, es_ES.UTF-8, zh_CN.UTF-8, pt_BR.UTF-8)
# Avoid setting LC_ALL=C.UTF-8 here so XFCE UI translations remain consistent in your chosen language.
export LANG="${LANG:-C.UTF-8}"
export LANGUAGE="${LANGUAGE:-$LANG}"
export LC_CTYPE="C.UTF-8"

# On-demand GPU alias for heavy 3D apps (e.g. gpu godot)
alias gpu='env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410'

# Global Firefox single-process safety net (prevents Android LMK crashes)
export MOZ_FORCE_DISABLE_E10S=1

# Limit Node.js heap memory to 512MB
export NODE_OPTIONS="--max-old-space-size=512"

# Persistent single SSH Agent (avoids spawning duplicate daemons per tab)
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

# 24-bit True Color support for Starship
export COLORTERM=truecolor
export TERM=xterm-256color

command -v starship >/dev/null 2>&1 && eval "$(starship init bash)"
command -v lsd >/dev/null 2>&1 && alias ls="lsd"

clear
echo 'Systemic Flow Dev Station' | figlet 2>/dev/null || echo 'Termux Dev Station'
neofetch 2>/dev/null || true
EOF
source ~/.bashrc
```

---

### Phase 4: Node-RED Deployment
Deploy the native event-driven automation platform (Node-RED) and clean npm cache immediately afterward:

```bash
curl -fsSL -o termux-nodered-native.sh 'https://raw.githubusercontent.com/Yerensoncasares/termux-dev-station/main/termux-nodered-native.sh'
chmod +x termux-nodered-native.sh
bash termux-nodered-native.sh
npm cache clean --force 2>/dev/null || true
```

---

### Phase 5: XFCE Desktop, Display Servers, and Core Dev Suite
To keep the storage footprint strictly lean (< 7 GB), core tools are separated from optional heavy GUI apps (such as Qt-based `qgit` or `audacity`):

```bash
# 1. Core lightweight XFCE desktop, compositor, and display servers
pkg install xfce4 xfce4-goodies xfce4-panel-profiles thunar htop xfce4-places-plugin picom -y
pkg install tigervnc termux-x11-nightly -y

# 2. Core native development applications
pkg install python code-oss godot firefox -y

# 3. Install RepoView globally for offline GitHub browsing
npm install -g repoview

# 4. (Optional) Extra GUI utilities — skip if optimizing for < 7 GB storage
# pkg install geany qgit audacity mtpaint -y

# 5. Clean package caches AFTER heavy installs complete
pkg clean && apt autoremove --purge -y
```

---

### Phase 6: Phantom Process Killer Fix (Android 12+)
Prevent Android from killing background development processes when switching apps (run via Wireless Debugging / ADB):

```bash
adb pair 192.168.xxx.xxx:xxxxx
adb connect 192.168.xxx.xxx:xxxxx
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
adb shell settings put global settings_enable_monitor_phantom_procs false
```

---

### Phase 7: VNC Startup Configuration (`xstartup`)
For TigerVNC sessions (`vnc-on`), initialize your configuration at `~/.vnc/xstartup`:

```bash
vncserver && vncserver -kill :1

cat << 'EOF' > ~/.vnc/xstartup
#!/data/data/com.termux/files/usr/bin/sh

export localhost="no"

# Force software rendering for baseline desktop stability
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe
export DISPLAY=:1

xset s off &
xset -dpms &

# Localization and runtime paths (inherits user's LANG from ~/.bashrc)
export LANG="${LANG:-C.UTF-8}"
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

### Phase 8: Visual Customization, Assets & Visual XFCE Walkthrough

#### 1. Base Themes and Starship Prompt
```bash
pkg install arc-gtk-theme papirus-icon-theme starship lsd fontconfig-utils -y

mkdir -p ~/.config
starship preset tokyo-night -o ~/.config/starship.toml

# Ensure graphical XFCE terminal loads ~/.bashrc without duplicating lines
grep -qxF '[ -f ~/.bashrc ] && . ~/.bashrc' ~/.bash_profile 2>/dev/null || \
  echo '[ -f ~/.bashrc ] && . ~/.bashrc' >> ~/.bash_profile
```

#### 2. Automated Assets Deployment (v1.0.2)
If you want to apply the pre-packaged theme, panel, and launcher bundle directly:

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

# Disable native XFCE compositor cleanly (even when XFCE D-Bus isn't running yet) so Picom doesn't crash
XFWM4_XML="$HOME/.config/xfce4/xfconf/xfce-perchannel-xml/xfwm4.xml"
[ -f "$XFWM4_XML" ] && sed -i 's/name="use_compositing" type="bool" value="true"/name="use_compositing" type="bool" value="false"/' "$XFWM4_XML"
xfconf-query -c xfwm4 -p /general/use_compositing -s false 2>/dev/null || true

# Fix deprecated :c type specifier warning in Picom v12+
[ -f ~/.config/picom/picom.conf ] && sed -i 's/_GTK_FRAME_EXTENTS@:c/_GTK_FRAME_EXTENTS@/' ~/.config/picom/picom.conf
source ~/.bashrc
```

#### 3. Visual XFCE Customization Walkthrough (Step-by-Step Screenshots)
Prefer to configure XFCE manually or verify every visual setting? Expand each stage below to follow the exact 39-screenshot walkthrough:

<details>
<summary><strong>Stage A: Base Appearance — GTK Theme, Icons & Fonts (Screenshots 01–06)</strong></summary>

1. Start from the default XFCE desktop and open **Applications > Settings > Settings Manager**:
   ![Default XFCE Desktop](./img/01-xfce-default-desktop.png)
   ![Open Settings Manager](./img/02-menu-settings-manager.png)
2. Open **Appearance**:
   ![Appearance Icon](./img/03-settings-appearance-hover.png)
3. Under **Style**, select **Arc-Dark**:
   ![Select Arc-Dark](./img/04-appearance-style-arc-dark.png)
4. Under **Icons**, select **Papirus**:
   ![Select Papirus Icons](./img/05-appearance-icons-papirus.png)
5. Under **Fonts**, set **Fira Code Regular** (Size `10`, DPI `96`):
   ![Select Fira Code Font](./img/06-appearance-fonts-fira-code.png)

</details>

<details>
<summary><strong>Stage B: Window Manager Styling — Xfwm-Gaps & macOS-Style Buttons (Screenshots 07–09)</strong></summary>

1. Open **Window Manager** from Settings Manager:
   ![Window Manager Icon](./img/07-settings-window-manager-hover.png)
   ![Default Window Style](./img/08-window-manager-default-style.png)
2. Select **Xfwm-Gaps**, set Title font to **Fira Code SemiBold (9)** and Title alignment to **Center**:
   ![Xfwm-Gaps Style Applied](./img/09-window-manager-xfwm-gaps.png)

</details>

<details>
<summary><strong>Stage C: Touch/Mouse Pointer Tuning & Cursor Theme (Screenshots 10–13)</strong></summary>

1. Open **Mouse and Touchpad**:
   ![Mouse and Touchpad Icon](./img/10-settings-mouse-touchpad-hover.png)
2. On **Lorie mouse** (Termux-X11 pointer), tune **Acceleration** from `2.0` to **`4.0`** and **Sensitivity** from `4 px` to **`1 px`** for smoother high-DPI movement:
   ![Default Lorie Mouse Speed](./img/11-mouse-lorie-default-speed.png)
   ![Tuned Lorie Mouse Speed](./img/12-mouse-lorie-tuned-speed.png)
3. Under **Theme**, choose **Moga-Candy-Purple** (Cursor size `16`):
   ![Moga-Candy-Purple Cursor](./img/13-mouse-cursor-moga-candy-purple.png)

</details>

<details>
<summary><strong>Stage D: Importing the Custom Panel Profile via Thunar (Screenshots 14–29)</strong></summary>

1. Open **Panel Profiles** from Settings Manager to view available layouts:
   ![Panel Profiles Icon](./img/14-settings-panel-profiles-hover.png)
   ![Panel Profiles Layouts](./img/15-panel-profiles-layouts-list.png)
2. Open your **Home** folder in Thunar and enable **View > Show Hidden Files** (`Ctrl+H`):
   ![Open Home Folder](./img/16-desktop-open-home-thunar.png)
   ![Show Hidden Files](./img/17-thunar-show-hidden-files.png)
3. Navigate to `~/.config/xfce4/panel/` and copy `panel.tar.bz2` into `$HOME` so the GTK file picker can browse it easily:
   ![Select .config](./img/18-thunar-select-dot-config.png)
   ![Select xfce4](./img/19-thunar-select-xfce4-config.png)
   ![Select panel folder](./img/20-thunar-select-panel-folder.png)
   ![Copy panel.tar.bz2](./img/21-thunar-copy-panel-archive.png)
   ![Navigate Home](./img/22-thunar-panel-tar-bz2-home-btn.png)
   ![Paste in Home](./img/23-thunar-paste-panel-in-home.png)
   ![Archive Ready in Home](./img/24-thunar-panel-archive-in-home.png)
4. Back in **Panel Profiles**, click **Import**, select `panel.tar.bz2`, give it a configuration name, and click **Apply Configuration**:
   ![Import Panel Profile](./img/25-panel-profiles-import-button.png)
   ![Select panel.tar.bz2](./img/26-panel-profiles-select-tar-bz2.png)
   ![Name Imported Panel](./img/27-panel-profiles-save-backup-name.png)
   ![Apply Configuration](./img/28-panel-profiles-apply-button.png)
   ![Confirm Apply New Top Panel](./img/29-panel-profiles-confirm-apply.png)

</details>

<details>
<summary><strong>Stage E: Compact Workspaces & Picom Autostart (Screenshots 30–35)</strong></summary>

1. Open **Workspaces** and rename the 4 workspaces cleanly (`1`, `2`, `3`, `4`) so the top bar stays compact:
   ![Workspaces Icon](./img/30-settings-workspaces-hover.png)
   ![Rename Workspaces](./img/31-workspaces-rename-layout.png)
2. Open **Session and Startup > Application Autostart** and verify **Picom (X compositor)**, `xfce4-notifyd`, and keyring/accessibility services are enabled:
   ![Session and Startup Icon](./img/32-settings-session-startup-hover.png)
   ![Application Autostart Tab](./img/33-session-startup-autostart-tab.png)
   ![Picom and Notifyd Enabled](./img/34-session-autostart-picom-notifyd.png)
   ![Background Services List](./img/35-session-autostart-services-list.png)

</details>

<details>
<summary><strong>Stage F: Custom Wallpaper & Minimalist Desktop Icons (Screenshots 36–39)</strong></summary>

1. Open **Desktop > Background**, set **Folder** to **Other...**, and select your custom wallpaper:
   ![Desktop Settings Icon](./img/36-settings-desktop-hover.png)
   ![Select Wallpaper Folder](./img/37-desktop-background-select-other.png)
   ![Custom Wallpaper Applied](./img/38-desktop-custom-wallpaper-applied.png)
2. Open **File/Launcher Icons** and uncheck **Home**, **File System**, **Trash**, and **Devices** for a clean, distraction-free workspace:
   ![Hide Default Desktop Icons](./img/39-desktop-hide-default-icons.png)

</details>

#### 4. Firefox Memory Shielding Profile (`user.js`)
Launch Firefox once so it creates a profile folder, close it, and inject strict memory limits to avoid Android LMK kills:

```bash
for profile in ~/.mozilla/firefox/*.default* ~/.mozilla/firefox/*.default-release*; do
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

### Phase 9: Enable On-Demand GPU Acceleration in Launchers (Optional)
Edit application launchers via Whisker Menu (Right-click > **Edit Application**):

* **Code-OSS (Software rendering for Electron stability):**
  `env LIBGL_ALWAYS_SOFTWARE=1 code-oss %F`
* **Firefox (On-demand VirGL GPU + single-process):**
  `env MOZ_FORCE_DISABLE_E10S=1 -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 firefox --single-process %u`
* **Godot Engine (On-demand VirGL GPU):**
  `env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 godot %u`

---

### Phase 10: Godot 4 Suite, Android SDK Structure & Safe External Editor

> **Technical Note:** Installing `apksigner` in Termux automatically pulls **Java 21 OpenJDK** (`openjdk-21`). `android-tools` was already installed in Phase 2.

#### 1. Prepare Tools and Symbolic Links
```bash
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

#### 2. Create Safe Code-OSS Wrapper for Godot
Because Godot runs with `GALLIUM_DRIVER=virpipe`, child processes inherit it and crash Electron. Create a clean wrapper in `$PREFIX/bin/code-oss-safe`:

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

#### 3. Configure Paths inside Godot Engine Editor
Open Godot (`gpu godot`), go to **Editor > Editor Settings > Export > Android**:
* **Java SDK Path:** `$PREFIX/lib/jvm/java-21-openjdk` (typically `/data/data/com.termux/files/usr/lib/jvm/java-21-openjdk`)
* **Android SDK Path:** `$HOME/android-sdk`
* **Debug Keystore:** `$HOME/.local/share/godot/keystores/debug.keystore`
* **Debug Keystore User:** `androiddebugkey`
* **Debug Keystore Password:** `android`

*(Optional: Under **Text Editor > External**, set Exec Path to `$PREFIX/bin/code-oss-safe` and Exec Flags to `{project} --goto {file}:{line}:{col}`.)*

---

### Phase 11: Triple Offline Knowledge Hub (Kiwix, Web Docs & RepoView)

1. **Kiwix Library (`kiwix.zip.*`, 8 parts):** `.zim` archives (ArchWiki, Termux Wiki, FreeCodeCamp, Bootstrap, LibreTexts).
2. **Web Suite & Books (`python.zip.*`, 3 parts):** Offline MDN Web Docs, Godot Docs, `learn-gdscript`, and `librosgratis.dev`.
3. **RepoView Repositories (`repos.zip.*`, 5 parts):** Offline GitHub-style local repository browser.

#### 1. Download Split Archives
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

#### 2. Storage-Efficient Reassembly and Extraction
> **Optimization:** Using `7z x archive.zip.001` (from `p7zip`) extracts multi-part archives **directly without duplicating them into a `*_temp.zip` file**, saving several GB of free space on mobile storage. And chaining with `&&` ensures parts are only deleted if extraction succeeds.

```bash
cd ~/storage/downloads

# Option A (Recommended - Zero temp file overhead using p7zip):
7z x kiwix.zip.001 -o"$HOME/storage/downloads/" && rm -f kiwix.zip.*
7z x python.zip.001 -o"$HOME/storage/downloads/" && rm -f python.zip.*
7z x repos.zip.001 -o"$HOME/storage/downloads/" && rm -f repos.zip.*

# Option B (Fallback using cat + unzip if p7zip is unavailable):
# cat kiwix.zip.* > kiwix_temp.zip && unzip -qo kiwix_temp.zip -d ~/storage/downloads/ && rm -f kiwix_temp.zip
# cat python.zip.* > python_temp.zip && unzip -qo python_temp.zip -d ~/storage/downloads/ && rm -f python_temp.zip
# cat repos.zip.* > repos_temp.zip && unzip -qo repos_temp.zip -d ~/storage/downloads/ && rm -f repos_temp.zip
```

> **Note:** Do not create nested directories manually; the archives unpack directly into `kiwix/`, `python/`, and `repos/`.

#### 3. Accessing the Offline Engines
* **From XFCE Menu:** Launch `Kiwix Docs Offline` (`:8080`), `Web & Godot Docs Offline` (`:8081`), or `RepoView Offline` (`:8082`).
* **From Terminal:** Run `Kw`, `Py`, or `Rp`.

---

## 🕹️ Optimized System Automation Scripts

All scripts live in `$PREFIX/bin/` for instant global access.

### 1. System Update Script (`up`)
Uses safe non-interactive `dpkg` config preservation instead of blindly piping `yes`:
```bash
cat << 'EOF' > "$PREFIX/bin/up"
#!/data/data/com.termux/files/usr/bin/bash
set -e
pkg update -y
apt list --upgradable
pkg upgrade -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold"
EOF
chmod +x "$PREFIX/bin/up"
```

### 2. Native X11 Graphical Startup (`on`)
Uses graceful cleanup before force kill, `$PREFIX/tmp`, and a `trap` to clean background graphics processes on exit:
```bash
cat << 'EOF' > "$PREFIX/bin/on"
#!/data/data/com.termux/files/usr/bin/bash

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

# Start VirGL Vulkan translation server
vgl angle=vulkan &
sleep 2

# Start Termux-X11
export DISPLAY=:0
termux-x11 :0 -ac &
sleep 2
am start --user 0 -n com.termux.x11/.MainActivity >/dev/null 2>&1 || true

# Audio and baseline software rendering for desktop stability
pulseaudio --start --exit-idle-time=-1 2>/dev/null || true
export LANG="${LANG:-C.UTF-8}"
export LANGUAGE="${LANGUAGE:-$LANG}"
export LC_CTYPE="C.UTF-8"
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"

dbus-run-session -- startxfce4
EOF
chmod +x "$PREFIX/bin/on"
```

### 3. VNC Server Startup (`vnc-on`)
Removes the non-functional unrooted `renice -n -10` and cleans sockets safely:
```bash
cat << 'EOF' > "$PREFIX/bin/vnc-on"
#!/data/data/com.termux/files/usr/bin/bash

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
echo -e "\n[✓] VNC server started. Connect your viewer to: 127.0.0.1:5901"
EOF
chmod +x "$PREFIX/bin/vnc-on"
```

### 4. Kiwix Offline Server Launcher (`Kw`)
Rebuilds `cursos_library.xml` atomically via a temporary XML file so deleted `.zim` files don't leave broken entries and existing ones don't duplicate:
```bash
cat << 'EOF' > "$PREFIX/bin/Kw"
#!/data/data/com.termux/files/usr/bin/bash

LIBRARY_DIR="$HOME/mi_kiwix_ui"
LIBRARY_XML="$LIBRARY_DIR/cursos_library.xml"
LIBRARY_TMP="${LIBRARY_XML}.tmp"
ZIM_PATH="$HOME/storage/downloads/kiwix"
PORT=8080

mkdir -p "$LIBRARY_DIR"

pkill -TERM -f "kiwix-serve" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true

rm -f "$LIBRARY_TMP"
shopt -s nullglob
zims=("$ZIM_PATH"/*.zim)
shopt -u nullglob

if [ ${#zims[@]} -gt 0 ]; then
  echo "[+] Indexing ${#zims[@]} .zim archive(s) from $ZIM_PATH..."
  for zim in "${zims[@]}"; do
    kiwix-manage "$LIBRARY_TMP" add "$zim"
  done
  mv "$LIBRARY_TMP" "$LIBRARY_XML"
  echo "[✓] Archives indexed cleanly."
else
  echo "[!] No .zim files found in $ZIM_PATH."
  exit 1
fi

echo "[+] Starting Kiwix server on http://127.0.0.1:$PORT..."
if [ -f "$LIBRARY_DIR/index.html" ]; then
  kiwix-serve --port="$PORT" -c "$LIBRARY_DIR/index.html" --library "$LIBRARY_XML" --daemon
else
  kiwix-serve --port="$PORT" --library "$LIBRARY_XML" --daemon
fi

echo "[✓] Kiwix running in background: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Kw"
```

### 5. Python UI Server Launcher (`Py`)
Frees port `8081` before starting to prevent `Address already in use` errors:
```bash
cat << 'EOF' > "$PREFIX/bin/Py"
#!/data/data/com.termux/files/usr/bin/bash

PORT=8081
SERVER_PY="$HOME/mi_ui_python/server.py"

if [ ! -f "$SERVER_PY" ]; then
  echo "[!] Error: File not found: $SERVER_PY"
  exit 1
fi

pkill -TERM -f "mi_ui_python/server.py" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true

echo "[+] Starting local Python server on http://localhost:$PORT..."
python3 "$SERVER_PY"
EOF
chmod +x "$PREFIX/bin/Py"
```

### 6. RepoView Offline GitHub Session Launcher (`Rp`)
Uses safe bash array globbing (handles directory names with spaces properly) and validates the background server process:
```bash
cat << 'EOF' > "$PREFIX/bin/Rp"
#!/data/data/com.termux/files/usr/bin/bash

PORT=8082
REPOS_DIR="$HOME/storage/downloads/repos"

pkill -TERM -f "repoview" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true
sleep 1

if [ ! -d "$REPOS_DIR" ]; then
  echo "[!] Directory not found: $REPOS_DIR"
  exit 1
fi

shopt -s nullglob
repos=("$REPOS_DIR"/*/)
shopt -u nullglob

if [ ${#repos[@]} -eq 0 ]; then
  echo "[!] No repositories found in $REPOS_DIR"
  exit 1
fi

echo "[+] Launching RepoView server on port $PORT (${#repos[@]} repositories)..."
repoview --repo "${repos[0]}" --port "$PORT" > /dev/null 2>&1 &
SERVER_PID=$!
sleep 2

if ! kill -0 "$SERVER_PID" 2>/dev/null; then
  echo "[!] RepoView failed to start on port $PORT."
  exit 1
fi

for repo in "${repos[@]:1}"; do
  repoview --repo "$repo" --port "$PORT" > /dev/null 2>&1
done

echo "[✓] All repositories indexed. Web session ready at: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Rp"
```

### 7. Clean Shutdown Script (`off`)
Sends graceful `SIGTERM` first so Firefox, Code-OSS, and XFCE flush state cleanly, then `SIGKILL` only for stubborn survivors:
```bash
cat << 'EOF' > "$PREFIX/bin/off"
#!/data/data/com.termux/files/usr/bin/bash

termux-wake-unlock
export TMPDIR="${TMPDIR:-$PREFIX/tmp}"

echo "Shutting down development workstation gracefully..."

# 1. Graceful termination (allows apps to save state and close SQLite/lock files)
DISPLAY=:0 xfce4-session-logout --logout --fast 2>/dev/null || true
pkill -TERM -f "xfce4-session|startxfce4|xfwm4|xfdesktop|xfce4-panel|picom" 2>/dev/null || true
pkill -TERM -f "kiwix-serve|mi_ui_python/server.py|repoview" 2>/dev/null || true
vncserver -kill :1 >/dev/null 2>&1 || true
vgl q 2>/dev/null || true
pulseaudio --kill 2>/dev/null || true

sleep 2

# 2. Force-stop remaining graphics / straggler processes
pkill -9 -f "xfce4-session|startxfce4|xfwm4|xfdesktop|xfce4-panel|picom" 2>/dev/null || true
pkill -9 Xvnc 2>/dev/null || true
am force-stop com.termux.x11 2>/dev/null || true
pkill -9 -f termux-x11 2>/dev/null || true
pkill -9 -f virgl 2>/dev/null || true
pkill -9 dbus-daemon 2>/dev/null || true

if command -v fuser >/dev/null 2>&1; then
  fuser -k 8080/tcp 8081/tcp 8082/tcp 2>/dev/null || true
fi

# 3. Clean runtime sockets and session cache
rm -rf "$TMPDIR"/.X11-unix/X* "$TMPDIR"/dbus-* "$TMPDIR"/pulse-*
rm -rf "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log "$HOME"/.cache/sessions/*

echo "[✓] Workstation cleanly stopped. RAM released."
EOF
chmod +x "$PREFIX/bin/off"
```

### 8. System Deep Cleaner Script (`clean`)
Reports storage reclaimed and uses `$PREFIX/tmp` safely:
```bash
cat << 'EOF' > "$PREFIX/bin/clean"
#!/data/data/com.termux/files/usr/bin/bash

export TMPDIR="${TMPDIR:-$PREFIX/tmp}"
echo "Starting Systemic Flow deep storage cleanup..."
df -h "$PREFIX" | awk 'NR==2 {print "Before: " $3 " used / " $4 " available"}'

apt clean && pkg clean && apt autoremove --purge -y
command -v npm >/dev/null 2>&1 && npm cache clean --force 2>/dev/null || true
command -v pip >/dev/null 2>&1 && pip cache purge 2>/dev/null || true

rm -rf ~/.cache/thumbnails/* ~/.cache/fontconfig/* 2>/dev/null || true
rm -rf ~/.mozilla/firefox/*.default*/cache2/* ~/.mozilla/firefox/*.default*/startupCache/* 2>/dev/null || true
rm -rf "$TMPDIR"/* ~/.vnc/*.log 2>/dev/null || true
[ -d "$HOME/.ollama" ] && rm -rf "$HOME/.ollama"

df -h "$PREFIX" | awk 'NR==2 {print "After:  " $3 " used / " $4 " available"}'
echo "[✓] Deep cleanup complete."
EOF
chmod +x "$PREFIX/bin/clean"
```

---

## 📜 License
This project is licensed under the **MIT License**. Created by **Systemic Flow**.
