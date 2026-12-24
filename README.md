### Oguzhan Ertas

**Senior AI / Product Engineer** · TypeScript, MCP & Agent Tooling, On-device ML, Rust · Open to 100% Remote (EMEA / US overlap)

Based in Istanbul. At [Reyz](https://reyz.ai), I trained and shipped an on-device bilingual (EN/TR) PII guard model in PyTorch and ONNX Runtime, built the evaluation gold-set pipeline, and owned Reyz Wrapped (a local Claude Code / Codex transcript skill and Cloudflare Workers app) plus `reyz.ai`. Previously Frontend Team Lead at [Atölye15](https://atolye15.com), where I led a shared component library redesign ([ui.baumappe.dev](https://ui.baumappe.dev)) across 5 microfrontends.

[erta.sh](https://erta.sh) · [CV (PDF)](https://erta.sh/oguzhan-ertas-cv.pdf) · [LinkedIn](https://www.linkedin.com/in/guzhane) · [oguzhan@erta.sh](mailto:oguzhan@erta.sh)

---

#### Selected Projects

| Project | What it is | Stack |
|---|---|---|
| **[Pinlet](https://pinlet.dev)** | Visual feedback tool pinning live UI comment threads across localhost, staging, and prod, with a hosted `@pinlet/mcp` server for coding agents. Used internally at Reyz. | TypeScript, WXT MV3, Hono, PostgreSQL, MCP, Fly.io |
| **[Ember](https://github.com/guzhane/ember-native)** ([site](https://guzhane.github.io/ember-native/)) | Native Rust media center for the Orange Pi 3 LTS (custom batched GLES2 renderer direct to DRM/KMS, zero-copy `libmpv` 1080p playback, ~54 MB RAM, 0.16% idle CPU) + LAN API and LG webOS TV app. | Rust, GLES2, DRM/KMS, libmpv, SQLite FTS, webOS |
| **[erta.sh](https://github.com/guzhane/erta.sh)** ([live](https://erta.sh)) | Interactive two-color pixel-art platformer portfolio (ordered dithering, mini-games, Gemini Q&A NPC) with a plain HTML mirror. | Astro, TypeScript, Cloudflare Workers, D1 |
| **[Molarchy](https://github.com/guzhane/molarchy)** ([site](https://guzhane.github.io/molarchy/)) | System cleaner and maintenance CLI for Arch Linux and Omarchy scanning 16 cache, log, Btrfs snapshot, and leftover categories with dry-run previews. | Go, Bash, Linux |
| **[omarchy-msi-charge-limit](https://github.com/guzhane/omarchy-msi-charge-limit)** | Omarchy bar widget to set battery charge limits on MSI laptops unsupported by `msi-ec`. | QML, Linux |
| **[Pergamon](https://github.com/guzhane/pergamon)** *(WIP)* | Offline compressed web library in Rust built to run in under 64 MB RAM. | Rust, Axum, SQLite FTS5, Zstd/LZMA2, BLAKE3 |

---

#### Core Stack

- **AI & Agent Tooling:** MCP (Model Context Protocol), Agent Skills, Claude Code, Codex CLI, JSON Schema pipelines, PyTorch, Hugging Face, ONNX Runtime (FP32/INT8), Label Studio
- **Frontend & Product:** TypeScript, React 19, Next.js, TanStack Start/Router/Table/Form, Astro, Tailwind CSS, Shadcn/UI, Radix UI, Design Systems, WXT/MV3 Extensions
- **Backend, Edge & Systems:** Node.js, Hono, Cloudflare Workers & D1, Drizzle ORM, PostgreSQL, PocketBase, SQLite (FTS5/BM25), GraphQL (Apollo), Better-Auth, Rust (Axum, GLES2/DRM), Go, Bash
- **Testing & Infra:** Playwright, Vitest, Cypress, GitHub Actions, OpenTofu, Docker, Fly.io, Linux

---

#### Talk

- **Navigating Redesigns** *(BBT Connect, 2024)*: Lessons from redesigning a long-lived shared component library across 5 microfrontends.
