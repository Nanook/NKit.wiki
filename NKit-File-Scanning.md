# File Scanning

NKit has a powerful and flexible file scanner that identifies candidates for processing. This is used when specifying the `-in` parameter on the command line, `in:` in the config, or when dragging and dropping files, folders, and archives onto the UI.

## How It Works

When NKit scans for input files, it:

1. Processes the provided paths, masks, and wildcards
2. Identifies supported image files by extension
3. Groups related files into logical images (split archives, multi-part, Cue+Bin, GDI)
4. Identifies index files (`.cue`, `.gdi`, `.tmd`) that reference data files
5. Optionally searches inside archives for images (when `-arc y` is set)

## Supported File Types

### Image Extensions

NKit recognises the following as disc image files:

`.nkit.iso`, `.nkit.gcz`, `.iso.dec`, `.dec.iso`, `.iso`, `.xiso`, `.bin`, `.raw`, `.ciso`, `.wbfs`, `.gcz`, `.gcm`, `.wia`, `.rvz`, `.wud`, `.wux`, `.nkit`, `.cso`, `.zso`, `.dax`, `.jso`, `.chd`, `.app`, `.tik`, `.cert`, `.h3`

### Index Extensions

Files that reference other data files (processed as a group):

`.cue`, `.gdi`, `.tmd`

### Archive Extensions

`.zipx`, `.zip`, `.rar`, `.7z`, `.gz`

## Split and Multi-Part Handling

NKit automatically groups split files into a single logical image:

- **Split images:** `file.001`, `file.002`, ... 
- **Split WBFS:** `file.wbfs`, `file.wbf1`, `file.wbf2`, ...
- **Multi-track:** `Track 01.bin`, `Track 02.bin`, ... (referenced by a `.cue`)
- **GDI tracks:** Referenced by the `.gdi` index file
- **Multi-part RAR:** `file.rar`, `file.r01`, ... or `file.part001.rar`, `file.part002.rar`, ...
- **Split archives:** `file.zip`, `file.z01`, ... or `file.7z`, `file.001`, ...

All parts are processed together as one image — even when contained inside split archives.

## Special Files

NKit also recognises certain special files regardless of location:

- `tmd` / `tmd.*` — WiiU title metadata
- `cetk` / `tik` — Tickets
- `ps3_disc.sfb` — PS3 disc identifier (used by Fix task)

## Recursion

- When `-r y` is set, NKit searches subdirectories for matching files
- When `-arc y` is set, NKit searches inside archives (recursion is always on within archives)
- Wildcards (`*`, `?`) in the filename portion trigger recursive searching of subdirectories

## Related

- [File Masks](NKit-File-Masks) — Detailed mask syntax, archive masks, regex
- [Usage](NKit-CLI) — Full parameter documentation
