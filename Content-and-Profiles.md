# Content and profiles

## Hdd1 content layout

```
Content/                         # Content partition root
  0000000000000000/              # shared/public content
    <TitleID>/
      000D0000/                  # arcade title
      00000002/                  # marketplace / DLC
      000B0000/                  # title update / installer
      00007000/                  # Games on Demand (deferred)
  00010000/                      # profile data
  <XUID>/                        # a profile directory
    FFFE07D1/00010000/<XUID>     # the profile package
    <TitleID>/00000001/          # saved games
```

The app builds device paths from this layout; `<TitleID>` folders are rejected
unless they are hex-format IDs, and `FFFE07D1` is reserved for system content.

## Profile packages

A profile package is an STFS `CON` package with content type `0x00010000`,
title ID `0xFFFE07D1`, and profile ID equal to the directory name. Inside:

| File | Purpose |
|---|---|
| `Account` | offline account blob; the gamertag is read from here |
| `FFFE07D1.gpd` | profile settings GPD |
| `<TitleID>.gpd` | one GPD per title played |
| `tile_32.png`, `tile_64.png`, `pp_32.png`, `pp_64.png` | gamerpic/tile images |
| `PEC`, `FFFE07D1.fit` | avatar/PEC data |
| `AvatarAssets/` | avatar asset entries |

The UI name is not stored in the package header; it is the gamertag inside
`Account`. A profile package that is missing therefore shows as "Unknown
Profile" even while its saves remain valid.

## Orphaned saves case

Observed on a retail drive: a profile package's directory entry had been deleted
(`nameLen = 0xE5`) and its FAT chain freed, while 148 title folders and 331 saved
games under the profile directory were still live. The content parser therefore
listed a profile with no package, no gamertag and no lock/icon, with all of the
saves attached to it.

The save data is not lost in this situation. Restoring a package with the same
profile ID reattaches everything:

- "Copy File(s) Here" reads the local package, calls `GetFatxFilePath()`, which
  resolves to `Content\Content\<XUID>\FFFE07D1\00010000\` for a profile, creates
  the path, injects the file and then matches the profile ID against the loaded
  profiles. An existing orphan profile gets its `content` attached and is no
  longer "unknown".
- The package file name must be the profile ID.

The case is also why the parser must not treat a deleted directory entry as a
file: the entry keeps its name, first cluster and size after deletion, but the
chain is gone.

## Implementation

`XContentDevice` (enumeration and paths), `XContentDeviceProfile::GetName`
(Account gamertag), `IXContentHeader::GetFatxFilePath` (routing on import),
`XContentDevice::CopyFileToDevice` (profile attach), and the content viewer's
selection builder for exports. Verified by enumerating the retail drive and by
the orphaned-saves restore.

## Export layouts

"Copy Selected to Local Disk" follows the selection and keeps folders:

| Selection | Layout |
|---|---|
| one save / package | `<file>` |
| several saves across titles | `<TitleID>/<content type>/<file>` |
| a title | `<TitleID>/<content type>/<file>` |
| a profile | `FFFE07D1/00010000/<XUID>` plus `<TitleID>/...` |
| a shared category | `<TitleID>/<content type>/<file>` |
| the device | `<XUID>/...` and `0000000000000000/...` |

"Copy Selected to Local Disk (Files Only)" drops every file into the chosen
folder and renames collisions with ` (2)`, ` (3)`, …. It is only offered when
the layouts actually differ, so a single file keeps a one-entry menu.

Import does not depend on the layout: each file is parsed and routed by its
STFS metadata through `GetFatxFilePath()`.
