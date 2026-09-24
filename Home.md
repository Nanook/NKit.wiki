<p align="center">
  <img src="https://raw.githubusercontent.com/Nanook/NKit/main/NKit-Banner.jpg" alt="NKit" />
</p>

# NKit & NKDS Wiki

Welcome to the NKit and NKDS documentation.

This wiki is a starting point and will be revised based on user feedback and questions. If something is unclear or missing, let us know on [Discord](Links).

---

## Source Code

The source code is currently in a private repository while a final refactor is completed. This may take several weeks. Releases are fully functional in the meantime — the refactor is about code quality and structure, not features. Bug fixes continue alongside the refactor work.

---

## Downloads

Download the latest release from [GitHub Releases](https://github.com/Nanook/NKit/releases). All builds are native AOT binaries — no .NET runtime required.

---

## Current Status

See [Current Status](Current-Status) for recent changes, known issues, and what's coming next.

---

## NKit — Disc Image Processor

NKit is a multiplatform disc image processor for game preservation. Convert, extract, scan, verify, fix, and deduplicate disc images across 14 gaming systems.

| Page | Description |
|------|-------------|
| [NKit Features](NKit-Features) | System support, formats, archive handling, platform support |
| [NKit Processing Tasks](NKit-Processing-Tasks) | Task descriptions and system/task support table |
| [NKit CLI](NKit-CLI) | Command-line parameters, configuration, setup |
| [NKit CLI Cheat Sheet](NKit-CLI-Cheat-Sheet) | Quick examples for all tasks |
| [NKit Verify](NKit-Verify) | Verification methods and logic |
| [NKit File Masks](NKit-File-Masks) | Wildcard, archive, and regex mask syntax |
| [NKit File Scanning](NKit-File-Scanning) | How NKit discovers and groups input files |

---

## NKDS — NKit DataStore

NKDS is a deduplicated game-storage format that achieves ~80% space savings with virtual filesystem mounting. Built on NKit's processing engine.

> ⚠️ NKDS is currently experimental. Do not delete source images after storing them — keep backups until the format is fully proven.

| Page | Description |
|------|-------------|
| [NKDS](NKDS) | Core concepts, storage format, deduplication, VFS, configuration |
| [NKDS CLI](NKDS-CLI) | Command reference, options, quick start |
| [NKDS CLI Cheat Sheet](NKDS-CLI-Cheat-Sheet) | Quick examples for all `nkds` commands |
| [NKDS OGMR](NKDS-OGMR) | One Game Many ROMs — per-game set workflow |

---

## General

| Page | Description |
|------|-------------|
| [Current Status](Current-Status) | Recent changes, known issues, upcoming work |
| [Roadmap](Roadmap) | Planned features |
| [Credits](Credits) | Contributors and acknowledgements |
| [Links](Links) | All official links (Discord, YouTube, Ko-fi, GitHub, related projects) |
