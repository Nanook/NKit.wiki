# NKDS CLI Cheat Sheet

A collection of `nkds` command examples. For NKit CLI examples, see the [Cheat Sheet](NKit-CLI-Cheat-Sheet).

---

## NKit Parameter Pass-Through

The `add`, `ogmr`, `verify`, and `export` commands pass unrecognised options directly to the NKit engine. This means any valid NKit parameter can be appended to these commands — keys, dats, verification mode, parallelism, system filter, etc.

> **Note:** Not all parameter combinations have been tested. If you encounter unexpected behaviour with pass-through options, please report it on [Discord](Links).

### When are keys needed?

| System | When | Example |
|--------|------|---------|
| WiiU | Adding, verifying, or exporting WUD/WUX images | `-keys WiiUKeys.zip` |
| PS3 | Adding, verifying, or exporting encrypted ISOs | `-keys PS3Keys.zip` |

### When are dats useful?

| Scenario | Example |
|----------|---------|
| Verify stored images against known-good checksums | `-dat wii.dat -v datLookup` |
| Rename exports to match dat entries | `-dat wii.dat -outAsDatMatch y` |
| Validate during import that images match dat | `-dat redump.dat` |

### Common pass-through parameters

| Parameter | Description | Commands |
|-----------|-------------|----------|
| `-keys <path>` | Key files (directory, zip, or mask) | add, ogmr, verify, export |
| `-dat <path>` | Dat file (directory, zip, or mask) | add, ogmr, verify, export |
| `-v <mode>` | Verify mode: `y`, `n`, `datLookup` | add, ogmr, verify, export |
| `-system <name>` | Limit to one system | add, ogmr |
| `-parallelism <n>` | Concurrent stream depth | add, ogmr, verify, export |
| `-scanOut <path>` | Save NKit scan files | add, ogmr |
| `-consoleLevel <level>` | Output verbosity: `none`, `info`, `detail` | add, ogmr, verify, export |

---

## Create a Set

```bash
# Basic — 50 GiB shards, 64 KiB blocks (defaults)
nkds create --datastore D:\NKitData wii                             # Windows
nkds create --datastore /data/nkit wii                              # Linux

# Custom shard size
nkds create --datastore D:\NKitData psp --shard-size 10GiB

# Single-file embedded mode (perfect for per-game OGMR sets)
nkds create --datastore D:\NKitData portable --shard-size 0

# Custom block size
nkds create --datastore D:\NKitData highres --block-size 128KiB --shard-size 100GiB

# Using an explicit .nkds path (auto-resolves directory and set name)
nkds create --datastore D:\NKitData\wiiu.nkds
```

---

## Add Images

```bash
# Add from a folder
nkds add --datastore D:\NKitData\wii.nkds D:\WiiISOs               # Windows
nkds add --datastore /data/nkit/wii.nkds /mnt/isos/wii             # Linux

# Recursive scan
nkds add --datastore D:\NKitData\wii.nkds D:\WiiISOs --recursive

# Multiple input paths
nkds add --datastore D:\NKitData\multisys.nkds D:\WiiISOs D:\GCISOs --recursive

# WiiU — keys required for encrypted WUD/WUX
nkds add --datastore D:\NKitData\wiiu.nkds D:\WiiU --recursive -keys WiiUKeys.zip

# PS3 — keys required for encrypted ISOs
nkds add --datastore D:\NKitData\ps3.nkds D:\PS3 --recursive -keys PS3Keys.zip

# With dat verification during import
nkds add --datastore D:\NKitData\wii.nkds D:\WiiISOs -dat wii.dat -v datLookup

# Skip verification (faster import)
nkds add --datastore D:\NKitData\wii.nkds D:\WiiISOs -v n

# Skip archive scanning (only process raw files)
nkds add --datastore D:\NKitData\wii.nkds D:\WiiISOs --no-archives

# Use a custom NKit config
nkds add --datastore D:\NKitData\wii.nkds D:\WiiISOs -cfg nkit.yaml

# Limit to one system only
nkds add --datastore D:\NKitData\multisys.nkds D:\Mixed --recursive -system wii
```

---

## Add Directories (Folder Storage)

```bash
# Store a folder directly (no NKit pipeline — raw block dedup)
nkds adddir --datastore D:\NKitData\extras.nkds D:\Homebrew

# Store multiple MAME versions — shared ROMs deduplicate automatically
nkds adddir --datastore D:\NKitData\mame.nkds D:\MAME\0.261
nkds adddir --datastore D:\NKitData\mame.nkds D:\MAME\0.262
nkds adddir --datastore D:\NKitData\mame.nkds D:\MAME\0.263

# Specify a custom set name
nkds adddir --datastore D:\NKitData --set saves D:\MySaves
```

---

## OGMR — One Game, Many ROMs

Pre-built OGMR YAML files and the `dat_grouper.py` generation script are available in the [`OGMR` folder](https://github.com/Nanook/NKit/tree/main/OGMR) of the public repo. See the [OGMR wiki page](NKDS-OGMR) for full documentation.

```bash
# Basic batch import — creates per-game sets from YAML
nkds ogmr wii_ogmr.yaml --datastore D:\NKitData D:\WiiISOs --recursive

# Embedded single-file sets (portable per-game archives)
nkds ogmr wii_ogmr.yaml --datastore D:\NKitData D:\WiiISOs --recursive --shard-size 0

# With keys for WiiU
nkds ogmr wiiu_ogmr.yaml --datastore D:\NKitData D:\WiiU --recursive -keys WiiUKeys.zip

# With custom NKit config and dat
nkds ogmr wii_ogmr.yaml --datastore D:\NKitData D:\WiiISOs --recursive -cfg nkit.yaml -dat wii.dat

# Using --ogmr flag instead of positional argument
nkds ogmr --ogmr wii_ogmr.yaml --datastore D:\NKitData --input D:\WiiISOs --recursive
```

**OGMR YAML format:**
```yaml
games:
  - name: "Mario Kart Wii"
    masks:
      - '^Mario Kart Wii(?= \(|\.iso|$)'
  - name: "Wii Sports"
    masks:
      - '^Wii Sports(?= \(|\.iso|$)'
      - '^Wii Sports Resort(?= \(|\.iso|$)'
  - name: "007 - Quantum of Solace"
    masks:
      - '^007 - Quantum(?= \(|\.iso|$)'
```

---

## List Images

```bash
# List all images across all sets
nkds list --datastore D:\NKitData

# Filter by system
nkds list --datastore D:\NKitData --system Wii

# Search by name
nkds list --datastore D:\NKitData --search "Mario"

# Show soft-deleted (removed) images
nkds list --datastore D:\NKitData -r

# JSON output (for scripting)
nkds list --datastore D:\NKitData --format json

# Alias
nkds ls --datastore D:\NKitData
```

---

## List Sets

```bash
nkds sets --datastore D:\NKitData
nkds sets --datastore D:\NKitData --format json
```

---

## Storage Statistics

```bash
# Summary for all sets
nkds stats --datastore D:\NKitData

# Single set with per-image details
nkds stats --datastore D:\NKitData\wii.nkds --details

# YAML output
nkds stats --datastore D:\NKitData --format yaml
```

---

## Verify

```bash
# Verify all images in a set
nkds verify --datastore D:\NKitData\wii.nkds --mask *.iso

# Verify specific images
nkds verify --datastore D:\NKitData\wii.nkds --mask "Mario*"

# Verify against a dat file
nkds verify --datastore D:\NKitData\wii.nkds --mask *.iso -dat wii.dat -v datLookup

# WiiU — keys needed for encrypted content verification
nkds verify --datastore D:\NKitData\wiiu.nkds --mask *.iso -keys WiiUKeys.zip

# With custom NKit config
nkds verify --datastore D:\NKitData\wii.nkds --mask *.iso -cfg nkit.yaml

# Alias
nkds vfy --datastore D:\NKitData\wii.nkds --mask *.iso
```

---

## Export

```bash
# Export as full ISO (expand)
nkds export --datastore D:\NKitData\wii.nkds --mask *.iso -out C:\Temp
nkds export --datastore /data/nkit/wii.nkds --mask *.iso -out /tmp/export   # Linux

# Export as RVZ
nkds export --datastore D:\NKitData\wii.nkds --mask *.iso -out C:\Temp --format rvz:zstd:19:128k:16

# Export as WUX (WiiU — keys required)
nkds export --datastore D:\NKitData\wiiu.nkds --mask *.iso -out C:\Temp --format wux -keys WiiUKeys.zip

# Export as WBFS
nkds export --datastore D:\NKitData\wii.nkds --mask "Mario*" -out C:\Temp --format wbfs

# Export as CSO (PS1/PS2/PSP/PS3)
nkds export --datastore D:\NKitData\ps2.nkds --mask *.iso -out C:\Temp --format cso

# Export with dat-matched renaming
nkds export --datastore D:\NKitData\wii.nkds --mask *.iso -out C:\Temp -dat wii.dat -outAsDatMatch y

# Export with custom config
nkds export --datastore D:\NKitData\wii.nkds --mask *.iso -out C:\Temp -cfg nkit.yaml
```

---

## Mount

```bash
# Mount all sets — default view (images + filesystem)
nkds mount --datastore D:\NKitData --mount N:\                      # Windows
nkds mount --datastore /data/nkit --mount /mnt/nkit                 # Linux

# Mount a single set
nkds mount --datastore D:\NKitData\wii.nkds --mount N:\

# Filesystem view only (browse disc contents as folders)
nkds mount --datastore D:\NKitData --mount N:\ -fs

# Image view only (ISOs as files)
nkds mount --datastore D:\NKitData --mount N:\ -i

# All views including system metadata
nkds mount --datastore D:\NKitData --mount N:\ -i -fs -s

# Update mode — rename/delete images from file explorer
nkds mount --datastore D:\NKitData --mount N:\ -u

# Linux with ownership and multi-user access
nkds mount --datastore /data/nkit --mount /mnt/nkit --uid 1000 --gid 1000 --allow-other
```

**Unmount:** Press `Ctrl+C` in the `nkds mount` console, or use your OS unmount command (`umount` on Linux, eject on Windows).

---

## Remove / Restore / Compact

```bash
# Soft-delete images (data preserved in shards)
nkds remove --datastore D:\NKitData\wii.nkds --mask "Bad Dump*"
nkds rm --datastore D:\NKitData\wii.nkds --mask "Example Shovelware (USA).iso"

# Restore before compacting
nkds restore --datastore D:\NKitData\wii.nkds --mask "Accidentally Removed*"

# Permanently reclaim space (IRREVERSIBLE — removed images cannot be restored after this)
nkds compact --datastore D:\NKitData\wii.nkds
nkds cp --datastore D:\NKitData\wii.nkds
```

> **Best practice:** When replacing a bad dump with a good dump, don't compact in between:
> 1. `nkds remove` the bad dump
> 2. `nkds add` the good dump (deduplicates against still-present blocks)
> 3. `nkds compact` to clean up
>
> This avoids destroying shared blocks that the new dump would have reused.

---

## Rollback

```bash
# Revert set to the state at a specific image (undo additions after that point)
nkds rollback --datastore D:\NKitData\wii.nkds "Example Game (USA).iso"
```

---

## Size Syntax

Shard and block sizes accept these suffixes (case-insensitive):

| Suffix | Meaning |
|--------|---------|
| `KiB`, `KB` | Kilobytes |
| `MiB`, `MB` | Megabytes |
| `GiB`, `GB` | Gigabytes |
| `TiB`, `TB` | Terabytes |

Examples: `50GiB`, `10GB`, `64KiB`, `128KB`, `0` (embedded mode)
