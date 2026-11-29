<div align="center">

<img src="assets/logo.svg" alt="Golem-Grimoire logo" width="160" />

# Golem-Grimoire

**Raise a server from an old laptop.**

Turn any old laptop or PC into a remote home server with Ubuntu, Tailscale, Coolify and Cloudflare.
Follow the **Grimoire** (step by step guide) or run the scripts and let Golem-Grimoire do the work.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?logo=ubuntu&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-private%20network-black?logo=tailscale&logoColor=white)
![Coolify](https://img.shields.io/badge/Coolify-self%20hosted%20PaaS-6B16ED)
![Cloudflare](https://img.shields.io/badge/Cloudflare-tunnel-F38020?logo=cloudflare&logoColor=white)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

</div>

---

## What is Golem-Grimoire?

You have an old laptop in a drawer. Golem-Grimoire helps you turn it into a small cloud server that you can reach from anywhere, deploy apps to with a click, and expose to the internet without opening a single router port.

This project started from a real setup: a 2018 era laptop (Intel i5 8th gen U series, 16 GB RAM, 512 GB SSD) running Ubuntu Server, Tailscale, Coolify and a Cloudflare Tunnel. Everything here has been written down so you can repeat it in an afternoon.

## What you get

- A headless Ubuntu Server that keeps running with the lid closed
- Private SSH access from anywhere through Tailscale
- Coolify to deploy apps, databases and services from Git
- Public websites through Cloudflare Tunnel, with no port forwarding and no static IP
- A hardened baseline: firewall, key only SSH, automatic security updates
- Docs for every step, plus scripts that automate them

## How it fits together

```
 You (anywhere)
     |
     |  Tailscale (private SSH and admin access)
     v
 +-----------------------------+            Internet
 |  Old laptop (Golem-Grimoire)         |               ^
 |  Ubuntu Server              |               |
 |  Docker + Coolify  ---------+--> Cloudflare Tunnel --> yourapp.example.com
 +-----------------------------+
```

## Quick start

> Golem-Grimoire is under active development. Until the CLI lands, use the Grimoire or the scripts.

**1. Install Ubuntu Server** on the laptop and finish the first boot. See [Grimoire 01](grimoire/01-ubuntu-server.md).

**2. Clone the repo on the laptop**

```bash
git clone https://github.com/Muhammad-waqar-uit/Golem-Grimoire.git
cd Golem-Grimoire
```

**3. Run the spells in order**

```bash
sudo ./scripts/01-base.sh          # updates, essentials, firewall, lid and power settings
sudo ./scripts/02-tailscale.sh     # install Tailscale and join your tailnet
sudo ./scripts/03-coolify.sh       # install Docker and Coolify
sudo ./scripts/04-cloudflare.sh    # install cloudflared and connect your tunnel
sudo ./scripts/05-harden.sh        # SSH keys only, fail2ban, unattended upgrades
```

Each script is short and readable. Read it before you run it.

## The Grimoire

The full guide lives in [`grimoire/`](grimoire/).

| Chapter | What it covers |
|---|---|
| [00 Overview](grimoire/00-overview.md) | What you need and how the pieces connect |
| [01 Ubuntu Server](grimoire/01-ubuntu-server.md) | Install, first boot, static LAN address |
| [02 Tailscale](grimoire/02-tailscale.md) | Private access from anywhere |
| [03 Coolify](grimoire/03-coolify.md) | Deploy apps and databases |
| [04 Cloudflare Tunnel](grimoire/04-cloudflare-tunnel.md) | Public domains without opening ports |
| [05 Hardening](grimoire/05-hardening.md) | Firewall, SSH, updates, backups |
| [06 Laptop tweaks](grimoire/06-laptop-tweaks.md) | Lid close, battery, fan and thermals |
| [07 Troubleshooting](grimoire/07-troubleshooting.md) | Common problems and fixes |

## Requirements

- An old laptop or PC (x86_64, 4 GB RAM minimum, 8 GB or more recommended)
- A USB drive for the Ubuntu installer
- A free [Tailscale](https://tailscale.com) account
- A domain managed by [Cloudflare](https://cloudflare.com) (only for public sites)
- Ethernet, or Wi-Fi if you must

## Project structure

```
Golem-Grimoire/
├── assets/            logo and images
├── grimoire/          the step by step docs
├── scripts/           one script per chapter
├── Golem-Grimoire/             Rust CLI (planned)
└── README.md
```

## Roadmap

- [x] Project name, structure and logo
- [ ] Grimoire chapters 00 to 07
- [ ] Scripts for every chapter
- [ ] Backup and restore guide
- [ ] Monitoring (uptime and resource alerts)
- [ ] Rust CLI: `Golem-Grimoire init`, `Golem-Grimoire doctor`, `Golem-Grimoire status`
- [ ] Guide for a spare desktop PC build
- [ ] Raspberry Pi and mini PC notes

## Contributing

Found a typo, a broken step or a better way? Open an issue or a pull request. Tested on different hardware? Add it to the hardware list in the Grimoire.

## Security notes

- Never expose SSH to the public internet. Use Tailscale.
- Keep your Cloudflare tunnel token and Tailscale auth keys out of Git.
- Read every script before running it as root.

## License

MIT. See [LICENSE](LICENSE).

<div align="center">

Made by [Muhammad Waqar](https://github.com/Muhammad-waqar-uit)

</div>
