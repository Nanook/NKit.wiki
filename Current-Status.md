# Current Status

> A living page — check back here for the latest updates, recent changes, and current known issues. This page will be maintained with each release.

---

## Recent Changes

### August 2026

- **NKDS launch** — First public release of NKDS DataStore (CLI + UI)
  - Content-addressed block storage with filesystem-level deduplication
  - Virtual filesystem mounting (Dokan/FUSE)
  - OGMR workflow for per-game sets
  - Folder storage for non-disc content
  - Supports all NKit systems (GameCube, Wii, Wii U, PS1, PS2, PS3, PSP, Dreamcast, Saturn, Sega CD, CD-i, PC Engine, Xbox, Xbox 360)
- **OGMR files published** — Pre-built game grouping masks for 8 systems (see [NKDS-OGMR](NKDS-OGMR))
- **Wiki updated** — Full documentation refresh for NKit 2 and NKDS

### Previous (NKit 2)

- Native AOT compilation — self-contained binaries, no .NET runtime required
- GrindCore statically linked — native compression (Zstandard, LZMA, ZLib, LZ4)
- Xbox / Xbox 360 support (Scan, Extract, Fix)
- PS3 Fix (IRD + files → ISO) and FixExtract (create IRDs)
- Dreamcast CUE ↔ GDI conversions including from CHD
- CSO/ZSO conversion for all ISO9660 systems
- RVZ LZMA/2 compression
- CHD support (all versions)
- Avalonia 12 UI with drag-and-drop on Linux
- Legacy Linux builds (Ubuntu 18.04+)
- Cross-platform: Windows, Linux, macOS (x64 + ARM64)

---

## Known Issues

| Area | Issue | Notes |
|------|-------|-------|
| Windows | Builds may be flagged as a virus by antivirus software | All builds are clean, automated GitHub Actions builds. This is a common false positive for unsigned native AOT executables. You may need to whitelist the files. |
| Linux | Binaries may fail with a glibc version error on older distributions | Use the legacy releases which support glibc 2.27+ (Ubuntu 18.04+). |
| macOS | Gatekeeper blocks unsigned binaries | See [macOS setup](#macos-gatekeeper) below. An Apple Developer certificate will be purchased from donations to sign future builds. |
| VFS | Requires additional software | Windows: [Dokan](https://github.com/dokan-dev/dokany/releases). Linux: FUSE 3. macOS: [FUSE-T](https://www.fuse-t.org/). |

---

## macOS Gatekeeper

macOS is currently the trickiest platform to set up due to Apple's Gatekeeper restrictions on unsigned binaries. The builds are not code-signed (an Apple Developer certificate costs $99/year — this will be purchased from donations).

**First-run steps:**

1. Attempt to run the app (double-click `nkit-ui` or run `./nkit` in Terminal)
2. You'll see an error: *"nkit" not opened — Apple could not verify "nkit" is free of malware...*
3. Open **System Settings → Privacy & Security**
4. Under the Security section you'll see: *"nkit" was blocked to protect your Mac*
5. Click **Open Anyway**
6. A second popup will appear about Apple not being able to verify NKit — click **Open Anyway** again
7. The app will now run. Subsequent launches won't be blocked.

Repeat for each binary (`nkit`, `nkds`, `nkit-ui`, `nkds-ui`).

**Alternative (Terminal method):**

Remove the quarantine attribute before running:
```bash
xattr -d com.apple.quarantine nkit nkds nkit-ui nkds-ui
chmod +x nkit nkds nkit-ui nkds-ui
```

**Note:** If you move the binary to a different location, macOS may re-quarantine it and you'll need to repeat the process.

---

## Upcoming

See the [Roadmap](Roadmap) for planned features.

---

## How to Stay Updated

- **[Current Status](Current-Status)** — This page, maintained with each release
- **[Links](Links)** — All official links (Discord, YouTube, GitHub, Ko-fi)
