# Minecraft DDoS hardening

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A practical guide and config set for hardening Minecraft Java servers against DDoS attacks, bot joins and abuse. Covers Paper, Purpur, Velocity and BungeeCord, plus the Linux firewall and kernel settings underneath them.

Every setting here exists in the software it is listed for. Values you must change are marked `CHANGE_ME` or use reserved documentation addresses (`203.0.113.x`, `2001:db8::`).

## Who this is for

- Server owners running Paper or Purpur on a VPS or dedicated server with root access.
- Networks running Velocity or BungeeCord in front of several backends.
- Anyone who just got attacked and wants to know what actually helps.

If you are on shared game hosting without root access, the server and proxy settings (docs 01, 02 and 05) still apply. The firewall and kernel parts need root.

## Quick start

1. Run `online-mode=true` on your server or proxy, and turn off query and RCON. [01](docs/01-server-properties.md)
2. If you run a proxy, switch to Velocity modern forwarding and make sure backends are not reachable from the internet. [02](docs/02-proxy-setup.md)
3. Edit and load the nftables ruleset, using the timed rollback so you cannot lock yourself out. [03](docs/03-linux-firewall.md)
4. Install the sysctl file after testing it. [04](docs/04-kernel-tuning.md)
5. Add proxy-level bot protection. [05](docs/05-bot-attacks.md)
6. Read the attack checklist now, not during an attack. [06](docs/06-during-an-attack.md)

## Contents

| File | What it covers |
| --- | --- |
| [docs/01-server-properties.md](docs/01-server-properties.md) | `server.properties`, `bukkit.yml`, `spigot.yml` and Paper global settings that reduce exposure. |
| [docs/02-proxy-setup.md](docs/02-proxy-setup.md) | Velocity modern forwarding, BungeeCord, and closing the backend bypass exploit. |
| [docs/03-linux-firewall.md](docs/03-linux-firewall.md) | How to use the nftables ruleset safely, and what a host firewall can and cannot do. |
| [docs/04-kernel-tuning.md](docs/04-kernel-tuning.md) | Kernel network settings for SYN floods and spoofed traffic. |
| [docs/05-bot-attacks.md](docs/05-bot-attacks.md) | Join floods and bot attacks: settings, plugin categories, firewall limits. |
| [docs/06-during-an-attack.md](docs/06-during-an-attack.md) | A calm checklist for when it is happening. |
| [docs/07-faq.md](docs/07-faq.md) | Short answers to common questions. |
| [configs/nftables/minecraft.nft](configs/nftables/minecraft.nft) | nftables ruleset: default drop, per-IP rate limits, backends open only to the proxy. |
| [configs/sysctl/99-minecraft-hardening.conf](configs/sysctl/99-minecraft-hardening.conf) | sysctl values, one reason per line. |

## The honest part

Server settings, plugins and a host firewall protect you against a lot: exposed backends, open ports, connection floods from a limited set of IPs, packet spam and bot joins.

They cannot stop a volumetric DDoS. When an attack sends more traffic than your server's network link can carry, the link is full before any packet reaches your firewall, and nothing you run on the server changes that. That kind of attack has to be filtered upstream, by a network with more capacity than the attack.

## Need network-level protection?

If attacks are filling your link, you need filtering in front of your server. Clouduxe offers DDoS-protected Minecraft hosting: https://clouduxe.com/ddos-protection/game-servers/minecraft

## Contributing

Corrections are welcome, especially for settings that change between versions. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).

---

Maintained by Clouduxe
