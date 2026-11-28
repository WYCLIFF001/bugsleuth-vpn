<p align="center">
<h1 align="center">Auto Script VPN Service Installer</h1>
<h2 align="center">SSH/OpenVPN/XRAY with Telegram Bot Management</h2>
<p align="center">
<img src="https://img.shields.io/badge/Release-v0.1.6-blue.svg">
<img src="https://img.shields.io/badge/Systemd-Required-green.svg">
<img src="https://img.shields.io/badge/License-MIT-yellow.svg">
<img src="https://img.shields.io/badge/IPv4-Supported-brightgreen.svg">
<img src="https://img.shields.io/badge/IPv6-Supported-brightgreen.svg">
</p>
</p>

---

<h2 align="center">Supported Linux Distribution</h2>
<p align="center"><img src="https://d33wubrfki0l68.cloudfront.net/5911c43be3b1da526ed609e9c55783d9d0f6b066/9858b/assets/img/debian-ubuntu-hover.png" width="400"></p>
<p align="center">
<img src="https://img.shields.io/static/v1?style=for-the-badge&logo=debian&label=Debian%2010&message=Buster&color=purple">
<img src="https://img.shields.io/static/v1?style=for-the-badge&logo=debian&label=Debian%2011&message=Bullseye&color=purple">
<img src="https://img.shields.io/static/v1?style=for-the-badge&logo=debian&label=Debian%2012&message=Bookworm&color=purple">
</p>
<p align="center">
<img src="https://img.shields.io/static/v1?style=for-the-badge&logo=ubuntu&label=Ubuntu%2020.04&message=Focal&color=red">
<img src="https://img.shields.io/static/v1?style=for-the-badge&logo=ubuntu&label=Ubuntu%2022.04&message=Jammy&color=red">
<img src="https://img.shields.io/static/v1?style=for-the-badge&logo=ubuntu&label=Ubuntu%2024.04&message=Noble&color=red">
</p>

---

<h2 align="center">Network Protocols</h2>
<h2 align="center">

![SSH](https://img.shields.io/badge/SSH-WebSocket-8020f3?style=for-the-badge&logo=Cloudflare&logoColor=white)
![OpenVPN](https://img.shields.io/badge/OpenVPN-TCP/UDP-20f380?style=for-the-badge&logo=Cloudflare&logoColor=white)
![VMESS](https://img.shields.io/badge/XRAY-Vmess-f34b20?style=for-the-badge&logo=Cloudflare&logoColor=white)
![VLESS](https://img.shields.io/badge/XRAY-VLess-f34b20?style=for-the-badge&logo=Cloudflare&logoColor=white)
![TROJAN](https://img.shields.io/badge/XRAY-Trojan-f34b20?style=for-the-badge&logo=Cloudflare&logoColor=white)

</h2>

---

## 📋 Requirements

1. Domain Name
2. Telegram Bot Token (Get from [@BotFather](https://t.me/botfather))
3. VPS with Root Access
4. Systemd Support

---

## 🌐 IPv4 & IPv6 Support

This installer fully supports both **IPv4** and **IPv6** network stacks:

- **Dual-Stack**: Works on servers configured with both IPv4 and IPv6
- **IPv4-only**: Standard single-stack IPv4 VPS setups supported out of the box
- **IPv6-only**: Pure IPv6 environments are also supported
- All services (SSH, OpenVPN, XRAY) bind to both stacks automatically where available
- Cloudflare DNS can be configured with both `A` (IPv4) and `AAAA` (IPv6) records pointing to your VPS

---

## ☁️ Cloudflare Settings

**PLEASE CONFIGURE YOUR DOMAIN IN CLOUDFLARE AS BELOW:**

| Setting | Value |
|---------|-------|
| SSL/TLS Encryption Mode | **Full** |
| SSL/TLS Recommender | **OFF** ❌ |
| gRPC | **ON** ✅ |
| WebSocket | **ON** ✅ |
| Always Use HTTPS | **OFF** ❌ |
| Under Attack Mode | **OFF** ❌ |

**DNS Configuration:** Set DNS record to **DNS Only** (Grey Cloud) — Point to your VPS IP (both `A` and `AAAA` records supported)

---

## 🚀 Installation

> **Note:** The installer auto-detects your CPU architecture and runs the correct binary. Supported architectures: `x86_64`, `aarch64`, `armv7`, `i686`, `riscv64`.

---

### Debian 10/11/12 (Buster/Bullseye/Bookworm)

**First Time Setup:**
```bash
apt update -y && apt install -y wget curl && apt upgrade -y && apt dist-upgrade -y && reboot
```

**Installation — x86_64 (64-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-x86_64 -O installer && chmod +x installer && ./installer
```

**Installation — aarch64 (64-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-aarch64 -O installer && chmod +x installer && ./installer
```

**Installation — armv7 (32-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-armv7 -O installer && chmod +x installer && ./installer
```

**Installation — i686 (32-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-i686 -O installer && chmod +x installer && ./installer
```

**Installation — riscv64 (RISC-V 64-bit):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-riscv64 -O installer && chmod +x installer && ./installer
```

---

### Ubuntu 20.04/22.04/24.04 LTS

**First Time Setup:**
```bash
apt-get update && apt-get install -y wget curl && apt-get upgrade -y && apt dist-upgrade -y && update-grub && reboot
```

**Installation — x86_64 (64-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-x86_64 -O installer && chmod +x installer && ./installer
```

**Installation — aarch64 (64-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-aarch64 -O installer && chmod +x installer && ./installer
```

**Installation — armv7 (32-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-armv7 -O installer && chmod +x installer && ./installer
```

**Installation — i686 (32-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-i686 -O installer && chmod +x installer && ./installer
```

**Installation — riscv64 (RISC-V 64-bit):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-riscv64 -O installer && chmod +x installer && ./installer
```

---

### CentOS 8/9 Stream / Rocky Linux 8/9

**First Time Setup:**
```bash
dnf install -y wget curl && dnf update -y && dnf upgrade -y && grub2-mkconfig -o /boot/grub2/grub.cfg && reboot
```

**Installation — x86_64 (64-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-x86_64 -O installer && chmod +x installer && ./installer
```

**Installation — aarch64 (64-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-aarch64 -O installer && chmod +x installer && ./installer
```

**Installation — armv7 (32-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-armv7 -O installer && chmod +x installer && ./installer
```

**Installation — i686 (32-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-i686 -O installer && chmod +x installer && ./installer
```

**Installation — riscv64 (RISC-V 64-bit):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-riscv64 -O installer && chmod +x installer && ./installer
```

---

### Fedora 38/39/40

**First Time Setup:**
```bash
dnf install -y wget curl && dnf update -y && dnf upgrade -y && grub2-mkconfig -o /boot/grub2/grub.cfg && reboot
```

**Installation — x86_64 (64-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-x86_64 -O installer && chmod +x installer && ./installer
```

**Installation — aarch64 (64-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-aarch64 -O installer && chmod +x installer && ./installer
```

**Installation — armv7 (32-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-armv7 -O installer && chmod +x installer && ./installer
```

**Installation — i686 (32-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-i686 -O installer && chmod +x installer && ./installer
```

**Installation — riscv64 (RISC-V 64-bit):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-riscv64 -O installer && chmod +x installer && ./installer
```

---

### AlmaLinux 8/9

**First Time Setup:**
```bash
dnf install -y wget curl && dnf update -y && dnf upgrade -y && grub2-mkconfig -o /boot/grub2/grub.cfg && reboot
```

**Installation — x86_64 (64-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-x86_64 -O installer && chmod +x installer && ./installer
```

**Installation — aarch64 (64-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-aarch64 -O installer && chmod +x installer && ./installer
```

**Installation — armv7 (32-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-armv7 -O installer && chmod +x installer && ./installer
```

**Installation — i686 (32-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-i686 -O installer && chmod +x installer && ./installer
```

**Installation — riscv64 (RISC-V 64-bit):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-riscv64 -O installer && chmod +x installer && ./installer
```

---

### Arch Linux / Manjaro

**First Time Setup:**
```bash
pacman -S --noconfirm wget curl && pacman -Syu --noconfirm && grub-mkconfig -o /boot/grub/grub.cfg && reboot
```

**Installation — x86_64 (64-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-x86_64 -O installer && chmod +x installer && ./installer
```

**Installation — aarch64 (64-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-aarch64 -O installer && chmod +x installer && ./installer
```

**Installation — armv7 (32-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-armv7 -O installer && chmod +x installer && ./installer
```

**Installation — i686 (32-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-i686 -O installer && chmod +x installer && ./installer
```

**Installation — riscv64 (RISC-V 64-bit):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-riscv64 -O installer && chmod +x installer && ./installer
```

---

### openSUSE Leap 15.x / Tumbleweed

**First Time Setup:**
```bash
zypper install -y wget curl && zypper refresh && zypper update -y && zypper dist-upgrade -y && reboot
```

**Installation — x86_64 (64-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-x86_64 -O installer && chmod +x installer && ./installer
```

**Installation — aarch64 (64-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-aarch64 -O installer && chmod +x installer && ./installer
```

**Installation — armv7 (32-bit ARM):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-armv7 -O installer && chmod +x installer && ./installer
```

**Installation — i686 (32-bit Intel/AMD):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-i686 -O installer && chmod +x installer && ./installer
```

**Installation — riscv64 (RISC-V 64-bit):**
```bash
wget -q https://github.com/WYCLIFF001/bugsleuth-vpn/releases/download/v0.1.6/installer-riscv64 -O installer && chmod +x installer && ./installer
```

---

## [ SERVICES ]

✅ **SSH SERVICES**
- SSH WebSocket TLS & Non-TLS: 443/80
- SSH UDP Custom: 8443
- SSH SSL/TLS: 443

✅ **OPENVPN SERVICES**
- OpenVPN WebSocket TLS & Non-TLS: 443/80
- OpenVPN TCP: 1194
- OpenVPN UDP: 2200
- OpenVPN SSL: 443

✅ **XRAY SERVICES**
- XRAY VMESS WS/gRPC/HTTPUpgrade/XHTTP: 443/80
- XRAY VLESS WS/gRPC/HTTPUpgrade/XHTTP: 443/80
- XRAY TROJAN WS/gRPC/HTTPUpgrade/XHTTP: 443/80

---

## [ OTHER FEATURES ]

✅ Telegram Bot Management<br>
✅ Account Auto-Delete (Expired)<br>
✅ Account Auto-Renewal<br>
✅ UDPGW : 7100-7300<br>
✅ SlowDNS Support<br>
✅ Multi-Protocol Support<br>
✅ Automated Installation<br>
✅ Admin Control Panel<br>
✅ IPv4 & IPv6 Dual-Stack Support<br>

---

```yaml
[ Service & Port Configuration ]

SSH SERVICES:
   - OpenSSH                 : 22
   - SSH WebSocket           : 80, 443
   - SSH WebSocket SSL       : 443
   - SSH UDP Custom          : 8443

OPENVPN SERVICES:
   - OpenVPN WS              : 80
   - OpenVPN WS SSL          : 443
   - OpenVPN TCP             : 1194
   - OpenVPN UDP             : 2200
   - OpenVPN SSL             : 443

XRAY SERVICES:
   - VLESS WS/gRPC           : 443/80
   - VLESS HTTPUpgrade       : 443/80
   - VLESS XHTTP             : 443/80
   - VMESS WS/gRPC           : 443/80
   - VMESS HTTPUpgrade       : 443/80
   - VMESS XHTTP             : 443/80
   - TROJAN WS/gRPC          : 443/80
   - TROJAN HTTPUpgrade      : 443/80
   - TROJAN XHTTP            : 443/80

OTHER SERVICES:
   - BadVPN UDP              : 7100, 7200, 7300
   - SlowDNS                 : Supported

XRAY TRANSPORT MODES:
   - WebSocket (WS)          : ✅
   - gRPC                    : ✅
   - HTTPUpgrade             : ✅
   - XHTTP (Reality)         : ✅
   - XHTTP (Vision)          : ✅
   - XHTTP (SplitHTTP)       : ✅

NETWORK STACK:
   - IPv4                    : ✅
   - IPv6                    : ✅
   - Dual-Stack (IPv4+IPv6)  : ✅
```

---

## 🤖 Telegram Bot Commands

```
/start  - Start bot & show main menu
/help   - Display help guide
/cancel - Cancel current operation
```

**Main Features:**
- 🔐 SSH Account Management (Create/Delete/Renew/List)
- 🚀 XRAY Account Management (VLESS/VMESS/TROJAN)
- ℹ️ Server Information
- 👥 Admin Management

**Account Creation Format:**
```
SSH    : username:password:days
XRAY   : username:days
Delete : password (SSH) / UUID (XRAY)
Renew  : password:days (SSH) / UUID:days (XRAY)
```

---

## 🔁 Running the script on a server that already has it

The script detects an existing installation and, instead of the install
wizard, shows the same server-information card followed by what is installed
against the latest GitHub releases:

| Binary | Installed | Latest | Status |
|--------|-----------|--------|--------|

and asks what to do:

- **Update** — install only the binaries that have a newer release
- **Force update** — re-download every binary, newer or not
- **Full reinstall** — run the whole installer again (asks to confirm first)
- **Quit** — change nothing

HAProxy is the only ingress. nginx is no longer installed; on an existing
server it is stopped and disabled during an update or reinstall.

## 🗑️ Uninstalling

```bash
installer --uninstall
```

Asks "Are you sure?" (default **No**) and then for the word `UNINSTALL` before
anything is touched. It then:

- stops and disables every service (ws, bssh, bot, bvpn, xray, udp-custom,
  dnstt, both OpenVPN instances, haproxy) and deletes their unit files
- unpins HAProxy, and removes the `haproxy`, `openvpn` and `speedtest` packages
  (and the Ookla repo)
- deletes the binaries — including `/usr/sbin/haproxy` and its backup
- deletes every folder it created: `/etc/websocket-proxy`, `/etc/xray`,
  `/etc/domain`, `/etc/openvpn`, `/etc/haproxy`, logs, `acme.sh`
- deletes the cron jobs (including the nightly auto-reboot), the sysctl / limits
  tuning and the banners, and takes its firewall rules out again

This **deletes the bot database (every account) and the TLS certificates** and
cannot be undone. Files that were edited in place (`sshd_config`, the PAM
password rules, `/etc/shells`, `limits.conf`), the hostname, timezone, kernel,
fail2ban and nginx are left alone — there is no original to restore.

If you reach the server through its own tunnel you will be disconnected when
`ws` stops; the uninstall carries on regardless and logs to
`/var/log/autoscript-uninstall.log`. A reboot afterwards is recommended.

## 🔒 Post Installation

**Required Open Ports (Cloud Firewall):**
```
22, 80, 443, 1194, 2200, 8443
```

**Verify Services:**
```bash
systemctl status haproxy
systemctl status ssh
systemctl status dropbear
systemctl status ws
systemctl status dnstt
systemctl status udp-custom
systemctl status xray
systemctl status openvpn-server@server-tcp-1194.service
systemctl status openvpn-server@server-udp-2200.service
systemctl status bot
```

---

## ⚠️ Important Notes

- Script requires **systemd** support
- Domain must be configured before installation
- Keep Telegram bot token secure
- Regular backups recommended
- Monitor server resources

---

## 📞 Support

Issues? Check [existing issues](../../issues) or [create new one](../../issues/new)

---

<p align="center">
<b>Made with ❤️ for the Community</b><br>
⭐ Star this repo if you find it useful!
</p>
