> Updated with each release. Check [Discord](Links) for the latest news between releases.

---

## Latest Release - v3.2.5

### Fixed in v3.2.5

- **CUE+BIN ISO9660 - path table in later section** - Discs where the path table spans multiple BIN sections (e.g. PalmOS) reported `FFFFFFFFFFFFFFFF` directory sizes, causing all files to be misread. NKit now pre-registers the root directory before the path table section is encountered so the FST cursor is seeded correctly
- **CUE+BIN ISO9660 - multi-area raw sector framing** - Multi-area CUE+BIN images (e.g. CDTV discs combining a data track with audio tracks) stored and reconstructed data from the wrong disc offset. The BufferStream cursor is now explicitly reset at each area boundary, so every section reads from the correct physical position regardless of how much look-ahead the previous section consumed
- **NKDS - duplicate image verify** - When an image was detected as a duplicate and rolled back (already in the DataStore), the verify step reported VerifyFailed even though the CRC was correct. The verify step is now correctly wired for the duplicate-rollback path; `ImageAlreadyExists` behaviour in the UI is unchanged
- **Exit code 0 for missing input** - `nkit <task> --in nonexistent.iso` and `nkds add nonexistent.zip` both returned exit 0 when no matching files were found; both now return exit 1

---

## v3.2.4

### Fixed in v3.2.4

- **UI - startup crash on Windows** - Tray icon asset URI used a hardcoded assembly name that did not match the actual output name; URI is now derived from the assembly at runtime
- **UI - blank window title in taskbar** - The taskbar button for NKit.UI and NKDS.UI showed no title; fixed via a `WindowDrawnDecorations` title style
- **NKDS add hang at ~49%** - `BinaryTransaction.CommitAsync` blocked indefinitely on shard flush; commit path is now fully async with cancellation token threading and a 60-second watchdog on dispose
- **WiiU CDN images - missing extension** - `.cdn` files were stored with no extension, making them unrecognisable in the DataStore after a dedupe round-trip
- **PSP Go / Dreamcast UDF crash** - UDF discs containing a descriptor with `TagId=0` caused a `NullReferenceException` in `FstIsoUdf.processFileSet`
- **WiiU CDN export routing** - Exporting a CDN image failed with "Task: [Convert] not supported for [WiiU:TmdApp] => [cdn]"
- **Storage Analysis - negative saved space** - Lossless ISO9660 sets displayed a negative "Saved Space" value; replaced with an amber "Block Overhead" label
- **UI - Windows Update restart crash** - Closing the main window during OS shutdown threw `InvalidOperationException`; `TryShutdown` is now wrapped in a try-catch
- **NKDS UI - Create Set dialog crash on Linux** - `MinHeight = Height` threw when `Height` was `NaN` on Linux
- **NKDS UI - tray icon crash on Linux exit** - Tray icon is now Windows-only
- **NKDS UI - Create Set folder path truncated on Linux** - Path limit raised to 4096
- **NKDS UI - hash columns not monospace** - CRC32 and XxHash64 columns now use a monospace font
- **NKDS UI - mount error contrast** - Mount error message background contrast increased
- **NKDS UI - elapsed timer overflow** - Timer display wrapped at 24 hours during long batch runs

### Changed in v3.2.4

- **Avalonia upgraded to 12.2.1** - includes X11 software rendering on Linux to prevent post-dialog window freezes
- **Forward-only file I/O** - `FileOptions.SequentialScan` applied to source image reads, shard writes, and output writes

---

## v3.2.3 ⚠️ Yanked

> Both UIs fail to start on Windows due to a tray icon asset URI bug. Use v3.2.4.

---

## v3.2.2

### Bug Fixes in v3.2.2

- **GC NKit ISO read corruption** - Some discs decoded incorrectly when the relocated-DOL path fired against a junk-encoded FST file at the same compact-source position, corrupting the decoded layout
- **Pipeline hang on slow or network-backed storage** - `async Task.Run` pipeline stages blocked thread-pool threads under DataStore lock contention, stalling indefinitely. All stages now use dedicated `LongRunning` threads with `BlockingCollection<T>` queues
- **Pipeline hang - GC compaction inlining** - Background GC compaction could prevent `completed.CompleteAdding()` from firing by inlining a continuation on a GC worker thread
- **NKDS add hang before verify** - `BlockWriter.InsertBlockWithCompression` had no cancellation token on its semaphore wait, blocking indefinitely if all slots were occupied on cancellation
- **Linux system install - config and persistence** - Config writability guard was missing; settings not persisted correctly; CSD title not updating after save
- **macOS NKDS bundle** - Bundle named `NkdsUi.app` instead of `NKDS.app`; `nkds-ui.yaml` missing from macOS packages; zip folder layer incorrect
- **CHD damaged hunk crash** - NKit no longer crashes on CHD files containing a damaged or unreadable hunk
- **RVZ conversion thread leak** - `CircularSequenceQueue` threads were never disposed, causing ~17 leaked threads per image in batch processing
- **NKDS CD sector typing - Mode 1 areas** - Sectors in Mode 1 tracks with a coincidental `0x02` mode byte were misclassified as Mode 2, causing 8 bytes per sector to return as zeros on export
- **NKDS Wii formatter null dereference** - Latent null dereference in the Other-area item selection predicate; no current input triggered it but scan-file reconstruction would crash
- **NKDS expand - CSO-stored images** - PS2 DVD ISOs stored as CSO could not be exported; routing now also matches `cso`, `cso2`, and `zso`
- **NKDS expand - non-standard CUE+BIN** - Discs with data beyond the last declared CUE track crashed on export with `IndexOutOfRangeException`; extra data is now preserved losslessly
- **NKDS exit codes** - `nkds add` and `nkds export` returned exit 0 on `VerifyFailed`; error detection now matches `nkds verify` behaviour
- **NKDS stats - image count always zero** - `nkds stats`/`nkds sets` always showed `Images: 0` and `Total Size: 0 B`; display-only defect, all image records were intact

---

## v3.2.1

### New Features in v3.2.1

- **NKDS Fast compact** (`CompactSetFast`) - index-only compaction that rebuilds the block index delta chain without touching shard files. Runs in seconds; exposed in the CLI, interactive CLI, and UI
- **NKDS Sequential shard compaction** - full compact now processes one shard at a time with a `.compact.progress` file so an interrupted compact can resume. Peak disk space is bounded to roughly 2× one shard
- **NKDS Compact: large block index support** - new `LargeByteArray` removes the 2 GiB hard limit that caused OOM failures on dense block indexes
- **NKDS UI improvements** - pending CRC display, `AlreadyExists` filter in dat checker, rename lock during dat verification
- **NKit UI** - version tooltip on the logo

### Bug Fixes in v3.2.1

- **7z archive read corruption** - GrindCore 0.10.0 fixes an out-of-bounds read in the native Brotli/7z path that caused silent data corruption
- **GC/Wii NKDS zero-fill gap storage** - zero-fill gaps (`FillByte=0x00`) were reconstructed as NJunk instead of zeros. Affects Datel discs (Action Replay, FreeLoader) and Cube CD coverdiscs - compact and re-add to repair any existing entries
- **Dat name parsing for multi-part images** - game name now read from the correct attribute, fixing mismatches for multi-part dat entries
- **Linux/macOS config fixes** - system mode config path resolution and first-run setup corrected

### Changed in v3.2.1

- **WiiU default format** - changed from `wux/app` to `wux/wua`
- **NKit UI** - WiiU format labels updated: "TMD" → "APP", added "WUA" and "Loadiine"
- **Dependencies** - Avalonia 12.1.5, GrindCore 0.10.0, xunit 4.0.2

---

## v3.2.0

### New Features in v3.2.0

- **GameCube nkit.iso conversion** - full lossless GameCube NKit ISO support. Converts any GameCube source to `.nkit.iso` with byte-identical output matching NKit v1. Handles relocated DOLs, zero-size FST files, and custom disc layouts. The canonical format name is `nkitiso`; the `.nkit.iso` file extension alias continues to be accepted
- **WiiU dual-format config** - WiiU image format and index format can now be configured independently. Set `image=wux` and `index=app`/`wua`/`loadiine` in any combination rather than being forced to a single format pair
- **ZArchive parallel compression** - WUA output now uses thread-local ZStd compressor contexts, enabling parallel per-block compression and significantly reducing conversion time on multi-core systems

### Bug Fixes in v3.2.0

- **Wii NKit ISO restore** - corrected two distinct categories of decode bug affecting a range of Wii images. Four NKit v1 protocol bugs affecting data-partition junk context, FST file sizes for junk-encoded entries, and gap source-cursor synchronisation. A separate wiped-partition decode bug where partitions with a null game ID were decoded with the wrong NKit source layout, corrupting all subsequent data; this affected Wii system and install disc types that use the null-ID partition encoding
- **ISO9660 DataStore round-trip** - fixed two round-trip failures for ISO9660 discs containing gap content before the FileSystem section, affecting PS2, PSP, and other CD/DVD-based systems
- **PS3 Extract: file size overflow** - `Buffer.TestRangeBounds` overflow caused inflated file sizes to be reported during PS3 disc extraction
- **UDF file size** - `ExtentLength` could exceed `InformationLength` on some UDF volumes, producing oversized reads
- **WUX memory usage** - fixed unbounded `ImageBlockReader` cache growth during WUX-to-WUA conversion
- **Thread-pool starvation and deadlocks** - eliminated thread-pool starvation under sustained load; fixed `BlockingThreadQueue` deadlock; fixed spurious debugger exceptions on task cancellation
- **Memory and handle leaks** - fixed thread, file-handle, and memory leaks at end-of-image-processing and on error paths; temp directory is now cleaned up on error for index-format output
- **Name sanitization** - `CleanseFileName` now substitutes `:` with `-` before the general invalid-character sweep, so dat descriptions such as `Title: Subtitle` produce the more readable `Title- Subtitle`. NKDS name sanitization now delegates to this shared method
- **VFS name safety** - fixed name disambiguation dot-splitting and VFS mount name character validation

---

## v3.1.0

### New Features in v3.1.0

- **WiiU WUA support** - reads and writes WUA (`.wua`) ZArchive images. Convert WUD/WUX/ISO to WUA or other index-based formats. WUA is a compressed ZArchive container storing decrypted WiiU content in `code/content/meta` layout
- **WiiU Loadiine support** - reads Loadiine folder sources (decrypted `code/content/meta` directory tree) and converts to WUA, AppTmd or other WiiU formats
- **WUA ↔ Loadiine conversion** - bidirectional conversion between WUA and Loadiine formats
- **WUA/Loadiine → AppTmd conversion** - converts decrypted WUA or Loadiine content to installable NUS AppTmd packages (verified working on hardware)
- **ZArchive container support** - full ZArchive read/write pipeline integration
- **Folder-format pipeline integration** - WUA and Loadiine sources work with all NKit tasks (scan, extract, convert, dedupe)

### Bug Fixes in v3.1.0

- **NKDS - ISO9660 non-standard sector bytes not restored on verify** - Mode2 sectors with non-standard intermediate bytes are now correctly packed and restored
- **NKDS - ISO9660 integer overflow crash on malformed PVD** - a 64MB FST buffer cap prevents a crash on discs with unrealistically large sector counts in the PVD
- **NKDS - ISO9660 FileSystem records overwriting File data** - ImageBuilder now skips FileSystem writes that overlap an already-committed File area, fixing reconstruction corruption
- **NKDS - BlockPadding stride conversion** - BlockPadding records are no longer passed through the stride size conversion, fixing verify failures for images with sector padding
- **NKDS - BlockWriter threading** - `WaitAll` now uses event signalling instead of a 100 ms polling loop; the semaphore is acquired after the per-key lock is released, removing a potential deadlock

---

## v3.0.1

### Bug Fixes in v3.0.1

- **PS2 NKDS VerifyFailed for mixed Mode2 CUE+BIN images** - PS2 disc images using mixed Mode2 tracks in CUE+BIN format now store and verify correctly
- **PS2 NKDS VerifyFailed: uncovered FS gaps missed** - a stale parallel-stage FST caused newly stored gaps to be missed, producing false verification failures
- **ISO9660 FST gap analysis regression** - directory entries resolved via the refactored `processDirectory` path were incorrectly included in gap analysis; now correctly skipped (regression from the v3 refactor)
- **Xbox beta disc support** - adds recognition of a known XGD1 beta disc (slightly larger than standard OG discs) and a known XGD3 beta disc (same size as XGD3v0 but with different video ISO lengths) - thanks [@Deterous](https://github.com/Deterous)

---

## v3.0.0

### What's New in v3

- **New interactive CLI** - run `nkit` or `nkds` with no arguments (or drop a file onto them) to launch a guided builder. Shows the equivalent command so it doubles as a way to learn the CLI. Both apps also detect when a file is dropped on them and pre-seed it into the interactive builder.
- **New verb-based CLI** - `nkit convert`, `nkds add`, `nkds mount` etc. with modern `--long` / `-short` options. Config keys and CLI names match.
- **New processing core** - async parallel pipeline (Input → PreProcess → Process → Output) with autoscaling workers. Live progress bar with throughput and stage stats.
- **Console colours** - log lines coloured by scope and task; Verify outcomes green/red.
- **NKDS compaction fixed** - v3 introduced validate-before-replace and promote-or-delete crash recovery for compaction. See [NKDS Data Safety](NKDS-Data-Safety).
- **NKDS dat verification** (UI) - load dats, classify images as Correct/Badly Named/Wrong CRC/Missing, auto-rename.
- **Config auto-setup** - both `nkit` and `nkds` create the full folder tree (`dats/`, `keys/`, `fix/`, `out/`, …) and copy a default config on first run.
- **FUSE/Dokan improvements** - stale mount cleanup, cleaner unmount on set close, cursor restored after interactive mode on Linux.
- **Window titles** - taskbar and alt-tab now show `NKit vX.Y.Z` / `NKDS vX.Y.Z` across all platforms.

---

## Known Issues

| Area | Issue | Workaround |
|------|-------|------------|
| Windows | Antivirus false positive on first run | Whitelist the executables. All builds are automated and unsigned (native AOT). |
| Linux | glibc error on older distros | Use the legacy build (glibc 2.27+, Ubuntu 18.04+). |
| macOS | Gatekeeper blocks unsigned binaries | See [macOS setup](#macos-gatekeeper) below. |
| VFS | Requires extra software | Windows: [Dokan](https://github.com/dokan-dev/dokany/releases). Linux: FUSE 3. macOS: [FUSE-T](https://www.fuse-t.org/). |
| Linux terminal | Resizing the terminal during processing may clip log lines | Known Spectre.Console limitation. Minimised in v3.0.0 - the live region resets on resize. |

---

## macOS Gatekeeper

Builds are not code-signed (an Apple Developer certificate will be purchased from donations).

**CLI build:**
```bash
xattr -d com.apple.quarantine nkit nkds
chmod +x nkit nkds
```

**UI build** - the zip contains `NKit.app`, `NKDS.app`, and two sign helper scripts. Run each helper once to ad-hoc sign:
```bash
./RunMeToSignNKit.command
./RunMeToSignNKDS.command
```

Both methods can be supplemented by **System Settings → Privacy & Security → Open Anyway** if macOS blocks the app after signing.

---

## Upcoming

See the [Roadmap](Roadmap) for planned features.

## How to Stay Updated

- **[Discord](Links)** - fastest way to get news and ask questions
- **[GitHub Releases](https://github.com/Nanook/NKit/releases)** - all release downloads
