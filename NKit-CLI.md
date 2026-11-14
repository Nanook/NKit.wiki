NKit is primarily a library with many features and options. The library uses a YAML config file to hold the various options. Applications using the library such as `nkit` can specify an alternative config if required.

This documentation reflects how the supplied command-line app (`nkit` / `nkit.exe`) functions. Please raise an issue if the app does not conform to this documentation and it will be bug fixed or the documentation updated.

## Interactive Mode

Run `nkit` with no arguments (or drop a file onto the executable) to launch the interactive guided builder. It walks you through picking a task and options, then shows the equivalent command line so it doubles as a way to learn the CLI. Dropping a file pre-seeds it as the input and asks only for the remaining options.

```bash
# Launch interactive builder
nkit

# Drop a file - interactive launches with the file pre-seeded
nkit "Super Mario World (USA).iso"
```

---

## Setup

NKit 3 releases are **native AOT binaries** - fully self-contained, single-file executables with no .NET runtime dependency. Download the appropriate archive for your platform and run directly.

### Windows

1. Download the Windows release archive and extract it
2. On first run, Windows SmartScreen may show "Windows protected your PC" - click **More info** → **Run anyway**
3. That's it. No runtime installation needed.

### Linux

1. Download the Linux release archive and extract it
2. Make the binaries executable:
   ```bash
   chmod +x nkit nkds nkit-ui nkds-ui
   ```
3. Run:
   ```bash
   ./nkit -task scan -in *.iso
   ```

Most modern distros (Debian 12+, Ubuntu 22.04+, Fedora 38+) have all required system libraries. If you encounter errors, check with `ldd ./nkit`.

Legacy builds (for older glibc systems) are also available.

### macOS

1. Download the macOS release archive and extract it
2. Remove the quarantine attribute:
   ```bash
   xattr -d com.apple.quarantine nkit nkds nkit-ui nkds-ui
   ```
3. Make executable and run:
   ```bash
   chmod +x nkit nkds nkit-ui nkds-ui
   ./nkit -task scan -in *.iso
   ```

Apple Silicon (M1/M2/M3/M4) uses the `osx-arm64` build; Intel Macs use `osx-x64`.

---

## Portable vs System Mode

On first run, NKit checks for a config file next to the executable:
- **Found** → Portable mode (everything in the same directory)
- **Not found** → System mode (config in OS-specific user location: `%APPDATA%\nkit` on Windows, `~/.config/nkit` on Linux/macOS)

---

## Input Parameters

This is a list of all input params supported by NKit. They can be set on the command line or read from a config file. By default `nkit.yaml` is loaded by the nkit app (matched by exe name). Parameter values in the config can be overridden by specifying them on the command line.

### Required Parameters

| Name | Description |
|------|-------------|
| `task` | Processing task to be performed. See [Processing Tasks](NKit-Processing-Tasks) |
| `in` | Input folder / file / archive / mask. See [File Masks](NKit-File-Masks) for detailed info. Config supports list format. Any bare CLI args (not `-name value`) are treated as input paths. |

**Supported Images:** iso / rvz / wud / wux / tmd / wbfs+wbf1 / ciso / iso.dec / wia / gcz / nkit.iso / nkit.gcz / cue+bin / gdi / dec.iso / chd / cso / zso / dax / jso / xiso / app

**Supported Archives:** zip / zipx / rar / 7z / gz (including split and multi-volume)

### Basic Parameters

| Name | Description | Default |
|------|-------------|---------|
| `out` | Output path. Filenames calculated from processed files | Source path |
| `tmp` | Temp path. Written here first, moved to `out` on completion | Source path |
| `r` | Scan input folders recursively. (Switch - presence enables.) | - |
| `arc` | Search inside archives for images: `y` / `n` | `y` |
| `v` | Verify: `y`, `n`, `datLookup` | `y` |

### Task-Specific Parameters

| Name | Description |
|------|-------------|
| `convert` | Target format string (e.g. `rvz:zstd:19:128k:16`, `wbfs`, `wux`, `wua`, `loadiine`, `apptmd`, `nkitiso`, `ciso`, `deciso`). `nkit.iso` is accepted as an alias for `nkitiso`. For systems with separate image and index formats (WiiU, PS1/PS2, Dreamcast), use `imageFormat/indexFormat` - e.g. `wux/wua` keeps the disc image as WUX while producing a WUA index, `wux/loadiine` for a Loadiine folder index. Default WiiU: `wux/app`. |
| `fixInfo` | Path to fix YAML (system-specific repair data) |
| `fixFiles` | Path to directory of recovery/fix files |
| `extract` | File mask or regex for Extract task filtering |

### General Parameters

| Name | Description | Default |
|------|-------------|---------|
| `system` | Limit scanning to specified system | All |
| `keys` | Path/mask to key files, folder, or archive | - |
| `dat` | Path/mask to dat files (supports archive masks) | - |
| `dat-match` | Rename output to matched dat entry: `y` / `n` | `n` |
| `dats-redump` | Folder/archive of Redump dat collection (auto-selected per system) | - |
| `dats-nointro` | Folder/archive of No-Intro dat collection (auto-selected per system) | - |
| `dats-tosec` | Folder/archive of TOSEC dat collection (auto-selected per system) | - |
| `base-in` | Base path for unrecognised images | - |
| `scan-out` | Save path for NKit scan files | - |
| `scan-in` | Path to load scans (for verify/dedupe) | - |
| `scan-format` | Scan output format: `Xml`, `YamlCompact`, `YamlVerbose` | `YamlCompact` |
| `console-level` | Console output: `none`, `info`, `detail`, `error`, `debug` | `info` |
| `log-level` | Log file detail level | `info` |
| `log` | Log file path | - |
| `results` | Enable per-image result logging: `y` / `n` | `n` |
| `results-out` | Results file path | - |
| `delete-processed` | Delete source on successful processing + verify: `y` / `n` | `n` |
| `skip-if-completed` | Skip if output file already exists: `y` / `n` | `n` |

### Keywords

Keywords can be used in path parameters. The default config uses them to dynamically specify file locations while processing.

| Keyword | Description |
|---------|-------------|
| `$appPath$` | Path of the executable |
| `$configPath$` | Configuration directory |
| `$userPath$` | User data directory |
| `$task$` | Current task (lowercase) |
| `$system$` | Current system (lowercase) - not valid for `in` or `tmp` |
| `$date$` | Current date as `yyyymmdd` |
| `$timestamp$` | Current timestamp as `yyyymmddhhmmss` |

---

## YAML Configuration Files

The config file specifies parameters and defaults for all NKit features. It serves as a reference allowing users to easily browse and edit settings.

Configuration parameters are split into types:

- **Root level** - Applied before processing begins
- **System level** - Per-system overrides (e.g. different dat paths per system)

System level params override Root level parameters of the same name when present. The params `task`, `system`, `in`, `r`, `arc`, `logOut`, `logOutLevel`, `consoleLevel` are root level only.

The default `nkit.yaml` can be overridden with the `-cfg` parameter:

```
nkit -cfg other.yaml -task scan -in *.*
```

Disable config entirely:
```
nkit -cfg n -task convert -in *.iso -convert rvz
```

### Per-System Values

Params can be specified per system by prefixing:
```
nkit *.iso -task convert -wii:convert rvz:zstd:19:128k:16 -gamecube:convert rvz:zstd:19:64k:8
nkit *.iso -wii:dat Wii*.dat -gamecube:dat GC*.dat
```

---

## Clone Workflow

Clone the `nkit` executable and create a matching YAML for task-specific tools:

```
rvzconvert.exe + rvzconvert.yaml → rvzconvert *.iso (convert to RVZ)
wuxconvert.exe + wuxconvert.yaml → wuxconvert *.wud (convert to WUX)
```

Dragging files onto the cloned app processes them with the matching config. The bundled `rvzconvert` and `wuxconvert` demonstrate this pattern.

---

## Command-Line Overrides

Command-line parameters supplement the config file. Parameter names are prefixed with `-` in the format `-name value`.

Any parameters not in `-name value` format are treated as input (`in`) paths/masks. This allows dragging files onto the app to process them using the default config.

If you need to specify an input starting with `-`, use the `-in` parameter explicitly or prefix with `--` (everything after `--` is treated as input paths only).

### Examples

```bash
# Load default config, scan for iso files
nkit -task scan -in *.iso -r y

# Multiple inputs
nkit *.iso *.rvz "../other path/*.wbfs"

# Override one system's convert format
nkit *.iso -task convert -wii:convert wbfs

# Use alternate config
nkit -cfg rvzconvert.yaml *.iso

# Clone app (loads rvzconvert.yaml automatically)
rvzconvert *.iso

# No config, explicit params
nkit -cfg n *.iso -task convert -convert rvz:zstd:19:128k:16

# Everything after -- is treated as input
nkit -task scan -- -weirdly-named-file.iso another.rvz
```

---

## Progress Display

When processing images, NKit shows a live progress line with throughput for each of the three pipeline stages:

```
Dedupe [1/2]: .1.2.3.4.5  ~ 0m 12s  In:124MiB/s  Proc:98MiB/s  Out:87MiB/s
```

### What In / Proc / Out mean

| Stage | What runs here | Threading |
|-------|---------------|-----------|
| **In** | Reading and decoding the source image (format detection, container decode, raw sector reads) | Serial |
| **Proc** | CPU-heavy work per section - Wii/WiiU decryption and hash validation/creation, PS3 de/encryption, junk generation, CRC/XXHash computation | **Parallel** (auto-scaling) |
| **Out** | Writing the output format in guaranteed section order - final CRC, output format encoding, file writes. Some formats such as RVZ compress blocks in parallel within this stage | Serial (ordered) |

### Why the numbers fluctuate

The throughput in each stage is not constant. Processing is not uniform across a disc - some sections require significantly more work than others (encrypted partitions, dense data areas, sections with large gaps). The numbers reflect actual throughput at that moment, so they rise and fall as the pipeline moves through different disc regions.

### The parallel stage

**Proc** auto-scales its worker count based on throughput feedback (hill-climbing). Currently the parallel work covers cryptographic operations and hash computation. Block compression for output formats like RVZ is performed in the Out stage rather than in parallel - this is a known planned improvement. Moving compression into the parallel stage requires tracking processed block checksums to know which blocks to compress and which to skip, and that work is deferred until the core is more stable.

If you see **Out** as the bottleneck (much lower than In and Proc), you are likely writing a compressed output format (RVZ, CSO) where compression is the limiting factor.

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Completed successfully |
| 1 | Completed with one or more failed images |
| 2 | Required parameters not specified |
| 3 | Config file error |
| 4 | Log file write error |
| 5 | Results file write error |
| 6 | Unknown error |
| 7 | Cancelled (Ctrl+C / SIGINT) |
