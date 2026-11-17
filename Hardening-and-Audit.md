# Hardening and audit

Confirmed defects and behavioural differences found while reconciling the
parsers with real media and the kernel. The full local audit lives outside the
checkout; this page is the public summary.

## Fixed

| Area | Issue | Status |
|---|---|---|
| STFS hash tables | level-0/1/2 indices and `BuildTableInMemory` wrote/read past fixed arrays for corrupt volumes | fixed; bounds checks |
| STFS block mapping | `BlockToAddress` accepted blocks at/past `allocatedBlockCount`; a corrupt file-table chain could read outside the data area | fixed; kernel bound applied (`STFS: reference to illegal block number`) |
| STFS names | lookup is exact; the kernel is case-insensitive and supports `*`/`?` | open difference, no known failure |
| SVOD | double free and empty listing on load | fixed (#9) |
| XEX zero-based compression | `isData`, `curBlock`, `offset` uninitialised when the position fell outside a block | fixed; validate and throw |
| XDBF | uninitialised `lengthChanged` in `SyncList`; `lastSyncedTime` stored a `time_t` in a `tm*` | fixed |
| FATX | chain walk had no bounds, length cap or cycle detection | fixed; reject out-of-range, cap length, detect repeats |
| FATX | interior free entry (`0`) treated as a terminator; the kernel treats it as corruption | open difference, documented |
| FATX/partition | zero cluster size reached a division | fixed; reject at parse |
| DeviceIO | `pos` uninitialised on POSIX; reads past EOF returned stale data after a failed `lseek` | fixed; initialise and reject |
| DeviceIO cache (PR #8) | window clamp underflowed when a read started past the device end, passing a wrapped length to `ReadRaw` | fixed on the PR branch; crash reproduced, guard verified |
| FATX security blob | `msLogoSize + 0x204` overflowed in 32-bit before allocation | fixed; checked widening |
| Profile/Account, YTGR | raw `FileIO*` with implicit copy caused double free | fixed; non-copyable |
| Partition dialogs | dialogs kept references to temporaries; use-after-free | fixed; value snapshots |
| PIRS avatar items | `skeletonVersion == 0` rejected although retail samples use it | fixed; accept 0 |

## Environment and quirks

- A sampled RGH-modified drive had `XTAF` in the System Cache region (stock is
  SFCX) and a random chain map there; the parser rejects the chain. Do not
  assume cache format without checking the magic.
- The same drive reported a pending sector and uncorrectable errors on USB;
  read failures there are hardware, not parser, failures.
- The FATX directory scan accepts `0x00` or `0xFF` as the end marker, matching
  the kernel.
- The Community PDF's `0xFFF4` entry-width threshold and "root is one cluster"
  claims are wrong; the kernel uses `0xFFF0` and directories can span clusters.

## Reporting parser findings

When a finding is reproduced, record: source path and line, the input class
(corrupt chain, oversized field, bad hash, truncated package), the observable
effect (exception, wrong data, crash), and whether it is reachable from a file
the user can drop into the app. Keep fixtures out of the repository; generate
them with the scripts under `tests/generators/` or keep them in the work folder.
