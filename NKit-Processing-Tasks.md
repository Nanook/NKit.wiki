NKit performs various tasks when processing disc images. The following table shows current system support:

| System | Convert | Dedupe (NKDS) | Expand | Extract | Fix | FixExtract | Scan | Verify |
|--------|:-------:|:-------------:|:------:|:-------:|:---:|:----------:|:----:|:------:|
| GameCube | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Wii | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| WiiU | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| PS3 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| PS1 | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| PS2 | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| PSP | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| Dreamcast | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| Saturn | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| Sega CD | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| CD-i | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| PC Engine | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| Xbox / Xbox 360 | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ |
| Default / ISO9660 | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |

**Notes:**
- Convert is available for all systems (CSO/ZSO for ISO9660 systems, XISO for Xbox, full format matrix for GC/Wii/WiiU)
- Dedupe (NKDS) creates the `.nkds` DataStore format used by the NKDS apps. Can also be triggered via `nkit -task dedupe` or `nkds add`.
- ConvertSwap performs bidirectional conversion: compressed → expand, uncompressed → convert

---

## Scan

Process an entire image and output a YAML NKit scan (`<name>.nkit.yaml`). Scans are a logical hybrid map of the image and filesystems. All scan data is exposed to the NKit engine as it processes images. They also serve as a fingerprint — as they're YAML they can be compared easily to determine differences between similar images.

Scans are container-independent: the same image in ISO/WBFS/CISO/WIA/RVZ produces an identical scan. PS3 encrypted and decrypted versions also produce the same scan.

---

## Convert

Convert an image to another format.

### Wii / GameCube

| Read | Write To |
|------|----------|
| ISO / GCM / CISO / WBFS (+ split) / WIA / RVZ / ISO.DEC / NKit (ISO / GCZ) | ISO, CISO, WBFS, RVZ (ZStandard / LZMA/2 / Uncompressed) |

When converting to ISO, NKit uses the Expand task internally.

RVZ is a fresh implementation from the [spec](https://github.com/dolphin-emu/dolphin/blob/master/docs/WiaAndRvz.md). Fully compatible with Dolphin. Not binary-equal to Dolphin-created RVZ due to NKit inserting source checksums (XXHash64, MD5, SHA-1, CRC32) and minor encoding differences.

WBFS and CISO support both lossless and lossy (scrubbed) modes. NKit is the first app to create **lossless WBFS and CISO** — expanding back to full ISO produces a byte-identical result.

### WiiU

| Read | Write To |
|------|----------|
| WUD / ISO | WUD (Expand), WUX, APP, WUA, Loadiine |
| WUX | WUD (Expand), WUX, APP, WUA, Loadiine |
| CDN / APP / tmd folder | APP |
| WUA (ZArchive) | APP, Loadiine, WUA |
| Loadiine folder | APP, WUA, Loadiine |

When converting to ISO (WUD), NKit uses the Expand task. CDN/APP sources can only convert to APP. WUA and Loadiine are lossy formats — the decrypted content is re-encrypted with a synthetic key, so the output is not byte-identical to the original disc. WUA ↔ Loadiine conversion is also supported.

### Dreamcast

Convert between Redump (CUE+BIN) ↔ Tosec (GDI) — including from CHD and Redump GDI.

### PS3

- Encrypted ISO → Decrypted ISO (with 3k3y header support)
- Decrypted ISO → Encrypted ISO
- ISO → CSO / ZSO (compressed as decrypted)

### ISO9660 Systems (PS1, PS2, PSP, Saturn, Sega CD, CD-i, PC Engine)

- ISO → CSO / ZSO
- CSO / ZSO / DAX / JSO → ISO

### Xbox / Xbox 360

- XISO reading and conversion

---

## ConvertSwap

Bidirectional smart conversion:
- If input is compressed (RVZ, WBFS, CISO, WUX, CSO, ZSO) → expands to full format (ISO/WUD)
- If input is uncompressed (ISO, WUD) → converts to configured compressed format

Useful for the clone-and-rename workflow where a single app toggles between compressed and expanded formats.

---

## Expand

Expands images to their full native state:

| System | Output Format |
|--------|--------------|
| GameCube | ISO |
| Wii | ISO |
| WiiU | WUD |
| PS3 | ISO (encrypted, requires key) |

---

## Extract

Extract file systems from images. A folder is created based on the source image name and files from the filesystem are extracted to it. Supports wildcard masks and regex for filtering. See [File Masks](NKit-File-Masks) for details.

### GameCube

```
/sys
  apploader.img
  bi2.bin
  boot.bin
  fst.bin
  main.dol
/files
  opening.bnr
  ...
```

### Wii

```
/DATA
  /disc
    header.bin
    region.bin
  /files
    ...
  /sys
    apploader.img
    bi2.bin
    boot.bin
    fst.bin
    main.dol
  cert.bin
  h3.bin
  ticket.bin
  tmd.bin
/UPDATE
  ...
/CHANNEL
  ...
```

### WiiU

WUD/WUX discs extract with full partition layout. APP/CDN and WUA/Loadiine sources extract the decrypted file tree:

```
<image-name>/
├── SI/
│   └── 02/
│       ├── title.cert
│       ├── title.tik
│       └── title.tmd
├── UP0000000000000000000000000000/
│   └── <date>/
│       └── ...
└── GM0005000000000000000000000000/
    ├── code/
    │   ├── app.xml
    │   ├── <title>.rpx
    │   └── cos.xml
    ├── content/
    │   └── ...
    └── meta/
        └── ...
```

WUA and Loadiine sources produce the same structure — the title's `code/`, `content/` and `meta/` folders plus the `title.tik`, `title.tmd` and `title.cert` from the SI partition.

### Xbox / Xbox 360

Files are extracted from the XISO filesystem. Images with out-of-order files are expanded before processing.

### ISO9660 Based Systems (PS1, PS2, PS3, PSP, Dreamcast, Saturn, Sega CD, CD-i, PC Engine)

Files are extracted matching the disc filesystem as if mounted. PS3 files are decrypted if the key is present.

---

## Fix

Fix works differently depending on the system. Generally the FixInfo and FixFiles should be set, along with a dat to enable NKit to verify the image.

### GameCube

Repairs the following edits:
- Scrubbing (blanking of junk data)
- Moved files (compacted / rearranged)
- Modified AppLdr.bin / Fst.bin
- Region changes, title changes, header edits

Requires FixFiles (extracted via FixExtract):
```
/FixFiles
  appldr[20030916][1A2B3C4D].bin
  fst[IDXX120000][1A2B3C4D][11AA22BB][FFEE0099].bin
```

### Wii

Repairs:
- Scrubbing (blanking of junk data)
- Update partition removal
- Channel removal

Requires FixFiles (extracted via FixExtract):
```
/FixFiles
  11AA22BB33CC44DD55EE66FF77AA88BB99CC00DD_N_FFEE0099
  IDXX120000_01_ABCD_N_A1B2C3D4
  ...
```

### PS3

Builds an ISO from extracted JB/folder files using an IRD. Scans for `PS3_DISC.SFB`, reads `PARAM.SFO`, and locates the best-fit IRD for image reconstruction.

Non-contiguous / interleaved files are supported (unique to NKit — other IRD tools do not support this).

```
/FixFiles
  Game1.ird
  Game2.ird
  /LookupFixFiles
    File1.bin
    File2.bin
```

### Xbox / Xbox 360

Rebuild XISO to full ISO format.

---

## FixExtract

Extracts recovery files that can be used with the Fix task to repair images matching a dat entry.

**Note:** In the UI, FixExtract is located within the Extract task options.

### GameCube

Produces:
- `appldr[<date>][<crc>].bin`
- `fst[<gameId>][<appldrCrc>][<fstCrc>][<headerCrc>].bin`

### Wii

Extracts all non-game partitions:
- `<ContentSHA>_<N/K>_<FullPartitionCrc>` — Update Partitions
- `<PartitionId>_<ChannelNo>_<GameId>_<N/K>_<FullPartitionCrc>` — Channels / VC

### PS3

Creates IRD files matching the format used by existing community tools:
- `<ImageName> [<GameTitle>] [<ImageCrc>].ird`

---

## Verify

Attempts to verify the image using various methods. Two modes:
- `y`: Auto verify (default for the Verify task)
- `datLookup`: Force checksum lookup against a dat file

Methods used in order of preference:
1. Internal source image checksums
2. DatMatch (filename matched in dat)
3. ScanCompare (matched NKit scan file)
4. DatLookup (checksum lookup in dat)

See the [Verify](NKit-Verify) page for detailed information.

---

## Dedupe (NKDS)

Dedupe processes disc images through the NKit pipeline and stores them into an NKDS DataStore — a content-addressed block store with filesystem-level deduplication and Zstandard compression.

Unlike traditional compression which operates on individual files in isolation, NKDS deduplicates across your entire collection. Shared system updates, engine libraries, textures, and media files are stored once regardless of how many images reference them.

**Key characteristics:**
- ~80% space savings for typical collections
- Byte-perfect reconstruction — every stored image is verifiable
- Mountable as a virtual filesystem (Dokan on Windows, FUSE on Linux/macOS)
- Crash-safe with dual-header atomic commits

Dedupe can be triggered via:
- `nkit -task dedupe` — the NKit CLI dedupe task
- `nkds add` — the NKDS CLI add command
- The NKDS UI add function

See the [NKDS](NKDS) page for full DataStore documentation.
