<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="mark-dark.svg">
    <img src="mark-light.svg" alt="EverestLab: the Everest ridge line" width="220">
  </picture>
</p>

<h1 align="center">EverestLab</h1>

<p align="center"><b>Know before you change. Prove after.</b></p>

---

EverestLab is self-hosted software for the infrastructure people click together: Proxmox, backup servers, network gear, NAS and containers. It records every change, shows what a planned change will affect, rehearses changes on a copy restored from your own backups, and proves that you can recover.

It runs on your hardware and is operated by your own IT. Nothing is sent to us.

### The expedition

| | Module | What it does |
|---|---|---|
| 📓 | **Logbook** | Read-only snapshots turned into one change timeline: what changed, when, and where |
| 🫁 | **Oxygen Check** | Restores backups into an isolated network on a schedule and proves they boot |
| 🌤️ | **Weather Window** | Before a change: what it affects, what to check, how to roll back |
| 🧗 | **Rotation** | Tries a planned change on a sandbox copy restored from backup first |
| ↩️ | **Turnaround** | A failed rehearsal says turn back, with the rollback ready |
| 🏔️ | **Summit Report** | Signed evidence for auditors, insurers and NIS2 |

### Principles

**Simple:** one service, a clear UI, plain language. **Quality:** fewer features, each tested on real infrastructure. **Secure by design:** read-only by default, least-privilege tokens, rehearsals only in isolated networks, no telemetry.

### Status

Pre-alpha. Logbook for Proxmox VE and Proxmox Backup Server is in testing. Early access opens in 2027.

<p align="center">
  <a href="https://everestlab.ai">everestlab.ai</a> (coming soon) · <a href="mailto:hello@everestlab.ai">hello@everestlab.ai</a> · Built in Dublin, Ireland
</p>
