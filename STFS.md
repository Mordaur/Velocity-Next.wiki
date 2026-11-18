# STFS

Secure Transacted File System: the container for profiles, saves, DLC, titles
and updates. The header, hash tables and file listing are shared; the signature
header distinguishes the variants.

| Variant | Magic | Header |
|---|---|---|
| `CON ` | `0x434F4E20` | console certificate (0x1A8), console-signed |
| `LIVE` | `0x4C495645` | 0x100-byte package signature |
| `PIRS` | `0x50495253` | 0x100-byte package signature |

## Header offsets used by the parser

| Offset | Field |
|---|---|
| `0x004` | CON certificate or LIVE/PIRS signature |
| `0x22C` | license entries (16 × 0x10) |
| `0x32C` | header SHA-1 |
| `0x340` | header size |
| `0x344` | content type |
| `0x348` | metadata version |
| `0x34C` | content size |
| `0x360` | title ID |
| `0x379` | volume descriptor |
| `0x3A9` | file system (STFS=0, SVOD=1) |
| `0x3FD` | device ID |
| `0x411` | display name (UTF-16**BE**) |
| `0xD11` | display description |
| `0x1611` | publisher name |
| `0x1691` | title name |
| `0x1711` | transfer flags |
| `0x171A` / `0x571A` | thumbnail / title thumbnail |

Display-name fields are UTF-16BE; free60 labels them UTF-8, which is wrong.

## Block and hash-tree math

The kernel's `StfsComputeBackingDataBlockNumber`, `StfsComputeLevelNBackingHashBlockNumber`
and the top-level cutoffs were decompiled from the devkit kernel and diffed
against `StfsPackage`:

| Formula | Kernel | Our code | Result |
|---|---|---|---|
| logical -> backing data block | `(((n + 0xAA)/0xAA) << sex) + n`, plus `((n + 0x70E4)/0x70E4) << sex` for `n >= 0xAA`, plus `1 << sex` for `n >= 0x70E4` | `ComputeBackingDataBlockNumber` | identical |
| level 0 hash block | `n/0xAA * blockStep[0]`, plus `((n/0x70E4)+1) << sex`, plus `1 << sex` for `n >= 0x70E4` | `ComputeLevel0BackingHashBlockNumber` | identical |
| level 1 | `blockStep[0]` below `0x70E4`, else `(1 << sex) + n/0x70E4 * blockStep[1]` | `ComputeLevel1BackingHashBlockNumber` | identical |
| level 2 | `blockStep[1]` | `ComputeLevel2BackingHashBlockNumber` | identical |
| block steps | `0xAB`/`0x718F` female, `0xAC`/`0x723A` male | same | identical |
| top level | `0xAA`, `0x70E4`, `0x4AF768` | `CalcualateTopLevel` | identical |

`sex` is `(~blockSeparation) & 1`; block separation also controls the top hash
table offset (`(blockSeparation & 2) << 0xB`).

## Hash entries

24 bytes each: 20-byte SHA-1, status byte at `0x14`, next block at
`0x15..0x17`. The kernel reads the next block as `*(DWORD*)(entry + 0x14) &
0xFFFFFF`, which on big-endian is exactly the three bytes after the status.

Every next block must be below the volume's allocated block count. The kernel
fails with `STFS: reference to illegal block number %08x`; our `BlockToAddress`
now applies the same bound (see [Hardening and audit](Hardening-and-Audit)).

## Not implemented, and why

- `StfsComputeNumberOfDataBlocks` (allocated blocks -> data blocks) is the
  inverse mapping used when building a volume descriptor for a new package.
  Our reader and rehash path do not create packages from a size, so it is not
  needed yet.
- The kernel maps file offsets through a cached contiguous run
  (`StfsByteOffsetToBlockNumber`); `ExtractFile` walks the chain per block.
  Same result, more hash reads. The Rust port can adopt the run cache.
- Kernel name lookup is case-insensitive and supports `*`/`?` patterns; our
  `GetFileEntry` compares exact strings. Internal callers use names captured
  from the listing, so this has not surfaced.
- `StfsIsValidFileName` enforces 40 characters and a 256-bit illegal-character
  bitmap; we do not validate names on read.
- Reads at or past `fileSize` return `STATUS_END_OF_FILE` in the kernel; our
  extraction never asks for offsets past the declared size.

## Implementation and verification

`StfsPackage::ComputeBackingDataBlockNumber`, `ComputeLevel{0,1,2}BackingHashBlockNumber`,
`CalcualateTopLevel`, `BlockToAddress`, `GetBlockHashEntry`, `ReadFileListing`,
`ExtractFile`; header parsing in `XContentHeader::readMetadata`. Verified by the
formula diff above, by parsing profile/game packages, and by extracting a 73 MB
internal file. See [Coverage](Coverage) for the open items.

## Avatar metadata (skeleton version)

Avatar items use content type `0x0009000`. The avatar metadata block starts at
`0x3D9` (subcategory, colorizable, GUID) and the **skeleton version byte is at
`0x3F1`**.

| Value | Meaning |
|---|---|
| `0` | unknown/legacy; observed in 2 of 4 retail PIRS avatar items |
| `1` | NXE |
| `2` | Natal |
| `3` | both |

Neither the kernel, the XAM public symbols nor the public XDK headers define a
validator for this byte (`XAVATAR_METADATA` is an opaque 1000-byte runtime
blob; free60 does not document it). The accepted range `0..3` is therefore
**corpus-derived**, not kernel-proven. Rejecting 0 was our bug; the metadata
editor keeps 0 selectable as "Unknown (0)".

## SVOD / GOD

SVOD packages (`fileSystem = 1`) split the data across several files and use a
block map instead of per-block hash chains. The app loads SVOD listings on
demand; the double-free and listing issues found on macOS were fixed in the
#9 change. Games on Demand (`00007000` + `.data` parts) are deferred to the
Rust backend, per the roadmap.
