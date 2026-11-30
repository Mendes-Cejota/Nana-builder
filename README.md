<div align="center">

# 🪻 Nanã Builder

**Converta pacotes `.deb` e `.rpm` em AppImage num único arquivo, pronto para qualquer distribuição Linux.**

Conversão automática, dependências resolvidas, atalhos no menu e atualizações sem criar cópias.

<br>

[![BAIXAR](https://img.shields.io/badge/BAIXAR-APPIMAGE-6d28d9?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/Mendes-Cejota/nana-builder/releases)
[![GITHUB](https://img.shields.io/badge/REPO-MENDES--CEJOTA-1e1b4b?style=for-the-badge&logo=github&logoColor=c4b5fd)](https://github.com/Mendes-Cejota/nana-builder)

</div>

---

## 🎯 Por que ele existe

Muitos programas para Linux (como Discord e clientes de ChatGPT) só são distribuídos em `.deb` (Debian, Ubuntu, Mint) ou `.rpm` (Fedora, openSUSE). Quem usa outras distros, como **Solus**, Arch ou Void, fica sem um jeito simples de instalar.

O **AppImage** resolve isso: um arquivo único, que não precisa de instalação nem de senha de administrador e roda em qualquer distro. Mas transformar um `.deb` em AppImage na mão dá trabalho: é preciso descobrir as bibliotecas que faltam, montar a estrutura, criar o atalho e repetir tudo a cada atualização. O **Nanã Builder** faz isso sozinho.

---

## ✨ Recursos

| Recurso | O que faz |
|---|---|
| 🖱️ **Arrastar e soltar** | Solte arquivos `.deb` e `.rpm` direto na janela ou escolha pelo botão |
| 📦 **Dependências automáticas** | Baixa e resolve dependências diretamente do repositório do **Ubuntu 22.04** |
| 🎛️ **Três opções ao finalizar** | **Instalar** (`~/.nana-apps` + menu + ícone), **Salvar…** (pasta escolhida sem cópias) ou **Cancelar** |
| 🔄 **Atualizações automáticas** | Baixa a nova versão, reconverte e substitui o arquivo antigo sem criar cópias |
| 🧩 **Meus apps** | Gerencie apps instalados: abrir, atualizar e desinstalar (com opção de apagar dados) |
| 📚 **Apps convertidos** | Lista tudo o que o Nanã já gerou, instalado ou só salvo |
| 📌 **Auto-instalação do Nanã** | Ao abrir o AppImage baixado, um botão instala o próprio Nanã no menu (e some depois) |
| 🧹 **Desinstalar o Nanã** | Remove o Nanã e tudo o que ele criou, mostrando antes cada pasta que será apagada |
| 💬 **Frases na tela** | Frases que vão passando na tela inicial e durante a conversão |
| 🎨 **Visual escuro temático** | Interface escura nas cores do ícone: preto, lilás, roxo e dourado |
| 💻 **Suporte a terminal** | Execute conversões e verificações via CLI |

---

## ⚙️ Como funciona

A conversão acontece numa **pasta temporária** em **5 etapas** com barra de progresso na tela. Nada é instalado no sistema antes da sua escolha, sem usar `eopkg`, `apt` nem `dnf`, e **sem pedir senha**:

1. **Abrindo o pacote.** O `.deb` ou `.rpm` é aberto em Python puro, sem `dpkg` nem `rpm`, lendo nome, versão, descrição e dependências em qualquer distro.
2. **Resolvendo dependências.** Baixa as dependências declaradas do **Ubuntu 22.04** (garantindo compatibilidade com distros de 2022 em diante), examina binários **ELF** para achar bibliotecas `.so` faltantes no índice oficial do Ubuntu (ou no sistema, em último caso) e deixa de fora o que toda distro já tem (`glibc`, OpenGL, X11/Wayland, áudio, GTK e GLib).
3. **Montando a estrutura do AppImage.** Cria o lançador (`AppRun`), o atalho (`.desktop`), escolhe o ícone de maior resolução e aplica ajustes específicos em apps **Electron** (Discord, Obsidian, VS Code).
4. **Verificando bibliotecas.** Confere se ficou faltando alguma biblioteca e avisa quais.
5. **Gerando o AppImage.** Gera o arquivo final com o `appimagetool`, que já vem embutido no Nanã.

---

## 🔄 Como as atualizações funcionam

Programas convertidos não trazem um sistema de atualização próprio. O Nanã guarda de onde cada app veio e consulta essa fonte de tempos em tempos:

| Fonte | Exemplo | Como o Nanã descobre |
|---|---|---|
| 🔗 **Link direto** | Discord | Lista de apps conhecidos com link fixo para a última versão |
| 🐙 **GitHub Releases** | Clientes de ChatGPT, Obsidian | Pelo campo *Homepage* do pacote |
| 📥 **Repositório APT** | Apps com repositório próprio | Pelo endereço do repositório que vem dentro do pacote |

Se não encontrar a fonte sozinho, basta colar o link em **⋯ → Fonte de atualização…**. Quando sai uma versão nova, o Nanã baixa, converte de novo e **substitui o arquivo no mesmo lugar** (`~/.nana-apps` ou pasta onde você salvou).

---

## 🖥️ Funciona em qualquer ambiente gráfico

O Nanã é feito em GTK4, mas **não depende do GNOME**. Ele roda no **GNOME, KDE Plasma, Budgie, XFCE, Cinnamon, MATE, Hyprland, Sway, i3** e outros, tanto no **Wayland** quanto no **X11**, mantendo sempre o mesmo visual escuro nas cores do Nanã.

Os AppImages gerados por ele também funcionam em qualquer ambiente gráfico.

---

## 📥 Instalação

1. Baixe o `Nana-Builder-x86_64.AppImage` na aba [Releases](https://github.com/Mendes-Cejota/nana-builder/releases).
2. Dê permissão de execução e abra:
   ```bash
   chmod +x Nana-Builder-x86_64.AppImage
   ./Nana-Builder-x86_64.AppImage
