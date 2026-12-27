<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="mark-dark.svg">
    <img src="mark-light.svg" alt="EverestLab: the Everest ridge line" width="220">
  </picture>
</p>

<h1 align="center">EverestLab</h1>

<p align="center"><b>Know before you change. Prove after.</b></p>

---

EverestLab is self-hosted software for Proxmox VE and Proxmox Backup Server. Today it records what changed and when, and restores your backups in a sandbox to prove that they boot. Later it will show what a planned change affects and rehearse it on a copy restored from your own backups.

It runs on your hardware and is operated by your own IT. Nothing is sent to us.

### The expedition

| | Module | What it does | Status |
|---|---|---|---|
| 📓 | **Logbook** | Read-only snapshots turned into one change timeline: what changed, when, and where | works |
| 🫁 | **Oxygen Check** | Restores backups into an isolated network on a schedule and proves they boot | works, early |
| 🌤️ | **Weather Window** | Before a change: what it affects, what to check, how to roll back | planned |
| 🧗 | **Rotation** | Tries a planned change on a sandbox copy restored from backup first | planned |
| ↩️ | **Turnaround** | A failed rehearsal says turn back, with the rollback ready | planned |
| 🏔️ | **Summit Report** | Signed evidence for auditors, insurers and NIS2 | next |

### Principles

**Simple:** one service, a clear UI, plain language. **Quality:** fewer features, each tested on real infrastructure. **Secure by design:** read-only by default, least-privilege tokens, rehearsals only in isolated networks, no telemetry.

### Status

Pre-alpha. Logbook and Oxygen Check run on one real cluster. A beta is planned for 2027.

<p align="center">
  <a href="https://everestlab.ai">everestlab.ai</a> (coming soon) · <a href="mailto:hello@everestlab.ai">hello@everestlab.ai</a> · Built in Dublin, Ireland
</p>

<p align="center"><sub>Proxmox® is a registered trademark of Proxmox Server Solutions GmbH. EverestLab is an independent project, not affiliated with or endorsed by them.</sub></p>
