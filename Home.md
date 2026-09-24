<p align="center">
  <img src="https://raw.githubusercontent.com/Nanook/NKit/main/NKit-Banner.jpg" alt="NKit" />
</p>

**NKit** is a multiplatform disc image processor for game preservation — convert, extract, scan, verify, fix, and deduplicate disc images across 14 gaming systems, reading directly from archives with no temp files.

**NKDS** (NKit DataStore) extends NKit with a content-addressed block store: deduplicate your entire collection to ~80% space savings, then mount it as a virtual drive so emulators see regular ISOs with no extraction needed.

Both ship as native AOT binaries — no .NET runtime required. [Download the latest release](https://github.com/Nanook/NKit/releases) and run directly.

Source code: [github.com/Nanook/NKit](https://github.com/Nanook/NKit) — contributions and bug reports welcome.

---

## Where to Start

**I'm new — where do I start?**
→ [Getting Started](Getting-Started)

**I want to convert, scan, verify or extract disc images**
→ [NKit Features](NKit-Features) · [Processing Tasks](NKit-Processing-Tasks) · [CLI Reference](NKit-CLI)

**I want to store my collection and mount it as a virtual drive**
→ [NKDS Overview](NKDS) · [NKDS CLI](NKDS-CLI) · [OGMR — per-game sets](NKDS-OGMR)

**I want to understand the storage format and data safety**
→ [NKDS Storage Model](NKDS-Storage-Model) · [NKDS Data Safety](NKDS-Data-Safety) · [NKDS Binary Format](NKDS-Binary-Format) · [NkFs Format](NKDS-NkFs-Format)

**I want to embed NKit/NKDS in my own project**
→ [Architecture](Architecture) · [Developer Guide](Developer-Guide)

**I want to build from source or contribute**
→ [Getting Started](Getting-Started) · [Contributing](Contributing)

**I want to see what's changed or what's planned**
→ [Current Status](Current-Status) · [Roadmap](Roadmap)

---

## NKit — Disc Image Processor

| Page | Description |
|------|-------------|
| [NKit Features](NKit-Features) | System support, formats, archive handling |
| [NKit Processing Tasks](NKit-Processing-Tasks) | What each task does and which systems support it |
| [NKit CLI](NKit-CLI) | Full parameter reference, config setup, examples |
| [NKit CLI Cheat Sheet](NKit-CLI-Cheat-Sheet) | Quick copy-paste examples |
| [NKit Verify](NKit-Verify) | How verification methods work and when each fires |
| [NKit Scan Format](NKit-Scan-Format) | The `.nkit.yaml` scan file — structure, container independence, verification use |
| [NKit File Masks](NKit-File-Masks) | Wildcard, archive, and regex mask syntax |
| [NKit File Scanning](NKit-File-Scanning) | How NKit discovers and groups input files |

---

## NKDS — NKit DataStore

| Page | Description |
|------|-------------|
| [NKDS User Guide](NKDS-User-Guide) | Complete user guide — CLI commands, UI application, quick start, examples |
| [NKDS](NKDS) | Core concepts, deduplication, VFS, storage modes |
| [NKDS CLI](NKDS-CLI) | Full command reference and quick start |
| [NKDS CLI Cheat Sheet](NKDS-CLI-Cheat-Sheet) | Quick examples for all `nkds` commands |
| [NKDS OGMR](NKDS-OGMR) | One Game Many ROMs — per-game embedded sets |
| [NKDS Storage Model](NKDS-Storage-Model) | How writes, crash safety, and compaction work |
| [NKDS Data Safety](NKDS-Data-Safety) | What is safe, what compaction does, what changed in v3 |
| [NKDS Binary Format](NKDS-Binary-Format) | NKitDataStore on-disk binary format — shards, index, block map |
| [NKDS NkFs Format](NKDS-NkFs-Format) | NkFs compact binary filesystem format used inside NKDS images |

---

## Reference

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | Design principles and how NKit + NKDS fit together |
| [Developer Guide](Developer-Guide) | Embedding the libraries, contributing, testing |
| [Getting Started](Getting-Started) | Install, first run, quick start examples |
| [Contributing](Contributing) | Build from source, run tests, submit a PR |
| [Current Status](Current-Status) | Recent changes, known issues, upcoming work |
| [Roadmap](Roadmap) | Planned features |
| [Credits](Credits) | Acknowledgements |
| [Links](Links) | Discord, YouTube, Ko-fi, GitHub, related projects |
