# ChessLab — Public Website (`ChessLab-Web`)

Official public website and download portal for **ChessLab v1.0.0**, an offline-first desktop chess analysis, game review, repertoire training, and **ATHENA 1.0** AI coaching studio built with **Tauri v2**, **Rust**, **SQLite**, **Stockfish 19**, and **Next.js App Router**.

> **Desktop App Repo:** [Vinamra-Mishra/ChessLab](https://github.com/Vinamra-Mishra/ChessLab) · **License:** [AGPL-3.0-or-later](./LICENSE)

## Core Pages

- **`/`** — Cinematic overview and workstation summary.
- **`/studio`** — Desktop workstation architecture (Tauri v2, SQLite, Opening Studio, SM-2 Drills).
- **`/analysis`** — MultiPV Stockfish 19 analysis & 11-tier Game Review.
- **`/athena`** — **ATHENA 1.0 + Maia-3** human-like sparring, move-risk prediction, and 4-tier mastery.
- **`/download`** — Direct `v1.0.0` installer links and SHA-256 checksums on GitHub Releases.
- **`/roadmap`** — Release milestones and core principles.

## Local Development

```bash
npm install
npm run dev
```

Build and lint:

```bash
npm run lint
npm run build
```
