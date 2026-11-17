# Coverage: source of truth -> code -> verification

Use this page when reviewing or changing a parser. A behavioural claim should
have a cited source and a verification row. "Proven" means the claim was
checked against the cited source and exercised on real data; "partial" means
the layout is known but not every edge; "pending" means the source exists but
has not been mined yet.

| Area | Source of truth | Implementation | Verification | Status |
|---|---|---|---|---|
| FATX partition offsets and superblock | free60 + retail drive | `FatxDrive::processBootSector`, `loadFatxDrive` | drive enumeration, corpus partition image | proven |
| FATX address arithmetic | free60 + kernel | `processBootSector`, `ClusterToOffset` | formula diff against `FatxProcessBootSector` | proven |
| FATX chain traversal and sentinels | kernel 16547 (`FatxFreeClusters`, `FatxFindNextDirectoryEntry`) | `FatxDrive::ReadClusterChain`, `GetChildFileEntries` | behaviour diff; corrupt-chain generator | proven; one documented difference |
| FATX directory entries / end marker | free60 + kernel | `GetChildFileEntries` | drive + corpus; 0x00/0xFF both accepted by kernel | proven |
| FATX file-name characters | kernel bitmap (`FatxFatIllegalTable`) | `FatxDrive::validFileChar` | bitmap diff over printable ASCII | proven |
| FATX timestamps | free60 | `FatxFileEntry` raw date/time DWORDs | layout only | partial (no conversion layer) |
| STFS header / variants | free60 + corpus | `XContentHeader::readMetadata` | CON/LIVE/PIRS corpus | proven for CON/LIVE; no PIRS sample |
| STFS block and hash math | kernel 16547 (`StfsComputeBackingDataBlockNumber`, `StfsComputeLevelNBackingHashBlockNumber`) | `StfsPackage::Compute*`, `CalcualateTopLevel` | formula-by-formula diff | proven |
| STFS hash-entry bounds | kernel + audit | `GetBlockHashEntry`, `ExtractBlock`, `BlockToAddress` | corrupt-chain reachability, extraction of 73 MB file | proven |
| STFS name lookup | kernel (case-insensitive, `*`/`?`) | exact `std::string` compare | none | open difference |
| STFS volume-descriptor builder | kernel (`StfsBuildVolumeDescriptor`, inverse `StfsComputeNumberOfDataBlocks`) | `WriteVolumeDescriptor` (rehash), no package creation from size | rehash on corpus | partial |
| SVOD block map | kernel (`SvodMapBlock`, not mined) | `Svod` | listing fix only | pending |
| XEX loader / compression | kernel (`XexLoadImage*`, `LZX_Decode*`, not mined) | `Xex*IO` | corpus | pending |
| ISO / GDFX / XGD3 | kernel (`Odfx*`, not mined) + disc observations | `IsoIO` | sample discs only | pending |
| SFCX cache format | kernel (`Sfcx*`, not mined) | none (cache partitions not browsed) | n/a | out of scope |
| Content layout (Hdd1) | ConsoleMods + retail drive | `XContentDevice` | drive scan | proven |
| Profile package / Account | corpus + retail drive | `XContentDeviceProfile`, `Account` | drive restore and gamertag read | proven |
| Cryptography (hashes, RSA, AES) | free60 + corpus + Botan | `XContentHeader`, `Xex` | corpus round-trips | partial |
| Device IO, helper, elevation | design + measurements | `DeviceIO`, `HelperDeviceIO`, helper | drive timings, loop device | proven |

## Open questions the source can still answer

- STFS name comparison: confirm the kernel's exact comparator and whether the
  app needs to match it (currently exact, listing-derived names work).
- STFS `StfsBuildVolumeDescriptor`: compare the writer path field by field; the
  inverse `StfsComputeNumberOfDataBlocks` is not implemented.
- SVOD: map/fragment functions and the GOD `.data` layout.
- XEX: header/section validation and the in-kernel LZX decoder.
- ISO/GDFX: `OdfxCdfMountVolume`, ISO standard ID, Joliet, extents.
- SFCX: only if cache partitions ever become browsable.
