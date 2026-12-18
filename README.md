<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="benchcroft_splash.jpeg">
    <source media="(prefers-color-scheme: light)" srcset="benchcroft_letterhead.jpeg">
    <img alt="Benchcroft" src="benchcroft_splash.jpeg" width="440">
  </picture>
  <p><strong>Your Code Never Leaves Your Metal.</strong></p>
  <p><em>Sovereign • Independent • Privacy-First On-Device AI Software</em></p>
  <p>
    <img src="https://img.shields.io/badge/Network-Air--Gapped-22C55E?style=for-the-badge" alt="Air-Gapped" />
    <img src="https://img.shields.io/badge/Telemetry-Zero-2563EB?style=for-the-badge" alt="Zero Telemetry" />
    <img src="https://img.shields.io/badge/Licensing-Perpetual_Offline-161920?style=for-the-badge" alt="Offline Licensing" />
  </p>
</div>

---

### Why Other AI Harnesses Are Insecure
- **Cloud IP Exposure:** Commercial coding tools stream private source code, prompts, and context to remote APIs.
- **Supply-Chain Bloat:** Heavy `npm` and `pip` dependency trees introduce external code execution risks.
- **Unsandboxed Shells:** Agents run with full user privileges over your `/home` folder, SSH keys, and environment secrets.

### How Benchcroft Protects Your Work
- **Zero Cloud & Zero Deps:** Pure Python 3 standard library daemon bound strictly to `127.0.0.1` loopback.
- **14-Gate Kernel Isolation:** Runs every file edit and test inside an unprivileged Linux `bubblewrap` namespace (`--unshare-all --cap-drop ALL`) with `systemd` read-only system paths.
- **Pre-Commit Gates:** Blocks leaked keys, escaping symlinks, and unsafe Python AST calls (`eval`, `exec`, `os.system`, `shell=True`) before merging to `main`, backed by offline Ed25519 signed sprint receipts.

### Three-Phase Engineering Workflow
1. **Scratchpad (`1.5B`):** Ask-first requirements brainstorming before drafting specs.
2. **Planner (`8B`):** Read-only checklist decomposition with automated `Verify:` test gates.
3. **Coder (`7B`):** Isolated branch edits inside `bubblewrap` with up to 2 self-repair passes and unified diff review.

### Software Suite & Releases
- **Benchcroft Workstation (`v1.0.0` Pre-Release):** Sovereign Linux (`x86_64`) offline AI coding workstation with Godot 4.7 / Blender 4.x docks and turnkey `.run` installers.
- **Que Offline Translator (`v0.27.0` Live):** 100% air-gapped Android (`arm64-v8a`) 10-language speech-to-speech translator — [Download Android APK](https://https://github.com)

---
<sub>Copyright (c) 2026 Michael Hewson trading as Benchcroft. All rights reserved.</sub>
