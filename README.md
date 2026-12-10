<h1 align="center">Auto Script VPN Service Installer</h1>
<h3 align="center">SSH · OpenVPN · XRAY — managed from a Telegram Bot</h3>

<p align="center">
  <a href="https://github.com/WYCLIFF001/bugsleuth-vpn/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/WYCLIFF001/bugsleuth-vpn?label=Release&color=blue"></a>
  <a href="https://github.com/WYCLIFF001/bugsleuth-vpn/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/WYCLIFF001/bugsleuth-vpn/total?label=Downloads&color=blue"></a>
  <img alt="Systemd required" src="https://img.shields.io/badge/Systemd-Required-green.svg">
  <img alt="License MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg">
  <img alt="IPv4" src="https://img.shields.io/badge/IPv4-Supported-brightgreen.svg">
  <img alt="IPv6" src="https://img.shields.io/badge/IPv6-Supported-brightgreen.svg">
</p>

<p align="center">
  <img alt="SSH WebSocket" src="https://img.shields.io/badge/SSH-WebSocket-8020f3?style=for-the-badge">
  <img alt="OpenVPN TCP/UDP" src="https://img.shields.io/badge/OpenVPN-TCP/UDP-20f380?style=for-the-badge">
  <img alt="XRAY VMess" src="https://img.shields.io/badge/XRAY-VMess-f34b20?style=for-the-badge">
  <img alt="XRAY VLESS" src="https://img.shields.io/badge/XRAY-VLESS-f34b20?style=for-the-badge">
  <img alt="XRAY Trojan" src="https://img.shields.io/badge/XRAY-Trojan-f34b20?style=for-the-badge">
</p>

<p align="center"><b>Tap your distro to jump straight to its install steps</b></p>

<p align="center">
  <a href="#debian"><img alt="Debian 10/11/12" src="https://img.shields.io/static/v1?style=for-the-badge&logo=debian&label=Debian&message=10%20%7C%2011%20%7C%2012&color=a80030"></a>
  <a href="#ubuntu"><img alt="Ubuntu 20.04/22.04/24.04" src="https://img.shields.io/static/v1?style=for-the-badge&logo=ubuntu&label=Ubuntu&message=20.04%20%7C%2022.04%20%7C%2024.04&color=e95420"></a>
  <a href="#centos-rocky"><img alt="CentOS Stream / Rocky" src="https://img.shields.io/static/v1?style=for-the-badge&logo=rockylinux&label=CentOS%20%2F%20Rocky&message=8%20%7C%209&color=10b981"></a>
  <a href="#almalinux"><img alt="AlmaLinux 8/9" src="https://img.shields.io/static/v1?style=for-the-badge&logo=almalinux&label=AlmaLinux&message=8%20%7C%209&color=0f4266"></a>
  <a href="#fedora"><img alt="Fedora 38/39/40" src="https://img.shields.io/static/v1?style=for-the-badge&logo=fedora&label=Fedora&message=38%20%7C%2039%20%7C%2040&color=51a2da"></a>
  <a href="#arch"><img alt="Arch / Manjaro" src="https://img.shields.io/static/v1?style=for-the-badge&logo=archlinux&label=Arch%20%2F%20Manjaro&message=rolling&color=1793d1"></a>
  <a href="#opensuse"><img alt="openSUSE" src="https://img.shields.io/static/v1?style=for-the-badge&logo=opensuse&label=openSUSE&message=Leap%2015.x%20%7C%20TW&color=73ba25"></a>
</p>

---

## Table of Contents

1. [Requirements](#requirements)
2. [Cloudflare settings](#cloudflare-settings)
3. [Installation](#installation)
   - [Step 1 — Prepare your distro](#step-1--prepare-your-distro): [Debian](#debian) · [Ubuntu](#ubuntu) · [CentOS / Rocky](#centos-rocky) · [AlmaLinux](#almalinux) · [Fedora](#fedora) · [Arch / Manjaro](#arch) · [openSUSE](#opensuse)
   - [Step 2 — Run the installer](#step-2--run-the-installer)
4. [Services & ports](#services--ports)
5. [Features](#features)
6. [Telegram bot](#telegram-bot)
7. [Updating an existing server](#updating-an-existing-server)
8. [License key already used on another server](#license-key-already-used-on-another-server)
9. [Post-installation](#post-installation)
10. [Uninstalling](#uninstalling)
11. [Maintainers](#maintainers)
12. [Important notes](#important-notes) · [Support](#support)

---

## Requirements

1. A **domain name**
2. A **Telegram bot token** (get one from [@BotFather](https://t.me/botfather))
3. A **VPS with root access**
4. **systemd** support

**IPv4 & IPv6:** dual-stack, IPv4-only and IPv6-only servers are all supported. Services bind to both stacks where available, and Cloudflare DNS can carry both `A` and `AAAA` records for your VPS.

---

## Cloudflare settings

Configure your domain in Cloudflare like this before installing:

| Setting | Value |
|---------|-------|
| SSL/TLS encryption mode | **Full** |
| SSL/TLS Recommender | **OFF** |
| gRPC | **ON** |
| WebSocket | **ON** |
| Always Use HTTPS | **OFF** |
| Under Attack Mode | **OFF** |

**DNS record:** set to **DNS only** (grey cloud) and point it to your VPS IP (`A` and/or `AAAA`).

---

## Installation

Installing is two steps: **prepare your distro** (one command, then reboot), then **run the installer**. The installer always comes from the **latest release**, so these commands never need a version number.

### Step 1 — Prepare your distro

Pick yours (or tap it in the badges at the top). Run the command as **root**, let the server reboot, then go to [Step 2](#step-2--run-the-installer).

| Distro | Versions | Jump to |
|--------|----------|---------|
| Debian | 10 Buster · 11 Bullseye · 12 Bookworm | [Debian](#debian) |
| Ubuntu | 20.04 Focal · 22.04 Jammy · 24.04 Noble | [Ubuntu](#ubuntu) |
| CentOS Stream / Rocky Linux | 8 · 9 | [CentOS / Rocky](#centos-rocky) |
| AlmaLinux | 8 · 9 | [AlmaLinux](#almalinux) |
| Fedora | 38 · 39 · 40 | [Fedora](#fedora) |
| Arch Linux / Manjaro | rolling | [Arch / Manjaro](#arch) |
| openSUSE | Leap 15.x · Tumbleweed | [openSUSE](#opensuse) |

<a id="debian"></a>
#### Debian 10 / 11 / 12

```bash
apt update -y && apt install -y wget curl && apt upgrade -y && apt dist-upgrade -y && reboot
```

Next: [Step 2 — Run the installer](#step-2--run-the-installer) · [Back to distro list](#step-1--prepare-your-distro)

<a id="ubuntu"></a>
#### Ubuntu 20.04 / 22.04 / 24.04 LTS

```bash
apt-get update && apt-get install -y wget curl && apt-get upgrade -y && apt dist-upgrade -y && update-grub && reboot
```

Next: [Step 2 — Run the installer](#step-2--run-the-installer) · [Back to distro list](#step-1--prepare-your-distro)

<a id="centos-rocky"></a>
#### CentOS 8 / 9 Stream · Rocky Linux 8 / 9

```bash
dnf install -y wget curl && dnf update -y && dnf upgrade -y && grub2-mkconfig -o /boot/grub2/grub.cfg && reboot
```

Next: [Step 2 — Run the installer](#step-2--run-the-installer) · [Back to distro list](#step-1--prepare-your-distro)

<a id="almalinux"></a>
#### AlmaLinux 8 / 9

```bash
dnf install -y wget curl && dnf update -y && dnf upgrade -y && grub2-mkconfig -o /boot/grub2/grub.cfg && reboot
```

Next: [Step 2 — Run the installer](#step-2--run-the-installer) · [Back to distro list](#step-1--prepare-your-distro)

<a id="fedora"></a>
#### Fedora 38 / 39 / 40

```bash
dnf install -y wget curl && dnf update -y && dnf upgrade -y && grub2-mkconfig -o /boot/grub2/grub.cfg && reboot
```

Next: [Step 2 — Run the installer](#step-2--run-the-installer) · [Back to distro list](#step-1--prepare-your-distro)

<a id="arch"></a>
#### Arch Linux / Manjaro

```bash
pacman -S --noconfirm wget curl && pacman -Syu --noconfirm && grub-mkconfig -o /boot/grub/grub.cfg && reboot
```

Next: [Step 2 — Run the installer](#step-2--run-the-installer) · [Back to distro list](#step-1--prepare-your-distro)

<a id="opensuse"></a>
#### openSUSE Leap 15.x / Tumbleweed

```bash
zypper install -y wget curl && zypper refresh && zypper update -y && zypper dist-upgrade -y && reboot
```

Next: [Step 2 — Run the installer](#step-2--run-the-installer) · [Back to distro list](#step-1--prepare-your-distro)

---

### Step 2 — Run the installer

Log back in as root after the reboot and run this one command. It detects your CPU architecture (`x86_64`, `aarch64`, `armv7`, `i686`, `riscv64`), downloads the matching binary from the **latest release**, and starts it:

```bash
ARCH=$(uname -m); case "$ARCH" in armv7*|armv8l) ARCH=armv7;; arm64) ARCH=aarch64;; i[3-5]86) ARCH=i686;; esac
wget -q "https://github.com/WYCLIFF001/bugsleuth-vpn/releases/latest/download/installer-$ARCH" -O installer && chmod +x installer && ./installer
```

<details>
<summary><b>Prefer to pick the architecture yourself?</b></summary>

<br>

Every link below points at `releases/latest/download/`, which GitHub always redirects to the newest release.

| Architecture | CPU | Command |
|--------------|-----|---------|
| `x86_64` | 64-bit Intel / AMD | `wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/latest/download/installer-x86_64 -O installer && chmod +x installer && ./installer` |
| `aarch64` | 64-bit ARM | `wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/latest/download/installer-aarch64 -O installer && chmod +x installer && ./installer` |
| `armv7` | 32-bit ARM | `wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/latest/download/installer-armv7 -O installer && chmod +x installer && ./installer` |
| `i686` | 32-bit Intel / AMD | `wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/latest/download/installer-i686 -O installer && chmod +x installer && ./installer` |
| `riscv64` | 64-bit RISC-V | `wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/latest/download/installer-riscv64 -O installer && chmod +x installer && ./installer` |

Not sure which one you have? Run `uname -m`.

</details>

<details>
<summary><b>Need a specific version instead of the latest?</b></summary>

<br>

Swap `latest/download` for `download/<tag>` — for example `releases/download/v0.1.7/installer-x86_64`. All tags are listed on the [Releases page](https://github.com/WYCLIFF001/bugsleuth-vpn/releases).

</details>

---

## Services & ports

| Group | Service | Port(s) |
|-------|---------|---------|
| **SSH** | bssh over WebSocket (TLS & non-TLS) | 443 / 80 |
| | SSH SSL/TLS | 443 |
| | SSH UDP Custom | 8443 |
| **OpenVPN** | WebSocket (TLS & non-TLS) | 443 / 80 |
| | TCP | 1194 |
| | UDP | 2200 |
| | SSL | 443 |
| **XRAY** | VMess — WS · gRPC · HTTPUpgrade · XHTTP | 443 / 80 |
| | VLESS — WS · gRPC · HTTPUpgrade · XHTTP | 443 / 80 |
| | Trojan — WS · gRPC · HTTPUpgrade · XHTTP | 443 / 80 |
| **Other** | BadVPN UDPGW | 7100, 7200, 7300 |
| | SlowDNS | supported |

**XRAY transport modes:** WebSocket · gRPC · HTTPUpgrade · XHTTP (Reality) · XHTTP (Vision) · XHTTP (SplitHTTP)

HAProxy is the only ingress — nginx is no longer installed. The server's own OpenSSH (port 22) is not part of the service and the installer never modifies it; see [Securing your server's SSH](#securing-your-servers-ssh).

---

## Features

- Telegram bot management
- Automatic deletion of expired accounts
- Account auto-renewal
- Multi-protocol support (SSH, OpenVPN, XRAY)
- SlowDNS and BadVPN UDPGW (7100–7300)
- Admin control panel
- Automated installation
- IPv4 / IPv6 dual-stack

---

## Telegram bot

| Command | What it does |
|---------|--------------|
| `/start` | Start the bot and show the main menu |
| `/help` | Show the help guide |
| `/cancel` | Cancel the current operation |

**Main features:** SSH account management (create / delete / renew / list) · XRAY account management (VLESS / VMess / Trojan) · server information · admin management.

**Message formats:**

```
Create : SSH  → username:password:days
         XRAY → username:days
Delete : password (SSH) / UUID (XRAY)
Renew  : password:days (SSH) / UUID:days (XRAY)
```

---

## Updating an existing server

Run the installer again on a server that already has it. Instead of the install wizard it shows the server-information card, then compares what is installed against the latest GitHub releases:

| Binary | Installed | Latest | Status |
|--------|-----------|--------|--------|

and asks what to do:

- **Update** — install only the binaries that have a newer release
- **Force update** — re-download every binary, newer or not
- **Full reinstall** — run the whole installer again (asks to confirm first)
- **Quit** — change nothing

On an existing server, nginx is stopped and disabled during an update or reinstall.

---

## License key already used on another server

A key is bound to the server(s) that activated it. When the installer (or `autobot --activate <KEY>`) finds the key active on a different server, nothing is changed and the installer asks whether to **force activate** instead. Forcing moves the key to this server and cuts the old one off.

The license server decides, not this machine. It only agrees when the server using the key has not contacted it for over an hour (every live server checks in hourly, plus a margin). A server that is still up is refused, and the installer says so.

```bash
autobot --activate <KEY>          # exit code 3 if the key is bound to another server
autobot --force-activate <KEY>    # replace that server; exit code 4 if it is still active
```

Exit codes: `0` activated · `1` any other failure · `3` key in use elsewhere · `4` force refused.

---

## Post-installation

**Open these ports in your cloud firewall** (22 is your own SSH access):

```
22, 80, 443, 1194, 2200, 8443
```

**Verify services:**

```bash
systemctl status haproxy
systemctl status bssh
systemctl status ws
systemctl status dnstt
systemctl status udp-custom
systemctl status xray
systemctl status openvpn-server@server-tcp-1194.service
systemctl status openvpn-server@server-udp-2200.service
systemctl status bot
systemctl status autoscript-iptables
```

Cron's unit name depends on the distro (`cron` on Debian, Ubuntu and openSUSE, `crond` on the RHEL family, `cronie` on Arch).

Logs live in the journal, which is kept across reboots and capped at 100 MB: `journalctl -u bssh -e`.

---

## What the installer takes from your distro

Everything else is a static binary, so the distro only supplies:

| Package | Used for |
|---------|----------|
| `openvpn` | OpenVPN server (the only service binary taken from the distro) |
| `haproxy` | its systemd unit and service user; the binary itself is replaced with our own build, and the package is then pinned so upgrades cannot undo that |
| `iptables` | NAT and port rules, restored at boot by `autoscript-iptables.service` |
| `socat` | certificate issuing (`acme.sh --standalone`) |
| `openssl`, `ca-certificates` | certificates and HTTPS downloads |
| `curl`, `wget` | downloading releases and `acme.sh` |
| `cron` | nightly reboot, certificate renewal, banner rotation |

Nothing else is installed (no fail2ban, rsyslog, git, jq or nginx).

## Securing your server's SSH

The installer no longer touches the server's own OpenSSH, so it stays exactly as your provider configured it. bssh has no connection to it. With no fail2ban, protect it yourself:

- Log in with an SSH key and turn password login off: set `PasswordAuthentication no` in `/etc/ssh/sshd_config.d/99-local.conf`, then `systemctl reload sshd` (or `ssh` on Debian/Ubuntu).
- Or, if you keep passwords, use a long random one and `PermitRootLogin prohibit-password`.
- Optional: restrict port 22 to your own IP in the cloud firewall.

---

## Uninstalling

```bash
installer --uninstall
```

Asks "Are you sure?" (default **No**) and then for the word `UNINSTALL` before anything is touched. It then:

- stops and disables every service (ws, bssh, bot, bvpn, xray, udp-custom, dnstt, both OpenVPN instances, haproxy) and deletes their unit files
- unpins HAProxy, and removes the `haproxy`, `openvpn` and `speedtest` packages (and the Ookla repo)
- deletes the binaries — including `/usr/sbin/haproxy` and its backup
- deletes every folder it created: `/etc/websocket-proxy`, `/etc/xray`, `/etc/domain`, `/etc/openvpn`, `/etc/haproxy`, logs, `acme.sh`
- deletes the cron jobs (including the nightly auto-reboot), the sysctl / limits tuning and the banners, and takes its firewall rules out again

> **Warning:** This **deletes the bot database (every account) and the TLS certificates** and cannot be undone. Files that were edited in place (the PAM password rules, `/etc/shells`, `limits.conf`), the hostname, timezone, kernel, fail2ban and nginx are left alone — there is no original to restore.

If you reach the server through its own tunnel you will be disconnected when `ws` stops; the uninstall carries on regardless and logs to `/var/log/autoscript-uninstall.log`. A reboot afterwards is recommended.

---

## Maintainers

### Cutting a release (no README edit needed)

The README never hard-codes a version. The install commands use `releases/latest/download/…` and the release badge reads the newest release from GitHub, so publishing a release is all it takes:

1. Bump `version` in `Cargo.toml`.
2. Build every architecture with `./static.sh` → `dist/installer-<arch>`.
3. Create a GitHub release (tag e.g. `v0.1.9`) and upload **all five** files, named exactly:
   `installer-x86_64`, `installer-aarch64`, `installer-armv7`, `installer-i686`, `installer-riscv64`.

> `latest` ignores drafts and pre-releases. If a release is marked pre-release, the README keeps serving the previous one.

### Building `configs.zip`

> `sshd_config` inside `configs.zip` is no longer used and can be dropped from the zip.

OpenVPN certificates are pre-generated so an install does not spend minutes on a CA and DH parameters. Only five files differ per set, so the zip holds the shared files once:

```
configs/openvpn/common/   server-*.conf, client-*.ovpn, openvpn-server@*.service
configs/openvpn/sets/N/   ca.crt  server.crt  server.key  dh.pem  ta.key
```

```bash
./vpn.sh 30 configs/openvpn/sets   # [count] [dir]: sets 1…30 (defaults: 30, current directory)
zip -r configs.zip configs         # needs: apt install easy-rsa openvpn
```

Re-running `vpn.sh` keeps the sets that are already complete and only makes the missing ones.

The installer picks one set at random per server and builds the client profiles from the template plus that set's `ca.crt`. The CA private key is created in a temporary directory and deleted; it is never part of a set. The server configs enable the management socket (`/run/openvpn-server/{tcp,udp}.sock`) that the bot uses to drop one user without restarting OpenVPN. On an update the installer adds it to servers installed by an older version.

The same socket is how the bot enforces each OpenVPN account's login limit. OpenVPN cannot do this itself (PAM's `maxlogins` is never consulted by its auth plugin), so every 10 seconds the bot lists the live clients, adds up each username across the TCP and UDP servers, and drops the newest connections beyond that account's limit (`client-kill <id> HALT`). An extra device can therefore be connected for up to 10 seconds. If the bot or a socket is unavailable nothing is blocked.

---

## Important notes

- The script requires **systemd**
- Configure your domain before installing
- Keep your Telegram bot token secret
- Back up regularly
- Monitor server resources

## Support

Issues? Check the [existing issues](../../issues) or [open a new one](../../issues/new).

---

<p align="center">
<b>Made for the Community</b><br>
Star this repo if you find it useful!
</p>
