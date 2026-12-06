<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/banner-escuro.svg">
  <img alt="Thinwork start: scripts de preparação para Ubuntu 24.04 LTS" src="docs/img/banner-claro.svg" width="100%">
</picture>

<p align="center">
  <b>Scripts para deixar um Ubuntu 24.04 LTS pronto para trabalhar.</b><br>
  Ferramentas de terminal, locale pt-BR, fuso de São Paulo, shell moderno e agendadores, com um comando.
</p>

<p align="center">
  <a href="#scripts"><img alt="Ver scripts" src="https://img.shields.io/badge/Ver_scripts-0f766e?style=for-the-badge"></a>
  <a href="mailto:ti@thinwork.com.br?subject=Ambiente%20Linux"><img alt="Falar com a Thinwork" src="https://img.shields.io/badge/Falar_com_a_Thinwork-57606a?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="#scripts">Scripts</a> ·
  <a href="#instalação">Instalação</a> ·
  <a href="#o-que-cada-script-faz">O que cada script faz</a> ·
  <a href="#segurança-básica-para-uma-vps">Segurança</a> ·
  <a href="#contribua">Contribua</a>
</p>

<p align="center">
  <img alt="Ubuntu 24.04 LTS" src="https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?logo=ubuntu&logoColor=white">
  <img alt="Bash" src="https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white">
  <a href="LICENSE"><img alt="Licença Apache-2.0" src="https://img.shields.io/badge/licen%C3%A7a-Apache--2.0-blue"></a>
</p>

> [!WARNING]
> **Para servidores internos.** Os scripts preparam o ambiente, mas não fazem o *hardening* completo de uma máquina exposta à internet. Para isso, veja [Segurança básica para uma VPS](#segurança-básica-para-uma-vps) ou [fale com a Thinwork](mailto:ti@thinwork.com.br).

## Scripts

| Script | Para quê | Executar como |
|---|---|---|
| [`ubuntu.sh`](ubuntu.sh) | Estação ou servidor de desenvolvimento: ferramentas de terminal, locale pt-BR, fuso, prompt e utilitários Docker. | `sudo` |
| [`vpsubuntu24.sh`](vpsubuntu24.sh) | VPS que vai receber o **aaPanel** com servidor de e-mail: limpa conflitos, ajusta kernel e firewall. | `sudo` |
| [`setup-zsh.sh`](setup-zsh.sh) | Zsh + Oh My Zsh + Powerlevel10k + plugins. Idempotente. | seu usuário (sem `sudo`) |
| [`jobstart.sh`](jobstart.sh) | Agendadores em `/etc/cron.*` (de 1 minuto a mensal e por dia da semana). | `sudo` |

## Instalação

Antes de qualquer `curl | bash`, **leia o script**. Baixe, revise e só então execute:

```bash
curl -fsSLO https://raw.githubusercontent.com/thinwrok/start/main/ubuntu.sh
less ubuntu.sh
sudo bash ubuntu.sh
```

Execução direta, depois de revisar:

```bash
# Ferramentas de desenvolvimento
curl -fsSL https://raw.githubusercontent.com/thinwrok/start/main/ubuntu.sh | sudo bash

# VPS para aaPanel (sem instalar o painel)
curl -fsSL https://raw.githubusercontent.com/thinwrok/start/main/vpsubuntu24.sh | sudo bash

# VPS para aaPanel, já instalando o painel
curl -fsSL https://raw.githubusercontent.com/thinwrok/start/main/vpsubuntu24.sh | sudo bash -s -- --install-aapanel

# Zsh com Powerlevel10k (no seu usuário)
curl -fsSL https://raw.githubusercontent.com/thinwrok/start/main/setup-zsh.sh | bash

# Agendadores cron
curl -fsSL https://raw.githubusercontent.com/thinwrok/start/main/jobstart.sh | sudo bash
```

## O que cada script faz

### `ubuntu.sh`: ambiente de desenvolvimento

- Atualiza o sistema e instala as ferramentas abaixo.
- Configura locale `pt_BR.UTF-8` e fuso `America/Sao_Paulo`.
- Ajusta o prompt colorido e `ls` com cores no `~/.bashrc`.
- Cria regras no UFW para 22, 80, 443, 3000 e 8080 (não liga o firewall).
- Instala [lazydocker](https://github.com/jesseduffield/lazydocker) e [ctop](https://github.com/bcicen/ctop) e abre o [oxker](https://github.com/mrjackwills/oxker) (esses três exigem Docker instalado).

| Categoria | Pacotes |
|---|---|
| Editores | `nano`, `tilde` |
| Monitoramento | `htop`, `btop`, `glances`, `ncdu` |
| Arquivos e sessões | `mc`, `lfm`, `tmux`, `fish`, `tar`, `zip`/`unzip`, `rsync` |
| Rede | `curl`, `wget`, `iputils-ping`, `tcpdump`, `openssl`, `swaks` |
| Utilitários | `git`, `jq`, `dialog`, `rpm`, `cpu-checker`, `apt-utils`, `apache2-utils` |

### `vpsubuntu24.sh`: VPS para aaPanel e e-mail

> [!CAUTION]
> Este script **remove** Apache, Nginx, MySQL/MariaDB, PHP, Postfix, Exim, Sendmail e Dovecot instalados pelo sistema e **reinicia o UFW** com regras novas. Use em uma VPS recém-criada, nunca em um servidor que já está em uso.

- Confere se é Ubuntu, se roda como root e avisa se há menos de 1 GB de RAM ou 10 GB de disco.
- Atualiza o sistema, remove os conflitos acima e instala utilitários, `ufw`, `fail2ban` e `unattended-upgrades`.
- Configura locale pt-BR, fuso de São Paulo, ajustes de kernel (`sysctl`) e limites de arquivos abertos.
- Liga o firewall com entrada bloqueada por padrão e libera: SSH (22 e a porta configurada no `sshd`, se for outra), HTTP/HTTPS (80/443), aaPanel (8888), FTP (21 e 39000-40000) e e-mail (25, 465, 587, 110, 995, 143, 993).
- Testa a saída pela porta 25 (muitos provedores bloqueiam) e confere o hostname (FQDN), importantes para o servidor de e-mail.
- Grava o log em `/var/log/vpsubuntu24.log`.
- Com `--install-aapanel`, baixa e executa o instalador oficial do aaPanel.

### `setup-zsh.sh`: shell moderno

Instala Zsh, Oh My Zsh e o tema Powerlevel10k, com os plugins `git`, `docker`, `docker-compose`, `sudo`, `history`, `zsh-autosuggestions`, `zsh-syntax-highlighting` e `zsh-completions`, e define o Zsh como shell padrão. Pode ser executado mais de uma vez. Não rode como root.

### `jobstart.sh`: agendadores cron

Cria as pastas `/etc/cron.1min`, `cron.5min`, `cron.10min`, `cron.15min`, `cron.30min`, `cron.hourly`, `cron.daily`, `cron.weekly`, `cron.monthly` e uma por dia da semana. Coloque um script executável na pasta e ele roda no intervalo dela.

> [!WARNING]
> O script **substitui o `/etc/crontab` inteiro**. Se você já tem entradas nele, faça uma cópia antes (`sudo cp /etc/crontab /etc/crontab.bak`).

## Segurança básica para uma VPS

Passos mínimos para uma máquina com acesso remoto liberado. Troque `SEU_USUARIO` e `IP_DO_SERVIDOR` pelos seus valores.

**1. Usuário administrador e chave SSH**

```bash
# No servidor (como root)
apt update && apt upgrade -y
adduser SEU_USUARIO
usermod -aG sudo SEU_USUARIO

# Na sua máquina
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"
ssh-copy-id -i ~/.ssh/id_ed25519.pub SEU_USUARIO@IP_DO_SERVIDOR
ssh SEU_USUARIO@IP_DO_SERVIDOR
```

**2. SSH sem senha e sem root** (em `/etc/ssh/sshd_config`)

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

```bash
sudo systemctl restart ssh   # teste o login com chave em outra janela antes de fechar a atual
```

**3. Firewall, Fail2Ban e atualizações automáticas**

```bash
sudo apt install -y ufw fail2ban unattended-upgrades
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo systemctl enable --now fail2ban
sudo dpkg-reconfigure unattended-upgrades
```

Acompanhe tentativas de acesso com `sudo tail -f /var/log/auth.log`.

## Contribua

Melhorias, correções e novos scripts são bem-vindos. Leia o [guia de contribuição](https://github.com/thinwrok/.github/blob/main/CONTRIBUTING.md). Vulnerabilidades seguem a [política de segurança](https://github.com/thinwrok/.github/blob/main/SECURITY.md), nunca por *issue* pública.

Quem contribui aparece em [Contributors](https://github.com/thinwrok/start/graphs/contributors).

## Licença

[Apache-2.0](LICENSE).

## Sobre a Thinwork

A [Thinwork](https://thinwork.com.br) faz engenharia de software desde 2007, em São Paulo: DevOps, consultoria e desenvolvimento, com os produtos [dbSlice](https://dbslice.net), [gateTK](https://gatetk.com) e [ZeroDLQ](https://zerodlq.com). Precisa montar um ambiente? Escreva para [ti@thinwork.com.br](mailto:ti@thinwork.com.br).
