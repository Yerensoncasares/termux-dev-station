# 📱 Termux-Dev-Station: 终极 Android 原生移动开发工作站
**Systemic Flow 项目**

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

🌐 **Available Languages / 语言:**

[🇺🇸 English](README.md) | [🇪🇸 Español](README_ES.md) | [🇨🇳 中文](README_ZH.md) | [🇧🇷 Português](README_PT.md)

</div>

欢迎！如果你想把你的 Android 设备（Samsung DeX、外接显示器或直接在手机/平板上）变成一台无需 Root、无需沉重虚拟化（PRoot/Chroot）的原生工程开发工作站，这里就是为你准备的。

---

## 💡 项目理念

本指南完全基于 **NewTermux (Zsh)** 原生运行：
* **Web 与服务端开发：** Node.js、Python 以及 Node-RED 可视化自动化。
* **Godot 4 原生游戏开发：** 直接在手机上编译、测试并导出 Android 调试 APK。
* **三重离线知识中心：** Kiwix（ArchWiki 等）、离线 Web/Godot 文档，以及 RepoView 离线 GitHub 浏览器。
* **云端自主 AI：** 通过 **Antigravity CLI** 使用 Google Gemini，不占用本地推理内存。
* **混合图形架构：** XFCE 桌面采用稳定的 CPU 软渲染，3D 重负载应用按需隔离调用 GPU（VirGL + ANGLE + Vulkan）。
* **轻量级存储：** 模块化安装加上深度清理脚本，基础占用控制在 7 GB 以内。

---

## 🖼️ 环境预览

| XFCE 桌面 | 代码编辑器 (Code OSS) |
| :---: | :---: |
| ![Modern XFCE](./img/xfce-modern-desktop.png) | ![VS Code](./img/vscode-bienvenida.png) |

| Godot Engine 4 | 自主 AI (Antigravity CLI) |
| :---: | :---: |
| ![Godot](./img/godot-project-manager.png) | ![Antigravity CLI](./img/antigravity-cli.png) |

| Node-RED | Firefox |
| :---: | :---: |
| ![Node-RED](./img/nodered-dashboard.png) | ![Firefox](./img/firefox-navegacion.png) |

---

## 🚀 准备终端：NewTermux (Zsh)

本工作站专为 **[NewTermux](https://github.com/Neo-Termux)**（`arm64-v8a`）构建，默认使用 **Zsh** 并支持命令预测与语法高亮。

---

## 🛠️ 分步安装指南

### 阶段 1：基础系统准备
使用 `apt full-upgrade` 获取稳定版本，避免后续依赖冲突：
```zsh
termux-setup-storage
termux-change-repo
apt update && apt full-upgrade -y
```

### 阶段 2：软件源、工具与 VirGL 加速 (Mali GPU)
```zsh
pkg install tur-repo x11-repo -y
pkg install git unzip p7zip wget curl ripgrep procps psmisc figlet neofetch kiwix-tools android-tools -y
pkg install virglrenderer virglrenderer-android angle-android vulkan-loader-generic openssl -y

pkg remove '*icd-swrast' 2>/dev/null || true

wget -q --show-progress 'https://github.com/ar37-rs/virgl-angle/releases/download/latest/mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb'
dpkg -i mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb
rm -f mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb

wget -q --show-progress 'https://github.com/ar37-rs/virgl-angle/raw/refs/heads/main/vgl'
chmod +x vgl && mv vgl "$PREFIX/bin/"
```

### 阶段 3：Antigravity CLI、SSH 密钥与 `~/.zshrc`
```zsh
pkg install glibc-repo -y
pkg install glibc ca-certificates resolv-conf -y
curl -fsSL https://raw.githubusercontent.com/wallentx/antigravity-cli-termux/dev/install.sh | bash

ssh-keygen -t ed25519 -C "your-github-email@example.com"
mkdir -p ~/.ssh/agent && chmod 700 ~/.ssh/agent
cat ~/.ssh/id_ed25519.pub
```

```zsh
cat << 'EOF' > ~/.zshrc
[[ $- != *i* ]] && return

export LANG="${LANG:-zh_CN.UTF-8}"
export LANGUAGE="${LANGUAGE:-$LANG}"
export LC_CTYPE="C.UTF-8"

alias gpu='env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410'
export MOZ_FORCE_DISABLE_E10S=1
export NODE_OPTIONS="--max-old-space-size=512"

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

export COLORTERM=truecolor
export TERM=xterm-256color
command -v lsd >/dev/null 2>&1 && alias ls="lsd"

clear
echo 'Systemic Flow Dev Station' | figlet 2>/dev/null || echo 'NewTermux Dev Station'
neofetch 2>/dev/null || true

[ -f ~/.zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh ] && source ~/.zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh
[ -f ~/.zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh ] && source ~/.zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
EOF
source ~/.zshrc
```

### 阶段 4：部署 Node-RED
```zsh
curl -fsSL -o termux-nodered-native.sh 'https://raw.githubusercontent.com/Yerensoncasares/termux-dev-station/main/termux-nodered-native.sh'
chmod +x termux-nodered-native.sh
bash termux-nodered-native.sh
npm cache clean --force 2>/dev/null || true
```

### 阶段 5：XFCE 桌面、显示服务与开发套件
```zsh
pkg install xfce4 xfce4-goodies xfce4-panel-profiles thunar htop xfce4-places-plugin picom -y
pkg install tigervnc termux-x11-nightly -y
pkg install python code-oss godot firefox -y
npm install -g repoview

# (可选) 额外图形工具
# pkg install gimp audacity mtpaint -y

pkg clean && apt autoremove --purge -y
```

### 阶段 6：修复 Android 12+ 幽灵进程杀手 (Phantom Process Killer)
```zsh
adb pair 192.168.xxx.xxx:xxxxx
adb connect 192.168.xxx.xxx:xxxxx
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
adb shell settings put global settings_enable_monitor_phantom_procs false
```

### 阶段 7：VNC 启动配置 (`xstartup`)
```zsh
vncserver && vncserver -kill :1

cat << 'EOF' > ~/.vnc/xstartup
#!/data/data/com.termux/files/usr/bin/sh
export localhost="no"
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe
export DISPLAY=:1
xset s off &
xset -dpms &
export LANG="${LANG:-zh_CN.UTF-8}"
export LANGUAGE="${LANGUAGE:-$LANG}"
export LC_CTYPE="C.UTF-8"
export TMPDIR="${TMPDIR:-$PREFIX/tmp}"
export XDG_RUNTIME_DIR="${TMPDIR}"
[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"
exec dbus-launch --exit-with-session startxfce4
EOF
chmod +x ~/.vnc/xstartup
```

### 阶段 8：视觉定制、资源部署与分步截图
```zsh
pkg install arc-gtk-theme papirus-icon-theme lsd fontconfig-utils -y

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

XFWM4_XML="$HOME/.config/xfce4/xfconf/xfce-perchannel-xml/xfwm4.xml"
[ -f "$XFWM4_XML" ] && sed -i 's/name="use_compositing" type="bool" value="true"/name="use_compositing" type="bool" value="false"/' "$XFWM4_XML"
xfconf-query -c xfwm4 -p /general/use_compositing -s false 2>/dev/null || true
[ -f ~/.config/picom/picom.conf ] && sed -i 's/_GTK_FRAME_EXTENTS@:c/_GTK_FRAME_EXTENTS@/' ~/.config/picom/picom.conf
source ~/.zshrc
```

<details>
<summary><strong>XFCE 视觉定制分步截图 (01–39)</strong></summary>

* **外观 (`Arc-Dark` / `Papirus` / `Fira Code`):** [01](./img/01-xfce-default-desktop.png) · [02](./img/02-menu-settings-manager.png) · [03](./img/03-settings-appearance-hover.png) · [04](./img/04-appearance-style-arc-dark.png) · [05](./img/05-appearance-icons-papirus.png) · [06](./img/06-appearance-fonts-fira-code.png)
* **窗口管理器 (`Xfwm-Gaps`):** [07](./img/07-settings-window-manager-hover.png) · [08](./img/08-window-manager-default-style.png) · [09](./img/09-window-manager-xfwm-gaps.png)
* **鼠标与光标 (`Lorie mouse` / `Moga-Candy-Purple`):** [10](./img/10-settings-mouse-touchpad-hover.png) · [11](./img/11-mouse-lorie-default-speed.png) · [12](./img/12-mouse-lorie-tuned-speed.png) · [13](./img/13-mouse-cursor-moga-candy-purple.png)
* **面板配置导入 (`panel.tar.bz2`):** [14](./img/14-settings-panel-profiles-hover.png) · [15](./img/15-panel-profiles-layouts-list.png) · [16](./img/16-desktop-open-home-thunar.png) · [17](./img/17-thunar-show-hidden-files.png) · [18](./img/18-thunar-select-dot-config.png) · [19](./img/19-thunar-select-xfce4-config.png) · [20](./img/20-thunar-select-panel-folder.png) · [21](./img/21-thunar-copy-panel-archive.png) · [22](./img/22-thunar-panel-tar-bz2-home-btn.png) · [23](./img/23-thunar-paste-panel-in-home.png) · [24](./img/24-thunar-panel-archive-in-home.png) · [25](./img/25-panel-profiles-import-button.png) · [26](./img/26-panel-profiles-select-tar-bz2.png) · [27](./img/27-panel-profiles-save-backup-name.png) · [28](./img/28-panel-profiles-apply-button.png) · [29](./img/29-panel-profiles-confirm-apply.png)
* **工作区与 Picom 自启动:** [30](./img/30-settings-workspaces-hover.png) · [31](./img/31-workspaces-rename-layout.png) · [32](./img/32-settings-session-startup-hover.png) · [33](./img/33-session-startup-autostart-tab.png) · [34](./img/34-session-autostart-picom-notifyd.png) · [35](./img/35-session-autostart-services-list.png)
* **壁纸与桌面图标:** [36](./img/36-settings-desktop-hover.png) · [37](./img/37-desktop-background-select-other.png) · [38](./img/38-desktop-custom-wallpaper-applied.png) · [39](./img/39-desktop-hide-default-icons.png)

</details>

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

### 阶段 9：按需启用 GPU 加速（可选）
* **Code-OSS:** `env LIBGL_ALWAYS_SOFTWARE=1 code-oss %F`
* **Firefox:** `env MOZ_FORCE_DISABLE_E10S=1 -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 firefox --single-process %u`
* **Godot Engine:** `env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 godot %u`

### 阶段 10：Godot 4、Android SDK 结构与安全编辑器包装器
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

cat << 'EOF' > "$PREFIX/bin/code-oss-safe"
#!/data/data/com.termux/files/usr/bin/sh
unset GALLIUM_DRIVER MESA_GL_VERSION_OVERRIDE MESA_GLSL_VERSION_OVERRIDE
export LIBGL_ALWAYS_SOFTWARE=1
exec "$PREFIX/bin/code-oss" "$@"
EOF
chmod +x "$PREFIX/bin/code-oss-safe"
```

### 阶段 11：三重离线知识中心 (Kiwix, Web Docs & RepoView)
```zsh
cd ~/storage/downloads
BASE_URL="https://github.com/Yerensoncasares/termux-dev-station/releases/download/V1.0.2"

for p in 001 002 003; do wget -c --show-progress "$BASE_URL/python.zip.$p"; done
for r in 001 002 003 004 005; do wget -c --show-progress "$BASE_URL/repos.zip.$r"; done
for k in 001 002 003 004 005 006 007 008; do wget -c --show-progress "$BASE_URL/kiwix.zip.$k"; done

7z x kiwix.zip.001 -o"$HOME/storage/downloads/" && rm -f kiwix.zip.*
7z x python.zip.001 -o"$HOME/storage/downloads/" && rm -f python.zip.*
7z x repos.zip.001 -o"$HOME/storage/downloads/" && rm -f repos.zip.*
```

---

## 🕹️ 系统自动化脚本 (Zsh)

所有脚本均位于 `$PREFIX/bin/` 并使用 **Zsh** 运行。

### 1. 系统更新 (`up`)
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

### 2. 原生 X11 启动 (`on`)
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
export LANG="${LANG:-zh_CN.UTF-8}"
export LANGUAGE="${LANGUAGE:-$LANG}"
export LC_CTYPE="C.UTF-8"
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"

dbus-run-session -- startxfce4
EOF
chmod +x "$PREFIX/bin/on"
```

### 3. VNC 启动 (`vnc-on`)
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
echo -e "\n[✓] VNC 服务器已启动: 127.0.0.1:5901"
EOF
chmod +x "$PREFIX/bin/vnc-on"
```

### 4. Kiwix 离线服务 (`Kw`)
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
  for zim in "${zims[@]}"; do
    kiwix-manage "$LIBRARY_TMP" add "$zim"
  done
  mv "$LIBRARY_TMP" "$LIBRARY_XML"
else
  echo "[!] 未找到 .zim 文件: $ZIM_PATH"
  exit 1
fi

if [ -f "$LIBRARY_DIR/index.html" ]; then
  kiwix-serve --port="$PORT" -c "$LIBRARY_DIR/index.html" --library "$LIBRARY_XML" --daemon
else
  kiwix-serve --port="$PORT" --library "$LIBRARY_XML" --daemon
fi

echo "[✓] Kiwix 已启动: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Kw"
```

### 5. Python UI 服务 (`Py`)
```zsh
cat << 'EOF' > "$PREFIX/bin/Py"
#!/data/data/com.termux/files/usr/bin/zsh

PORT=8081
SERVER_PY="$HOME/mi_ui_python/server.py"

if [ ! -f "$SERVER_PY" ]; then
  echo "[!] 未找到文件: $SERVER_PY"
  exit 1
fi

pkill -TERM -f "mi_ui_python/server.py" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true

python3 "$SERVER_PY"
EOF
chmod +x "$PREFIX/bin/Py"
```

### 6. RepoView 服务 (`Rp`)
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
  echo "[!] 目录不存在: $REPOS_DIR"
  exit 1
fi

repos=("$REPOS_DIR"/*/)

if (( ${#repos} == 0 )); then
  echo "[!] 未找到仓库: $REPOS_DIR"
  exit 1
fi

repoview --repo "${repos[1]}" --port "$PORT" > /dev/null 2>&1 &
SERVER_PID=$!
sleep 2

if ! kill -0 "$SERVER_PID" 2>/dev/null; then
  echo "[!] RepoView 启动失败。"
  exit 1
fi

for repo in "${repos[@]:1}"; do
  repoview --repo "$repo" --port "$PORT" > /dev/null 2>&1
done

echo "[✓] RepoView 已就绪: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Rp"
```

### 7. 安全关闭 (`off`)
```zsh
cat << 'EOF' > "$PREFIX/bin/off"
#!/data/data/com.termux/files/usr/bin/zsh

termux-wake-unlock
export TMPDIR="${TMPDIR:-$PREFIX/tmp}"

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

echo "[✓] 工作站已安全关闭。"
EOF
chmod +x "$PREFIX/bin/off"
```

### 8. 深度清理 (`clean`)
```zsh
cat << 'EOF' > "$PREFIX/bin/clean"
#!/data/data/com.termux/files/usr/bin/zsh

export TMPDIR="${TMPDIR:-$PREFIX/tmp}"
df -h "$PREFIX" | awk 'NR==2 {print "Before: " $3 " used / " $4 " available"}'

apt clean && pkg clean && apt autoremove --purge -y
command -v npm >/dev/null 2>&1 && npm cache clean --force 2>/dev/null || true
command -v pip >/dev/null 2>&1 && pip cache purge 2>/dev/null || true

rm -rf ~/.cache/thumbnails/* ~/.cache/fontconfig/* 2>/dev/null || true
rm -rf ~/.mozilla/firefox/*.default*/cache2/* ~/.mozilla/firefox/*.default*/startupCache/* 2>/dev/null || true
rm -rf "$TMPDIR"/* ~/.vnc/*.log 2>/dev/null || true
[ -d "$HOME/.ollama" ] && rm -rf "$HOME/.ollama"

df -h "$PREFIX" | awk 'NR==2 {print "After:  " $3 " used / " $4 " available"}'
echo "[✓] 深度清理完成。"
EOF
chmod +x "$PREFIX/bin/clean"
```

---

## 📜 许可证
本项目基于 **MIT 许可证**。由 **Systemic Flow** 创建。
