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
| FATX timestamps | kernel 16547 (`FatxFatTimestampToTime`/`FatxTimeToFatTimestamp`, identical STFS pair) + round-trip test | `FatxFileEntry`, `DWORDToMSTime`/`MSTimeToDWORD` | bit-by-bit match with the kernel codec (year 1980 base, two-second units, 5-bit fields); 1980..2050 round-trip and 21->20 rounding in `tests/smoke.cpp` | proven |
| STFS header / variants | free60 + corpus | `XContentHeader::readMetadata` | CON/LIVE/PIRS corpus; 4 PIRS packages | proven |
| STFS avatar skeleton metadata | XDK 21256.3 tools + devkit symbols + retail 17559 | `XContentHeader`, `metadata.cpp`, `AvatarAsset` | STRB is authoritative (verifier 1/2, `AV0142`/`AV0149`); `0x3F1` is a header hint read only by the automation query; 16547 kernel clean | proven |
| STFS block and hash math | kernel 16547 (`StfsComputeBackingDataBlockNumber`, `StfsComputeLevelNBackingHashBlockNumber`) | `StfsPackage::Compute*`, `CalcualateTopLevel` | formula-by-formula diff | proven |
| STFS hash-entry bounds | kernel + audit | `GetBlockHashEntry`, `ExtractBlock`, `BlockToAddress` | corrupt-chain reachability, extraction of 73 MB file | proven |
| STFS name lookup | kernel (case-insensitive, `*`/`?`) | exact `std::string` compare | none | open difference |
| STFS volume-descriptor builder | kernel (`StfsBuildVolumeDescriptor`, inverse `StfsComputeNumberOfDataBlocks`) | `WriteVolumeDescriptor` (rehash), no package creation from size | rehash on corpus | partial |
| SVOD header / descriptor | kernel (`SvodReadBackingBlocks`, `SvodMapBlock`) + GOD corpus | `SVOD`, `StfsDefinitions` | synthetic package, corpus header arithmetic | proven |
| SVOD block map / parts | kernel (`SvodReadBackingBlocks`, `SvodFetchFragmentHandle`) | `SvodLayout`, `SVOD`, `SvodIO` | synthetic legacy package, group/first-sector checks | proven legacy; enhanced partial |
| SVOD hash verification | kernel verifies the whole chain | not implemented | none | open |
| XEX header / sections | kernel (`XexpLoadFile`, `XexLoadImageHeaders`) + corpus | `Xex::Parse` | two corpus files (3/6 sections) | proven |
| XEX compression type 1 | kernel (`XexpLoadRawImage`) | `XexZeroBasedCompressionIO` | corpus type 1 absent | partial |
| XEX compression type 2 | kernel (`XexpLoadCompressedImage`) + corpus | `Xex::ExtractCompressedData`, `XexLzxDecoder` | both corpus files decode to imageSize, PE, match an independent decoder | proven |
| XEX compression type 3 (delta) | kernel (`XexpDeltaDecompress`) | not implemented | none | pending |
| XEX stored LZX / E8 | kernel | decoder | corpus flag/clear paths only | untested |
| XEX encryption / hashes | kernel (`XexpVerifyXexHeaders`, `XexTransformImageKey`) | key trial only | corpus metadata | partial |
| ISO / GDFX mount | kernel (`OdfxGdfMountVolume`, `OdfxValidateFileExtent`) | `IsoImage::ParseISO` | retail XGD2/XGD3 images + synthetic XGD1 | proven; XGD1 experimental |
| ISO 2352-byte dumps | device-layer convention | `IsoInfo::sectorStride` | synthetic Mode 1/2 | experimental |
| ISO directory walk | kernel (`OdfxGdfFindNextDirectoryEntry`) | `IsoImage::ReadFileListing` | six retail XGD2/XGD3 images, 13,376 files; record-level parser | proven |
| ISO / GDFX directories | kernel (`OdfxGdfFindNextDirectoryEntry`) | `IsoImage::ReadFileListing` | synthetic bounds/marker/cycle/traversal fixtures | proven |
| ISO 2352-byte dumps | device layer | not implemented | none | open |
| Crypto: CON resign/hashes | kernel (`XeKeysConsolePrivateKeySign`, `XeCryptSha`) + 3 corpus saves | `XContentHeader`, `StfsPackage`, `Account` | PKCS#1 block and hashes re-derived | proven |
| Crypto: LIVE/PIRS signatures | kernel/CON corpus: RSA-2048 PKCS#1 v1.5/SHA-1 over `0x22C/0x118` | `XContentHeader::VerifyPackageSignature` | 4/4 PIRS verify; LIVE samples are modified fixtures | PIRS proven; LIVE-retail pending |
| Crypto: XEX BeSig | kernel (`XeCryptBnQwBeSigFormat/Verify`) | not implemented | none | pending |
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
