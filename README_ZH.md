# 📱 Termux-Dev-Station：Android 终极原生开发工作站
**Systemic Flow 出品**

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

🌐 **语言选择 / Available Languages:**

[🇺🇸 English](README.md) | [🇪🇸 Español](README_ES.md) | [🇨🇳 中文](README_ZH.md) | [🇧🇷 Português](README_PT.md)

</div>

欢迎！如果您曾想将 Android 设备（通过 Samsung DeX 模式、连接外接显示器，或直接在手机/平板上）打造成一个无需 Root、无需沉重模拟层、无需神秘黑盒脚本的真正工程与开发工作站，那么您来对地方了。

本指南打破了必须安装整个 Linux 操作系统（PRoot/Chroot）才能在手机上进行真正编程的迷思。在这里，我们将**原生性能、轻量级编辑器与直接硬件图形加速**结合，构建出 100% 稳定的开发环境。

本指南融合了两个维度的优势：**通俗易懂、配有完整图文实操教程的分步解析**让您透彻理解系统底层发生的变化；同时提供**精准严谨的技术指令与久经实战检验的 Bash 自动化运维脚本**，彻底释放硬件潜能。

---

## 💡 项目设计哲学与透明度

我们经历过陈旧过时的网络教程、卡顿低效的模拟器，以及动辄安装臃肿 Linux 镜像却导致系统内存与电池迅速耗尽的黑盒自动化脚本。本项目截然不同：**基于 NewTermux / Termux 100% 原生构建**，绝无盲目黑盒操作，也不依赖极易失效的第三方 GPU 包装脚本。

这里没有中间虚拟化损耗，完全依托 Termux 原生生态榨取硬件性能：
* **Web 与服务端开发：** 完整的 Node.js 与 Python 运行环境，结合 Node-RED 可视化事件驱动流引擎。
* **Godot 4 原生游戏开发：** 在手机端独立完成游戏工程构建、调试并直接编译签名导出 Android Debug APK，无需依赖 PC。
* **三位一体离线知识库：** 本地极速检索海量技术文档（DevDocs、MDN、ArchWiki、Godot Docs），并通过 RepoView 离线查阅本地 GitHub 仓库，零网络依赖。
* **端侧极速云端 AI：** 通过 Google Gemini 驱动的 **Antigravity CLI** 提供终端智能交互助手，推理过程占用 0 MB 本地运行内存。
* **混合渲染架构：** CPU 软渲染高稳定性 XFCE 桌面，按需为大型 3D 应用提供独立 GPU 硬件加速（`virglrenderer-android`）。
* **系统占用低于 7 GB：** 模块化精简软件包，搭配专属深度清理脚本，将系统基底长期控制在 7 GB 以内。

---

## 🖼️ 环境界面预览

| 现代化 XFCE 桌面 | 核心代码编辑器 (Code OSS) |
| :---: | :---: |
| ![Modern XFCE](./img/xfce-modern-desktop.png) | ![VS Code](./img/vscode-bienvenida.png) |

| Godot 4 游戏引擎 (Android 导出) | 自主 AI 智能体 (Antigravity CLI) |
| :---: | :---: |
| ![Godot](./img/godot-project-manager.png) | ![Antigravity CLI](./img/antigravity-cli.png) |

| 自动化流控制 (Node-RED) | 加固型浏览器 (Firefox) |
| :---: | :---: |
| ![Node-RED](./img/nodered-dashboard.png) | ![Firefox](./img/firefox-navegacion.png) |

---

## 📍 目录索引

1. [⚡ 混合图形加速架构 (原生 VirGL-Android)](#-混合图形加速架构-原生-virgl-android)
2. [📋 桌面环境与显示服务器选择](#-桌面环境与显示服务器选择)
3. [🚀 准备工作：配置 NewTermux](#-准备工作配置-newtermux)
4. [🛠️ 分步安装指南（手动配置）](#️-分步安装指南手动配置)
   * [第 1 阶段：基础系统准备](#第-1-阶段基础系统准备)
   * [第 2 阶段：软件源、系统工具与原生 GPU 加速](#第-2-阶段软件源系统工具与原生-gpu-加速)
   * [第 3 阶段：自主 AI 智能体 (Antigravity CLI)、SSH 密钥与 Shell 美化](#第-3-阶段自主-ai-智能体-antigravity-cli-ssh-密钥与-shell-美化)
   * [第 4 阶段：部署 Node-RED 与磁盘清理](#第-4-阶段部署-node-red-与磁盘清理)
   * [第 5 阶段：安装 XFCE 桌面、显示服务器与核心开发套件](#第-5-阶段安装-xfce-桌面显示服务器与核心开发套件)
   * [第 6 阶段：解决幽灵进程查杀问题 (Android 12+)](#第-6-阶段解决幽灵进程查杀问题-android-12)
   * [第 7 阶段：VNC 启动配置 (`xstartup`)](#第-7-阶段vnc-启动配置-xstartup)
   * [第 8 阶段：视觉定制、资源包部署与 XFCE 界面图文实操](#第-8-阶段视觉定制资源包部署与-xfce-界面图文实操)
   * [第 9 阶段：在启动项中启用按需 GPU 加速（可选）](#第-9-阶段在启动项中启用按需-gpu-加速可选)
   * [第 10 阶段：Godot 4 套件、原生 Android SDK 目录结构与安全外部编辑器](#第-10-阶段godot-4-套件原生-android-sdk-目录结构与安全外部编辑器)
   * [第 11 阶段：三位一体离线知识库 (Kiwix、Web 文档与 RepoView)](#第-11-阶段三位一体离线知识库-kiwixweb-文档与-repoview)
5. [🕹️ 系统自动化脚本 (Bash)](#️-系统自动化脚本-bash)
6. [📜 开源许可证](#-开源许可证)

---

## ⚡ 混合图形加速架构 (原生 VirGL-Android)

不同于绝大多数局限于高通骁龙（Adreno/Turnip）平台的方案，本配置直接通过 Termux 官方的 `virglrenderer-android` 服务端，在 **ARM Mali GPU**（联发科天玑/曦力、三星猎户座、紫光展锐）上成功实现了**真实 GPU 硬件加速**，无需任何容易失效的第三方外部包装脚本。

Systemic Flow 高性能表现的核心在于**按需隔离架构**：
1. 基础桌面环境采用 CPU 软渲染（`llvmpipe`），保证 100% 运行稳定性，彻底根除桌面黑屏、花屏与崩溃闪退（`BadMatch` 错误）。
2. `virgl_test_server_android` 进程在纯净隔离的后台运行（彻底剥离 Mesa 客户端污染变量），**仅**响应大型 3D 应用（如 Godot Engine、Blockbench 或 Firefox）的硬件渲染请求。

该机制在保障高帧率流畅运行的同时，能让设备在持续满载下保持极低温度（约 36 °C）。

---

## 📋 桌面环境与显示服务器选择

针对低功耗与内存敏感型设备（如 4 至 8 GB RAM）进行了深度优化：

### 1. 桌面环境：XFCE4
* **XFCE：** 极其轻量、极速且模块化。配合定制的面板配置与 `Xfwm-Gaps`，既具备现代桌面的高颜值，又仅占用极少的系统内存。

### 2. 显示服务器模式
* **原生 X11 (`termux-x11-nightly`)：** 通过专属 Android App 直接渲染至屏幕（`DISPLAY=:0`），具备超低输入延迟以及完善的触控与触控笔支持，为日常首选推荐模式。
* **VNC 服务器 (TigerVNC)：** 适用于无投屏线或无线大屏扩展场景，局域网连接 `127.0.0.1:5901` 即可远程工作。

---

## 🚀 准备工作：配置 NewTermux

推荐使用 **[NewTermux](https://github.com/Neo-Termux)** (`arm64-v8a`)，它默认集成了现代 Zsh 提示符、实时命令预测、内置备份/恢复快捷按钮以及现代触控操作体验：

* **为何选择 NewTermux？** 现代化触控界面、专为编程优化的扩展按键栏、原生字体渲染、开箱即用的 Zsh 提示符与自动建议预测，并完全兼容 `/data/data/com.termux/files/...` 系统路径。
* **脚本兼容性：** 本指南中所有系统脚本均采用标准 **Bash** 编写（`#!/data/data/com.termux/files/usr/bin/bash`），确保在 NewTermux (Zsh)、原版 Termux 以及 XFCE 图形快捷方式中具备 100% 兼容性。

---

## 🛠️ 分步安装指南（手动配置）

### 第 1 阶段：基础系统准备
授予存储读取权限，配置本地镜像源（可选）并全量升级系统基础包：

```bash
termux-setup-storage
termux-change-repo  # (可选：按需选择更快的本地镜像)
apt update && apt full-upgrade -y
```

---

### 第 2 阶段：软件源、系统工具与原生 GPU 加速
添加核心社区源（`tur-repo`、`x11-repo`），安装开发工具（包含 `p7zip` 用于免临时文件解压分卷及 `psmisc` 提供 `fuser` 命令）、终端美化工具、Kiwix 工具链，以及官方原生 `virglrenderer-android` 硬件服务端：

```bash
pkg install tur-repo x11-repo -y
pkg install git unzip p7zip wget curl ripgrep procps psmisc figlet neofetch kiwix-tools android-tools -y
pkg install virglrenderer-android openssl -y
```

---

### 第 3 阶段：自主 AI 智能体 (Antigravity CLI)、SSH 密钥与 Shell 美化

1. **安装 glibc 依赖并部署 Antigravity CLI：**
   ```bash
   pkg install glibc-repo -y
   pkg install glibc ca-certificates resolv-conf -y
   curl -fsSL https://raw.githubusercontent.com/wallentx/antigravity-cli-termux/dev/install.sh | bash
   ```

2. **生成 GitHub SSH 密钥：**
   ```bash
   ssh-keygen -t ed25519 -C "your-github-email@example.com"
   mkdir -p ~/.ssh/agent && chmod 700 ~/.ssh/agent
   cat ~/.ssh/id_ed25519.pub
   ```

3. **配置启动环境 (`~/.bashrc` 与 `~/.zshrc` 视觉同步)：**
   我们在 `~/.bashrc`（供 XFCE 与 Bash 脚本使用）中配置中文语言环境（`zh_CN.UTF-8`）、按需 GPU 别名、禁用无障碍桥接（`NO_AT_BRIDGE=1` 以消除 Godot 启动卡顿）、持久化 SSH 代理及 Firefox 内存安全限制，并将 Systemic Flow 启动横幅与核心变量无损追加到 `~/.zshrc`（保留 NewTermux 自带的精美提示符与命令预测）：

```bash
# 1. 配置 ~/.bashrc (用于 XFCE 图形终端与 Bash 脚本)
cat << 'EOF' > ~/.bashrc
# 语言环境配置：明确指定中文 UTF-8，确保桌面菜单与系统完美汉化
export LANG=zh_CN.UTF-8
export LANGUAGE=zh_CN.UTF-8
export LC_ALL=C.UTF-8

# 3D 大型应用按需 GPU 硬件加速别名 (如：gpu godot)
alias gpu='env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410'

# 禁用 AT-SPI 无障碍桥接，防止 Godot/GTK 启动时等待 D-Bus 超时卡死 30 秒
export NO_AT_BRIDGE=1

# Firefox 单进程全局安全限制 (防止触发 Android LMK 内存查杀)
export MOZ_FORCE_DISABLE_E10S=1

# 限制 Node.js 垃圾回收堆内存最大为 512 MB
export NODE_OPTIONS="--max-old-space-size=512"

# 持久化单一 SSH Agent 代理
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

# 启用 24 位真彩色支持
export COLORTERM=truecolor
export TERM=xterm-256color

command -v lsd >/dev/null 2>&1 && alias ls="lsd"

if [[ $- == *i* ]]; then
  clear
  echo 'Systemic Flow Dev Station' | figlet 2>/dev/null || echo 'NewTermux Dev Station'
  neofetch 2>/dev/null || true
fi
EOF

# 2. 将 Systemic Flow 横幅与关键变量安全追加到 NewTermux 的 ~/.zshrc，不破坏其原生提示符与预测功能
if [ -f ~/.zshrc ] && ! grep -q "SYSTEMIC FLOW DEV STATION" ~/.zshrc; then
cat << 'EOF' >> ~/.zshrc

# === SYSTEMIC FLOW DEV STATION ===
export LANG=zh_CN.UTF-8
export LANGUAGE=zh_CN.UTF-8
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

### 第 4 阶段：部署 Node-RED 与磁盘清理
部署原生流式自动化控制台（Node-RED），并清理 npm 安装缓存：

```bash
curl -fsSL -o termux-nodered-native.sh 'https://raw.githubusercontent.com/Yerensoncasares/termux-dev-station/main/termux-nodered-native.sh'
chmod +x termux-nodered-native.sh
bash termux-nodered-native.sh
npm cache clean --force 2>/dev/null || true
```

---

### 第 5 阶段：安装 XFCE 桌面、显示服务器与核心开发套件
安装 XFCE4 桌面核心套件、显示服务器（`TigerVNC` 与原生的 `termux-x11-nightly`）、RepoView 以及原生桌面开发套件（PulseAudio 由 XFCE 依赖自动补全）：

```bash
# 1. 轻量化 XFCE 桌面、窗口合成器与图形服务
pkg install xfce4 xfce4-goodies xfce4-panel-profiles thunar htop xfce4-places-plugin picom -y
pkg install tigervnc termux-x11-nightly -y

# 2. 原生核心开发应用程序 (Node.js 已在上一阶段由 Node-RED 部署完毕)
pkg install python code-oss godot firefox -y

# 3. 全局安装 RepoView 用于本地离线 GitHub 仓库浏览
npm install -g repoview

# 4. 彻底清理大包下载产生的 apt 缓存
pkg clean && apt autoremove --purge -y
```

---

### 第 6 阶段：解决幽灵进程查杀问题 (Android 12+)
防止 Android 进程冻结机制在后台切换时误杀编译与服务进程（通过无线调试 / ADB 执行）：

```bash
adb pair 192.168.xxx.xxx:xxxxx
adb connect 192.168.xxx.xxx:xxxxx
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
adb shell settings put global settings_enable_monitor_phantom_procs false
```

---

### 第 7 阶段：VNC 启动配置 (`xstartup`)
若选用 TigerVNC 远程会话（`vnc-on`），初始化配置文件 `~/.vnc/xstartup`：

```bash
vncserver && vncserver -kill :1

cat << 'EOF' > ~/.vnc/xstartup
#!/data/data/com.termux/files/usr/bin/sh

export localhost="no"

# 强制基础桌面使用 CPU 软渲染确保最高稳定性
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe
export DISPLAY=:1

xset s off &
xset -dpms &

# 中文语言环境、无障碍修复与运行路径变量
export NO_AT_BRIDGE=1
export LANG=zh_CN.UTF-8
export LANGUAGE=zh_CN.UTF-8
export LC_ALL=C.UTF-8
export TMPDIR=/data/data/com.termux/files/usr/tmp
export XDG_RUNTIME_DIR=${TMPDIR}

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"
dbus-launch --exit-with-session startxfce4
EOF
chmod +x ~/.vnc/xstartup
```

---

### 第 8 阶段：视觉定制、资源包部署与 XFCE 界面图文实操

#### 1. 基础主题、字体与 SVG 矢量图标支持 (`librsvg`)
安装视觉主题包并配置 `librsvg`，随后刷新 `gdk-pixbuf` 缓存，彻底杜绝 GTK 图标加载异常：

```bash
pkg install arc-gtk-theme papirus-icon-theme lsd fontconfig-utils librsvg -y
gdk-pixbuf-query-loaders --update-cache
```

#### 2. 自动化部署 Assets 资源包 (v1.0.2)
下载 Systemic Flow v1.0.2 官方发布包，自动展开全套配置（XFCE 任务栏、Picom、GTK 主题、高分辨率图标与应用启动器），并清理临时文件：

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

# 禁用 XFCE 自带合成器，由 Picom 接管高级窗口淡入淡出动画
xfconf-query -c xfwm4 -p /general/use_compositing -s false 2>/dev/null || true

source ~/.bashrc 2>/dev/null || true
```

#### 3. XFCE 桌面视觉深度调优图文实操（分步截图）

<details>
<summary><strong>阶段 A：基础外观 — GTK 主题、图标与字体（截图 01–06）</strong></summary>

1. 从默认的 XFCE 桌面出发，打开 **应用程序 > 设置 > 设置管理器**：
   ![Default XFCE Desktop](./img/01-xfce-default-desktop.png)
   ![Open Settings Manager](./img/02-menu-settings-manager.png)
2. 点击进入 **外观** 选项：
   ![Appearance Icon](./img/03-settings-appearance-hover.png)
3. 在 **样式** 选项卡中，选择 **Arc-Dark** 主题：
   ![Select Arc-Dark](./img/04-appearance-style-arc-dark.png)
4. 在 **图标** 选项卡中，选择 **Papirus**：
   ![Select Papirus Icons](./img/05-appearance-icons-papirus.png)
5. 在 **字体** 选项卡中，将系统字体指定为 **Fira Code Regular**（字号 `10`，DPI `96`）：
   ![Select Fira Code Font](./img/06-appearance-fonts-fira-code.png)

</details>

<details>
<summary><strong>阶段 B：窗口管理器样式 — Xfwm-Gaps 与 macOS 风格按钮（截图 07–09）</strong></summary>

1. 在设置管理器中点击打开 **窗口管理器**：
   ![Window Manager Icon](./img/07-settings-window-manager-hover.png)
   ![Default Window Style](./img/08-window-manager-default-style.png)
2. 选择 **Xfwm-Gaps** 样式，标题字体设置为 **Fira Code SemiBold (9)**，标题对齐方式设为 **居中**：
   ![Xfwm-Gaps Style Applied](./img/09-window-manager-xfwm-gaps.png)

</details>

<details>
<summary><strong>阶段 C：触控/鼠标指针调校与光标主题（截图 10–13）</strong></summary>

1. 打开 **鼠标和触摸板**：
   ![Mouse and Touchpad Icon](./img/10-settings-mouse-touchpad-hover.png)
2. 针对 **Lorie mouse**（Termux-X11 指针），将 **加速度** 从 `2.0` 调优至 **`4.0`**，**灵敏度** 从 `4 px` 调整至 **`1 px`**：
   ![Default Lorie Mouse Speed](./img/11-mouse-lorie-default-speed.png)
   ![Tuned Lorie Mouse Speed](./img/12-mouse-lorie-tuned-speed.png)
3. 在 **主题** 选项卡下，选择 **Moga-Candy-Purple** 光标（大小设为 `16`）：
   ![Moga-Candy-Purple Cursor](./img/13-mouse-cursor-moga-candy-purple.png)

</details>

<details>
<summary><strong>阶段 D：通过 Thunar 文件管理器导入定制面板配置（截图 14–29）</strong></summary>

1. 在设置管理器中打开 **面板配置管理 (Panel Profiles)**：
   ![Panel Profiles Icon](./img/14-settings-panel-profiles-hover.png)
   ![Panel Profiles Layouts](./img/15-panel-profiles-layouts-list.png)
2. 在桌面上打开 **主文件夹 (Home)**，按下 `Ctrl+H` 开启 **查看 > 显示隐藏文件**：
   ![Open Home Folder](./img/16-desktop-open-home-thunar.png)
   ![Show Hidden Files](./img/17-thunar-show-hidden-files.png)
3. 导航至 `~/.config/xfce4/panel/`，将里面的 `panel.tar.bz2` 压缩包复制并粘贴到 `$HOME` 根目录下：
   ![Select .config](./img/18-thunar-select-dot-config.png)
   ![Select xfce4](./img/19-thunar-select-xfce4-config.png)
   ![Select panel folder](./img/20-thunar-select-panel-folder.png)
   ![Copy panel.tar.bz2](./img/21-thunar-copy-panel-archive.png)
   ![Navigate Home](./img/22-thunar-panel-tar-bz2-home-btn.png)
   ![Paste in Home](./img/23-thunar-paste-panel-in-home.png)
   ![Archive Ready in Home](./img/24-thunar-panel-archive-in-home.png)
4. 返回 **面板配置管理** 窗口，点击 **导入 (Import)**，选择 `panel.tar.bz2`，填写配置名称并点击 **应用配置**：
   ![Import Panel Profile](./img/25-panel-profiles-import-button.png)
   ![Select panel.tar.bz2](./img/26-panel-profiles-select-tar-bz2.png)
   ![Name Imported Panel](./img/27-panel-profiles-save-backup-name.png)
   ![Apply Configuration](./img/28-panel-profiles-apply-button.png)
   ![Confirm Apply New Top Panel](./img/29-panel-profiles-confirm-apply.png)

</details>

<details>
<summary><strong>阶段 E：紧凑型工作区与 Picom 自启动（截图 30–35）</strong></summary>

1. 打开 **工作区**，将 4 个工作区重命名为极简数字（`1`、`2`、`3`、`4`）：
   ![Workspaces Icon](./img/30-settings-workspaces-hover.png)
   ![Rename Workspaces](./img/31-workspaces-rename-layout.png)
2. 打开 **会话和启动 > 应用程序自启动**，确认 **Picom**、`xfce4-notifyd` 及密钥环守护进程处于勾选启用状态：
   ![Session and Startup Icon](./img/32-settings-session-startup-hover.png)
   ![Application Autostart Tab](./img/33-session-startup-autostart-tab.png)
   ![Picom and Notifyd Enabled](./img/34-session-autostart-picom-notifyd.png)
   ![Background Services List](./img/35-session-autostart-services-list.png)

</details>

<details>
<summary><strong>阶段 F：个性化壁纸与极简桌面图标设置（截图 36–39）</strong></summary>

1. 打开 **桌面 > 背景**，将 **文件夹** 更改为 **其它...**，选中你的专属个性化壁纸：
   ![Desktop Settings Icon](./img/36-settings-desktop-hover.png)
   ![Select Wallpaper Folder](./img/37-desktop-background-select-other.png)
   ![Custom Wallpaper Applied](./img/38-desktop-custom-wallpaper-applied.png)
2. 切换至 **图标** 选项卡，取消勾选 **主文件夹**、**文件系统**、**回收站** 与 **可移动设备**，保持桌面纯净无杂质：
   ![Hide Default Desktop Icons](./img/39-desktop-hide-default-icons.png)

</details>

#### 4. Firefox 内存加固配置文件 (`user.js`)
```bash
for profile in ~/.mozilla/firefox/*.default* ~/.mozilla/firefox/*.default-release*; do
  if [ -d "$profile" ]; then
    cat << 'EOF' > "$profile/user.js"
// === SYSTEMIC FLOW 内存防护配置 ===
user_pref("browser.cache.memory.enable", true);
user_pref("browser.cache.memory.capacity", 32768); // 内存缓存严格限制在 32MB 以内
user_pref("browser.sessionhistory.max_total_viewers", 1); // 禁用前进后退缓存膨胀
user_pref("browser.sessionhistory.max_entries", 10);
user_pref("browser.tabs.unloadOnLowMemory", true); // 低内存自动休眠非活动标签页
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

### 第 9 阶段：在启动项中启用按需 GPU 加速（可选）
基础桌面保持 CPU 软渲染运行，对于高功耗 3D 软件，可在 Whisker 菜单中右键选择 **编辑应用程序** 修改启动指令：

* **Code-OSS（保持软件渲染避免 Electron 渲染故障）：**
  `env LIBGL_ALWAYS_SOFTWARE=1 code-oss %F`
* **Firefox（注入按需 VirGL GPU 硬件加速 + 单进程）：**
  `env MOZ_FORCE_DISABLE_E10S=1 -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 firefox --single-process %u`
* **Godot Engine（注入按需 VirGL GPU 硬件加速）：**
  `env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 godot %f`

---

### 第 10 阶段：Godot 4 套件、原生 Android SDK 目录结构与安全外部编辑器

> **技术要点：** 安装 `apksigner` 时包管理器会自动拉取 **Java 21 OpenJDK** (`openjdk-21`) 依赖。`android-tools` 已在第 2 阶段就绪。Godot 4 在执行首次导出时会自动在本地生成调试签名证书（`debug.keystore`），无需手动创建。

#### 1. 建立工具链与软链接
```bash
pkg install apksigner -y

mkdir -p ~/android-sdk/platform-tools ~/android-sdk/build-tools/36.0.0

ln -sf "$(command -v adb)" ~/android-sdk/platform-tools/adb
ln -sf "$(command -v apksigner)" ~/android-sdk/build-tools/36.0.0/apksigner
```

#### 2. 为 Godot 构建专用的安全 Code-OSS 隔离包装器
当 Godot 挂载 VirGL 运行时（`GALLIUM_DRIVER=virpipe`），其派生的所有子进程会默认继承该变量，导致基于 Electron 的 Code-OSS 启动即崩溃。我们通过包装器隔离清理该环境变量：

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

#### 3. 在 Godot 编辑器内指定路径
启动 Godot（`gpu godot`），前往 **编辑器 > 编辑器设置 > 导出 > Android**：
* **Java SDK Path:** `$PREFIX/lib/jvm/java-21-openjdk`（通常位于 `/data/data/com.termux/files/usr/lib/jvm/java-21-openjdk`）
* **Android SDK Path:** `$HOME/android-sdk`

*(可选操作：在 **文本编辑器 > 外部** 中，将执行路径指向 `$PREFIX/bin/code-oss-safe`，执行标志设为 `{project} --goto {file}:{line}:{col}`。)*

---

### 第 11 阶段：三位一体离线知识库 (Kiwix、Web 文档与 RepoView)

1. **Kiwix 知识库 (`kiwix.zip.*`，共 8 卷)：** `.zim` 格式离线全量百科（完整 ArchWiki、Termux 官方手册、FreeCodeCamp、Bootstrap、LibreTexts 理工科教科书）。
2. **Web 开发与电子书套件 (`python.zip.*`，共 3 卷)：** 全量离线版 MDN Web Docs 圣经、Godot 官方完整文档、交互式 `learn-gdscript` 教程及 `librosgratis.dev` 技术电子书库。
3. **RepoView 离线代码仓 (`repos.zip.*`，共 5 卷)：** 具备完整代码树展示、差异对比及 Markdown 渲染的本地 GitHub 离线镜像浏览服务。

#### 1. 终端分卷下载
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

#### 2. 免临时文件高效重组与解压 (7z)
```bash
cd ~/storage/downloads

# 利用 p7zip 零临时空间流式解压
7z x kiwix.zip.001 -o"$HOME/storage/downloads/" && rm -f kiwix.zip.*
7z x python.zip.001 -o"$HOME/storage/downloads/" && rm -f python.zip.*
7z x repos.zip.001 -o"$HOME/storage/downloads/" && rm -f repos.zip.*
```

> **注意：** 无需预先手动创建子目录，压缩包会自动解压至对应的 `kiwix/`、`python/` 与 `repos/` 根目录。

#### 3. 访问本地离线服务引擎
* **从 XFCE Whisker 菜单直接启动：** 点击桌面快捷方式即可拉起对应后台并呼出 Firefox 打开对应端口：`Kiwix Docs Offline` (`:8080`)、`Web & Godot Docs Offline` (`:8081`) 或 `RepoView Offline` (`:8082`)。
* **从终端直接调用：** 运行 `Kw`、`Py` 或 `Rp` 命令。

---

## 🕹️ 系统自动化脚本 (Bash)

所有运维脚本均归档于 `$PREFIX/bin/` 目录，统一采用标准 **Bash** 编写，在 Termux、NewTermux 与 XFCE 中均具备完美兼容性。

### 1. 系统全量升级脚本 (`up`)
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

### 2. 原生 X11 图形会话启动脚本 (`on`)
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

# 启动纯净环境的原生 Android VirGL 服务 (避免被 Mesa 客户端变量污染)
env -u LIBGL_ALWAYS_SOFTWARE -u GALLIUM_DRIVER -u MESA_GL_VERSION_OVERRIDE -u MESA_EXTENSION_OVERRIDE -u LD_LIBRARY_PATH virgl_test_server_android &
sleep 2

# 启动 Termux-X11 与 Android 视图容器
export DISPLAY=:0
termux-x11 :0 -ac >/dev/null 2>&1 &
sleep 2
am start --user 0 -n com.termux.x11/.MainActivity >/dev/null 2>&1

# 启动音频服务、无障碍卡顿修复与环境变量
pulseaudio --start --exit-idle-time=-1 2>/dev/null
export NO_AT_BRIDGE=1
export LANG=zh_CN.UTF-8
export LANGUAGE=zh_CN.UTF-8
export LC_ALL=C.UTF-8
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"

# 纯净启动 XFCE 会话 (Picom 动画合成器由自启服务拉起)
dbus-run-session -- startxfce4
EOF
chmod +x "$PREFIX/bin/on"
```

### 3. VNC 远程会话启动脚本 (`vnc-on`)
```bash
cat << 'EOF' > "$PREFIX/bin/vnc-on"
#!/data/data/com.termux/files/usr/bin/bash

termux-wake-lock
export TMPDIR=/data/data/com.termux/files/usr/tmp
export DISPLAY=:1

# 1. 清理残留套接字
vncserver -kill :1 >/dev/null 2>&1
rm -rf "$TMPDIR"/.X11-unix/X1 "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log
rm -rf "$TMPDIR"/.virgl_test*

# 2. 启动纯净环境的原生 VirGL-Android 硬件加速服务
pkill -9 -f virgl 2>/dev/null
env -u LIBGL_ALWAYS_SOFTWARE -u GALLIUM_DRIVER -u MESA_GL_VERSION_OVERRIDE -u MESA_EXTENSION_OVERRIDE -u LD_LIBRARY_PATH virgl_test_server_android &
sleep 2
sync

# 3. 音频初始化
pulseaudio --start --exit-idle-time=-1 2>/dev/null

# 4. 启动 VNC 监听服务
vncserver :1 -geometry 1280x720 -depth 24 -localhost no
echo -e "\n[✓] VNC 服务已就绪，请连接客户端至：127.0.0.1:5901"
renice -n -10 -p $(pgrep -f vncserver) 2>/dev/null
EOF
chmod +x "$PREFIX/bin/vnc-on"
```

### 4. Kiwix 离线文档管理脚本 (`Kw`)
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
  echo "[+] 正在扫描并索引 $ZIM_PATH 目录下的 ${#zims[@]} 个 .zim 知识包..."
  for zim in "${zims[@]}"; do
    kiwix-manage "$LIBRARY_TMP" add "$zim"
  done
  mv "$LIBRARY_TMP" "$LIBRARY_XML"
  echo "[✓] 知识包索引建立完毕。"
else
  echo "[!] $ZIM_PATH 目录下未检测到 .zim 格式文档。"
  exit 1
fi

echo "[+] 正在启动 Kiwix 服务至 http://127.0.0.1:$PORT..."
if [ -f "$LIBRARY_DIR/index.html" ]; then
  kiwix-serve --port="$PORT" -c "$LIBRARY_DIR/index.html" --library "$LIBRARY_XML" --daemon
else
  kiwix-serve --port="$PORT" --library "$LIBRARY_XML" --daemon
fi

echo "[✓] Kiwix 正在后台运行，请在浏览器中访问：http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Kw"
```

### 5. Python 离线文档服务管理脚本 (`Py`)
```bash
cat << 'EOF' > "$PREFIX/bin/Py"
#!/data/data/com.termux/files/usr/bin/bash

PORT=8081
SERVER_PY="$HOME/mi_ui_python/server.py"

if [ ! -f "$SERVER_PY" ]; then
  echo "[!] 启动失败：未找到文件 $SERVER_PY"
  exit 1
fi

pkill -TERM -f "mi_ui_python/server.py" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true

echo "[+] 正在启动 Python 本地 Web 文档服务至 http://localhost:$PORT..."
python3 "$SERVER_PY"
EOF
chmod +x "$PREFIX/bin/Py"
```

### 6. RepoView 离线代码仓服务脚本 (`Rp`)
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
  echo "[!] 目录不存在：$REPOS_DIR"
  exit 1
fi

repos=("$REPOS_DIR"/*/)

if [ ${#repos[@]} -eq 0 ]; then
  echo "[!] $REPOS_DIR 目录下未发现 Git 仓库。"
  exit 1
fi

echo "[+] 正在启动 RepoView 服务至端口 $PORT (共发现 ${#repos[@]} 个仓库)..."
repoview --repo "${repos[0]}" --port "$PORT" > /dev/null 2>&1 &
SERVER_PID=$!
sleep 2

if ! kill -0 "$SERVER_PID" 2>/dev/null; then
  echo "[!] 启动 RepoView 失败，请检查端口 $PORT 是否被占用。"
  exit 1
fi

for repo in "${repos[@]:1}"; do
  repoview --repo "$repo" --port "$PORT" > /dev/null 2>&1
done

echo "[✓] 全部代码仓库索引完毕，会话访问地址：http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Rp"
```

### 7. 一键安全关机脚本 (`off`)
```bash
cat << 'EOF' > "$PREFIX/bin/off"
#!/data/data/com.termux/files/usr/bin/bash

termux-wake-unlock
export TMPDIR=/data/data/com.termux/files/usr/tmp

echo "正在关闭开发工作站并安全释放资源..."

# 1. 彻底退出 XFCE 桌面会话与合成器
killall -9 xfce4-session startxfce4 xfwm4 xfdesktop xfce4-panel picom 2>/dev/null
pkill -9 -f picom 2>/dev/null

# 2. 终止所有图形服务器 (VNC、X11 与 VirGL)
vncserver -kill :1 >/dev/null 2>&1
pkill -9 Xvnc 2>/dev/null
am force-stop com.termux.x11 2>/dev/null
pkill -9 -f termux-x11 2>/dev/null
pkill -9 -f virgl 2>/dev/null

# 3. 关闭后台守护服务与本地文档服务端
killall -9 dbus-daemon 2>/dev/null
pulseaudio --kill 2>/dev/null
pkill -9 -f "kiwix-serve" 2>/dev/null
pkill -9 -f "mi_ui_python/server.py" 2>/dev/null
pkill -9 -f "repoview" 2>/dev/null

# 4. 强制释放本地监听网络端口
command -v fuser >/dev/null 2>&1 && fuser -k 8080/tcp 8081/tcp 8082/tcp 2>/dev/null

# 5. 深度清理临时套接字缓存文件
rm -rf "$TMPDIR"/.X11-unix/X* "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$TMPDIR"/.virgl_test*
rm -rf "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log "$HOME"/.cache/sessions/*

echo "[✓] 所有服务已安全退出，运行内存已彻底释放。"
EOF
chmod +x "$PREFIX/bin/off"
```

### 8. 系统深度空间清理脚本 (`clean`)
```bash
cat << 'EOF' > "$PREFIX/bin/clean"
#!/data/data/com.termux/files/usr/bin/bash

export TMPDIR="${TMPDIR:-$PREFIX/tmp}"
echo "正在启动 Systemic Flow 存储深度清理程序..."
df -h "$PREFIX" | awk 'NR==2 {print "清理前: 已用 " $3 " / 剩余 " $4}'

apt clean && pkg clean && apt autoremove --purge -y
command -v npm >/dev/null 2>&1 && npm cache clean --force 2>/dev/null || true
command -v pip >/dev/null 2>&1 && pip cache purge 2>/dev/null || true

rm -rf ~/.cache/thumbnails/* ~/.cache/fontconfig/* 2>/dev/null || true
rm -rf ~/.mozilla/firefox/*.default*/cache2/* ~/.mozilla/firefox/*.default*/startupCache/* 2>/dev/null || true
rm -rf "$TMPDIR"/* ~/.vnc/*.log 2>/dev/null || true
[ -d "$HOME/.ollama" ] && rm -rf "$HOME/.ollama"

df -h "$PREFIX" | awk 'NR==2 {print "清理后: 已用 " $3 " / 剩余 " $4}'
echo "[✓] 深度清理完毕，存储占用已达到最优状态。"
EOF
chmod +x "$PREFIX/bin/clean"
```

---

## 📜 开源许可证
本项目遵循 **MIT 许可证** 开源发布。由 **Systemic Flow** 倾力打造。