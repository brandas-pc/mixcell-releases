# Mixcell OS — Official Releases & Auto-Update Channel

[![Latest Release](https://img.shields.io/github/v/release/brandas-pc/mixcell-releases?label=release&color=dc2626)](https://github.com/brandas-pc/mixcell-releases/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/brandas-pc/mixcell-releases/total?label=downloads&color=2563eb)](https://github.com/brandas-pc/mixcell-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6.svg)](https://github.com/brandas-pc/mixcell-releases/releases/latest)
[![Updates](https://img.shields.io/badge/updates-electron--updater-47848F.svg)](#how-automatic-updates-work)
[![Storage](https://img.shields.io/badge/storage-SQLite%20Local--First-003B57.svg)](#data-persistence--backups)

> **Language / Idioma:** [English (EN)](#english-documentation) | [Português (PT-BR)](#documentação-em-português-pt-br)

---

## English Documentation

This repository is the **official public distribution and auto-update channel** for **Mixcell OS** — a local-first, offline desktop application for managing technical assistance **Service Orders (O.S.)**, customer records, partial payments & refunds, period financial reports, and two-copy A4 printing.

> **Note:** This repository hosts **compiled release binaries and update manifests only**. Application source code is maintained in a separate private repository and compiled reproducibly via GitHub Actions.

### Download Latest Version

Go to **[GitHub Releases (Latest)](https://github.com/brandas-pc/mixcell-releases/releases/latest)** and choose the package that fits your setup:

| Artifact | Audience | Auto-Update | Description |
| :--- | :--- | :---: | :--- |
| **`Mixcell-OS-Setup-<version>.exe`** | **Recommended (Store Counter PC)** | **Yes** | Per-user Windows NSIS installer. Creates Desktop & Start Menu shortcuts and receives automatic in-app updates. |
| **`Mixcell-OS-Portable-<version>.exe`** | Testing / USB / Ad-hoc | No | Zero-install standalone executable. Runs directly without modifying shortcuts or Windows installer registry. |
| **`latest.yml`** | `electron-updater` | — | Release metadata and SHA-512 checksums consumed automatically by installed clients. |
| **`Mixcell-OS-Setup-<version>.exe.blockmap`** | `electron-updater` | — | Differential update map enabling faster incremental downloads between versions. |

### How Automatic Updates Work

Starting from **`v2.2.0`**, installations performed with **`Mixcell-OS-Setup-*.exe`** check this repository automatically whenever the computer has internet access.

```mermaid
flowchart LR
    CI["GitHub Actions CI<br/>(Windows x64 Build)"] -->|"Publishes .exe, .blockmap<br/>& latest.yml"| REL["brandas-pc/mixcell-releases<br/>(Public Releases)"]
    APP["Mixcell OS Desktop<br/>(Installed via Setup.exe)"] -->|"Silent check on startup<br/>or via Settings"| REL
    REL -->|"SHA-512 verified<br/>differential download"| APP
    APP -->|"Hot SQLite Backup"| BK["AppData / Mixcell OS / backups<br/>mixcell-pre-update-*.sqlite"]
    APP -->|"Per-user install<br/>& auto-relaunch"| NEW["Updated Mixcell OS<br/>(Data preserved)"]
```

1. **Silent Detection:** 4 seconds after launch (or manually under **Configurações → Atualizações do Aplicativo**), the app queries `latest.yml`.
2. **In-App Download:** When a newer version is available, a banner appears at the top of the interface with a **Download** button and live progress bar.
3. **Preventive Backup:** Before applying the update, the app automatically writes a consistent SQLite snapshot to `%APPDATA%\Mixcell OS\backups\`.
4. **Zero-Admin Install:** Because the installer is scoped per user (`perMachine: false`), updates apply cleanly without UAC administrator prompts and reopen the app automatically.

### First-Time Windows Installation

1. Download **`Mixcell-OS-Setup-<version>.exe`** from the **[Latest Release](https://github.com/brandas-pc/mixcell-releases/releases/latest)**.
2. Run the installer. *(If Windows SmartScreen shows a warning because the binary is not EV code-signed, click **More info → Run anyway**.)*
3. Launch **Mixcell OS** from the Desktop or Start Menu shortcut.

### Data Persistence & Backups

- **Primary Database:** `%APPDATA%\Mixcell OS\mixcell.sqlite` (preserved intact across every upgrade).
- **Automatic Pre-Update Backups:** `%APPDATA%\Mixcell OS\backups\`.
- **Manual Backup:** Available anytime inside the app under **Configurações → Baixar Backup Agora**.
- **Admin Area Lock:** The **Relatórios** and **Configurações** tabs are protected by an Admin PIN (default initial PIN: `1234`). Changing the PIN generates an offline recovery code (`MIX-XXXX-XXXX`). If both are lost, close the app and run `"Mixcell OS.exe" --reset-admin-pin`.

### Integrity Verification (SHA-512)

Every release publishes its SHA-512 hash inside [`latest.yml`](https://github.com/brandas-pc/mixcell-releases/releases/latest/download/latest.yml). To verify an installer manually on Windows PowerShell:

```powershell
# Compare the Base64 SHA-512 digest against the sha512 field in latest.yml
$hash = (Get-FileHash .\Mixcell-OS-Setup-2.2.0.exe -Algorithm SHA512).Hash
$bytes = for ($i = 0; $i -lt $hash.Length; $i += 2) { [Convert]::ToByte($hash.Substring($i, 2), 16) }
[Convert]::ToBase64String($bytes)
```

---

## Documentação em Português (PT-BR)

Este repositório é o **canal público oficial de downloads e atualizações automáticas** do **Mixcell OS** — sistema desktop *local-first* e 100% offline para gestão de **Ordens de Serviço (O.S.)**, clientes, pagamentos parciais e estornos, relatórios financeiros por período e impressão A4 em 2 vias.

> **Observação:** Este repositório publica **apenas os instaladores compilados e os metadados de atualização**. O código-fonte da aplicação permanece em repositório privado e é compilado automaticamente via GitHub Actions.

### Baixar a Versão Mais Recente

Acesse **[Releases no GitHub (Última Versão)](https://github.com/brandas-pc/mixcell-releases/releases/latest)** e escolha o arquivo ideal:

| Arquivo | Indicação | Auto-Update | Descrição |
| :--- | :--- | :---: | :--- |
| **`Mixcell-OS-Setup-<versão>.exe`** | **Recomendado (Computador da Loja)** | **Sim** | Instalador padrão do Windows. Cria atalho na Área de Trabalho e atualiza automaticamente dentro do app. |
| **`Mixcell-OS-Portable-<versão>.exe`** | Testes / Uso avulso | Não | Executável portátil sem instalação (não recebe atualizações automáticas). |
| **`latest.yml`** | Uso interno do app | — | Manifesto com a versão mais recente e hash SHA-512 de verificação. |
| **`Mixcell-OS-Setup-<versão>.exe.blockmap`** | Uso interno do app | — | Mapa de blocos para downloads diferenciais mais rápidos entre versões. |

### Como Instalar no Windows (1ª Vez)

1. Baixe o **`Mixcell-OS-Setup-<versão>.exe`** na página de **[Releases](https://github.com/brandas-pc/mixcell-releases/releases/latest)**.
2. Execute o instalador. *(Na primeira execução, se o Windows SmartScreen exibir aviso por não haver certificado digital pago, clique em **Mais informações → Executar assim mesmo**.)*
3. Abra o **Mixcell OS** pelo atalho criado na Área de Trabalho ou Menu Iniciar.

### Como Funcionam as Atualizações Automáticas

A partir da versão **`v2.2.0`** (usando o instalador `Setup`), não é mais necessário baixar novos arquivos manualmente:

1. **Aviso automático:** Ao abrir o programa com internet, ele verifica silenciosamente se há versão nova (também é possível checar em **Configurações → Atualizações do Aplicativo**).
2. **Download dentro do app:** Quando houver novidade, aparece uma barra no topo da tela com o botão **Baixar atualização** e acompanhamento do progresso.
3. **Backup preventivo automático:** Ao clicar em **Reiniciar e atualizar**, o sistema salva automaticamente uma cópia de segurança do banco de dados em `%APPDATA%\Mixcell OS\backups\` antes de aplicar a atualização.
4. **Atualização transparente:** O programa fecha, aplica a nova versão mantendo todos os seus dados intactos e reabre pronto para uso.

### Onde Ficam Salvos os Dados e Backups

- **Banco de dados principal:** `%APPDATA%\Mixcell OS\mixcell.sqlite` (preservado entre todas as atualizações).
- **Backups automáticos pré-atualização:** `%APPDATA%\Mixcell OS\backups\`.
- **Backup manual:** Acesse **Configurações → Baixar Backup Agora** para salvar uma cópia `.sqlite` em qualquer pasta ou pen drive.
- **Senha do Administrador:** As abas **Relatórios** e **Configurações** são protegidas por senha (padrão inicial: `1234`). Ao alterá-la em **Configurações**, o sistema gera um código de recuperação offline (`MIX-XXXX-XXXX`). Caso perca ambos, feche o aplicativo e execute `"Mixcell OS.exe" --reset-admin-pin` para restaurar a senha padrão `1234`.
