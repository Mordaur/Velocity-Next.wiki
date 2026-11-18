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

## Directory records

64-byte fixed header + name; little-endian:

| Offset | Size | Field |
|---|---|---|
| 0x00 | u16 ×2 | AVL left/right (ignored by the linear enumerator) |
| 0x04 | u32 | start sector |
| 0x08 | u32 | size in bytes |
| 0x0C | u8 | attributes (`0x10` directory) |
| 0x0D | u8 | name length |
| 0x0E | n | raw name bytes (no terminator, no encoding conversion) |

- A record must satisfy `offset <= 0x7F2` and `offset + nameLen <= 0x7F2`
  inside its 2048-byte sector; otherwise the kernel returns
  `STATUS_DISK_CORRUPT_ERROR`.
- A `0xFFFFFFFF` dword is an **end marker for the sector**: skip to the next
  2048-byte boundary and continue. It is not end-of-directory.
- Stride is `(nameLen + 17) & ~3`.
- Names are raw bytes. Lookup in the kernel is case-insensitive; GDF does not
  strip `;`/`.` (that is ISO9660/CDFS behaviour).
- Enumeration stops at the declared directory size; directories can span
  sectors. The kernel's per-directory cap is 4096 records (`0x40000` bytes).

## Our implementation

`IsoImage::ParseISO` / `ReadFileListing` / `GetFileEntry` / `extractFile`.

Verified with synthetic images:

- valid nested listing and extraction
- XGD2 and XGD3 sparse layouts and type reporting
- missing `0x7EC` signature → open fails
- root extent past EOF → open fails
- directory spanning sectors, end marker at sector offset 0
- cyclic directory (depth/visited guard)
- record crossing a sector boundary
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
