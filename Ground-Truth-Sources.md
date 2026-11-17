# Ground truth sources

No single source is authoritative for Xbox 360 formats. Each finding below
says which source established it.

## Sources and what they are good for

| Source | Trust | Covers | Caveats |
|---|---|---|---|
| free60 wiki, [FATX](https://free60project.github.io/wiki/System-Software/Systems/FATX/) | high for layout, partial for semantics | partition offsets, superblock, chainmap arithmetic, directory entries | does not define sentinel values or out-of-range behaviour |
| free60 wiki, [STFS](https://free60.org/System-Software/Formats/STFS/) | high for layout | header offsets, block/hash-tree layout | its sample C# hash code admits it "may not work perfectly"; display-name fields are UTF-16BE, not UTF-8 |
| [xboxdevwiki FATX](https://xboxdevwiki.net/FATX) | low for 360 | original-Xbox header only | little-endian original Xbox; no traversal |
| [ConsoleMods files/directories](https://consolemods.org/wiki/Xbox_360:Files_and_Directories) | high for content paths | Hdd1 content layout, profile folders | uses `0001000` (one zero short) for the profile content type |
| `xbox360-file-reference.pdf` (community write-up citing free60) | medium | XTAF and STFS overview | three errors; see [FATX](FATX) and [STFS](STFS) |
| Devkit kernel `xboxkrnld.exe` 16547.0 + PDB, from `Xbox360 SDK 21256.3` (`XDK/bin/xbox/symsrv/`) | **ground truth** for behaviour | FATX, STFS, SVOD, SFCX, XEX loader, Odfx, XeCrypt | devkit build; one version behind the 17489 symbol map; proprietary, not redistributed |
| [xkrnl-decomp](https://github.com/AleBello7276/xkrnl-decomp) (CC0) | high for 17489 symbol names | FATX and STFS function names, diagnostic strings | FATX/STFS units are not decompiled yet; symbol map only |
| Original-Xbox checked kernel 5455 + PDB | context only | shared NTOS `fatx` lineage, assert expressions | x86, little-endian FATX; not a 360 oracle |

## How the kernel was read

1. The XDK installer is a bundle of 15 CABs. Extracting the symbol-server CAB
   gives `xboxkrnld.exe` (PPC64 big-endian) and `xboxkrnld.pdb` for two builds,
   plus the `c`, `d`, `ct`, `dt` variants.
2. The PDB publics give `name -> section:offset`. Section indices are 1-based
   PE sections; offsets print in decimal.
3. The addresses are imported into IDA, and Hex-Rays decompiles the named
   functions. Types are present in the PDB; module streams are not.
4. Kernel version appears in the decompiler's assert helper name
   (`xboxkrnl.exe@16547.0+...`). The 17489 symbol map from xkrnl-decomp matches
   the function set, so the behaviour is treated as stable across those builds.

## Discrepancy policy

When sources disagree, the wiki states the disagreement and which source was
followed. The kernel wins for behaviour; free60 wins for on-disk layout unless
the kernel contradicts it. Observations from real hardware are recorded with
the drive/partition they came from.
