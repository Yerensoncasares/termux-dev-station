# 📱 Termux-Dev-Station: A Estação de Desenvolvimento Nativa Definitiva no Android
**Um projeto da Systemic Flow**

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

🌐 **Idiomas disponíveis / Available Languages:**

[🇺🇸 English](README.md) | [🇪🇸 Español](README_ES.md) | [🇨🇳 中文](README_ZH.md) | [🇧🇷 Português](README_PT.md)

</div>

Seja bem-vindo! Se você já quis transformar seu dispositivo Android (no modo Samsung DeX, conectado a um monitor externo ou diretamente no seu celular/tablet) em um verdadeiro computador de desenvolvimento e engenharia sem necessidade de root, pesadas camadas de emulação, nem scripts mágicos obscuros, você está no lugar certo.

Este guia quebra o mito de que você precisa emular sistemas operacionais inteiros (PRoot/Chroot) para programar de verdade em um smartphone. Aqui combinamos **execução nativa, editores leves e aceleração gráfica direta por hardware** para construir um ambiente 100% estável.

Este projeto entrega o melhor de dois mundos: uma **explicação transparente e passo a passo acompanhada de tutoriais visuais completos** para que você entenda cada alteração realizada no sistema, juntamente com **comandos precisos e scripts de automação em Bash testados em batalha** prontos para extrair o máximo do seu hardware.

---

## 💡 Filosofia do Projeto e Transparência

Percorremos o caminho de testar tutoriais desatualizados, emuladores lentos e scripts de caixa-preta que instalam distribuições Linux infladas, degradando a memória e a bateria do dispositivo sem explicação. Este guia é diferente: **ele roda 100% nativamente no NewTermux / Termux** sem automações cegas e sem hacks externos instáveis de GPU.

Não há camadas intermediárias de virtualização. Aproveitamos o ambiente direto do Termux para extrair o desempenho máximo:
* **Desenvolvimento Web e Servidores:** Ambiente completo com Node.js, Python e automações visuais com Node-RED.
* **GameDev Nativo com Godot 4:** Criação de projetos e exportação de pacotes APK de depuração diretamente no celular sem necessidade de um PC.
* **Tríade de Conhecimento Offline:** Acesso local instantâneo a documentação técnica (DevDocs, MDN, ArchWiki, Godot Docs) e repositórios locais do GitHub via RepoView sem internet.
* **IA Autônoma Apoiada na Nuvem:** Assistência de código no terminal impulsionada pelo Google Gemini via **Antigravity CLI**, consumindo 0 MB de memória RAM local em inferência.
* **Aceleração Gráfica Híbrida:** Desktop XFCE seguro por CPU combinado com aceleração GPU isolada sob demanda (`virglrenderer-android`) para tarefas 3D pesadas.
* **Ocupação Inferior a 7 GB:** Seleção modular de pacotes junto a um script de limpeza profunda integrado para manter o armazenamento base abaixo dos 7 GB.

---

## 🖼️ Prévia do Ambiente

| Desktop XFCE (Otimizado e Moderno) | Editor de Código (Code OSS) |
| :---: | :---: |
| ![Modern XFCE](./img/xfce-modern-desktop.png) | ![VS Code](./img/vscode-bienvenida.png) |

| Godot Engine 4 (Exportação Android) | IA Autônoma (Antigravity CLI) |
| :---: | :---: |
| ![Godot](./img/godot-project-manager.png) | ![Antigravity CLI](./img/antigravity-cli.png) |

| Automação de Eventos (Node-RED) | Navegador Web Blindado (Firefox) |
| :---: | :---: |
| ![Node-RED](./img/nodered-dashboard.png) | ![Firefox](./img/firefox-navegacion.png) |

---

## 📍 Índice de Conteúdos

1. [⚡ Arquitetura Híbrida de Aceleração (VirGL-Android Nativo)](#-arquitetura-híbrida-de-aceleração-virgl-android-nativo)
2. [📋 Ambiente e Servidor Gráfico](#-ambiente-e-servidor-gráfico)
3. [🚀 Passo Prévio: Preparando o NewTermux](#-passo-prévio-preparando-o-newtermux)
4. [🛠️ Guia de Instalação Passo a Passo (Manual)](#️-guia-de-instalação-passo-a-passo-manual)
   * [Fase 1: Preparação do Sistema Base](#fase-1-preparação-do-sistema-base)
   * [Fase 2: Repositórios, Utilitários do Sistema e Aceleração GPU Nativa](#fase-2-repositórios-utilitários-do-sistema-e-aceleração-gpu-nativa)
   * [Fase 3: Assistente de IA Autônomo (Antigravity CLI), Chaves SSH e Design do Shell](#fase-3-assistente-de-ia-autônomo-antigravity-cli-chaves-ssh-e-design-do-shell)
   * [Fase 4: Implantação do Node-RED e Limpeza de Espaço](#fase-4-implantação-do-node-red-e-limpeza-de-espaço)
   * [Fase 5: Instalação do Desktop XFCE, Servidores Gráficos e Suíte de Desenvolvimento](#fase-5-instalação-do-desktop-xfce-servidores-gráficos-e-suíte-de-desenvolvimento)
   * [Fase 6: Solução para o Bloqueio de Processos Fantasma (Android 12+)](#fase-6-solução-para-o-bloqueio-de-processos-fantasma-android-12)
   * [Fase 7: Configuração de Inicialização (`xstartup` para VNC)](#fase-7-configuração-de-inicialização-xstartup-para-vnc)
   * [Fase 8: Personalização Visual, Assets e Passo a Passo Visual do XFCE](#fase-8-personalização-visual-assets-e-passo-a-passo-visual-do-xfce)
   * [Fase 9: Habilitar Aceleração de GPU nos Lançadores (Opcional)](#fase-9-habilitar-aceleração-de-gpu-nos-lançadores-opcional)
   * [Fase 10: Suíte Godot 4, Estrutura do Android SDK e Editor Externo Seguro](#fase-10-suíte-godot-4-estrutura-do-android-sdk-e-editor-externo-seguro)
   * [Fase 11: Tríade de Conhecimento Offline (Kiwix, Web Docs e RepoView)](#fase-11-tríade-de-conhecimento-offline-kiwix-web-docs-e-repoview)
5. [🕹️ Scripts de Automação do Sistema (Bash)](#️-scripts-de-automação-do-sistema-bash)
6. [📜 Licença](#-licença)

---

## ⚡ Arquitetura Híbrida de Aceleração (VirGL-Android Nativo)

Diferente da maioria dos tutoriais limitados estritamente a processadores Qualcomm Snapdragon (Adreno/Turnip), esta configuração ativa a **aceleração gráfica por GPU real em processadores com GPU ARM Mali** (MediaTek Dimensity/Helio, Exynos, Unisoc) diretamente através do servidor oficial `virglrenderer-android` do Termux, sem depender de wrappers externos propensos a falhas.

O pilar do desempenho da Systemic Flow reside no **isolamento sob demanda**:
1. O ambiente de desktop base é renderizado por software (CPU `llvmpipe`) para garantir estabilidade absoluta, eliminando travamentos e telas pretas (erros `BadMatch`).
2. O processo `virgl_test_server_android` roda limpo em segundo plano (livre de variáveis de cliente do Mesa) e atende chamadas 3D **apenas** quando solicitado por aplicativos pesados (como Godot Engine, Blockbench ou Firefox).

Essa abordagem mantém altas taxas de quadros quando necessário, enquanto conserva seu dispositivo frio (~36 °C) sob cargas de trabalho contínuas.

---

## 📋 Ambiente e Servidor Gráfico

Para maximizar a duração da bateria e a multitarefa em dispositivos com recursos moderados (ex: 4 a 8 GB de RAM):

### 1. O Desktop: XFCE4
* **XFCE:** Leve, rápido e modular. Combinado com perfis de painel personalizados e `Xfwm-Gaps`, oferece um espaço de trabalho moderno com consumo mínimo de memória RAM.

### 2. Escolha do Servidor Gráfico (Display Server)
* **X11 Nativo (`termux-x11-nightly`):** Renderizado direto na tela através do aplicativo Android Termux-X11 (`DISPLAY=:0`). Oferece a menor latência de entrada e excelente integração com toque e caneta. Recomendado para o dia a dia.
* **Servidor VNC (TigerVNC):** Ideal para acesso remoto a partir de monitores externos na rede Wi-Fi local (`127.0.0.1:5901`) ou telas secundárias.

---

## 🚀 Passo Prévio: Preparando o NewTermux

Recomendamos o **[NewTermux](https://github.com/Neo-Termux)** (`arm64-v8a`), que já vem pré-configurado com um prompt Zsh moderno, predição de comandos em tempo real, botões integrados de backup/restauração e controles táteis otimizados:

* **Por que o NewTermux?** Interface tátil modernizada, barra de ferramentas com teclas estendidas otimizada para programação, renderização de fontes aprimorada, prompt Zsh com sugestões automáticas nativas e compatibilidade binária total com os caminhos `/data/data/com.termux/files/...`.
* **Compatibilidade de Scripts:** Todos os scripts do sistema neste guia usam **Bash** padrão (`#!/data/data/com.termux/files/usr/bin/bash`), garantindo 100% de compatibilidade tanto no NewTermux (Zsh) quanto no Termux clássico e nos lançadores gráficos do XFCE.

---

## 🛠️ Guia de Instalação Passo a Passo (Manual)

### Fase 1: Preparação do Sistema Base
Conceda permissões de armazenamento, selecione opcionalmente um espelho local rápido e atualize completamente os pacotes do sistema:

```bash
termux-setup-storage
termux-change-repo  # (Opcional: selecione espelhos mais rápidos)
apt update && apt full-upgrade -y
```

---

### Fase 2: Repositórios, Utilitários do Sistema e Aceleração GPU Nativa
Adicione os repositórios comunitários essenciais (`tur-repo`, `x11-repo`), ferramentas de desenvolvimento (incluindo `p7zip` para extração de arquivos divididos sem arquivos temporários e `psmisc` para `fuser`), decorações de terminal (`figlet`, `neofetch`), o servidor Kiwix e o servidor gráfico oficial `virglrenderer-android`:

```bash
pkg install tur-repo x11-repo -y
pkg install git unzip p7zip wget curl ripgrep procps psmisc figlet neofetch kiwix-tools android-tools -y
pkg install virglrenderer-android openssl -y
```

---

### Fase 3: Assistente de IA Autônomo (Antigravity CLI), Chaves SSH e Design do Shell

1. **Instalar dependências glibc e implantar o Antigravity CLI:**
   ```bash
   pkg install glibc-repo -y
   pkg install glibc ca-certificates resolv-conf -y
   curl -fsSL https://raw.githubusercontent.com/wallentx/antigravity-cli-termux/dev/install.sh | bash
   ```

2. **Gerar Chave SSH para o GitHub:**
   ```bash
   ssh-keygen -t ed25519 -C "seu-email-do-github@exemplo.com"
   mkdir -p ~/.ssh/agent && chmod 700 ~/.ssh/agent
   cat ~/.ssh/id_ed25519.pub
   ```

3. **Configurar Ambiente de Inicialização (`~/.bashrc` e Sincronização Visual no `~/.zshrc`):**
   Configuramos a localização explícita em português (`pt_BR.UTF-8`), o alias de GPU sob demanda, a desativação da ponte de acessibilidade (`NO_AT_BRIDGE=1`), o agente SSH persistente, os limites do Firefox e o banner visual da Systemic Flow em **ambos** os arquivos (`~/.bashrc` para XFCE/Bash e adicionado de forma limpa ao final do `~/.zshrc` para que o NewTermux mantenha seu design e predições nativas junto com nosso banner e aliases):

```bash
# 1. Configurar ~/.bashrc (Usado pelo terminal gráfico do XFCE e scripts Bash)
cat << 'EOF' > ~/.bashrc
# Localização: Idioma português explícito para que o sistema e menus fiquem traduzidos
export LANG=pt_BR.UTF-8
export LANGUAGE=pt_BR.UTF-8
export LC_ALL=C.UTF-8

# Alias para habilitar GPU sob demanda em apps 3D (ex: gpu godot)
alias gpu='env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410'

# Evitar travamentos de 30s pelo barramento de acessibilidade no Godot/GTK
export NO_AT_BRIDGE=1

# Rede de segurança monoprocesso para o Firefox (evita travamentos por falta de RAM)
export MOZ_FORCE_DISABLE_E10S=1

# Limitar memória máxima do coletor de lixo do Node.js a 512 MB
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

if [[ $- == *i* ]]; then
  clear
  echo 'Systemic Flow Dev Station' | figlet 2>/dev/null || echo 'NewTermux Dev Station'
  neofetch 2>/dev/null || true
fi
EOF

# 2. Adicionar o banner da Systemic Flow e variáveis-chave ao ~/.zshrc do NewTermux sem apagar seu prompt nem predições
if [ -f ~/.zshrc ] && ! grep -q "SYSTEMIC FLOW DEV STATION" ~/.zshrc; then
cat << 'EOF' >> ~/.zshrc

# === SYSTEMIC FLOW DEV STATION ===
export LANG=pt_BR.UTF-8
export LANGUAGE=pt_BR.UTF-8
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

### Fase 4: Implantação do Node-RED e Limpeza de Espaço
Implante a plataforma leve de automação orientada a eventos (Node-RED) e execute a limpeza da memória cache do npm:

```bash
curl -fsSL -o termux-nodered-native.sh 'https://raw.githubusercontent.com/Yerensoncasares/termux-dev-station/main/termux-nodered-native.sh'
chmod +x termux-nodered-native.sh
bash termux-nodered-native.sh
npm cache clean --force 2>/dev/null || true
```

---

### Fase 5: Instalação do Desktop XFCE, Servidores Gráficos e Suíte de Desenvolvimento
Instalamos os pacotes essenciais do ambiente gráfico XFCE4, servidores de exibição (`TigerVNC` e `termux-x11-nightly`), RepoView e a suíte de desenvolvimento nativa (PulseAudio é resolvido automaticamente pelo XFCE):

```bash
# 1. Desktop XFCE leve, compositor e servidores gráficos
pkg install xfce4 xfce4-goodies xfce4-panel-profiles thunar htop xfce4-places-plugin picom -y
pkg install tigervnc termux-x11-nightly -y

# 2. Aplicativos de desenvolvimento nativos (Node.js já foi instalado pelo Node-RED)
pkg install python code-oss godot firefox -y

# 3. Instalar RepoView globalmente para navegação offline do GitHub
npm install -g repoview

# 4. Limpar caches de pacotes após concluir as instalações
pkg clean && apt autoremove --purge -y
```

---

### Fase 6: Solução para o Bloqueio de Processos Fantasma (Android 12+)
Evite que o Android encerre seus processos em segundo plano ao alternar entre aplicativos (execute via Depuração Sem Fio / ADB):

```bash
adb pair 192.168.xxx.xxx:xxxxx
adb connect 192.168.xxx.xxx:xxxxx
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
adb shell settings put global settings_enable_monitor_phantom_procs false
```

---

### Fase 7: Configuração de Inicialização (`xstartup` para VNC)
Para sessões com o TigerVNC (`vnc-on`), inicialize seu arquivo de configuração em `~/.vnc/xstartup`:

```bash
vncserver && vncserver -kill :1

cat << 'EOF' > ~/.vnc/xstartup
#!/data/data/com.termux/files/usr/bin/sh

export localhost="no"

# Forçar renderização por software para estabilidade do desktop
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe
export DISPLAY=:1

xset s off &
xset -dpms &

# Localização em português, desativação do AT-Bridge e diretórios de execução
export NO_AT_BRIDGE=1
export LANG=pt_BR.UTF-8
export LANGUAGE=pt_BR.UTF-8
export LC_ALL=C.UTF-8
export TMPDIR=/data/data/com.termux/files/usr/tmp
export XDG_RUNTIME_DIR=${TMPDIR}

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"
dbus-launch --exit-with-session startxfce4
EOF
chmod +x ~/.vnc/xstartup
```

---

### Fase 8: Personalização Visual, Assets e Passo a Passo Visual do XFCE

#### 1. Temas Base, Fontes e Suporte SVG (`librsvg`)
Instalamos os temas visuais junto com `librsvg` e atualizamos o cache do `gdk-pixbuf` para evitar erros de carregamento de ícones no GTK:

```bash
pkg install arc-gtk-theme papirus-icon-theme lsd fontconfig-utils librsvg -y
gdk-pixbuf-query-loaders --update-cache
```

#### 2. Implantação Automatizada de Assets (v1.0.2)
Baixe o pacote oficial da Systemic Flow v1.0.2, aplique as configurações completas (painéis XFCE, Picom, temas GTK e ícones personalizados) e remova os arquivos temporários:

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

# Desativar compositor nativo do XFCE para que o Picom assuma o controle sem conflitos
xfconf-query -c xfwm4 -p /general/use_compositing -s false 2>/dev/null || true

source ~/.bashrc 2>/dev/null || true
```

#### 3. Passo a Passo Visual de Personalização do XFCE (Capturas Etapa por Etapa)

<details>
<summary><strong>Etapa A: Aparência Base — Tema GTK, Ícones e Fontes (Capturas 01–06)</strong></summary>

1. Comece a partir do desktop XFCE padrão e abra **Aplicações > Configurações > Gerenciador de configurações**:
   ![Default XFCE Desktop](./img/01-xfce-default-desktop.png)
   ![Open Settings Manager](./img/02-menu-settings-manager.png)
2. Abra **Aparência**:
   ![Appearance Icon](./img/03-settings-appearance-hover.png)
3. Na aba **Estilo**, selecione **Arc-Dark**:
   ![Select Arc-Dark](./img/04-appearance-style-arc-dark.png)
4. Na aba **Ícones**, selecione **Papirus**:
   ![Select Papirus Icons](./img/05-appearance-icons-papirus.png)
5. Na aba **Fontes**, selecione **Fira Code Regular** (Tamanho `10`, DPI `96`):
   ![Select Fira Code Font](./img/06-appearance-fonts-fira-code.png)

</details>

<details>
<summary><strong>Etapa B: Estilo do Gerenciador de Janelas — Xfwm-Gaps e Botões estilo macOS (Capturas 07–09)</strong></summary>

1. Abra **Gerenciador de janelas** a partir do Gerenciador de configurações:
   ![Window Manager Icon](./img/07-settings-window-manager-hover.png)
   ![Default Window Style](./img/08-window-manager-default-style.png)
2. Selecione **Xfwm-Gaps**, defina a fonte do título como **Fira Code SemiBold (9)** e o alinhamento no **Centro**:
   ![Xfwm-Gaps Style Applied](./img/09-window-manager-xfwm-gaps.png)

</details>

<details>
<summary><strong>Etapa C: Ajuste do Ponteiro de Toque/Mouse e Tema do Cursor (Capturas 10–13)</strong></summary>

1. Abra **Mouse e touchpad**:
   ![Mouse and Touchpad Icon](./img/10-settings-mouse-touchpad-hover.png)
2. No dispositivo **Lorie mouse** (ponteiro do Termux-X11), ajuste a **Aceleração** de `2.0` para **`4.0`** e a **Sensibilidade** de `4 px` para **`1 px`**:
   ![Default Lorie Mouse Speed](./img/11-mouse-lorie-default-speed.png)
   ![Tuned Lorie Mouse Speed](./img/12-mouse-lorie-tuned-speed.png)
3. Na aba **Tema**, escolha **Moga-Candy-Purple** (Tamanho do cursor `16`):
   ![Moga-Candy-Purple Cursor](./img/13-mouse-cursor-moga-candy-purple.png)

</details>

<details>
<summary><strong>Etapa D: Importação do Perfil de Painel Personalizado via Thunar (Capturas 14–29)</strong></summary>

1. Abra **Perfis de painel** a partir do Gerenciador de configurações:
   ![Panel Profiles Icon](./img/14-settings-panel-profiles-hover.png)
   ![Panel Profiles Layouts](./img/15-panel-profiles-layouts-list.png)
2. Abra a pasta **Início** no Thunar e ative **Exibir > Mostrar arquivos ocultos** (`Ctrl+H`):
   ![Open Home Folder](./img/16-desktop-open-home-thunar.png)
   ![Show Hidden Files](./img/17-thunar-show-hidden-files.png)
3. Navegue até `~/.config/xfce4/panel/` e copie o arquivo `panel.tar.bz2` para `$HOME`:
   ![Select .config](./img/18-thunar-select-dot-config.png)
   ![Select xfce4](./img/19-thunar-select-xfce4-config.png)
   ![Select panel folder](./img/20-thunar-select-panel-folder.png)
   ![Copy panel.tar.bz2](./img/21-thunar-copy-panel-archive.png)
   ![Navigate Home](./img/22-thunar-panel-tar-bz2-home-btn.png)
   ![Paste in Home](./img/23-thunar-paste-panel-in-home.png)
   ![Archive Ready in Home](./img/24-thunar-panel-archive-in-home.png)
4. De volta aos **Perfis de painel**, clique em **Importar**, selecione `panel.tar.bz2`, defina um nome e clique em **Aplicar configuração**:
   ![Import Panel Profile](./img/25-panel-profiles-import-button.png)
   ![Select panel.tar.bz2](./img/26-panel-profiles-select-tar-bz2.png)
   ![Name Imported Panel](./img/27-panel-profiles-save-backup-name.png)
   ![Apply Configuration](./img/28-panel-profiles-apply-button.png)
   ![Confirm Apply New Top Panel](./img/29-panel-profiles-confirm-apply.png)

</details>

<details>
<summary><strong>Etapa E: Espaços de Trabalho Compactos e Inicialização Automática do Picom (Capturas 30–35)</strong></summary>

1. Abra **Espaços de trabalho** e renomeie os 4 espaços de forma limpa (`1`, `2`, `3`, `4`):
   ![Workspaces Icon](./img/30-settings-workspaces-hover.png)
   ![Rename Workspaces](./img/31-workspaces-rename-layout.png)
2. Abra **Sessão e inicialização > Início automático de aplicativos** e verifique se o **Picom**, `xfce4-notifyd` e os serviços de chaveiros estão ativados:
   ![Session and Startup Icon](./img/32-settings-session-startup-hover.png)
   ![Application Autostart Tab](./img/33-session-startup-autostart-tab.png)
   ![Picom and Notifyd Enabled](./img/34-session-autostart-picom-notifyd.png)
   ![Background Services List](./img/35-session-autostart-services-list.png)

</details>

<details>
<summary><strong>Etapa F: Papel de Parede Personalizado e Ícones Minimalistas na Área de Trabalho (Capturas 36–39)</strong></summary>

1. Abra **Área de trabalho > Fundo**, mude a **Pasta** para **Outro...**, e selecione seu papel de parede personalizado:
   ![Desktop Settings Icon](./img/36-settings-desktop-hover.png)
   ![Select Wallpaper Folder](./img/37-desktop-background-select-other.png)
   ![Custom Wallpaper Applied](./img/38-desktop-custom-wallpaper-applied.png)
2. Abra a aba **Ícones** e desmarque **Pasta pessoal**, **Sistema de arquivos**, **Lixeira** e **Dispositivos**:
   ![Hide Default Desktop Icons](./img/39-desktop-hide-default-icons.png)

</details>

#### 4. Perfil de Blindagem de Memória para o Firefox (`user.js`)
```bash
for profile in ~/.mozilla/firefox/*.default* ~/.mozilla/firefox/*.default-release*; do
  if [ -d "$profile" ]; then
    cat << 'EOF' > "$profile/user.js"
// === BLINDAGEM DE MEMÓRIA SYSTEMIC FLOW ===
user_pref("browser.cache.memory.enable", true);
user_pref("browser.cache.memory.capacity", 32768); // Limitar cache em RAM a 32MB
user_pref("browser.sessionhistory.max_total_viewers", 1); // Desativar bfcache
user_pref("browser.sessionhistory.max_entries", 10);
user_pref("browser.tabs.unloadOnLowMemory", true); // Suspender abas inativas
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

### Fase 9: Habilitar Aceleração de GPU nos Lançadores (Opcional)
Edite os lançadores no Menu Whisker (clique com o botão direito > **Editar aplicativo**):

* **Code-OSS (Renderização por software para estabilidade do Electron):**
  `env LIBGL_ALWAYS_SOFTWARE=1 code-oss %F`
* **Firefox (GPU VirGL sob demanda + monoprocesso):**
  `env MOZ_FORCE_DISABLE_E10S=1 -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 firefox --single-process %u`
* **Godot Engine (GPU VirGL sob demanda):**
  `env -u LIBGL_ALWAYS_SOFTWARE GALLIUM_DRIVER=virpipe MESA_GL_VERSION_OVERRIDE=4.1COMPAT MESA_GLSL_VERSION_OVERRIDE=410 godot %f`

---

### Fase 10: Suíte Godot 4, Estrutura do Android SDK e Editor Externo Seguro

> **Nota Técnica:** Instalar o `apksigner` instala automaticamente o **Java 21 OpenJDK** (`openjdk-21`). O `android-tools` já foi instalado na Fase 2. A Godot gera sua chave de depuração (`debug.keystore`) automaticamente ao exportar.

#### 1. Preparar Ferramentas e Links Simbólicos
```bash
pkg install apksigner -y

mkdir -p ~/android-sdk/platform-tools ~/android-sdk/build-tools/36.0.0

ln -sf "$(command -v adb)" ~/android-sdk/platform-tools/adb
ln -sf "$(command -v apksigner)" ~/android-sdk/build-tools/36.0.0/apksigner
```

#### 2. Criar Wrapper Seguro para o Code-OSS na Godot
Como a Godot roda com GPU ativa (`GALLIUM_DRIVER=virpipe`), qualquer subprocesso filho herda essa variável. Aplicativos Electron (Code-OSS) travam ao herdar o VirGL. Criamos um wrapper permanente:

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

#### 3. Configurar Caminhos no Editor da Godot
Abra a Godot (`gpu godot`), vá em **Editor > Configurações do Editor > Exportar > Android**:
* **Java SDK Path:** `$PREFIX/lib/jvm/java-21-openjdk` (geralmente `/data/data/com.termux/files/usr/lib/jvm/java-21-openjdk`)
* **Android SDK Path:** `$HOME/android-sdk`

*(Opcional: Em **Editor de Texto > Externo**, defina o caminho como `$PREFIX/bin/code-oss-safe` e as flags como `{project} --goto {file}:{line}:{col}`).*

---

### Fase 11: Tríade de Conhecimento Offline (Kiwix, Web Docs e RepoView)

1. **Biblioteca Kiwix (`kiwix.zip.*`, 8 partes):** Arquivos `.zim` (ArchWiki, Termux Wiki, FreeCodeCamp, Bootstrap, LibreTexts).
2. **Suíte Web e Livros (`python.zip.*`, 3 partes):** Cópias offline do MDN Web Docs, Godot Docs, `learn-gdscript` e `librosgratis.dev`.
3. **Repositórios Locais do RepoView (`repos.zip.*`, 5 partes):** Navegador local de repositórios estilo GitHub sem internet.

#### 1. Baixar Arquivos Divididos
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

#### 2. Reconstrução e Extracción Eficiente (Zero Arquivos Temporários com 7z)
```bash
cd ~/storage/downloads

# Extração direta usando p7zip
7z x kiwix.zip.001 -o"$HOME/storage/downloads/" && rm -f kiwix.zip.*
7z x python.zip.001 -o"$HOME/storage/downloads/" && rm -f python.zip.*
7z x repos.zip.001 -o"$HOME/storage/downloads/" && rm -f repos.zip.*
```

> **Nota:** Não crie pastas aninhadas manualmente; os arquivos se descompactam diretamente em `kiwix/`, `python/` e `repos/`.

#### 3. Acesso aos Motores Offline
* **Pelo Menu XFCE:** Inicie `Kiwix Docs Offline` (`:8080`), `Web & Godot Docs Offline` (`:8081`) ou `RepoView Offline` (`:8082`).
* **Pelo Terminal:** Execute `Kw`, `Py` ou `Rp`.

---

## 🕹️ Scripts de Automação do Sistema (Bash)

Todos os scripts residem em `$PREFIX/bin/` e executam em **Bash** padrão para garantir compatibilidade máxima entre Termux, NewTermux e XFCE.

### 1. Script de Atualização do Sistema (`up`)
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

### 2. Inicialização Gráfica X11 Nativa (`on`)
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

# Iniciar VirGL nativo do Android com ambiente 100% limpo (sem variáveis de cliente Mesa)
env -u LIBGL_ALWAYS_SOFTWARE -u GALLIUM_DRIVER -u MESA_GL_VERSION_OVERRIDE -u MESA_EXTENSION_OVERRIDE -u LD_LIBRARY_PATH virgl_test_server_android &
sleep 2

# Iniciar Termux-X11 e aplicativo Android
export DISPLAY=:0
termux-x11 :0 -ac >/dev/null 2>&1 &
sleep 2
am start --user 0 -n com.termux.x11/.MainActivity >/dev/null 2>&1

# Servidor de áudio, correção de acessibilidade e variáveis de ambiente
pulseaudio --start --exit-idle-time=-1 2>/dev/null
export NO_AT_BRIDGE=1
export LANG=pt_BR.UTF-8
export LANGUAGE=pt_BR.UTF-8
export LC_ALL=C.UTF-8
export LIBGL_ALWAYS_SOFTWARE=1
export GALLIUM_DRIVER=llvmpipe

[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"

# Inicialização limpa do XFCE (Picom iniciará via autostart)
dbus-run-session -- startxfce4
EOF
chmod +x "$PREFIX/bin/on"
```

### 3. Inicialização do Servidor VNC (`vnc-on`)
```bash
cat << 'EOF' > "$PREFIX/bin/vnc-on"
#!/data/data/com.termux/files/usr/bin/bash

termux-wake-lock
export TMPDIR=/data/data/com.termux/files/usr/tmp
export DISPLAY=:1

# 1. Limpeza de sockets anteriores
vncserver -kill :1 >/dev/null 2>&1
rm -rf "$TMPDIR"/.X11-unix/X1 "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log
rm -rf "$TMPDIR"/.virgl_test*

# 2. Iniciar servidor gráfico nativo VirGL-Android com ambiente limpo
pkill -9 -f virgl 2>/dev/null
env -u LIBGL_ALWAYS_SOFTWARE -u GALLIUM_DRIVER -u MESA_GL_VERSION_OVERRIDE -u MESA_EXTENSION_OVERRIDE -u LD_LIBRARY_PATH virgl_test_server_android &
sleep 2
sync

# 3. Áudio
pulseaudio --start --exit-idle-time=-1 2>/dev/null

# 4. Iniciar servidor VNC
vncserver :1 -geometry 1280x720 -depth 24 -localhost no
echo -e "\n[✓] Servidor VNC iniciado. Conecte seu visualizador em: 127.0.0.1:5901"
renice -n -10 -p $(pgrep -f vncserver) 2>/dev/null
EOF
chmod +x "$PREFIX/bin/vnc-on"
```

### 4. Servidor de Documentação Offline Kiwix (`Kw`)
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
  echo "[+] Indexando ${#zims[@]} arquivo(s) .zim de $ZIM_PATH..."
  for zim in "${zims[@]}"; do
    kiwix-manage "$LIBRARY_TMP" add "$zim"
  done
  mv "$LIBRARY_TMP" "$LIBRARY_XML"
  echo "[✓] Documentos indexados com sucesso."
else
  echo "[!] Nenhum arquivo .zim encontrado em $ZIM_PATH."
  exit 1
fi

echo "[+] Iniciando servidor Kiwix em http://127.0.0.1:$PORT..."
if [ -f "$LIBRARY_DIR/index.html" ]; then
  kiwix-serve --port="$PORT" -c "$LIBRARY_DIR/index.html" --library "$LIBRARY_XML" --daemon
else
  kiwix-serve --port="$PORT" --library "$LIBRARY_XML" --daemon
fi

echo "[✓] Kiwix executando em segundo plano: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Kw"
```

### 5. Lançador do Servidor UI Python (`Py`)
```bash
cat << 'EOF' > "$PREFIX/bin/Py"
#!/data/data/com.termux/files/usr/bin/bash

PORT=8081
SERVER_PY="$HOME/mi_ui_python/server.py"

if [ ! -f "$SERVER_PY" ]; then
  echo "[!] Erro: Arquivo não encontrado: $SERVER_PY"
  exit 1
fi

pkill -TERM -f "mi_ui_python/server.py" 2>/dev/null || true
command -v fuser >/dev/null 2>&1 && fuser -k "$PORT/tcp" 2>/dev/null || true

echo "[+] Iniciando servidor local Python em http://localhost:$PORT..."
python3 "$SERVER_PY"
EOF
chmod +x "$PREFIX/bin/Py"
```

### 6. Lançador de Sessão de Repositórios RepoView (`Rp`)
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
  echo "[!] Diretório não encontrado: $REPOS_DIR"
  exit 1
fi

repos=("$REPOS_DIR"/*/)

if [ ${#repos[@]} -eq 0 ]; then
  echo "[!] Nenhum repositório encontrado em $REPOS_DIR"
  exit 1
fi

echo "[+] Iniciando servidor RepoView na porta $PORT (${#repos[@]} repositórios)..."
repoview --repo "${repos[0]}" --port "$PORT" > /dev/null 2>&1 &
SERVER_PID=$!
sleep 2

if ! kill -0 "$SERVER_PID" 2>/dev/null; then
  echo "[!] Falha ao iniciar o RepoView na porta $PORT."
  exit 1
fi

for repo in "${repos[@]:1}"; do
  repoview --repo "$repo" --port "$PORT" > /dev/null 2>&1
done

echo "[✓] Todos os repositórios indexados. Sessão pronta em: http://localhost:$PORT"
EOF
chmod +x "$PREFIX/bin/Rp"
```

### 7. Script de Encerramento Limpo (`off`)
```bash
cat << 'EOF' > "$PREFIX/bin/off"
#!/data/data/com.termux/files/usr/bin/bash

termux-wake-unlock
export TMPDIR=/data/data/com.termux/files/usr/tmp

echo "Encerrando estação de desenvolvimento..."

# 1. Matar ambiente XFCE e Compositor
killall -9 xfce4-session startxfce4 xfwm4 xfdesktop xfce4-panel picom 2>/dev/null
pkill -9 -f picom 2>/dev/null

# 2. Encerrar servidores gráficos (VNC, X11 e VirGL)
vncserver -kill :1 >/dev/null 2>&1
pkill -9 Xvnc 2>/dev/null
am force-stop com.termux.x11 2>/dev/null
pkill -9 -f termux-x11 2>/dev/null
pkill -9 -f virgl 2>/dev/null

# 3. Encerrar daemons de suporte e servidores locais
killall -9 dbus-daemon 2>/dev/null
pulseaudio --kill 2>/dev/null
pkill -9 -f "kiwix-serve" 2>/dev/null
pkill -9 -f "mi_ui_python/server.py" 2>/dev/null
pkill -9 -f "repoview" 2>/dev/null

# 4. Liberar portas de rede
command -v fuser >/dev/null 2>&1 && fuser -k 8080/tcp 8081/tcp 8082/tcp 2>/dev/null

# 5. Limpeza de temporários e cache
rm -rf "$TMPDIR"/.X11-unix/X* "$TMPDIR"/dbus-* "$TMPDIR"/pulse-* "$TMPDIR"/.virgl_test*
rm -rf "$HOME"/.vnc/*.pid "$HOME"/.vnc/*.log "$HOME"/.cache/sessions/*

echo "[✓] Tudo encerrado e limpo. Memória RAM liberada."
EOF
chmod +x "$PREFIX/bin/off"
```

### 8. Script de Limpeza Profunda do Sistema (`clean`)
```bash
cat << 'EOF' > "$PREFIX/bin/clean"
#!/data/data/com.termux/files/usr/bin/bash

export TMPDIR="${TMPDIR:-$PREFIX/tmp}"
echo "Iniciando limpeza profunda da Systemic Flow..."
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
Este projeto é distribuído sob a licença **MIT**. Desenvolvido pela **Systemic Flow**.