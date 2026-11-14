NKit's aim is to encompass many of the features of useful tools used to process and manipulate game images. Tools that convert, scan, extract, fix, edit etc.

Many of these tools:

- Are out of development
- Are not available on all platforms
- Don't work in later versions of operating systems
- Are not open source
- Do not support batch operations
- Fail on some images

NKit aims to implement useful processing features and bring them up to date in one library for anyone to use. All requests and suggestions are welcomed.

---

## Planned / In Progress

The following features are currently planned or under active development. This list will change over time as features are implemented and new requests are approved.

### NKit Engine

- Reading Aaruf format
- Reading CDI (Padus DiscJuggler)
- Reading MDS+MDF (Alcohol 120%)
- Reading CCD+IMG+SUB (CloneCD)
- Reading High Sierra ISO
- Convert ISO9660 / Cue+Bin to CHD
- Convert to Aaru
- Dreamcast MIL-CD to CDI
- Full support for ISO9660 Form2 sectors (audio interleave)
- TOC format + SUB data support
- NDS Encryption / Decryption
- 3DS Support
- Vita Support
- Wii WAD Support
- WiiU WUA reading and writing ✅ v3.1.0
- Xbox GOD (Games on Demand) format
- ZArchive format ✅ v3.1.0
- Image building / modification (for modders)
- BinMerge support
- Additional disc image format reading (NRG, CCD)
- N64 big/little endian, rom header tools

### NKDS DataStore

- ISO9660 system dedupe improvements
- Additional VFS configuration options
- Cloud storage integration considerations
- Par2 / Reed-Solomon self-healing for shard data integrity

### NuGet Libraries (planned)

The following libraries are planned for NuGet release - not yet published:

| Package | Purpose |
|---------|---------|
| `NKit` | Disc image processing engine - embed Convert, Extract, Scan, Verify, Fix, Dedupe in your own project |
| `NKitDataStore` | Block storage engine - content-addressed shards, compaction, crash-safe writes |
| `NKDS` | DataStore product - set management and VFS mount orchestration |

---

## Out of Scope

NKit may share features with other tools, but it is not:

- A ROM / disc manager
- A disc dumper / ripper
- A tool to aid piracy
- A hacking / cracking tool
