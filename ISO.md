# ISO / GDFX (XDVDFS)

The disc filesystem used by Xbox 360 game partitions (XGD1/2/3). The kernel
implements it in the `Odfx` driver, together with CDFS/UDF for video
partitions. Our `IsoImage` implements the GDF path only.

## Mount

- Sector size is **2048** at the ODFX layer. 2352-byte raw dumps belong to the
  device layer and are not converted by ODFX (we do not convert them at all;
  see open items).
- The descriptor is at byte `0x10000` of the volume. The signature
  `MICROSOFT*XBOX*MEDIA` must appear **twice in the same sector**: at `0x000`
  and `0x7EC`.
- Root directory: start sector at `+0x14`, size at `+0x18`, validated as an
  extent inside the volume (`OdfxValidateFileExtent`); a bad extent fails the
  mount.
- Probe order is XGD3 (`0x2090000`) → XGD2 (`0xFDA0000`) → XGD1 (`0x10000`).
  The volume base is `descriptorAddress - 0x10000`:
  - XGD1 base `0`
  - XGD2 base `0xFD90000` (LBA `0x1FB20`)
  - XGD3 base `0x02080000` (LBA `0x4100`)
- The kernel never uses a non-zero volume base inside ODFX; the video/data split
  is a device-layer concept.
- Scene images are produced and verified with abgx360, which probes sector 32
  at `0`, `0xFD90000` (XGD2) and `0x2080000` (XGD3) — the same bases — and
  addresses everything in 2048-byte sectors. Its directory walk uses the AVL
  child offsets (u16, little-endian, ×4), so it never meets a sector tail.

## Directory records

14-byte fixed header + name, little-endian (the kernel loads the u32 fields
with `lwbrx`, which is a little-endian load on the big-endian CPU):

| Offset | Size | Field |
|---|---|---|
| 0x00 | u16 ×2 | AVL left/right (4-byte units; ignored by the linear enumerator) |
| 0x04 | u32 | start sector |
| 0x08 | u32 | size in bytes |
| 0x0C | u8 | attributes (`0x10` directory) |
| 0x0D | u8 | name length |
| 0x0E | n | raw name bytes (no terminator, no encoding conversion) |

The kernel's sector-tail rule (`OdfxGdfFindNextDirectoryEntry`):

1. Read the first u32 at the current offset **before any bounds check**. If it
   is `0xFFFFFFFF`, the rest of the sector is padding: continue at the next
   2048-byte boundary. It is not end-of-directory.
2. Otherwise, a tail with `inSector > 0x7F2`, or a record whose
   `inSector + nameLen > 0x7F2`, is corruption and the kernel returns
   `STATUS_DISK_CORRUPT_ERROR`.
3. Otherwise the record is valid and the next offset is
   `(nameLen + 17) & ~3` from the record start.
4. Enumeration stops at the declared directory size.

A record never straddles a sector boundary. Directories can span many sectors:
the 0xFFFFFFFF marker is the normal way to pad a sector tail.

Names are raw bytes. Lookup in the kernel is case-insensitive; GDF does not
strip `;`/`.` (that is ISO9660/CDFS behaviour).

## Our implementation

`IsoImage::ParseISO` / `ReadFileListing` / `GetFileEntry` / `extractFile`.

Verified with synthetic images and retail media:

- valid nested listing and extraction; XGD2 and XGD3 sparse layouts
- **multi-sector directories**: sector tails carrying the end marker are
  skipped and the walk continues (previously it stopped at the first tail, so
  `ixGameFramework\Shaders\_ps` listed 54 of 87 files and `lps\AlbumJackets`
  73 of 80)
- all six retail XGD2/XGD3 images match a record-level parser (119, 1065, 1576,
  3351, 3607 and 3658 files; 13,376 total) and the previously missing entries
  extract byte-identically to a raw read at the recorded sector/size
- missing `0x7EC` signature → open fails
- root extent past EOF → open fails
- directory crossing a sector boundary, end marker at sector offset 0
- cyclic directory (depth/visited guard)
- path-traversal name (`..\..\x`) → extraction rejected
- case-insensitive lookup
- read-only image (FileIO read-only fallback)

## Tested coverage

| Layout | Status |
|---|---|
| XGD2 | tested on retail Lips images: mount, listing, extraction, parsed `default.xex` |
| XGD3 | tested on retail Marvel Avengers and Kinect Star Wars: same checks |
| XGD1 | synthetic only; **experimental** |
| 2352-byte Mode 1/2 | synthetic only; **experimental** |
| XSF | unsupported |

Redump-style Xbox 360 dumps are 2048-byte/sector ISO images; 2352-byte raw
dumps are a separate CD-style layout. The UI and README mark XGD1 and 2352 as
experimental.

## Open items

1. **2352-byte-sector dumps**: detect the stride and user-data offset
   (16 or 24 bytes) and map `sector * 2352 + userOffset`; today such an image is
   reported as "Invalid Xbox 360 ISO".
2. **Name display**: GDF names are byte strings; the GUI currently decodes them
   as UTF-8. Non-ASCII bytes become replacement characters, so a display→lookup
   round-trip can fail. Keep bytes end-to-end or decode as Latin-1.
3. **UDF/CDFS video partitions**: not implemented (the kernel has `OdfxUdf*` and
   `OdfxCdf*`); out of scope for game files.
4. Full-disc XGD3 images start with a UDF video partition; only the game
   partition is browsable today.
