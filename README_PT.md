# 📱 Termux-Dev-Station: A Estação de Desenvolvimento Nativa Definitiva no Android
**Um Projeto Systemic Flow**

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

🌐 **Available Languages / Idiomas disponíveis:**

[🇺🇸 English](README.md) | [🇪🇸 Español](README_ES.md) | [🇨🇳 中文](README_ZH.md) | [🇧🇷 Português](README_PT.md)

</div>

Bem-vindo! Se você sempre quis transformar seu dispositivo Android (no modo Samsung DeX, conectado a um monitor externo ou diretamente no celular/tablet) em uma verdadeira estação de engenharia e desenvolvimento sem root, camadas pesadas de emulação ou scripts mágicos obscuros, você está no lugar certo.

Este guia quebra o mito de que é necessário emular sistemas Linux completos (PRoot/Chroot) para programar software real no celular. Aqui combinamos **execução nativa, editores leves e aceleração gráfica por hardware** para construir um ambiente 100% estável.

---

## 💡 Filosofia do Projeto e Transparência

Passamos por tutoriais desatualizados, emuladores lentos e scripts de caixa preta que instalam distribuições Linux pesadas degradando memória e bateria sem explicação. Este guia é diferente: **roda 100% nativamente no NewTermux (Zsh)** sem automações cegas.

Não há camadas intermediárias de virtualização. Aproveitamos o ambiente nativo do NewTermux para extrair o máximo desempenho:
* **Desenvolvimento Web e Servidores:** Node.js, Python e automação visual com Node-RED.
* **GameDev Nativo com Godot 4:** Compile, teste e exporte APKs de depuração Android diretamente no dispositivo sem precisar de PC.
* **Triplo Hub de Conhecimento Offline:** Acesso local instantâneo a documentação técnica (DevDocs, MDN, ArchWiki, Godot Docs) e repositórios GitHub locais via RepoView sem internet.
* **IA Autônoma na Nuvem:** Assistência de código no terminal com Google Gemini via **Antigravity CLI**, consumindo 0 MB de RAM local em inferência.
* **Arquitetura Gráfica Híbrida:** Desktop XFCE renderizado por CPU para estabilidade, com aceleração GPU isolada sob demanda para cargas 3D pesadas.
* **Armazenamento Enxuto:** Seleção modular de pacotes e script de limpeza profunda para manter o uso base abaixo de 7 GB.

---

## 🖼️ Prévia do Ambiente

| Desktop XFCE (Moderno e Otimizado) | Editor de Código (Code OSS) |
| :---: | :---: |
| ![XFCE Moderno](./img/xfce-modern-desktop.png) | ![VS Code](./img/vscode-bienvenida.png) |

| Godot Engine 4 (Exportação Android) | IA Autônoma (Antigravity CLI) |
| :---: | :---: |
| ![Godot](./img/godot-project-manager.png) | ![Antigravity CLI](./img/antigravity-cli.png) |

| Automação por Eventos (Node-RED) | Navegador Web Otimizado (Firefox) |
| :---: | :---: |
| ![Node-RED](./img/nodered-dashboard.png) | ![Firefox](./img/firefox-navegacion.png) |

---

## 📍 Índice

1. [⚡ Arquitetura de Aceleração Híbrida (VirGL + Vulkan + ANGLE)](#-arquitetura-de-aceleração-híbrida-virgl--vulkan--angle)
2. [📋 Seleção de Ambiente e Servidor Gráfico](#-seleção-de-ambiente-e-servidor-gráfico)
3. [🚀 Passo Preliminar: Preparando o NewTermux (Zsh)](#-passo-preliminar-preparando-o-newtermux-zsh)
4. [🛠️ Guia de Instalação Passo a Passo](#️-guia-de-instalação-passo-a-passo)
   * [Fase 1: Preparação do Sistema Base](#fase-1-preparação-do-sistema-base)
   * [Fase 2: Repositórios, Utilitários e Aceleração VirGL (GPU Mali)](#fase-2-repositórios-utilitários-e-aceleração-virgl-gpu-mali)
   * [Fase 3: Agente IA Autônomo (Antigravity CLI), Chaves SSH e Perfil Zsh](#fase-3-agente-ia-autônomo-antigravity-cli-chaves-ssh-e-perfil-zsh)
   * [Fase 4: Implantação do Node-RED](#fase-4-implantação-do-node-red)
   * [Fase 5: Desktop XFCE, Servidores Gráficos e Suíte de Desenvolvimento](#fase-5-desktop-xfce-servidores-gráficos-e-suíte-de-desenvolvimento)
   * [Fase 6: Correção do Phantom Process Killer (Android 12+)](#fase-6-correção-do-phantom-process-killer-android-12)
   * [Fase 7: Configuração de Inicialização VNC (`xstartup`)](#fase-7-configuração-de-inicialização-vnc-xstartup)
   * [Fase 8: Personalização Visual, Assets e Guia Visual XFCE](#fase-8-personalização-visual-assets-e-guia-visual-xfce)
   * [Fase 9: Ativar Aceleração GPU Sob Demanda nos Lançadores (Opcional)](#fase-9-ativar-aceleração-gpu-sob-demanda-nos-lançadores-opcional)
   * [Fase 10: Suíte Godot 4, Estrutura Android SDK e Editor Externo Seguro](#fase-10-suíte-godot-4-estrutura-android-sdk-e-editor-externo-seguro)
   * [Fase 11: Triplo Hub de Conhecimento Offline (Kiwix, Web Docs e RepoView)](#fase-11-triplo-hub-de-conhecimento-offline-kiwix-web-docs-e-repoview)
5. [🕹️ Scripts de Automação do Sistema (Zsh)](#️-scripts-de-automação-do-sistema-zsh)
6. [📜 Licença](#-licença)

---

## ⚡ Arquitetura de Aceleração Híbrida (VirGL + Vulkan + ANGLE)

Ao contrário da maioria dos guias móveis limitados a Qualcomm Snapdragon (Adreno/Turnip), esta configuração habilita **aceleração real por hardware em GPUs ARM Mali** (MediaTek Dimensity/Helio, Exynos, Unisoc) através de um pipeline nativo de tradução (`VirGL` -> `ANGLE` -> `Vulkan`).

A base da estabilidade é o **isolamento sob demanda**:
1. O desktop base renderiza via software (`CPU llvmpipe`) para estabilidade total, eliminando travamentos e telas pretas (`BadMatch`).
2. A renderização 3D é delegada à GPU de forma isolada **apenas** quando solicitada por aplicativos pesados (Godot Engine, Blockbench ou Firefox).

---

## 📋 Seleção de Ambiente e Servidor Gráfico

Para maximizar a bateria e multitarefa em dispositivos com recursos limitados (ex.: 4–8 GB de RAM):

### 1. O Desktop: XFCE4
* **XFCE:** Leve, rápido e modular. Combinado com perfis de painel personalizados e `Xfwm-Gaps`, oferece um ambiente moderno com mínimo consumo de RAM.

### 2. Servidor Gráfico
* **X11 Nativo (`termux-x11-nightly`):** Renderização direta no app Termux-X11 (`DISPLAY=:0`). Menor latência e melhor suporte a toque/stylus. Recomendado para uso diário.
* **Servidor VNC (TigerVNC):** Ideal para acesso remoto via Wi-Fi local (`127.0.0.1:5901`) ou telas secundárias.

---

## 🚀 Passo Preliminar: Preparando o NewTermux (Zsh)

Esta estação é construída exclusivamente para o **[NewTermux](https://github.com/Neo-Termux)** (`arm64-v8a`), que utiliza **Zsh** com previsão/autocompletar de comandos e realce de sintaxe:

* **Por que NewTermux?** Interface tátil modernizada, barra de teclas extra otimizada para programação, ergonomia Zsh nativa e compatibilidade total com os caminhos `/data/data/com.termux/files/...`.

---

## 🛠️ Guia de Instalação Passo a Passo

### Fase 1: Preparação do Sistema Base
Conceda permissões de armazenamento, escolha um espelho local opcionalmente e execute `apt full-upgrade` para baixar a versão estável dos pacotes e evitar conflitos futuros:

```zsh
termux-setup-storage
termux-change-repo  # (Opcional: selecionar espelhos locais mais rápidos)
apt update && apt full-upgrade -y
```

---

### Fase 2: Repositórios, Utilitários e Aceleração VirGL (GPU Mali)
Adicione repositórios comunitários (`tur-repo`, `x11-repo`), utilitários base (incluindo `psmisc` para `fuser` e `p7zip` para extração sem arquivos temporários) e a pilha VirGL/ANGLE/Vulkan:

```zsh
pkg install tur-repo x11-repo -y
pkg install git unzip p7zip wget curl ripgrep procps psmisc figlet neofetch kiwix-tools android-tools -y
pkg install virglrenderer virglrenderer-android angle-android vulkan-loader-generic openssl -y

# 1. Remover rasterizadores de software conflitantes se existirem
pkg remove '*icd-swrast' 2>/dev/null || true

# 2. Instalar wrapper Vulkan Mesa ICD
wget -q --show-progress 'https://github.com/ar37-rs/virgl-angle/releases/download/latest/mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb'
dpkg -i mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb
rm -f mesa-vulkan-icd-wrapper_25.0.0-1_aarch64.deb

# 3. Instalar utilitário vgl para gerenciar o servidor VirGL
wget -q --show-progress 'https://github.com/ar37-rs/virgl-angle/raw/refs/heads/main/vgl'
chmod +x vgl && mv vgl "$PREFIX/bin/"
```

---

### Fase 3: Agente IA Autônomo (Antigravity CLI), Chaves SSH e Perfil Zsh

1. **Instalar dependências glibc e implantar Antigravity CLI:**
   ```zsh
   pkg install glibc-repo -y
   pkg install glibc ca-certificates resolv-conf -y
   curl -fsSL https://raw.githubusercontent.com/wallentx/antigravity-cli-termux/dev/install.sh | bash
   ```

2. **Gerar chave SSH do GitHub e diretório do agente:**
   ```zsh
   ssh-keygen -t ed25519 -C "seu-email-github@exemplo.com"
   mkdir -p ~/.ssh/agent && chmod 700 ~/.ssh/agent
   cat ~/.ssh/id_ed25519.pub
   ```

3. **Configurar ambiente de inicialização (`~/.zshrc`):**
   * **Guarda interativa:** Evita que `clear`/`figlet`/`neofetch` quebrem scripts não interativos.
   * **Agente SSH único persistente:** Reutiliza um único socket em `~/.ssh/agent/env` sem duplicar processos por aba.
   * **Locale neutro:** Respeita o idioma escolhido (`pt_BR.UTF-8`, `en_US.UTF-8`, `es_ES.UTF-8`, `zh_CN.UTF-8`, ou `C.UTF-8`) sem forçar `LC_ALL=C.UTF-8`.

```zsh
cat << 'EOF' > ~/.zshrc
# Sair se o shell não for interativo
[[ $- != *i* ]] && return

# Localização: ajuste para o seu idioma preferido (pt_BR.UTF-8, en_US.UTF-8, es_ES.UTF-8, zh_CN.UTF-8)
export LANG="${LANG:-pt_BR.UTF-8}"
export LANGUAGE="${LANGUAGE:-$LANG}"
export LC_CTYPE="C.UTF-8"

# Alias GPU sob demanda para apps 3D pesados (ex. gpu godot)
alias gpu='env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410'

# Proteção global de processo único no Firefox (evita encerramentos do LMK do Android)
export MOZ_FORCE_DISABLE_E10S=1

# Limitar memória heap do Node.js a 512MB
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

# Suporte True Color de 24 bits
export COLORTERM=truecolor
export TERM=xterm-256color

command -v lsd >/dev/null 2>&1 && alias ls="lsd"

clear
echo 'Systemic Flow Dev Station' | figlet 2>/dev/null || echo 'NewTermux Dev Station'
neofetch 2>/dev/null || true

# Plugins Zsh do NewTermux (se instalados)
[ -f ~/.zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh ] && source ~/.zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh
[ -f ~/.zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh ] && source ~/.zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
EOF
source ~/.zshrc
```

---

### Fase 4: Implantação do Node-RED
```zsh
curl -fsSL -o termux-nodered-native.sh 'https://raw.githubusercontent.com/Yerensoncasares/termux-dev-station/main/termux-nodered-native.sh'
chmod +x termux-nodered-native.sh
bash termux-nodered-native.sh
npm cache clean --force 2>/dev/null || true
```

---

### Fase 5: Desktop XFCE, Servidores Gráficos e Suíte de Desenvolvimento
```zsh
# 1. Desktop XFCE leve, compositor e servidores gráficos
pkg install xfce4 xfce4-goodies xfce4-panel-profiles thunar htop xfce4-places-plugin picom -y
pkg install tigervnc termux-x11-nightly -y

# 2. Aplicativos nativos de desenvolvimento
pkg install python code-oss godot firefox -y

# 3. Instalar RepoView globalmente para navegação GitHub offline
npm install -g repoview

# 4. (Opcional) Aplicativos gráficos extras
# pkg install gimp audacity mtpaint -y

# 5. Limpar cache DEPOIS de instalar todos os pacotes pesados
pkg clean && apt autoremove --purge -y
```

---

### Fase 6: Correção do Phantom Process Killer (Android 12+)
```zsh
adb pair 192.168.xxx.xxx:xxxxx
adb connect 192.168.xxx.xxx:xxxxx
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
adb shell settings put global settings_enable_monitor_phantom_procs false
```

---

### Fase 7: Configuração de Inicialização VNC (`xstartup`)
```zsh
vncserver && vncserver -kill :1

cat << 'EOF' > ~/.vnc/xstartup
#!/data/data/com.termux/files/usr/bin/sh

export localhost="no"

# Forçar renderização por software para estabilidade base do desktop
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe
export DISPLAY=:1

xset s off &
xset -dpms &

# Herdar idioma do usuário e caminhos de execução
export LANG="${LANG:-pt_BR.UTF-8}"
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

### Fase 8: Personalização Visual, Assets e Guia Visual XFCE

#### 1. Temas Base e Fontes
```zsh
pkg install arc-gtk-theme papirus-icon-theme lsd fontconfig-utils -y
```

#### 2. Implantação Automatizada de Assets (v1.0.2)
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

# Desativar compositor nativo do XFCE para que o Picom não falhe
XFWM4_XML="$HOME/.config/xfce4/xfconf/xfce-perchannel-xml/xfwm4.xml"
[ -f "$XFWM4_XML" ] && sed -i 's/name="use_compositing" type="bool" value="true"/name="use_compositing" type="bool" value="false"/' "$XFWM4_XML"
xfconf-query -c xfwm4 -p /general/use_compositing -s false 2>/dev/null || true

# Corrigir sintaxe :c obsoleta no Picom v12+
[ -f ~/.config/picom/picom.conf ] && sed -i 's/_GTK_FRAME_EXTENTS@:c/_GTK_FRAME_EXTENTS@/' ~/.config/picom/picom.conf
source ~/.zshrc
```

#### 3. Guia Visual de Personalização XFCE (Passo a Passo com Capturas)

<details>
<summary><strong>Etapa A: Aparência Base — Tema GTK, Ícones e Fontes (Capturas 01–06)</strong></summary>

1. No desktop XFCE padrão, abra **Aplicativos > Configurações > Gerenciador de Configurações**:
   ![Desktop XFCE padrão](./img/01-xfce-default-desktop.png)
   ![Abrir Gerenciador de Configurações](./img/02-menu-settings-manager.png)
2. Entre em **Aparência**:
   ![Ícone Aparência](./img/03-settings-appearance-hover.png)
3. Em **Style**, selecione **Arc-Dark**:
   ![Selecionar Arc-Dark](./img/04-appearance-style-arc-dark.png)
4. Em **Icons**, selecione **Papirus**:
   ![Selecionar ícones Papirus](./img/05-appearance-icons-papirus.png)
5. Em **Fonts**, escolha **Fira Code Regular** (Tamanho `10`, DPI `96`):
   ![Selecionar fonte Fira Code](./img/06-appearance-fonts-fira-code.png)

</details>

<details>
<summary><strong>Etapa B: Gerenciador de Janelas — Xfwm-Gaps e Botões (Capturas 07–09)</strong></summary>

1. Abra **Gerenciador de Janelas** em Configurações:
   ![Ícone Gerenciador de Janelas](./img/07-settings-window-manager-hover.png)
   ![Estilo padrão](./img/08-window-manager-default-style.png)
2. Selecione **Xfwm-Gaps**, fonte do título **Fira Code SemiBold (9)** e alinhamento **Center**:
   ![Estilo Xfwm-Gaps aplicado](./img/09-window-manager-xfwm-gaps.png)

</details>

<details>
<summary><strong>Etapa C: Ajuste do Ponteiro e Tema de Cursor (Capturas 10–13)</strong></summary>

1. Abra **Mouse e Touchpad**:
   ![Ícone Mouse e Touchpad](./img/10-settings-mouse-touchpad-hover.png)
2. Em **Lorie mouse**, ajuste **Acceleration** de `2.0` para **`4.0`** e **Sensitivity** de `4 px` para **`1 px`**:
   ![Velocidade padrão Lorie mouse](./img/11-mouse-lorie-default-speed.png)
   ![Velocidade ajustada Lorie mouse](./img/12-mouse-lorie-tuned-speed.png)
3. Em **Theme**, escolha **Moga-Candy-Purple** (tamanho `16`):
   ![Cursor Moga-Candy-Purple](./img/13-mouse-cursor-moga-candy-purple.png)

</details>

<details>
<summary><strong>Etapa D: Importar o Perfil do Painel com Thunar (Capturas 14–29)</strong></summary>

1. Abra **Perfis de Painéis**:
   ![Ícone Perfis de Painéis](./img/14-settings-panel-profiles-hover.png)
   ![Lista de perfis de painel](./img/15-panel-profiles-layouts-list.png)
2. Abra **Home** no Thunar e ative **View > Show Hidden Files** (`Ctrl+H`):
   ![Abrir pasta Home](./img/16-desktop-open-home-thunar.png)
   ![Mostrar arquivos ocultos](./img/17-thunar-show-hidden-files.png)
3. Vá até `~/.config/xfce4/panel/` e copie `panel.tar.bz2` para `$HOME`:
   ![Selecionar .config](./img/18-thunar-select-dot-config.png)
   ![Selecionar xfce4](./img/19-thunar-select-xfce4-config.png)
   ![Selecionar pasta panel](./img/20-thunar-select-panel-folder.png)
   ![Copiar panel.tar.bz2](./img/21-thunar-copy-panel-archive.png)
   ![Ir para Home](./img/22-thunar-panel-tar-bz2-home-btn.png)
   ![Colar em Home](./img/23-thunar-paste-panel-in-home.png)
   ![Arquivo pronto em Home](./img/24-thunar-panel-archive-in-home.png)
4. Em **Panel Profiles**, clique em **Import**, selecione `panel.tar.bz2`, dê um nome e clique em **Apply Configuration**:
   ![Botão Importar](./img/25-panel-profiles-import-button.png)
   ![Selecionar panel.tar.bz2](./img/26-panel-profiles-select-tar-bz2.png)
   ![Nomear configuração](./img/27-panel-profiles-save-backup-name.png)
   ![Botão Aplicar](./img/28-panel-profiles-apply-button.png)
   ![Confirmar e ver barra superior](./img/29-panel-profiles-confirm-apply.png)

</details>

<details>
<summary><strong>Etapa E: Áreas de Trabalho e Autostart do Picom (Capturas 30–35)</strong></summary>

1. Abra **Áreas de Trabalho** e renomeie os 4 espaços (`1`, `2`, `3`, `4`):
   ![Ícone Áreas de Trabalho](./img/30-settings-workspaces-hover.png)
   ![Renomear espaços](./img/31-workspaces-rename-layout.png)
2. Abra **Sessão e Inicialização > Application Autostart** e verifique **Picom**, `xfce4-notifyd` e serviços de chaveiro:
   ![Ícone Sessão e Inicialização](./img/32-settings-session-startup-hover.png)
   ![Aba Application Autostart](./img/33-session-startup-autostart-tab.png)
   ![Picom e Notifyd ativados](./img/34-session-autostart-picom-notifyd.png)
   ![Serviços em segundo plano](./img/35-session-autostart-services-list.png)

</details>

<details>
<summary><strong>Etapa F: Papel de Parede e Ícones Limpos (Capturas 36–39)</strong></summary>

1. Abra **Área de Trabalho > Background**, mude **Folder** para **Other...** e escolha seu papel de parede:
   ![Ícone Área de Trabalho](./img/36-settings-desktop-hover.png)
   ![Selecionar pasta de fundo](./img/37-desktop-background-select-other.png)
   ![Papel de parede aplicado](./img/38-desktop-custom-wallpaper-applied.png)
2. Em **File/Launcher Icons**, desmarque **Home**, **File System**, **Trash** e **Devices**:
   ![Ocultar ícones da área de trabalho](./img/39-desktop-hide-default-icons.png)

</details>

#### 4. Escudo de Memória para Firefox (`user.js`)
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

### Fase 9: Ativar Aceleração GPU Sob Demanda nos Lançadores (Opcional)
Edite os lançadores pelo Menu Whisker (Clique direito > **Edit Application**):

* **Code-OSS:** `env LIBGL_ALWAYS_SOFTWARE=1 code-oss %F`
* **Firefox:** `env MOZ_FORCE_DISABLE_E10S=1 -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 firefox --single-process %u`
* **Godot Engine:** `env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 godot %u`

---

### Fase 10: Suíte Godot 4, Estrutura Android SDK e Editor Externo Seguro

> **Nota Técnica:** Instalar `apksigner` puxa automaticamente o **Java 21 OpenJDK** (`openjdk-21`). `android-tools` já foi instalado na Fase 2.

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
unset GALLIUM_DRIVER
unset MESA_GL_VERSION_OVERRIDE
unset MESA_GLSL_VERSION_OVERRIDE
export LIBGL_ALWAYS_SOFTWARE=1
exec "$PREFIX/bin/code-oss" "$@"
EOF
chmod +x "$PREFIX/bin/code-oss-safe"
```

No Godot (`gpu godot`), em **Editor > Editor Settings > Export > Android**:
* **Java SDK Path:** `$PREFIX/lib/jvm/java-21-openjdk`
* **Android SDK Path:** `$HOME/android-sdk`
* **Debug Keystore:** `$HOME/.local/share/godot/keystores/debug.keystore`
* **Debug Keystore User:** `androiddebugkey`
* **Debug Keystore Password:** `android`

---

### Fase 11: Triplo Hub de Conhecimento Offline (Kiwix, Web Docs e RepoView)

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

## 🕹️ Scripts de Automação do Sistema (Zsh)

Todos os scripts residem em `$PREFIX/bin/` e executam em **Zsh**.

### 1. Atualização do Sistema (`up`)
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

### 2. Inicialização Gráfica X11 Nativa (`on`)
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
export LANG="${LANG:-pt_BR.UTF-8}"
export LANGUAGE="${LANGUAGE:-$LANG}"
export LC_CTYPE="C.UTF-8"
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"

dbus-run-session -- startxfce4
EOF
chmod +x "$PREFIX/bin/on"
```

### 3. Inicialização VNC (`vnc-on`)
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
echo -e "\n[✓] Servidor VNC iniciado. Conecte seu visualizador em: 127.0.0.1:5901"
EOF
chmod +x "$PREFIX/bin/vnc-on"
```

### 4. Lançador Kiwix (`Kw`)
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
  echo "[+] Indexando ${#zims} arquivo(s) .zim..."
  for zim in "${zims[@]}"; do
    kiwix-manage "$LIBRARY_TMP" add "$zim"
  done
  mv "$LIBRARY_TMP" "$LIBRARY_XML"
else
  echo "[!] Nenhum arquivo .zim encontrado em $ZIM_PATH."
  exit 1
fi

if [ -f "$LIBRARY_DIR/index.html" ]; then
  kiwix-serve --port="$PORT" -c "$LIBRARY_DIR/index.html" --library "$LIBRARY_XML" --daemon
else
  kiwix-serve --port="$PORT" --library "$LIBRARY_XML" --daemon
fi

echo "[✓] Kiwix ativo em: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Kw"
```

### 5. Lançador Python UI (`Py`)
```zsh
cat << 'EOF' > "$PREFIX/bin/Py"
#!/data/data/com.termux/files/usr/bin/zsh

PORT=8081
SERVER_PY="$HOME/mi_ui_python/server.py"

if [ ! -f "$SERVER_PY" ]; then
  echo "[!] Erro: Arquivo não encontrado: $SERVER_PY"
  exit 1
fi

pkill -TERM -f "mi_ui_python/server.py" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true

echo "[+] Iniciando servidor Python em http://localhost:$PORT..."
python3 "$SERVER_PY"
EOF
chmod +x "$PREFIX/bin/Py"
```

### 6. Lançador RepoView (`Rp`)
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
  echo "[!] Diretório não encontrado: $REPOS_DIR"
  exit 1
fi

repos=("$REPOS_DIR"/*/)

if (( ${#repos} == 0 )); then
  echo "[!] Nenhum repositório encontrado em $REPOS_DIR"
  exit 1
fi

repoview --repo "${repos[1]}" --port "$PORT" > /dev/null 2>&1 &
SERVER_PID=$!
sleep 2

if ! kill -0 "$SERVER_PID" 2>/dev/null; then
  echo "[!] RepoView falhou ao iniciar na porta $PORT."
  exit 1
fi

for repo in "${repos[@]:1}"; do
  repoview --repo "$repo" --port "$PORT" > /dev/null 2>&1
done

echo "[✓] Repositórios indexados em: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Rp"
```

### 7. Desligamento Limpo (`off`)
```zsh
cat << 'EOF' > "$PREFIX/bin/off"
#!/data/data/com.termux/files/usr/bin/zsh

termux-wake-unlock
export TMPDIR="${TMPDIR:-$PREFIX/tmp}"

echo "Encerrando estação de desenvolvimento..."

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

echo "[✓] Estação encerrada. RAM liberada."
EOF
chmod +x "$PREFIX/bin/off"
```

### 8. Limpeza Profunda (`clean`)
```zsh
cat << 'EOF' > "$PREFIX/bin/clean"
#!/data/data/com.termux/files/usr/bin/zsh

export TMPDIR="${TMPDIR:-$PREFIX/tmp}"
echo "Iniciando limpeza profunda Systemic Flow..."
df -h "$PREFIX" | awk 'NR==2 {print "Antes:  " $3 " usado / " $4 " disponível"}'

apt clean && pkg clean && apt autoremove --purge -y
command -v npm >/dev/null 2>&1 && npm cache clean --force 2>/dev/null || true
command -v pip >/dev/null 2>&1 && pip cache purge 2>/dev/null || true

rm -rf ~/.cache/thumbnails/* ~/.cache/fontconfig/* 2>/dev/null || true
rm -rf ~/.mozilla/firefox/*.default*/cache2/* ~/.mozilla/firefox/*.default*/startupCache/* 2>/dev/null || true
rm -rf "$TMPDIR"/* ~/.vnc/*.log 2>/dev/null || true
[ -d "$HOME/.ollama" ] && rm -rf "$HOME/.ollama"

df -h "$PREFIX" | awk 'NR==2 {print "Depois: " $3 " usado / " $4 " disponível"}'
echo "[✓] Limpeza profunda concluída."
EOF
chmod +x "$PREFIX/bin/clean"
```

---

## 📜 Licença
Este projeto está sob a **Licença MIT**. Criado por **Systemic Flow**.
