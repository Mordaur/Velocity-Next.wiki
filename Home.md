# Velocity-Next backend findings

This wiki is the evidence base for the Xbox 360 formats and kernel behaviour
implemented in [Velocity-Next](https://github.com/Mordaur/Velocity-Next).
The source tree is the implementation; this wiki is the proof behind it. Every
behavioural claim should be traceable to a cited source and, where possible, to
the backend symbol that implements it.

## Start here

| Page | Contents |
|---|---|
| [Coverage matrix](Coverage) | Claim -> source of truth -> implementation -> verification |
| [Ground truth sources](Ground-Truth-Sources) | Which source is trusted for what, how the kernel was read, discrepancy policy |
| [FATX / XTAF](FATX) | Partition layout, chain traversal, directory entries, kernel-confirmed rules |
| [STFS](STFS) | CON/LIVE/PIRS header, block and hash math, bounds |
| [SVOD / GOD](SVOD) | Part layout, hash chain, block mapping, GOD notes |
| [XEX](XEX) | Header/sections, compression types, LZX gap, encryption |
| [ISO / GDFX](ISO) | Mount validation, directory records, XGD1/2/3 |
| [Crypto](Crypto) | CON signatures, hashes, ciphers, keyvault |
| [Content and profiles](Content-and-Profiles) | Hdd1 layout, profile packages, orphaned saves, export layouts |
| [Device access](Device-Access) | Raw-device IO, helper/elevation, caches, measured costs |
| [Hardening and audit](Hardening-and-Audit) | Confirmed defects, fixes, open differences |

## Scope and status

Proven against hardware or the kernel: FATX layout and traversal, FATX
file-name rules, the STFS header and block math, STFS bounds, SVOD block layout
and mapping, XEX headers/sections, GDFX mount and directory rules, the CON
signature model, content and profile layout, and device access. Known gaps:
XEX delta compression, SVOD per-read hash verification, ISO 2352-byte dumps
(synthetic only), LIVE-retail signature confirmation, and SFCX cache browsing.
[Coverage](Coverage) tracks every row and its status.

## Method

On-disk observations come from a 250 GB retail drive read through the
privileged helper, plus extracted corpus samples. Kernel behaviour comes from
the devkit kernel `xboxkrnld.exe` (kernel 16547.0) shipped in the XDK symbol
server, with its PDB: functions are located through the PDB publics and read
with Hex-Rays. The 17489 symbol map from
[xkrnl-decomp](https://github.com/AleBello7276/xkrnl-decomp) shows the same
driver layout, so the behaviour is treated as stable across those builds.

## Contributing

When a parser changes, update its [Coverage](Coverage) row: source and
verification, not just "fixed". If a source disagrees with another, state both
and which one was followed. Observations from real media should name the
partition and region they came from.

## Legal

Reverse engineering for interoperability is documented here as facts about
formats and behaviour. The Xbox 360 SDK is proprietary; its kernel and PDB are
not redistributed by this project. Community documentation (free60,
xboxdevwiki, consolemods) is linked rather than copied. Do not add decompiled
Microsoft code to the repository.
