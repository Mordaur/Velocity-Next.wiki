# SVOD / GOD

SVOD (`fileSystem = 1`) is the container used by Games on Demand. It is a
header file plus a directory of `Data####` part files:

```
<TitleID>/00007000/<NAME>              header (STFS-style, content type 0x7000)
<TitleID>/00007000/<NAME>.data/Data0000 part 0
                              Data0001 part 1
                              ...
```

GOD is not a separate format below the header: `contentType 0x7000`,
`contentSize == 0`, and `Data####` parts. The same block layer applies.

## Part layout

A full part is **41,616 physical 4 KiB blocks**:

```
block 0                       master hash block (204 × 20-byte SHA-1)
block 1                       level-0 hash block for data blocks   0..203
blocks 2..205                 data blocks                         0..203
block 206                     level-0 hash block for data blocks 204..407
blocks 207..410               data blocks                       204..407
...
```

- Data blocks per group: **204** (`0xCC`), because a hash entry is a bare
  20-byte SHA-1 (no status/next fields).
- Groups (level-0 blocks) per part: **203** (`0xCB`).
- Data blocks per part: `203 × 204 = 41,412` (`0xA1C4`).
- Master slot `g` is the SHA-1 of level-0 block `g` for `g < 203`; **slot 203
  (offset 4060)** is the SHA-1 of the next part's master block. The chain is
  `rootHash(descriptor) → master[0] → master[1] → …`, rooted in the signed
  header.
- The last part is partial; its data and level-0 counts shrink, but block 0 is
  still the master.

## Mapping

`b` = logical data block, `phys` = physical block across all parts:

```
data:        phys = b + b/204 + b/41412 + 2
level-0:     phys = 205*(b/204) + b/41412 + 1
master:      phys = 41616*(b/41412)
part         = phys / 0xA290
offset       = (phys % 0xA290) * 0x1000
```

Part-relative form (used in the code):

```
part        = b / 41412
r           = b % 41412
dataOffset  = (r + r/204 + 2) * 0x1000
level0      = (r/204 + 1) * 0x1000
master      = 0
```

Sector form: `b = sector/2`, and the data address adds the group tables as
above. The old `(sector % 0x198 == 0 && sector != 0) ? 0 : 1` term was one
block low at every group start, returning level-0 hash bytes as file data.

## Header fields

| Offset | Field |
|---|---|
| `0x379` | 0x24-byte SVOD descriptor: rootHash, flags, dataBlockCount, dataBlockOffset |
| `0x39D` | dataFileCount (parts), big-endian u32 |
| `0x3A1` | dataFileCombinedSize (payload + hash blocks), big-endian u64 |
| `0x3A9` | file system = 1 |

`dataBlockCount` and `dataBlockOffset` are **big-endian u24**. The corpus GOD
header proves it: BE gives 1,441,370 data blocks and makes
`dataBlockCount + ceil(count/204) + dataFileCount` equal the combined size to
the byte; LE would give 5,963,285 and a physically impossible volume.

`flags != 0` means enhanced layout: the GDF volume's byte 0 is data block 1
(one-block shift), and virtual block 16 aliases onto data block 0. A zero flags
byte is the legacy layout.

## Our implementation

`SVOD`, `SvodIO`, `IndexableMultiFileIO`, `SvodLayout.h`; the GDF listing is
read through the shared layout helper.

Verified with a synthetic legacy package:

- header mount and `Data0000` validation (renamed/missing part rejected)
- big-endian `dataBlockCount` (80 sectors for 40 data blocks)
- group-boundary mapping: sector `0x198` → physical `0xCF000`
- enhanced/legacy data block offsets (`0x3000` vs `0x2000`)
- GDF listing and file read through `SvodIO`

Verified on a complete GOD package (Lips, 30 parts) produced from the retail
ISO:

- `VerifyRoot()` ok; 1576 files / 274 directories, the same as the ISO
- `default.xex`, `ixGameFramework/Shaders/_ps/PS_MAT_SMP._ps` and an
  `lps/AlbumJackets` entry are byte-identical to the ISO extraction
- the GDF listing uses the same sector-tail rule as the ISO walker: a
  0xFFFFFFFF dword skips to the next sector, so multi-sector directories are
  enumerated completely (previously 1536 of 1576 files)

## Open items

1. **Hash verification** is per-volume, not per-read. `VerifyRoot()` checks
   part 0's master block against the descriptor rootHash at open, and
   `Verify()` walks every data block, level-0 table and the master chain. Per-
   read verification (the kernel's behaviour, with zero-fill on mismatch) is
   still not implemented, so a read after open can return corrupt data without
   an error.
2. `dataBlockOffset` has no non-zero sample yet; the subtraction is implemented
   but needs a real image to confirm.
3. The enhanced-layout path is implemented and unit-tested at the mapping level,
   but not exercised on a real enhanced package.
4. The kernel caps parts at 56 (`0x38`); `ValidateDataFiles()` rejects 0 and
   values above `0x38`.
5. `SvodMultiFileIO` is dead code and should be removed.
