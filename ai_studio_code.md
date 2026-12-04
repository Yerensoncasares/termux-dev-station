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

This project delivers the best of both worlds: a **step-by-step, transparent explanation with full visual walkthroughs** so you understand every change made to your system, paired with **precise commands and battle-tested automation scripts** ready to unlock your hardware's full potential.

---

## 💡 Project Philosophy and Transparency

We have navigated through outdated tutorials, sluggish emulators, and black-box scripts that install bloated Linux distributions, degrading system memory and battery without explanation. This guide is different: **it runs 100% natively on Termux/NewTermux** with zero blind automations.

There are no intermediate virtualization layers. We leverage Termux's bare-metal environment to extract peak performance:
* **Web and Server Development:** Full-stack runtime with Node.js, Python, and visual automation with Node-RED.
* **Native GameDev with Godot 4:** Build, test, and export Android debug APKs entirely on-device without needing a PC.
* **Triple Offline Knowledge Hub:** Instant local access to technical documentation (DevDocs, MDN, ArchWiki, Godot Docs) and local offline GitHub repositories via RepoView without internet.
* **Cloud-Powered Autonomous AI:** Instant terminal coding assistance powered by Google Gemini via **Antigravity CLI**, consuming 0 MB of local RAM for inference.
* **Hybrid Graphics Architecture:** Stable CPU-rendered XFCE desktop paired with isolated on-demand GPU acceleration for heavy 3D workloads.
* **Sub-7 GB Footprint:** An entire multi-discipline engineering environment occupying less than 6.95 GB of baseline storage, maintained with a built-in deep cleaner script.

---

## 🖼️ Environment Preview

| XFCE Desktop (Modern & Optimized) | Code Editor (Code OSS) |
| :---: | :---: |
| ![Modern XFCE](./img/xfce-modern-desktop.png) | ![VS Code](./img/vscode-bienvenida.png) |

| Godot Engine 4 (Android Export) | 3D Modeling (Blockbench GPU) |
| :---: | :---: |
| ![Godot](./img/godot-project-manager.png) | ![Blockbench](./img/opencode-asistente.png) |

| Event Automation (Node-RED) | Hardened Web Browser (Firefox) |
| :---: | :---: |
| ![Node-RED](./img/nodered-dashboard.png) | ![Firefox](./img/firefox-navegacion.png) |

---

## 📍 Table of Contents

1. [⚡ Hybrid Acceleration Architecture (VirGL + Vulkan + ANGLE)](#-hybrid-acceleration-architecture-virgl--vulkan--angle)
2. [📋 Environment and Display Server Selection](#-environment-and-display-server-selection)
3. [🚀 Preliminary Step: Preparing the Terminal (NewTermux Recommended)](#-preliminary-step-preparing-the-terminal-newtermux-recommended)
4. [🛠️ Step-by-Step Installation Guide (Manual)](#️-step-by-step-installation-guide-manual)
   * [Phase 1: Base System Preparation](#phase-1-base-system-preparation)
   * [Phase 2: Repositories, System Utilities, and VirGL Acceleration (Mali GPU)](#phase-2-repositories-system-utilities-and-virgl-acceleration-mali-gpu)
   * [Phase 3: Autonomous AI Agent (Antigravity CLI), SSH Keys & Shell Profile](#phase-3-autonomous-ai-agent-antigravity-cli-ssh-keys--shell-profile)
   * [Phase 4: Node-RED Deployment and Space Cleanup](#phase-4-node-red-deployment-and-space-cleanup)
   * [Phase 5: XFCE Desktop, Display Servers, and Tools Installation](#phase-5-xfce-desktop-display-servers-and-tools-installation)
   * [Phase 6: Phantom Process Killer Fix (Android 12+)](#phase-6-phantom-process-killer-fix-android-12)
   * [Phase 7: VNC Startup Configuration (`xstartup`)](#phase-7-vnc-startup-configuration-xstartup)
   * [Phase 8: Visual Customization, Assets & Visual XFCE Walkthrough](#phase-8-visual-customization-assets--visual-xfce-walkthrough)
   * [Phase 9: Enable On-Demand GPU Acceleration in Launchers (Optional)](#phase-9-enable-on-demand-gpu-acceleration-in-launchers-optional)
   * [Phase 10: Godot 4 Suite, Android SDK Structure & Safe External Editor](#phase-10-godot-4-suite-android-sdk-structure--safe-external-editor)
   * [Phase 11: Triple Offline Knowledge Hub (Kiwix, Web Docs & RepoView)](#phase-11-triple-offline-knowledge-hub-kiwix-web-docs--repoview)
5. [🕹️ System Automation Scripts](#️-system-automation-scripts)
6. [📜 License](#-license)
   
---
   
## ⚡ Hybrid Acceleration Architecture (VirGL + Vulkan + ANGLE)

Unlike most mobile guides restricted strictly to Qualcomm Snapdragon (Adreno/Turnip), this setup enables **real GPU hardware acceleration on ARM Mali GPUs** (MediaTek Dimensity/Helio, Exynos, Unisoc) via a specialized native translation pipeline (`VirGL` -> `ANGLE` -> `Vulkan`).

The cornerstone of Systemic Flow's performance is our **on-demand architecture**:
1. We render the base desktop environment via software (CPU `llvmpipe`) for rock-solid stability, eliminating desktop freezes and black-screen crashes (`BadMatch` errors).
2. We delegate 3D rendering to the GPU in isolation **only** when requested by heavy applications (such as Godot Engine, Blockbench, or Firefox).

This approach maintains high framerates where needed while keeping your device cool (~36 °C) under sustained workloads.

---

## 📋 Environment and Display Server Selection

To maximize battery life and multitasking on resource-constrained devices (e.g., 4–8 GB RAM):

### 1. The Desktop: XFCE4
* **XFCE:** Lightweight, fast, and modular. It serves as our baseline. Paired with custom panel profiles and `Xfwm-Gaps`, it delivers a modern workspace with minimal RAM overhead.

### 2. Display Server Selection
* **Native X11 (`termux-x11-nightly`):** Directly rendered to the screen via the Termux-X11 Android application (`DISPLAY=:0`). Offers the lowest input latency and seamless touchscreen/stylus integration. Highly recommended.
* **VNC Server (TigerVNC):** Ideal for external monitors or remote desktop access over local Wi-Fi at `127.0.0.1:5901`.

*Both servers are configured for maximum flexibility.*

---

## 🚀 Preliminary Step: Preparing the Terminal (NewTermux Recommended)

To ensure the best visual experience and developer ergonomics, we recommend using **[NewTermux](https://github.com/Neo-Termux)** (or the official Termux `arm64-v8a` build from GitHub Releases):

* **Why NewTermux?** It provides a modernized touch interface, an enhanced extra-keys toolbar optimized for coding, native font rendering, built-in Zsh ergonomics, and seamless visual consistency with the Systemic Flow aesthetic.
* **Compatibility:** It maintains full binary compatibility with standard Termux repositories and file structures (`/data/data/com.termux/files/...`), meaning all scripts and paths in this guide run out of the box with zero modifications.

---

## 🛠️ Step-by-Step Installation Guide (Manual)

### Phase 1: Base System Preparation
Grant storage permissions, optionally configure repository mirrors, and bring the system up to date:

```bash
termux-setup-storage
termux-change-repo  # (Optional: select faster local mirrors)
apt list --upgradable
apt full-upgrade -y
```

---

### Phase 2: Repositories, System Utilities, and VirGL Acceleration (Mali GPU)
Add essential community repositories (`tur-repo`, `x11-repo`), development tools (including `p7zip` for fast multi-part extraction and `psmisc` for `fuser`), terminal cosmetics (`figlet`, `neofetch`), the Kiwix server, and the Vulkan/ANGLE translation layer:

```bash
pkg install tur-repo x11-repo android-tools -y
pkg install git unzip p7zip wget curl ripgrep procps psmisc figlet neofetch kiwix-tools -y
pkg install virglrenderer virglrenderer-android angle-android vulkan-loader-generic openssl -y

# 1. Remove conflicting software rasterizers if present
pkg remove '*icd-swrast' 2>/dev/null || true

# 2. Install Vulkan Mesa ICD wrapper
wget -q --show-progress 'https://github.com/ar37-rs/virgl-angle/releases/download/latest/mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb'
dpkg -i mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb
rm -f mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb

# 3. Install vgl utility for VirGL server management
wget -q --show-progress 'https://github.com/ar37-rs/virgl-angle/raw/refs/heads/main/vgl'
chmod +x vgl && mv vgl "$PREFIX/bin/"
```

---

### Phase 3: Autonomous AI Agent (Antigravity CLI), SSH Keys & Shell Profile
Rather than exhausting local RAM with slow on-device models, we deploy **[Antigravity CLI](https://github.com/wallentx/antigravity-cli-termux)** for instant, cloud-backed code editing via Gemini, along with automated GitHub authentication:

1. **Install glibc Dependencies and Deploy Antigravity CLI:**
   ```bash
   pkg install glibc-repo -y
   pkg install glibc ca-certificates resolv-conf -y
   curl -fsSL https://raw.githubusercontent.com/wallentx/antigravity-cli-termux/dev/install.sh | bash
   ```

2. **Generate GitHub SSH Key:**
   ```bash
   # Generate an Ed25519 key (press Enter to accept default path)
   ssh-keygen -t ed25519 -C "your-github-email@example.com"

   # Display public key to copy to GitHub (Settings > SSH and GPG keys)
   cat ~/.ssh/id_ed25519.pub
   ```

3. **Configure Unified Environment (`~/.bashrc` with Zsh Bridge):**
   Set up your clean shell startup with SSH agent persistence, on-demand GPU alias, True Color, and memory safety limits. We also bridge `~/.zshrc` so NewTermux and XFCE share identical commands:
```bash
cat << 'EOF' > ~/.bashrc
# Localization: Explicit locale keeps desktop apps and menus properly translated
export LANG=es_ES.UTF-8
export LANGUAGE=es_ES.UTF-8
export LC_ALL=C.UTF-8

# On-demand GPU alias for heavy 3D apps (e.g. gpu godot)
alias gpu='env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410'

# Global Firefox single-process safety net (prevents Android LMK crashes)
export MOZ_FORCE_DISABLE_E10S=1

# Limit Node.js garbage collection memory to 512MB
export NODE_OPTIONS="--max-old-space-size=512"

# SSH Agent Auto-launch
eval "$(ssh-agent -s)" >/dev/null 2>&1
ssh-add ~/.ssh/id_ed25519 >/dev/null 2>&1

# 24-bit True Color support for Starship
export COLORTERM=truecolor
export TERM=xterm-256color

eval "$(starship init bash)" 2>/dev/null || true
alias ls="lsd"

clear
echo 'Systemic Flow Dev Station' | figlet 2>/dev/null || echo 'NewTermux Dev Station'
neofetch 2>/dev/null || true
EOF

# Ensure NewTermux (Zsh) and subshells inherit ~/.bashrc cleanly
grep -q 'source ~/.bashrc' ~/.zshrc 2>/dev/null || echo '[ -f ~/.bashrc ] && source ~/.bashrc' >> ~/.zshrc
source ~/.bashrc
```

---

### Phase 4: Node-RED Deployment and Space Cleanup
Deploy the lightweight event-driven automation platform (Node-RED) and run storage cleanup routines:

```bash
curl -fsSL -o termux-nodered-native.sh 'https://raw.githubusercontent.com/Yerensoncasares/termux-dev-station/main/termux-nodered-native.sh'
chmod +x termux-nodered-native.sh
bash termux-nodered-native.sh

# Storage cleanup routine
npm cache clean --force 2>/dev/null || true
pip cache purge 2>/dev/null || true
pkg clean && apt autoremove --purge -y
rm -rf "$PREFIX/tmp"/*
```

---

### Phase 5: XFCE Desktop, Display Servers, and Tools Installation
Install XFCE4 desktop packages, display servers (`TigerVNC` and `termux-x11-nightly`), RepoView, and native development suites (PulseAudio is automatically resolved by XFCE):

```bash
# Lightweight XFCE desktop environment and core apps
pkg install xfce4 xfce4-goodies xfce4-panel-profiles thunar htop xfce4-places-plugin picom geany qgit audacity mtpaint -y 

# Display servers and system tools
pkg install tigervnc termux-x11-nightly -y  # High-performance native X11 server

# Native development applications (Node.js is pre-installed by Node-RED)
pkg install python code-oss godot firefox -y

# Install RepoView globally for offline GitHub browsing
npm install -g repoview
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

# Localization and runtime paths
export LANG=es_ES.UTF-8
export LANGUAGE=es_ES.UTF-8
export LC_ALL=C.UTF-8
export TMPDIR=/data/data/com.termux/files/usr/tmp
export XDG_RUNTIME_DIR=${TMPDIR}

# Load Xresources and start session
[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"
dbus-launch --exit-with-session startxfce4
EOF
chmod +x ~/.vnc/xstartup
```

---

### Phase 8: Visual Customization, Assets & Visual XFCE Walkthrough

#### 1. Base Themes, Starship & Graphical Terminal Styling
```bash
# 1. Base utilities, fonts, and themes
pkg install arc-gtk-theme papirus-icon-theme starship lsd fontconfig-utils -y

# 2. Terminal prompt setup (Starship Tokyo Night preset)
mkdir -p ~/.config
starship preset tokyo-night -o ~/.config/starship.toml

# 3. Ensure graphical XFCE terminal loads ~/.bashrc cleanly
echo '[ -f ~/.bashrc ] && . ~/.bashrc' >> ~/.bash_profile
```

#### 2. Deploy Assets v1.0.2 (Themes, Icons, Desktop Configs, and App Suite)
Download the official Systemic Flow v1.0.2 release package, deploy settings (XFCE panels, Picom, GTK themes, and custom application launchers), and purge temporary files:

```bash
# 1. Cleanup and download package v1.0.2
rm -rf ~/.fonts ~/.themes ~/.icons ~/assets.zip.001 ~/assets
curl -L -o ~/assets.zip.001 "https://github.com/Yerensoncasares/termux-dev-station/releases/download/V1.0.2/assets.zip.001"

# 2. Extract package into home directory (creates ~/assets/)
unzip -qo ~/assets.zip.001 -d ~/ && rm -f ~/assets.zip.001

# 3. Deploy themes, fonts, and base icons
cp -rf ~/assets/.icons ~/assets/.themes ~/assets/.fonts ~/
fc-cache -fv

# 4. Deploy custom application icons
mkdir -p ~/.local/share/icons
cp -rf ~/assets/icons/* ~/.local/share/icons/ 2>/dev/null || true

# 5. Copy preconfigured desktop files (xfce4, gtk-3.0, picom, autostart, terminalrc)
mkdir -p ~/.config
cp -rf ~/assets/config/* ~/.config/

# 6. Install desktop launchers (Blockbench, DevDocs, Kiwix, Python Docs, RepoView)
mkdir -p ~/.local/share/applications
cp -rf ~/assets/applications/* ~/.local/share/applications/ 2>/dev/null || true
update-desktop-database ~/.local/share/applications/ 2>/dev/null || true

# 7. Move documentation and server modules (Python UI & Kiwix UI) to $HOME
cp -rf ~/assets/docs/mi_kiwix_ui ~/assets/docs/mi_ui_python ~/

# 8. Deploy local offline repositories for RepoView
mkdir -p ~/storage/downloads/repos
cp -rf ~/assets/repos/* ~/storage/downloads/repos/ 2>/dev/null || true

# 9. Clean temporary extraction directory
rm -rf ~/assets

# 10. Disable native XFCE compositor so Picom manages compositing
xfconf-query -c xfwm4 -p /general/use_compositing -s false 2>/dev/null || true

# 11. Bashrc integration
source ~/.bashrc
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
While the desktop runs on software rendering for stability, you can attach GPU acceleration to heavy applications directly in their application entries:

* **Code-OSS (VS Code):** Kept in **software rendering** (`LIBGL_ALWAYS_SOFTWARE=1`) to avoid Electron rendering glitches.
* **Firefox and Godot Engine:** Routed through **on-demand GPU acceleration** (`GALLIUM_DRIVER=virpipe`) for responsive 3D rendering.

To configure them directly via Whisker Menu (Right-click > **Edit Application**):

* **Code-OSS:** `env LIBGL_ALWAYS_SOFTWARE=1 /data/data/com.termux/files/usr/bin/code-oss %F`
* **Firefox:** `env MOZ_FORCE_DISABLE_E10S=1 -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 firefox --single-process %u`
* **Godot Engine:** `env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 godot %u`

---

### Phase 10: Godot 4 Suite, Android SDK Structure & Safe External Editor

Godot inside Termux does not require downloading Google's monolithic Android Studio SDK (whose precompiled binaries are x86_64-exclusive). Godot only checks for a standardized directory hierarchy and native debugging/signing binaries.

> **Technical Note:** Installing `apksigner` in Termux automatically installs **Java 21 OpenJDK** (`openjdk-21`) as a direct package dependency.

#### 1. Prepare Tools and Symbolic Links
```bash
# 1. Install Android tools (pulls OpenJDK 21 automatically)
pkg install android-tools apksigner -y

# 2. Build folder structure required by Godot
mkdir -p ~/android-sdk/platform-tools
mkdir -p ~/android-sdk/build-tools/36.0.0
mkdir -p ~/.local/share/godot/keystores

# 3. Symlink adb to platform-tools
ln -sf $(which adb) ~/android-sdk/platform-tools/adb

# 4. Symlink apksigner to build-tools
ln -sf $(which apksigner) ~/android-sdk/build-tools/36.0.0/apksigner

# 5. Generate debug keystore
if [ ! -f ~/.local/share/godot/keystores/debug.keystore ]; then
    keytool -genkey -v -keystore ~/.local/share/godot/keystores/debug.keystore \
      -storepass android -alias androiddebugkey -keypass android -keyalg RSA \
      -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
fi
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

* **Java SDK Path:** `/data/data/com.termux/files/usr/lib/jvm/java-21-openjdk`
* **Android SDK Path:** `/data/data/com.termux/files/home/android-sdk`
* **Debug Keystore:** `/data/data/com.termux/files/home/.local/share/godot/keystores/debug.keystore`
* **Debug Keystore User:** `androiddebugkey`
* **Debug Keystore Password:** `android`

*(Optional: In **Text Editor > External**, set Exec Path to `/data/data/com.termux/files/usr/bin/code-oss-safe` and Exec Flags to `{project} --goto {file}:{line}:{col}`)*.

---

### Phase 11: Triple Offline Knowledge Hub (Kiwix, Web Docs & RepoView)

To ensure zero reliance on internet connectivity and avoid unverified search results, the station bundles three offline documentation and code exploration engines:

1. **Kiwix Library (`kiwix.zip.*`):** 8-part split archive containing `.zim` files: full **ArchWiki**, Termux Wiki, FreeCodeCamp courses, Bootstrap, and LibreTexts university textbooks (Mathematics & Engineering).
2. **Web Suite and Books (`python.zip.*`):** 3-part split archive containing full offline websites: **MDN Web Docs**, official **Godot Docs**, interactive **learn-gdscript** tutorials, and the **librosgratis.dev** library.
3. **RepoView Local Repositories (`repos.zip.*`):** 5-part split archive with offline GitHub-like browser running locally with markdown preview, diffs, and file tree.

---

#### 📥 1. Direct Terminal Download (Optional)
Download split volumes directly into your Android Downloads folder:

```bash
cd ~/storage/downloads
BASE_URL="https://github.com/Yerensoncasares/termux-dev-station/releases/download/V1.0.2"

# Download 3 parts of Python / Web Docs
for p in 001 002 003; do
  wget -c --show-progress "$BASE_URL/python.zip.$p"
done

# Download 5 parts of repos / Github Docs
for r in 001 002 003 004 005; do
  wget -c --show-progress "$BASE_URL/repos.zip.$r"
done

# Download 8 parts of Kiwix
for k in 001 002 003 004 005 006 007 008; do
  wget -c --show-progress "$BASE_URL/kiwix.zip.$k"
done
```

---

#### 📦 2. Archive Reassembly and Extraction (Zero-Temp Overhead with 7z)
Extract all split volumes directly into their respective folders without temporary file overhead:

```bash
cd ~/storage/downloads

# Extract directly using p7zip
7z x kiwix.zip.001 -o"$HOME/storage/downloads/" && rm -f kiwix.zip.*
7z x python.zip.001 -o"$HOME/storage/downloads/" && rm -f python.zip.*
7z x repos.zip.001 -o"$HOME/storage/downloads/" && rm -f repos.zip.*
```

> **Note:** Do not create nested directories manually; the zip files automatically unpack into `kiwix/`, `python/`, and `repos/`.

---

#### 🚀 3. Accessing the Offline Engines
* **From XFCE Desktop:** Launch any of the hubs with a single click from the Whisker Menu:
  * **Kiwix Docs Offline** ➔ Opens Kiwix server on port 8080.
  * **Web & Godot Docs Offline** ➔ Opens Python Web server on port 8081.
  * **RepoView Offline** ➔ Opens local GitHub browser on port 8082.
* **From Terminal:** 
  * `Kw`: Starts Kiwix (`http://localhost:8080`).
  * `Py`: Starts Python Docs Server (`http://localhost:8081`).
  * `Rp`: Starts RepoView session (`http://localhost:8082`).

---

## 🕹️ System Automation Scripts

All scripts reside in `$PREFIX/bin/` so they can be invoked from any terminal prompt.

### 1. System Update Script (`up`)
```bash
cat << 'EOF' > "$PREFIX/bin/up"
#!/data/data/com.termux/files/usr/bin/bash
apt list --upgradable
yes | pkg update && pkg upgrade -y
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
vgl q 2>/dev/null
pkill -9 -f virgl 2>/dev/null
pkill -9 -f picom 2>/dev/null
sleep 1

TMPDIR=/data/data/com.termux/files/usr/tmp
rm -rf "$TMPDIR"/.X11-unix/X* "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$HOME"/.cache/sessions/*

# Start graphics server in Vulkan mode (remains alive for the entire session)
vgl angle=vulkan &
sleep 2

# Start Termux-X11 and Android activity
export DISPLAY=:0
termux-x11 :0 -ac &
sleep 2
am start --user 0 -n com.termux.x11/.MainActivity >/dev/null 2>&1

# Sound server and environment variables
pulseaudio --start --exit-idle-time=-1 2>/dev/null
export LANG=es_ES.UTF-8
export LANGUAGE=es_ES.UTF-8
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

# 2. Launch Vulkan graphics server
vgl q 2>/dev/null
pkill -9 -f virgl 2>/dev/null
vgl angle=vulkan &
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

LIBRARY_DIR="$HOME/mi_kiwix_ui"
LIBRARY_XML="$LIBRARY_DIR/cursos_library.xml"
ZIM_PATH="$HOME/storage/downloads/kiwix"
PORT=8080

mkdir -p "$LIBRARY_DIR"

# Free port 8080 if already bound
fuser -k $PORT/tcp 2>/dev/null || pkill -f "kiwix-serve" 2>/dev/null

echo "[+] Indexing .zim archives from $ZIM_PATH..."
if ls "$ZIM_PATH"/*.zim 1> /dev/null 2>&1; then
    for zim in "$ZIM_PATH"/*.zim; do
        kiwix-manage "$LIBRARY_XML" add "$zim"
    done
    echo "[✓] Archives indexed successfully."
else
    echo "[!] No .zim files found in $ZIM_PATH."
fi

echo "[+] Starting Kiwix server on http://127.0.0.1:$PORT..."
if [ -f "$LIBRARY_DIR/index.html" ]; then
    kiwix-serve --port=$PORT -c "$LIBRARY_DIR/index.html" --library "$LIBRARY_XML" --daemon
else
    kiwix-serve --port=$PORT --library "$LIBRARY_XML" --daemon
fi

echo "[✓] Kiwix running in background. Open browser at http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Kw"
```

### 5. Python UI Server Launcher (`Py`)
```bash
cat << 'EOF' > "$PREFIX/bin/Py"
#!/data/data/com.termux/files/usr/bin/bash
if [ -f "$HOME/mi_ui_python/server.py" ]; then
    echo "[+] Starting local Python server on port 8081..."
    python3 "$HOME/mi_ui_python/server.py"
else
    echo "[!] Error: File not found: $HOME/mi_ui_python/server.py"
fi
EOF
chmod +x "$PREFIX/bin/Py"
```

### 6. RepoView Offline GitHub Session Launcher (`Rp`)
```bash
cat << 'EOF' > "$PREFIX/bin/Rp"
#!/data/data/com.termux/files/usr/bin/bash

PORT=8082
REPOS_DIR="$HOME/storage/downloads/repos"

# 1. Free port 8082 if bound
fuser -k $PORT/tcp 2>/dev/null || pkill -f "repoview" 2>/dev/null
sleep 1

if [ ! -d "$REPOS_DIR" ]; then
    echo "[!] Directory not found: $REPOS_DIR"
    exit 1
fi

echo "[+] Launching RepoView session server on port $PORT..."
FIRST_REPO=$(find "$REPOS_DIR" -mindepth 1 -maxdepth 1 -type d | head -n 1)

if [ -z "$FIRST_REPO" ]; then
    echo "[!] No repositories found in $REPOS_DIR"
    exit 1
fi

# Launch background server with first repo
repoview --repo "$FIRST_REPO" --port $PORT > /dev/null 2>&1 &
sleep 2

# Join all remaining repositories into the same session
for repo in "$REPOS_DIR"/*/; do
    [ -d "$repo" ] && [ "$repo" != "$FIRST_REPO/" ] && repoview --repo "$repo" --port $PORT > /dev/null 2>&1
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

# 2. Stop graphics servers (VNC, X11, and Vulkan)
vncserver -kill :1 >/dev/null 2>&1
pkill -9 Xvnc 2>/dev/null
am force-stop com.termux.x11 2>/dev/null
pkill -9 -f termux-x11 2>/dev/null
vgl q 2>/dev/null
pkill -9 -f virgl 2>/dev/null

# 3. Stop background services and documentation servers
killall -9 dbus-daemon 2>/dev/null
pulseaudio --kill 2>/dev/null
pkill -9 -f "kiwix-serve" 2>/dev/null
pkill -9 -f "mi_ui_python/server.py" 2>/dev/null
pkill -9 -f "repoview" 2>/dev/null

# 4. Release network ports
fuser -k 8080/tcp 2>/dev/null
fuser -k 8081/tcp 2>/dev/null
fuser -k 8082/tcp 2>/dev/null

# 5. Clean runtime sockets and cache
rm -rf "$TMPDIR"/.X11-unix/X* "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* 
rm -rf "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log "$HOME"/.cache/sessions/*

echo "[✓] Workstation cleanly stopped. RAM released."
EOF
chmod +x "$PREFIX/bin/off"
```

### 8. System Deep Cleaner Script (`clean`)
Purges package caches, removes orphaned dependencies, clears npm/pip caches, flushes temporary runtime sockets, and cleans browser history caches to keep system storage strictly below 7 GB:
```bash
cat << 'EOF' > "$PREFIX/bin/clean"
#!/data/data/com.termux/files/usr/bin/bash

echo "Starting Systemic Flow deep storage cleanup..."

# 1. APT and system packages cache
apt clean && pkg clean && apt autoremove --purge -y

# 2. Runtimes cache (npm & pip)
npm cache clean --force 2>/dev/null || true
pip cache purge 2>/dev/null || true

# 3. Browser, thumbnails, and fonts cache
rm -rf ~/.cache/thumbnails/* 2>/dev/null
rm -rf ~/.cache/fontconfig/* 2>/dev/null
rm -rf ~/.mozilla/firefox/*.default*/cache2/* 2>/dev/null
rm -rf ~/.mozilla/firefox/*.default*/startupCache/* 2>/dev/null

# 4. Temporary runtime files and sockets
rm -rf /data/data/com.termux/files/usr/tmp/* 2>/dev/null
rm -rf ~/.vnc/*.log 2>/dev/null

# 5. Remove legacy Ollama models if lingering
[ -d "$HOME/.ollama" ] && rm -rf "$HOME/.ollama"

echo "[✓] Deep cleanup complete. Storage footprint optimized."
EOF
chmod +x "$PREFIX/bin/clean"
```

---

## 📜 License
This project is licensed under the **MIT License**. Created by **Systemic Flow**.