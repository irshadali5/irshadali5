<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./.github/assets/hero-light.svg" />
    <img src="./.github/assets/hero-dark.svg" alt="Irshad Ali — Systems Architect &amp; AI Infrastructure Engineer" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://irshadali.org/"><img src="https://img.shields.io/website?url=https%3A%2F%2Firshadali.org&style=for-the-badge&label=portfolio&labelColor=0D1117&color=7C3AED&up_message=online&down_message=offline&logo=rust&logoColor=white" alt="Portfolio status" /></a>
  <a href="https://linkedin.com/in/irshadali5"><img src="https://img.shields.io/badge/LinkedIn-irshadali5-0A66C2?style=for-the-badge&labelColor=0D1117&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://twitter.com/irshadali5"><img src="https://img.shields.io/badge/X-@irshadali5-111827?style=for-the-badge&labelColor=0D1117&logo=x&logoColor=white" alt="X / Twitter" /></a>
  <a href="mailto:contact@irshadali.org"><img src="https://img.shields.io/badge/Email-let's%20talk-34D399?style=for-the-badge&labelColor=0D1117&logo=protonmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=22D3EE&center=true&vCenter=true&width=780&lines=High-Performance+Systems+Architect+%26+AI+Infra+Engineer;100%25+Safe+Rust+%E2%80%A2+C%2B%2B20+%E2%80%A2+Distributed+Storage;MVCC+Database+Engines+%26+Raft+Consensus+Clusters;Zero-Copy+Linux+io_uring+%26+SIMD+Vector+Search;Powered+by+Coffee%2C+Cargo+%26+Cyberpunk+Anime" alt="Irshad Ali typing tagline" />
</p>

<div align="center">
  <code>Rust (unsafe_code = forbid)</code> ·
  <code>Distributed Systems</code> ·
  <code>MVCC &amp; Raft</code> ·
  <code>Linux io_uring &amp; eBPF</code> ·
  <code>WASM / WASI</code> ·
  <code>AI &amp; Vector Search</code>
</div>

---

## 👋 About Me

I'm **Irshad Ali** — a systems programmer and architect obsessed with **low-latency execution, memory safety, and mechanical sympathy**. I design and build distributed storage engines, zero-copy network proxies, WebAssembly sandboxes, and full-stack Rust platforms that stay fast under extreme load.

- 🦀 **Pure Rust & Systems Safety.** Building production services and engines with `unsafe_code = "forbid"`, Tokio async actors, and zero-cost abstractions.
- 🗄️ **Storage & Consensus Internals.** Embedded MVCC SQL engines (slotted-page B+ trees, group-commit WAL) and linearizable Raft state machines.
- ⚡ **Kernel-Level Performance.** Linux `io_uring` SQPOLL rings, zero-copy `splice(2)` TCP forwarding, eBPF observability, and AVX-512 / NEON SIMD kernels.
- 🧠 **AI & Edge Infrastructure.** HNSW vector search engines with scalar quantization and sub-millisecond WASI serverless sandboxes.
- ⚔️ **Anime & Craft.** Big fan of *Solo Leveling*, *Ghost in the Shell*, and *Steins;Gate* — bringing the same clean cybernetic aesthetic to terminal tooling and web UIs.

<details>
  <summary><strong>🔭 Currently building &amp; exploring</strong></summary>

<br />

- **[irshadlab/siar](https://github.com/irshadlab/siar)** — Zero-infrastructure, multi-transport, offline-first decentralized messaging and delay-tolerant networking (DTN) with Loopix mixnet &amp; Sphinx packets in pure Rust.
- **[irshadlab/aequora](https://github.com/irshadlab/aequora)** — Database-neutral, server-authoritative, local-first synchronization engine written in Rust.
- **[aequora-site](https://github.com/irshadali5/aequora-site)** — Technical portal, 36 system architecture specifications, 66-crate API matrix, and interactive protocol simulator for Aequora Sync.
- **[siarpdf](https://github.com/irshadali5/siarpdf)** — Pure-Rust, grep-like CLI for fast full-text searching across PDF documents.

</details>

---

## ⚡ System Status

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/anime-status-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./.github/assets/anime-status-light.svg" />
    <img src="./.github/assets/anime-status-dark.svg" alt="Irshad Ali — System Status and Engineering Attributes" width="100%" />
  </picture>
</p>

---

## 🚀 Featured Work

### 🛰️ [irshadlab/siar](https://github.com/irshadlab/siar) — Survivable Identity & Autonomous Routing

> A reusable, zero-infrastructure, multi-transport, offline-first decentralized messaging and **delay-tolerant networking (DTN)** platform written in **pure Rust**.
> Built for censorship- and partition-resilient communication over **BLE, Wi-Fi Direct, and Wi-Fi Aware**, with **MLS** encryption and anonymity powered by **Loopix mixnet**, **Sphinx packets**, and the **Nym network**.
>
> `Rust` · `DTN` · `Mixnet (Loopix / Nym)` · `Sphinx` · `MLS` · `P2P Mesh` · `BLE / Wi-Fi Direct`

### 🔄 [irshadlab/aequora](https://github.com/irshadlab/aequora) — Local-First Synchronization Engine

> A **database-neutral, server-authoritative, local-first synchronization engine** written in **Rust**.
> Synchronizes **typed domain operations and authoritative state transitions** across clients and servers — rather than raw SQL, database pages, or vendor-specific write-ahead logs.
>
> `Rust` · `Local-First` · `Sync Engine` · `Postgres` · `Authoritative State`

<br />

| Project | What it is | Stack |
| :-- | :-- | :-- |
| 🌐 **[dev](https://github.com/irshadali5/dev)** | A self-hostable personal publishing platform compiled into a single binary with **`unsafe_code = "forbid"`**. | Combines **Leptos (SSR + WASM hydration)**, **Axum**, **Stoolap** (embedded MVCC SQL), and **Tantivy** (full-text search) — plus built-in RSS/Atom/JSON feeds, dynamic OpenGraph generation, Argon2 + Passkeys/WebAuthn auth, and interactive `/tools` (Rust runner, SLA calculator, Raft quorum planner). |
| 🏗️ **[forgeyard](https://github.com/irshadlab/forgeyard)** | Cloud-native distributed build, CI/CD orchestration, and codebase intelligence engine. | Rust · Distributed Systems · CI/CD |
| 📄 **[siarpdf](https://github.com/irshadali5/siarpdf)** | Pure-Rust, grep-like command-line tool for searching text-bearing PDF files. | Rust · CLI · Search |
| 🌙 **[night](https://github.com/irshadali5/night)** | Experimental systems & tooling exploration written in Rust. | Rust · Systems |

---

## 🛠️ Engineering Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=rust,cpp,wasm,linux,postgres,sqlite,git,githubactions&theme=dark" alt="Core: Rust, C++, WebAssembly, Linux, PostgreSQL, SQLite, Git, GitHub Actions" />

</div>

| Domain | Technologies & Practices |
| :-- | :-- |
| **Languages & Core** | Rust (`unsafe_code = forbid`), C++20 / C, SQL, WebAssembly / WASI |
| **Distributed Systems & Storage** | Stoolap (Embedded MVCC), LuxDB, KiviDB, PostgreSQL, Raft Consensus, Tantivy |
| **Networking & Performance** | Pingap (Pingora Reverse Proxy), Linux `io_uring` & `epoll`, Zero-Copy TCP Splicing, SIMD (AVX-512 / NEON), gRPC / Tonic, Tokio |
| **Systems, Containers & Security** | Kiri (Rust Container Runtime), Linux eBPF, Argon2, WebAuthn / Passkeys, MLS / Sphinx / Mixnet |

---

## 📊 Open Source Signals

<div align="center">
  <img src="./.github/assets/metrics.base.svg" alt="GitHub activity summary" width="49%" />
  <img src="./.github/assets/metrics.languages.svg" alt="Most used languages" width="49%" />
</div>

<div align="center">
  <img src="./.github/assets/contributions-3d.svg" alt="3D isometric contribution calendar" width="88%" />
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/snake.svg" />
  <img src="./.github/assets/snake.svg" alt="Contribution graph snake animation" width="100%" />
</picture>

<sub align="center">

All metrics and contribution graphs above are generated automatically by GitHub Actions and committed to this repository — zero broken external embeds.
Setup guide in **[docs/PROFILE_SETUP.md](./docs/PROFILE_SETUP.md)**.

</sub>

---

## 💬 Let's Build Together

Open to **Principal / Staff Systems** roles, **distributed storage & networking** challenges, and **high-performance Rust** collaborations.

<p align="center">
  <a href="https://irshadali.org/"><img src="https://img.shields.io/badge/Portfolio-irshadali.org-7C3AED?style=for-the-badge&labelColor=0D1117&logo=rust&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/irshadali5"><img src="https://img.shields.io/badge/Connect-LinkedIn-06B6D4?style=for-the-badge&labelColor=0D1117&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:contact@irshadali.org"><img src="https://img.shields.io/badge/Say%20Hi-contact%40irshadali.org-34D399?style=for-the-badge&labelColor=0D1117&logo=protonmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <sub><em>"El. Psy. Kongroo."</em> — Built with pure craft, safe Rust, and a love for great systems.</sub>
</p>
