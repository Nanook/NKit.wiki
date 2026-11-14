NKit 3 is a multiplatform (CLI + UI) disc image processor written in C#/.NET 10 (native AOT compiled). Primarily aimed at game preservation; capable of reading multiple formats, containers and archives for various systems. No .NET runtime required - download and run.

NKDS (NKit DataStore) extends NKit with content-addressed block storage, deduplication, compression, virtual filesystem mounting, and folder storage. See the [NKDS](NKDS) page for full details.

## Applications

| App | Type | Description |
|-----|------|-------------|
| `nkit` / `nkit.exe` | CLI | Disc image processing (convert, extract, scan, verify, fix, dedupe) |
| `nkit-ui` / `nkit-ui.exe` | GUI (Avalonia) | Same features with drag-and-drop, progress, visual config |
| `nkds` / `nkds.exe` | CLI | DataStore management (add, mount, export, compact, verify) |
| `nkds-ui` / `nkds-ui.exe` | GUI (Avalonia) | Full DataStore UI with storage analysis, per-image stats, mounting |

## System Summary

The following features are currently supported.

### GameCube

- Retail / Non-Retail (e.g. System images / Action Replay) / Customs
- Reads ISO / GCM / CISO / WBFS (+ split) / ISO.DEC / WIA / RVZ / NKit (ISO / GCZ)
- Writes Lossless ISO / CISO / WBFS / RVZ (ZStandard / LZMA/2 / Uncompressed) / NKit ISO (`nkitiso`)
- Writes Lossy (Regular) CISO / WBFS
- File Extract for all formats (Masks and Regex)
- Fix region hacks / Unscrub reordered files
- Truncated / Oversized images
- ISO Dedupe and reconstruct
- File system support
- NKit Scan Output
- Dedupe and recreate images
- Process from archives without temp file or caching ISO / GCM / CISO / WBFS / ISO.DEC / RVZ (All NKit created / most Dolphin created)
- Optional Rename to matched dat item
- Verify against internal checksums (where available) / dat / nkit scan

### Wii

- Retail / RVT-R / RVT-H / Non-Retail (e.g. Freeloader) / Customs
- Reads ISO / CISO / WBFS (+ split) / WIA / RVZ / ISO.DEC / NKit (ISO / GCZ)
- Writes Lossless ISO / CISO / WBFS / RVZ (ZStandard / LZMA/2 / Uncompressed)
- Writes Lossy (Regular) CISO / WBFS
- File Extract for all formats (Masks and Regex)
- Fix region hacks / Unscrub / Correct Update Partition insert / add missing channel/VCs to match dat
- Missing + Filled Update Partitions - including system images with incrementing Int32s
- Truncated / Oversized images
- Scrub Detection
- Ticket / TMD Cert Validation and Fake signing detection
- ISO Dedupe and reconstruct
- File system support
- NKit Scan Output
- Read from archives without temp file or caching ISO / GCM / CISO / WBFS / ISO.DEC / RVZ (All NKit created / most Dolphin created)
- Optional Rename to matched dat item
- Verify against internal checksums / dat / nkit scan

### WiiU

- Reads WUD / WUX / CDN / APP / WUA (ZArchive) / Loadiine folder
- Writes WUD / WUX / APP / WUA / Loadiine
- File Extract for all formats (Masks and Regex)
- Retail / Non-Retail (e.g. Dev Discs)
- Key lookup (files / zip / keys.txt brute-force)
- Key validation
- Ticket / TMD Cert Validation
- TmdApp folder source processing (multi-TMD)
- WUA - lossless ZArchive container (code/content/meta + title.tik/tmd/cert)
- Loadiine - decrypted folder layout (code/content/meta, no encryption)
- Convert between all WiiU formats. Single-file (WUD/WUX) can convert to any format; index-based (WUA/Loadiine/APP) convert between each other but not back to a single-file encrypted disc image
- File system support
- NKit Scan Output
- Process from archives without temp file or caching WUD / WUX / WUA
- Optional Rename to matched dat item
- Verify against dat / nkit scan

### ISO9660 Systems (PS1 / PS2 / PS3 / PSP / Dreamcast / Saturn / Sega CD / CD-i / PC Engine)

- File Systems and Extensions: UDF / ISO9660 / CD-XA / Joliet / Romeo / RockRidge / El Torito
- Reads ISO (Mode 1 / 2 + Form2) / Cue+Bin / GDI (Dreamcast)
- Reads ZSO / CSO (+ CSO2) / JSO / DAX
- Reads CHD (all versions)
- Writes ZSO / CSO (+ CSO2) - PS3 compressed as decrypted
- File Extract (Masks and Regex)
- All filesystems scanned in one pass
- ECC / EDC Validation
- Multi-Session support
- Dedupe and recreate images
- NKit Scan Output
- Process from archives without temp file or caching
- Optional Rename to matched dat item
- Verify against dat / nkit scan

#### PS3 Specific

- Key lookup (files / zip / keys.txt brute-force)
- PS3 Key validation
- PS3 Encrypt / Decrypt
- PS3 3k3y header support
- PS3 IRD+Files → ISO (Fix Task)
- PS3 IRD creation (FixExtract Task)
- Non-contiguous / interleaved file support (unique to NKit)

#### Dreamcast Specific

- Convert between Redump(CUE) ↔ Tosec(GDI) - including from CHD and Redump GDI

### Xbox / Xbox 360

- Reads XISO
- File Extract (Masks and Regex)
- File system support (XISO filesystem)
- Fix - rebuild XISO to ISO
- Dedupe and recreate images
- NKit Scan Output
- Process from archives without temp file or caching
- Optional Rename to matched dat item
- Verify against dat / nkit scan

### Default / ISO9660

- Any unrecognised ISO9660 image
- Reads ISO / CSO / ZSO
- Writes CSO / ZSO
- File Extract (Masks and Regex)
- Dedupe and recreate images
- NKit Scan Output
- Verify against dat / nkit scan

---

## Archive Support (Forward-Reading)

NKit is a forward-reading processor. Where possible, images are processed from archives without saving to disk or extracting to memory:

| Format | Split | Multi-Volume | Solid |
|--------|:-----:|:------------:|:-----:|
| Rar (1-5) | ✅ | ✅ | ✅ |
| Zip / ZipX | ✅ | ✅ | - |
| 7-Zip | ✅ | - | ✅ |
| GZip | ✅ | - | - |

ZStandard and XZ compression supported within Zip and 7-Zip archives.

---

## Batch Processing

- Images processed in batches or singularly
- Images can reside in the filesystem or within archives
- NKit scans paths/files and collates all candidates before processing
- Split images, multi-part archives and Cue/Bin/GDI processed as single logical images
- Automatic parallel Read/Process/Write streaming (worker count self-tunes to the machine)
- Delete source on success / skip if output exists

---

## NKit Scans

- YAML map of a full image (logical hybrid view of parts, layout, filesystem) - saved as `<name>.nkit.yaml`
- Container-independent (same image in ISO/WBFS/CISO/WIA/RVZ → identical scan)
- Encryption-independent (PS3 encrypted/decrypted → same scan)
- Useful for finding duplicates, diffs, and corruption
- Required by Dedupe for image reconstruction
- Older `.nkit` XML scans are still read for backwards compatibility

---

## Verification

- Multiple methods: InScanCompare, InChecksum, DatMatch, ScanCompare, DatLookup
- Automatic fallback chain based on available data
- Full support for No-Intro and Redump dat files (in directories or archives)

See the [Verify](NKit-Verify) page for detailed information.

---

## Configuration

- YAML config with portable/system modes
- Per-system parameter overrides
- Keyword expansion (`$appPath$`, `$system$`, `$date$`, etc.)
- Clone-and-rename workflow for task-specific tools
- Command-line parameter overrides

---

## Key Management

- `.key` (binary), `.dkey` (ASCII), `.keys` / `keys.txt` (multi-key text files)
- Side-by-side key lookup (imagename.key/dkey)
- Brute-force key matching (WiiU, PS3) - tries all cached keys automatically

---

## Result Output

Processed image results can be logged to a file where each line holds information about the image. CRCs and any verification results are included. This allows batch processing to be reviewed easily upon completion.

---

## Platform Support

| Platform | Architecture | Notes |
|----------|-------------|-------|
| Windows | x64, ARM64 | No runtime needed. SmartScreen bypass on first run. |
| Linux | x64, ARM64 | `chmod +x` then run. Legacy builds for older glibc. |
| macOS | Apple Silicon, Intel | Remove quarantine attribute on first run. |

All releases are native AOT binaries - fully self-contained, no .NET runtime installation required.
