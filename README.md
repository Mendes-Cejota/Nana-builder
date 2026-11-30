<div align="center">

# 🪻 Nanã Builder

**Converta pacotes `.deb` e `.rpm` em AppImage num único arquivo, pronto para qualquer distribuição Linux.**

Conversão automática, dependências resolvidas, atalhos no menu e atualizações sem dor de cabeça.

<br>

[![BAIXAR](https://img.shields.io/badge/BAIXAR-APPIMAGE-6d28d9?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/Mendes-Cejota/nana-builder/releases)
[![GITHUB](https://img.shields.io/badge/REPO-MENDES--CEJOTA-1e1b4b?style=for-the-badge&logo=github&logoColor=c4b5fd)](https://github.com/Mendes-Cejota/nana-builder)

</div>

---

## 🎯 Por que ele existe

Muitos programas para Linux (como Discord e clientes de ChatGPT) só são distribuídos em `.deb` ou `.rpm`. Quem usa distros como **Solus**, Arch ou Void acaba ficando sem um caminho simples para instalar esses apps.

O **AppImage** resolve isso com um arquivo único, sem exigir instalação de sistema nem senha de root. Fazer isso manualmente—caçando `.so`, montando estrutura, ajustando `.desktop` e repetindo tudo a cada versão nova—é trabalhoso. O **Nanã Builder** automatiza esse fluxo do início ao fim.

---

## ✨ Recursos

| Recurso | O que faz |
|---|---|
| 🖱️ **Arrastar e soltar** | Solte arquivos `.deb` e `.rpm` direto na janela ou escolha pelo seletor |
| 📦 **Dependências automáticas** | Baixa e resolve dependências com base no **Ubuntu 22.04** |
| 🎛️ **Três escolhas ao finalizar** | **Instalar** (`~/.nana-apps` + menu + ícone), **Salvar…** (pasta escolhida sem cópias) ou **Cancelar** |
| 🔄 **Atualizações automáticas** | Verifica novas versões na origem, reconverte e substitui no mesmo local sem duplicar |
| 🧩 **Meus apps** | Gerencie apps instalados: abrir, atualizar e desinstalar (com opção de limpar dados) |
| 📚 **Apps convertidos** | Histórico completo do que já foi gerado, instalado ou salvo |
| 🧹 **Desinstalar o Nanã** | Remove o programa e os arquivos criados, exibindo cada pasta antes de apagar |
| 💬 **Frases na tela** | Frases exibidas na tela inicial e durante o processo de conversão |
| 🎨 **Visual escuro temático** | Interface escura inspirada nas cores do ícone: preto, lilás, roxo e dourado |
| 💻 **Suporte a terminal** | Execute conversões e checagens diretamente via CLI |

---

## ⚙️ Como funciona

A conversão acontece em **5 etapas** acompanhadas por barra de progresso na tela, **sem tocar no gerenciador de pacotes do sistema** (`eopkg`, `apt`, `dnf`) e **sem pedir senha**:

1. **Abrindo o pacote.** Lê `.deb` e `.rpm` em Python puro (sem depender de `dpkg` ou `rpm`), extraindo nome, versão, descrição e dependências declaradas.
2. **Resolvendo dependências.** Busca dependências no **Ubuntu 22.04** (para manter compatibilidade com distros de 2022 em diante), inspeciona binários **ELF** em busca de bibliotecas `.so` faltantes e ignora o que já pertence à base do sistema (como `glibc`, drivers OpenGL, X11/Wayland, áudio, GTK e GLib).
3. **Montando a estrutura do AppImage.** Gera o `AppRun`, cria o arquivo `.desktop`, seleciona o ícone de maior resolução e aplica ajustes específicos quando o pacote é **Electron** (como Discord, Obsidian e VS Code).
4. **Verificando bibliotecas.** Confere se restou alguma dependência ausente e informa o que foi encontrado.
5. **Gerando o AppImage.** Empacota o resultado final usando o `appimagetool` já incluído no Nanã Builder.

---

## 🔄 Como as atualizações funcionam

Programas convertidos nem sempre têm auto-atualizador próprio. O Nanã Builder registra a origem de cada app e consulta essa fonte periodicamente:

| Fonte | Exemplo | Como é identificada |
|---|---|---|
| 🔗 **Link direto** | Discord | Catálogo de apps com URL fixa da versão mais recente |
| 🐙 **GitHub Releases** | Clientes de ChatGPT, Obsidian | A partir do campo *Homepage* do pacote |
| 📥 **Repositório APT** | Apps que declaram repositório próprio | Pelo endereço de repositório presente no pacote |

Se a fonte não for detectada automaticamente, basta definir manualmente em **⋯ → Fonte de atualização…**. Quando há nova versão, o arquivo no destino (`~/.nana-apps` ou pasta escolhida) é substituído diretamente.

---

## 📥 Como usar

1. Baixe `Nana-Builder-x86_64.AppImage` na aba [Releases](https://github.com/Mendes-Cejota/nana-builder/releases)
2. Clique com o botão direito → **Propriedades** → marque **Permitir execução como programa**
3. Abra o app, arraste um `.deb` ou `.rpm` e escolha **Instalar**, **Salvar…** ou **Cancelar** 🚀

### 📌 Integração com o menu (recomendado)

Ao usar **Instalar** no Nanã Builder, o app já vai para `~/.nana-apps` com atalho e ícone no menu. Se preferir gerenciar AppImages manualmente com o [Gear Lever](https://github.com/mijorus/gearlever), você pode salvar na pasta de sua escolha e integrá-los por lá.

---

## 🛠️ Tecnologias e estrutura

**Tecnologias**
- **Python 3** para a lógica e processamento de pacotes
- **GTK4 + libadwaita** para a interface gráfica
- **appimagetool** embarcado para empacotamento
- **Repositório Ubuntu 22.04** para resolução de dependências

**Estrutura do código**

| Caminho | Função |
|---|---|
| `nana/pkg.py` | Leitura e extração de pacotes `.deb` e `.rpm` |
| `nana/elf.py` | Análise de dependências dinâmicas (`.so`) em binários ELF |
| `nana/deps.py` | Resolução de dependências do Ubuntu 22.04 e filtros do sistema |
| `nana/builder.py` | Montagem do AppDir e geração do `.AppImage` |
| `nana/updates.py` | Detecção de fontes, verificação e aplicação de atualizações |
| `nana/library.py` | Controle de apps instalados e convertidos |
| `nana/integration.py` | Atalhos de menu, ícones, notificações e rotina de remoção |
| `nana/settings.py` | Persistência das configurações do usuário |
| `nana/ui/` | Janelas, componentes GTK4/libadwaita e tema escuro |
| `data/` | Ícone, imagens e frases do projeto |
| `build/build-appimage.sh` | Script de empacotamento do próprio Nanã Builder |

---

## 📂 Onde ficam os arquivos

| Caminho | Conteúdo |
|---|---|
| `~/.nana-apps` | Apps **instalados** (pasta oculta: use `Ctrl+H` no gerenciador de arquivos) |
| Pasta escolhida | Apps **salvos** avulsos |
| `~/.local/share/nana-builder` | Biblioteca de apps e ferramentas auxiliares |
| `~/.cache/nana-builder` | Pacotes baixados e índices de cache (pode ser limpo sem perder apps) |
| `~/.config/nana-builder` | Arquivos de configuração |

---

## 🖥️ Requisitos

O Nanã Builder utiliza Python e GTK4/libadwaita disponíveis na maioria das distros com ambiente GNOME/GTK. Caso falte algum pacote, o próprio app indica o que instalar:

| Distribuição | Comando |
|---|---|
| **Solus** | `sudo eopkg it python-gobject libgtk-4 libadwaita zstd` |
| **Ubuntu / Debian** | `sudo apt install python3-gi gir1.2-gtk-4.0 gir1.2-adw-1 zstd` |
| **Fedora** | `sudo dnf install python3-gobject gtk4 libadwaita zstd` |
| **Arch Linux** | `sudo pacman -S python-gobject gtk4 libadwaita zstd` |

---

## ⌨️ Uso pelo terminal

```bash
./Nana-Builder-x86_64.AppImage                                   # abre a interface gráfica
./Nana-Builder-x86_64.AppImage --convert app.deb --install       # converte e instala
./Nana-Builder-x86_64.AppImage --convert app.deb --save ~/Apps   # converte e salva na pasta
./Nana-Builder-x86_64.AppImage --check-updates                   # verifica atualizações
