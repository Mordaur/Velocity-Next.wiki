# FATX / XTAF

The Xbox 360 file system. On 360 media the on-disk magic reads `XTAF` (the
numeric constant is `0x58544146`; it appears as `XTAF` because the 360 stores
multi-byte metadata big-endian). The original Xbox uses `FATX` little-endian.

## Partition layout on a retail HDD

| Region | Offset | Notes |
|---|---|---|
| Security sector | `0x2000` | serial, firmware, model, MS logo hash/size, RSA signature |
| "Josh" sector | `0x800` | `Josh` magic |
| System Cache | `0x80000` | SFCX on a stock drive (see below) |
| Game Cache | `0x80080000` | SFCX; not enumerated by the app |
| System Extended (SysExt) | `0x10C080000` | FATX, 16 KB clusters |
| System Extended 2 | `0x118EB0000` | FATX, 16 KB clusters |
| Xbox 1 compatibility | `0x120EB0000` | FATX, 16 KB clusters |
| Data / Content | `0x130EB0000` | FATX, 16 KB clusters on the sampled 250 GB drive |

Superblock (big-endian):

```
58 54 41 46   "XTAF"
55 B6 A4 F0   partition ID
00 00 00 20   sectors per cluster (0x20 = 16 KB)
00 00 00 01   root cluster
```

System Cache uses `0x40` sectors per cluster (32 KB). A modified/reformatted
drive can show `XTAF` where a stock drive has SFCX; always check the magic.

## Addressing

Given partition `address`, `size`, `clusterSize` and entry width (2 or 4 bytes):

```
chainmap        = address + 0x1000
chainmapSize    = round_up_0x1000((size / clusterSize + 1) * entryWidth)
dataStart       = address + 0x1000 + chainmapSize
clusterCount    = (size - 0x1000 - chainmapSize) / clusterSize
entry(cluster)  = chainmap + cluster * entryWidth
offset(cluster) = dataStart + clusterSize * (cluster - 1)
```

Entry width is 4 bytes when `clusterCount + 1 >= 0xFFF0` (and always on a
growable USB data partition), 2 bytes otherwise. The kernel uses **`0xFFF0`**;
the community PDF says `0xFFF4`, which is wrong.

## Following a chain

A non-empty file or directory occupies at least one cluster; an empty file has
first cluster `0` and no chain. While the current cluster is not last, read
`entry(cluster)` and use it as the next cluster. The file size decides how much
of the last cluster is valid. Directories are files with the directory bit and
can span clusters (enumeration stops at file offset `0x40000`, i.e. 4096
records).

| Entry value | Meaning |
|---|---|
| `0x00000000` | free. An empty file has no chain; a free entry *inside* a chain is corruption. |
| `0xFFFFFFFF` (`0xFFFF` on a 16-bit volume) | last cluster. On FAT16 only `0xFFFF`; `0xFFF0..0xFFFE` are invalid. |
| `1 .. clusterCount` | next cluster |

## Validation

Reject, do not clamp:

- cluster `0` or any cluster greater than `clusterCount`;
- a free entry in the middle of a chain;
- a chain longer than `clusterCount + 1`;
- a cluster already visited in the same chain (loop or cross-link).

The kernel's diagnostic strings are the evidence that these are corruption
checks, not invented strictness: `FATX: invalid starting cluster`,
`FATX: FAT table is corrupt`, `FATX: corrupt FAT chain found ...`,
`FATX: FAT has circular link`, `FATX: too many clusters`,
`FATX: volume too small to hold the FAT`, and the sector/cluster geometry
messages. The maximum cluster count is `0x0FFFFFFF`.

Our `ReadClusterChain` implements all but the interior-free rule: it stops on
`0` as well as on last. That is a known difference (see
[Hardening and audit](Hardening-and-Audit)).

## Directory entries

64 bytes each, `clusterSize / 64` per cluster:

| Offset | Field |
|---|---|
| `0x00` | name length; `0xE5` = deleted |
| `0x01` | attributes (`0x10` = directory, `0x08` = volume, …) |
| `0x02` | name, 42 bytes max |
| `0x2C` | first cluster |
| `0x30` | file size |
| `0x34` | creation, last write, last access (16-bit date + time pairs) |

A name length of `0x00` **or** `0xFF` ends the scan (the kernel accepts both).
Deleted entries keep their name, first cluster and size, but their FAT chain is
freed; that is what makes a deleted file describable after the fact.

Valid file-name characters are everything printable except
`" * + , / : ; < = > ? \ |`; the kernel keeps a 256-bit bitmap of them. Our
validation matches that set.

## Implementation and verification

`FatxDrive::processBootSector` / `ClusterToOffset` (addressing),
`ReadClusterChain` (traversal and validation), `GetChildFileEntries`
(directories) and `validFileChar` (names). Verified against the retail drive,
the FATX partition corpus sample, the corrupt-chain generator, and the
decompiled `FatxProcessBootSector` / `FatxFreeClusters` /
`FatxFindNextDirectoryEntry`. The one difference is the interior-free rule; see
[Coverage](Coverage).

## Discrepancies

- The community PDF says 2-byte FAT entries apply below `0xFFF4` clusters; the
  kernel uses `0xFFF0`.
- The PDF says the root directory occupies only one cluster; directories are
  walked through their chain and may span clusters.
- free60 labels both cache regions SFCX; the kernel contains a separate SFCX
  driver, but a modified drive can have FATX there. Check the magic.
- The original-Xbox sources are little-endian and document `.`/`..` entries;
  360 XTAF has neither.
