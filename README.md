# 📱 Termux-Dev-Station: The Ultimate Native Android Development Station
**A Systemic Flow Project**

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

Welcome! If you've ever wanted to turn your Android device (in Samsung DeX mode, connected to an external monitor, or directly on your phone/tablet) into a real engineering and development workstation without root, heavy emulation layers, or obscure magic scripts, you're in the right place.

This guide shatters the myth that you need to emulate full Linux operating systems (PRoot/Chroot) to write real software on a phone. Here we combine **native execution, lightweight editors, and direct hardware graphics acceleration** to build a 100% stable environment.

This project delivers the best of both worlds: a **step-by-step, transparent explanation with full visual walkthroughs** so you understand every change made to your system, paired with **precise commands and battle-tested Bash automation scripts** ready to unlock your hardware's full potential.

---

## 💡 Project Philosophy and Transparency

We have navigated through outdated tutorials, sluggish emulators, and black-box scripts that install bloated Linux distributions, degrading system memory and battery without explanation. This guide is different: **it runs 100% natively on NewTermux / Termux** with zero blind automations and zero third-party GPU wrapper hacks.

There are no intermediate virtualization layers. We leverage Termux's bare-metal environment to extract peak performance:
* **Web and Server Development:** Full-stack runtime with Node.js, Python, and visual automation with Node-RED.
* **Native GameDev with Godot 4:** Build, test, and export Android debug APKs entirely on-device without needing a PC.
* **Triple Offline Knowledge Hub:** Instant local access to technical documentation (DevDocs, MDN, ArchWiki, Godot Docs) and local offline GitHub repositories via RepoView without internet.
* **Cloud-Powered Autonomous AI:** Instant terminal coding assistance powered by Google Gemini via **Antigravity CLI**, consuming 0 MB of local RAM for inference.
* **Hybrid Graphics Architecture:** Stable CPU-rendered XFCE desktop paired with isolated on-demand GPU acceleration (`virglrenderer-android`) for heavy 3D workloads.
* **Sub-7 GB Footprint:** Modular package selection plus a built-in deep cleaner script to keep baseline usage under 7 GB.

---

## 🖼️ Environment Preview

| XFCE Desktop (Modern & Optimized) | Code Editor (Code OSS) |
| :---: | :---: |
| ![Modern XFCE](./img/xfce-modern-desktop.png) | ![VS Code](./img/vscode-bienvenida.png) |

| Godot Engine 4 (Android Export) | Autonomous AI (Antigravity CLI) |
| :---: | :---: |
| ![Godot](./img/godot-project-manager.png) | ![Antigravity CLI](./img/antigravity-cli.png) |

| Event Automation (Node-RED) | Hardened Web Browser (Firefox) |
| :---: | :---: |
| ![Node-RED](./img/nodered-dashboard.png) | ![Firefox](./img/firefox-navegacion.png) |

---

## 📍 Table of Contents

1. [⚡ Hybrid Acceleration Architecture (Native VirGL-Android)](#-hybrid-acceleration-architecture-native-virgl-android)
2. [📋 Environment and Display Server Selection](#-environment-and-display-server-selection)
3. [🚀 Preliminary Step: Preparing NewTermux](#-preliminary-step-preparing-newtermux)
4. [🛠️ Step-by-Step Installation Guide (Manual)](#️-step-by-step-installation-guide-manual)
   * [Phase 1: Base System Preparation](#phase-1-base-system-preparation)
   * [Phase 2: Repositories, System Utilities, and Native GPU Acceleration](#phase-2-repositories-system-utilities-and-native-gpu-acceleration)
   * [Phase 3: Autonomous AI Agent (Antigravity CLI), SSH Keys & Shell Styling](#phase-3-autonomous-ai-agent-antigravity-cli-ssh-keys--shell-styling)
   * [Phase 4: Node-RED Deployment and Space Cleanup](#phase-4-node-red-deployment-and-space-cleanup)
   * [Phase 5: XFCE Desktop, Display Servers, and Core Dev Suite](#phase-5-xfce-desktop-display-servers-and-core-dev-suite)
   * [Phase 6: Phantom Process Killer Fix (Android 12+)](#phase-6-phantom-process-killer-fix-android-12)
   * [Phase 7: VNC Startup Configuration (`xstartup`)](#phase-7-vnc-startup-configuration-xstartup)
   * [Phase 8: Visual Customization, Assets & Visual XFCE Walkthrough](#phase-8-visual-customization-assets--visual-xfce-walkthrough)
   * [Phase 9: Enable On-Demand GPU Acceleration in Launchers (Optional)](#phase-9-enable-on-demand-gpu-acceleration-in-launchers-optional)
   * [Phase 10: Godot 4 Suite, Android SDK Structure & Safe External Editor](#phase-10-godot-4-suite-android-sdk-structure--safe-external-editor)
   * [Phase 11: Triple Offline Knowledge Hub (Kiwix, Web Docs & RepoView)](#phase-11-triple-offline-knowledge-hub-kiwix-web-docs--repoview)
5. [🕹️ System Automation Scripts (Bash)](#️-system-automation-scripts-bash)
6. [📜 License](#-license)

---

## ⚡ Hybrid Acceleration Architecture (Native VirGL-Android)

Unlike most mobile guides restricted strictly to Qualcomm Snapdragon (Adreno/Turnip), this setup enables **real GPU hardware acceleration on ARM Mali GPUs** (MediaTek Dimensity/Helio, Exynos, Unisoc) directly via Termux's official `virglrenderer-android` server, without external wrapper hacks.

The cornerstone of Systemic Flow's performance is **on-demand isolation**:
1. The base desktop environment renders via software (CPU `llvmpipe`) for rock-solid stability, eliminating desktop freezes and black-screen crashes (`BadMatch` errors).
2. The `virgl_test_server_android` process runs cleanly in the background (stripped of client Mesa variables) and receives 3D rendering calls **only** from heavy applications (such as Godot Engine, Blockbench, or Firefox).

This approach maintains high framerates where needed while keeping your device cool (~36 °C) under sustained workloads.

---

## 📋 Environment and Display Server Selection

To maximize battery life and multitasking on resource-constrained devices (e.g., 4–8 GB RAM):

### 1. The Desktop: XFCE4
* **XFCE:** Lightweight, fast, and modular. Paired with custom panel profiles and `Xfwm-Gaps`, it delivers a modern workspace with minimal RAM overhead.

### 2. Display Server Selection
* **Native X11 (`termux-x11-nightly`):** Directly rendered via the Termux-X11 Android app (`DISPLAY=:0`). Lowest input latency and best touchscreen/stylus integration. Recommended for daily use.
* **VNC Server (TigerVNC):** Ideal for remote desktop access over local Wi-Fi (`127.0.0.1:5901`) or secondary displays.

---

## 🚀 Preliminary Step: Preparing NewTermux

We recommend **[NewTermux](https://github.com/Neo-Termux)** (`arm64-v8a`), which comes pre-configured with a sleek Zsh prompt, live command predictions, built-in backup/restore buttons, and modern touch controls:

* **Why NewTermux?** Modernized touch interface, enhanced extra-keys toolbar optimized for coding, native Zsh prompt & autosuggestions out of the box, and full binary compatibility with `/data/data/com.termux/files/...` paths.
* **Script Compatibility:** All system scripts in this guide use standard **Bash** (`#!/data/data/com.termux/files/usr/bin/bash`), ensuring 100% compatibility across NewTermux (Zsh), standard Termux, and XFCE graphical launchers.

---

## 🛠️ Step-by-Step Installation Guide (Manual)

### Phase 1: Base System Preparation
Grant storage permissions, optionally choose a faster local mirror, and bring the system up to date:

```bash
termux-setup-storage
termux-change-repo  # (Optional: select faster local mirrors)
apt update && apt full-upgrade -y
```

---

### Phase 2: Repositories, System Utilities, and Native GPU Acceleration
Add essential community repositories (`tur-repo`, `x11-repo`), development tools (including `p7zip` for zero-temp split archive extraction and `psmisc` for `fuser`), terminal cosmetics (`figlet`, `neofetch`), the Kiwix server, and the official `virglrenderer-android` hardware server:

```bash
pkg install tur-repo x11-repo -y
pkg install git unzip p7zip wget curl ripgrep procps psmisc figlet neofetch kiwix-tools android-tools -y
pkg install virglrenderer-android openssl -y
```

---

### Phase 3: Autonomous AI Agent (Antigravity CLI), SSH Keys & Shell Styling

1. **Install glibc Dependencies and Deploy Antigravity CLI:**
   ```bash
   pkg install glibc-repo -y
   pkg install glibc ca-certificates resolv-conf -y
   curl -fsSL https://raw.githubusercontent.com/wallentx/antigravity-cli-termux/dev/install.sh | bash
   ```

2. **Generate GitHub SSH Key:**
   ```bash
   ssh-keygen -t ed25519 -C "your-github-email@example.com"
   mkdir -p ~/.ssh/agent && chmod 700 ~/.ssh/agent
   cat ~/.ssh/id_ed25519.pub
   ```

3. **Configure Startup Environment (`~/.bashrc` and `~/.zshrc` Visual Sync):**
   We configure English localization (`en_US.UTF-8`), on-demand GPU alias, accessibility timeout bypass (`NO_AT_BRIDGE=1`), persistent SSH agent, Firefox single-process limits, and the Systemic Flow terminal banner inside **both** `~/.bashrc` (for XFCE/Bash) and `~/.zshrc` (preserving NewTermux's native Zsh prompt and predictions while adding the banner and aliases):

```bash
# 1. Configure ~/.bashrc (Used by XFCE graphical terminal and Bash scripts)
cat << 'EOF' > ~/.bashrc
# Localization: Explicit English locale for consistent desktop and menus
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
export LC_ALL=C.UTF-8

# On-demand GPU alias for heavy 3D apps (e.g. gpu godot)
alias gpu='env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410'

# Disable AT-SPI accessibility bridge to prevent 30s startup freezes in Godot/GTK
export NO_AT_BRIDGE=1

# Global Firefox single-process safety net (prevents Android LMK crashes)
export MOZ_FORCE_DISABLE_E10S=1

# Limit Node.js garbage collection memory to 512MB
export NODE_OPTIONS="--max-old-space-size=512"

# Persistent single SSH Agent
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

# 24-bit True Color support
export COLORTERM=truecolor
export TERM=xterm-256color

command -v lsd >/dev/null 2>&1 && alias ls="lsd"

if [[ $- == *i* ]]; then
  clear
  echo 'Systemic Flow Dev Station' | figlet 2>/dev/null || echo 'NewTermux Dev Station'
  neofetch 2>/dev/null || true
fi
EOF

# 2. Append Systemic Flow banner and environment variables cleanly to NewTermux's ~/.zshrc
if [ -f ~/.zshrc ] && ! grep -q "SYSTEMIC FLOW DEV STATION" ~/.zshrc; then
cat << 'EOF' >> ~/.zshrc

# === SYSTEMIC FLOW DEV STATION ===
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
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

### Phase 4: Node-RED Deployment and Space Cleanup
Deploy the lightweight event-driven automation platform (Node-RED) and clean npm cache:

```bash
curl -fsSL -o termux-nodered-native.sh 'https://raw.githubusercontent.com/Yerensoncasares/termux-dev-station/main/termux-nodered-native.sh'
chmod +x termux-nodered-native.sh
bash termux-nodered-native.sh
npm cache clean --force 2>/dev/null || true
```

---

### Phase 5: XFCE Desktop, Display Servers, and Core Dev Suite
Install XFCE4 desktop packages, display servers (`TigerVNC` and `termux-x11-nightly`), RepoView, and native development suites (PulseAudio is automatically resolved by XFCE):

```bash
# 1. Core lightweight XFCE desktop, compositor, and display servers
pkg install xfce4 xfce4-goodies xfce4-panel-profiles thunar htop xfce4-places-plugin picom -y
pkg install tigervnc termux-x11-nightly -y

# 2. Core native development applications (Node.js is pre-installed by Node-RED)
pkg install python code-oss godot firefox -y

# 3. Install RepoView globally for offline GitHub browsing
npm install -g repoview

# 4. Clean package caches AFTER heavy installs complete
pkg clean && apt autoremove --purge -y
```

---

### Phase 6: Phantom Process Killer Fix (Android 12+)
To prevent Android from terminating background development services when switching applications, execute via Wireless ADB:

```bash
adb pair 192.168.xxx.xxx:xxxxx
adb connect 192.168.xxx.xxx:xxxxx
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
adb shell settings put global settings_enable_monitor_phantom_procs false
```

---

### Phase 7: VNC Startup Configuration (`xstartup`)
For TigerVNC sessions (`vnc-on`), initialize your configuration file at `~/.vnc/xstartup`:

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

# Localization, accessibility fix, and runtime paths
export NO_AT_BRIDGE=1
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
export LC_ALL=C.UTF-8
export TMPDIR=/data/data/com.termux/files/usr/tmp
export XDG_RUNTIME_DIR=${TMPDIR}

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"
dbus-launch --exit-with-session startxfce4
EOF
chmod +x ~/.vnc/xstartup
```

---

### Phase 8: Visual Customization, Assets & Visual XFCE Walkthrough

#### 1. Base Themes, Fonts, and SVG Support (`librsvg`)
Install visual themes along with `librsvg` and refresh the `gdk-pixbuf` loader cache to ensure crisp GTK icon rendering:

```bash
pkg install arc-gtk-theme papirus-icon-theme lsd fontconfig-utils librsvg -y
gdk-pixbuf-query-loaders --update-cache
```

#### 2. Automated Assets Deployment (v1.0.2)
Download the official Systemic Flow v1.0.2 release package, deploy settings (XFCE panels, Picom, GTK themes, and custom application launchers), and purge temporary files:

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

# Disable native XFCE compositor cleanly so Picom manages compositing
xfconf-query -c xfwm4 -p /general/use_compositing -s false 2>/dev/null || true

source ~/.bashrc 2>/dev/null || true
```

#### 3. Visual XFCE Customization Walkthrough (Step-by-Step Screenshots)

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
2. On **Lorie mouse** (Termux-X11 pointer), tune **Acceleration** from `2.0` to **`4.0`** and **Sensitivity** from `4 px` to **`1 px`**:
   ![Default Lorie Mouse Speed](./img/11-mouse-lorie-default-speed.png)
   ![Tuned Lorie Mouse Speed](./img/12-mouse-lorie-tuned-speed.png)
3. Under **Theme**, choose **Moga-Candy-Purple** (Cursor size `16`):
   ![Moga-Candy-Purple Cursor](./img/13-mouse-cursor-moga-candy-purple.png)

</details>

<details>
<summary><strong>Stage D: Importing the Custom Panel Profile via Thunar (Screenshots 14–29)</strong></summary>

1. Open **Panel Profiles** from Settings Manager:
   ![Panel Profiles Icon](./img/14-settings-panel-profiles-hover.png)
   ![Panel Profiles Layouts](./img/15-panel-profiles-layouts-list.png)
2. Open **Home** in Thunar and enable **View > Show Hidden Files** (`Ctrl+H`):
   ![Open Home Folder](./img/16-desktop-open-home-thunar.png)
   ![Show Hidden Files](./img/17-thunar-show-hidden-files.png)
3. Navigate to `~/.config/xfce4/panel/` and copy `panel.tar.bz2` into `$HOME`:
   ![Select .config](./img/18-thunar-select-dot-config.png)
   ![Select xfce4](./img/19-thunar-select-xfce4-config.png)
   ![Select panel folder](./img/20-thunar-select-panel-folder.png)
   ![Copy panel.tar.bz2](./img/21-thunar-copy-panel-archive.png)
   ![Navigate Home](./img/22-thunar-panel-tar-bz2-home-btn.png)
   ![Paste in Home](./img/23-thunar-paste-panel-in-home.png)
   ![Archive Ready in Home](./img/24-thunar-panel-archive-in-home.png)
4. Back in **Panel Profiles**, click **Import**, select `panel.tar.bz2`, name it, and click **Apply Configuration**:
   ![Import Panel Profile](./img/25-panel-profiles-import-button.png)
   ![Select panel.tar.bz2](./img/26-panel-profiles-select-tar-bz2.png)
   ![Name Imported Panel](./img/27-panel-profiles-save-backup-name.png)
   ![Apply Configuration](./img/28-panel-profiles-apply-button.png)
   ![Confirm Apply New Top Panel](./img/29-panel-profiles-confirm-apply.png)

</details>

<details>
<summary><strong>Stage E: Compact Workspaces & Picom Autostart (Screenshots 30–35)</strong></summary>

1. Open **Workspaces** and rename the 4 workspaces cleanly (`1`, `2`, `3`, `4`):
   ![Workspaces Icon](./img/30-settings-workspaces-hover.png)
   ![Rename Workspaces](./img/31-workspaces-rename-layout.png)
2. Open **Session and Startup > Application Autostart** and verify **Picom**, `xfce4-notifyd`, and keyring services are enabled:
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
2. Open **File/Launcher Icons** and uncheck **Home**, **File System**, **Trash**, and **Devices**:
   ![Hide Default Desktop Icons](./img/39-desktop-hide-default-icons.png)

</details>

#### 4. Firefox Memory Shielding Profile (`user.js`)
```bash
for profile in ~/.mozilla/firefox/*.default* ~/.mozilla/firefox/*.default-release*; do
  if [ -d "$profile" ]; then
    cat << 'EOF' > "$profile/user.js"
// === SYSTEMIC FLOW MEMORY SHIELD ===
user_pref("browser.cache.memory.enable", true);
user_pref("browser.cache.memory.capacity", 32768); // Cap RAM cache at 32MB
user_pref("browser.sessionhistory.max_total_viewers", 1); // Disable bfcache bloat
user_pref("browser.sessionhistory.max_entries", 10);
user_pref("browser.tabs.unloadOnLowMemory", true); // Suspend background tabs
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
  `env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 godot %f`

---

### Phase 10: Godot 4 Suite, Android SDK Structure & Safe External Editor

> **Technical Note:** Installing `apksigner` automatically pulls **Java 21 OpenJDK** (`openjdk-21`). `android-tools` was already installed in Phase 2. Godot generates its `debug.keystore` automatically upon export.

#### 1. Prepare Tools and Symbolic Links
```bash
pkg install apksigner -y

mkdir -p ~/android-sdk/platform-tools ~/android-sdk/build-tools/36.0.0

ln -sf "$(command -v adb)" ~/android-sdk/platform-tools/adb
ln -sf "$(command -v apksigner)" ~/android-sdk/build-tools/36.0.0/apksigner
```

#### 2. Create Safe Code-OSS Wrapper for Godot
Because Godot runs with GPU acceleration enabled (`GALLIUM_DRIVER=virpipe`), any child process it spawns inherits this variable. Electron applications (Code-OSS) crash when inheriting VirGL. We create a permanent wrapper:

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
Launch Godot (`gpu godot`), navigate to **Editor > Editor Settings > Export > Android**, and configure the paths:

* **Java SDK Path:** `$PREFIX/lib/jvm/java-21-openjdk` (typically `/data/data/com.termux/files/usr/lib/jvm/java-21-openjdk`)
* **Android SDK Path:** `$HOME/android-sdk`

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

#### 2. Storage-Efficient Reassembly and Extraction (Zero-Temp Overhead with 7z)
```bash
cd ~/storage/downloads

# Extract directly using p7zip
7z x kiwix.zip.001 -o"$HOME/storage/downloads/" && rm -f kiwix.zip.*
7z x python.zip.001 -o"$HOME/storage/downloads/" && rm -f python.zip.*
7z x repos.zip.001 -o"$HOME/storage/downloads/" && rm -f repos.zip.*
```

> **Note:** Do not create nested directories manually; the archives unpack directly into `kiwix/`, `python/`, and `repos/`.

#### 3. Accessing the Offline Engines
* **From XFCE Menu:** Launch `Kiwix Docs Offline` (`:8080`), `Web & Godot Docs Offline` (`:8081`), or `RepoView Offline` (`:8082`).
* **From Terminal:** Run `Kw`, `Py`, or `Rp`.

---

## 🕹️ System Automation Scripts (Bash)

All scripts reside in `$PREFIX/bin/` and execute on standard **Bash** for universal compatibility across Termux, NewTermux, and XFCE.

### 1. System Update Script (`up`)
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

### 2. Native X11 Graphical Startup (`on`)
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

# Start native Android VirGL server with a clean environment (unpolluted by Mesa client overrides)
env -u LIBGL_ALWAYS_SOFTWARE -u GALLIUM_DRIVER -u MESA_GL_VERSION_OVERRIDE -u MESA_EXTENSION_OVERRIDE -u LD_LIBRARY_PATH virgl_test_server_android &
sleep 2

# Start Termux-X11 and Android activity
export DISPLAY=:0
termux-x11 :0 -ac >/dev/null 2>&1 &
sleep 2
am start --user 0 -n com.termux.x11/.MainActivity >/dev/null 2>&1

# Sound server, accessibility fix, and environment variables
pulseaudio --start --exit-idle-time=-1 2>/dev/null
export NO_AT_BRIDGE=1
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
export LC_ALL=C.UTF-8
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"

# Clean XFCE launch (Picom starts automatically via autostart)
dbus-run-session -- startxfce4
EOF
chmod +x "$PREFIX/bin/on"
```

### 3. VNC Server Startup (`vnc-on`)
```bash
cat << 'EOF' > "$PREFIX/bin/vnc-on"
#!/data/data/com.termux/files/usr/bin/bash

termux-wake-lock
export TMPDIR=/data/data/com.termux/files/usr/tmp
export DISPLAY=:1

# 1. Clean previous sockets
vncserver -kill :1 >/dev/null 2>&1
rm -rf "$TMPDIR"/.X11-unix/X1 "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log
rm -rf "$TMPDIR"/.virgl_test*

# 2. Launch native Android VirGL graphics server with clean environment
pkill -9 -f virgl 2>/dev/null
env -u LIBGL_ALWAYS_SOFTWARE -u GALLIUM_DRIVER -u MESA_GL_VERSION_OVERRIDE -u MESA_EXTENSION_OVERRIDE -u LD_LIBRARY_PATH virgl_test_server_android &
sleep 2
sync

# 3. Audio
pulseaudio --start --exit-idle-time=-1 2>/dev/null

# 4. Start VNC server
vncserver :1 -geometry 1280x720 -depth 24 -localhost no
echo -e "\n[✓] VNC server started. Connect your viewer to: 127.0.0.1:5901"
renice -n -10 -p $(pgrep -f vncserver) 2>/dev/null
EOF
chmod +x "$PREFIX/bin/vnc-on"
```

### 4. Kiwix Offline Server Launcher (`Kw`)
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
  echo "[!] Directory not found: $REPOS_DIR"
  exit 1
fi

repos=("$REPOS_DIR"/*/)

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
```bash
cat << 'EOF' > "$PREFIX/bin/off"
#!/data/data/com.termux/files/usr/bin/bash

termux-wake-unlock
export TMPDIR=/data/data/com.termux/files/usr/tmp

echo "Shutting down development workstation..."

# 1. Kill XFCE and Compositor
killall -9 xfce4-session startxfce4 xfwm4 xfdesktop xfce4-panel picom 2>/dev/null
pkill -9 -f picom 2>/dev/null

# 2. Stop graphics servers (VNC, X11, and VirGL)
vncserver -kill :1 >/dev/null 2>&1
pkill -9 Xvnc 2>/dev/null
am force-stop com.termux.x11 2>/dev/null
pkill -9 -f termux-x11 2>/dev/null
pkill -9 -f virgl 2>/dev/null

# 3. Stop background services and documentation servers
killall -9 dbus-daemon 2>/dev/null
pulseaudio --kill 2>/dev/null
pkill -9 -f "kiwix-serve" 2>/dev/null
pkill -9 -f "mi_ui_python/server.py" 2>/dev/null
pkill -9 -f "repoview" 2>/dev/null

# 4. Release network ports
command -v fuser >/dev/null 2>&1 && fuser -k 8080/tcp 8081/tcp 8082/tcp 2>/dev/null

# 5. Clean runtime sockets and cache
rm -rf "$TMPDIR"/.X11-unix/X* "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$TMPDIR"/.virgl_test*
rm -rf "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log "$HOME"/.cache/sessions/*

echo "[✓] Workstation cleanly stopped. RAM released."
EOF
chmod +x "$PREFIX/bin/off"
```

### 8. System Deep Cleaner Script (`clean`)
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