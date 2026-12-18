<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="benchcroft_splash.jpeg">
    <source media="(prefers-color-scheme: light)" srcset="benchcroft_letterhead.jpeg">
    <img alt="Benchcroft — AI Software Engineering" src="benchcroft_splash.jpeg" width="440" style="border-radius: 16px;">
  </picture>
  <p><strong>Your Code Never Leaves Your Metal.</strong></p>
  <p><em>Sovereign • Independent • Privacy-First On-Device AI Software</em></p>

  <p>
    <img src="https://img.shields.io/badge/Network-100%25_Air--Gapped-22C55E?style=for-the-badge" alt="100% Air-Gapped" />
    <img src="https://img.shields.io/badge/Telemetry-Zero-2563EB?style=for-the-badge" alt="Zero Telemetry" />
    <img src="https://img.shields.io/badge/Licensing-Perpetual_Offline-161920?style=for-the-badge" alt="Perpetual Offline Licensing" />
  </p>
</div>

---

### Why Benchcroft Exists
Benchcroft was built in response to constant data harvesting, cloud lock-in, and recurring seat taxes across modern AI tools. Every time proprietary source code, voice, or personal context is sent to remote APIs, it creates IP exposure and external dependency.

**We believe the future of AI belongs on-device: air-gapped, sovereign, independent, and privacy-first.** Every Benchcroft product runs 100% locally on your own hardware with zero cloud calls and zero phone-home checks.

---

### Product Suite & Pre-Release Tracker

| Product | Platform | Status | What It Does | Links |
| :--- | :--- | :--- | :--- | :--- |
| **Benchcroft Workstation (`v1.0.0`)** | Linux (`x86_64`) | **PRE-RELEASE / SEEDING** | 100% offline, `bubblewrap`-sandboxed AI coding workstation (`127.0.0.1:8420`). Pairs zero-dependency Python orchestration with local Ollama models, SQLite FTS5 BM25 retrieval (`<50 ms`), 14 automated security gates, Godot 4.7 / Blender 4.x editor docks, and turnkey online (`116 KB`) + air-gap (`10 GB`) `.run` installers. | *Pre-Release Packaging Active* |
| **Que Offline Translator (`v0.27.0`)** | Android (`arm64-v8a`) | **LIVE RELEASE** | 100% air-gapped face-to-face speech-to-speech translator across 10 spoken languages (`whisper.cpp` + `Gemma-3-1B` + `Piper` neural voices) with zero network permissions (`INTERNET` stripped). | [Download v0.27.0 APK](https://https://github.com/que-releases/releases/tag/v0.27.0) |
| **Que (`v0.28.0-rc1`)** | Android (`arm64-v8a`) | **IN DEVELOPMENT** | Hands-free **Ping-Pong Auto-Reply Mode** (auto-triggers guest mic after speech playback) and expanded regional voice packs. | *Upcoming on `que-releases`* |

---

### Core Engineering Principles
- **Zero Cloud & Zero Telemetry:** Localhost loopback (`127.0.0.1`) on Linux workstations; zero network permissions on Android.
- **Defense-in-Depth Isolation:** Unprivileged Linux `bubblewrap` namespaces (`--unshare-all --cap-drop ALL`), `systemd` read-only code paths, pre-commit AST/secret scanning, and Ed25519 signed sprint receipts.
- **No Subscriptions:** Open-core workstation runtime with perpetual Ed25519 offline plugin keys (`BC1.`) and self-contained offline installers.

---
<sub>Copyright (c) 2026 Michael Hewson trading as Benchcroft. All rights reserved.</sub>
