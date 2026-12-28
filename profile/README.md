<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="mark-dark.svg">
    <img src="mark-light.svg" alt="EverestLab: the Everest ridge line" width="220">
  </picture>
</p>

<h1 align="center">EverestLab</h1>

<p align="center"><b>See it. Change it safely. Find the cracks.</b></p>

---

Open-source tools for people who run their own servers. Developed by [Ondrej Gomola](https://ondrejgomola.com) in a real homelab in Dublin.

| | Tool | What it does | Status |
|---|---|---|---|
| 🔭 | **[Labsight](https://github.com/ojplayerone/labsight)** | See your whole lab from one place: a self-hosted dashboard for Proxmox, UniFi, Docker, backups, storage and power | ready to use |
| 🫁 | **SouthCol** | Check your oxygen before the summit: records every change in Proxmox VE and restores your backups in a sandbox to prove that they boot | works on one real cluster, source not public yet |
| 🧊 | **Crevasse** | Find the cracks before you fall in: daily security checks for small infrastructure: post-quantum encryption and known vulnerabilities | works on one real cluster, in testing, source not public yet |

### The same rules for all three

- **Your data stays with you.** Everything runs on your own servers. No telemetry.
- **Read first.** Access tokens that can only read. SouthCol's restore tests have their own token, for a sandbox. Crevasse doesn't sign in to your systems at all.
- **Honest about limits.** "Works" means that it has run on a real cluster.
- **Open source.** MIT licence. Nothing is for sale.

<p align="center">
  <a href="https://everestlab.ai">everestlab.ai</a> · <a href="mailto:hello@everestlab.ai">hello@everestlab.ai</a> · Made in Dublin, Ireland
</p>

<p align="center"><sub>Proxmox® is a registered trademark of Proxmox Server Solutions GmbH. These are independent projects, not affiliated with or endorsed by them.</sub></p>
