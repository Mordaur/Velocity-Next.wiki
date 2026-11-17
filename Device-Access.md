# Device access

All byte access goes through `BaseIO`; layers compose:
`FileIO` / `DeviceIO` -> `FatxIO` / `MultiFileIO` -> `StfsIO` / `IsoIO` ->
`Xex*IO`. Raw-device paths differ per OS (`\\.\PHYSICALDRIVE#`,
`/dev/sdX`, `/dev/rdiskX`); the GUI never opens the device itself when
elevation is needed.

## Elevation

A small on-demand helper does the privileged I/O:

| OS | Transport | Start |
|---|---|---|
| Windows | named pipe | starts as invoker, falls back to a read-only handle |
| Linux | Unix socket | `sudo -n` fast path, then `pkexec` |
| macOS | socket + `osascript` authorisation | experimental, untested on hardware |

The helper is started once per run and exits with its client. Declining
elevation is not retried. `USB`/network shares are not supported by this path.

Read-only access is the default; writes need an elevated handle. On Linux a
user in the `disk` group can read directly without the helper; on Windows an
elevated process can open the volume directly. Permission failures are not
parser bugs.

## Caches and cost

Two independent caches:

| Cache | Layer | Saves |
|---|---|---|
| `HelperDeviceIO` 64 KiB window | client side | one socket/pipe round trip per window instead of per `ReadWord`/`ReadDword` |
| `DeviceIO` 64 KiB window (PR #8) | physical I/O | one physical transfer per window for direct/raw access |

Measured on the 250 GB drive through the helper: `FatxDrive` construction
~61 ms, `XContentDevice::LoadDevice` ~11.6 s for 53 games / 74 DLC / 5 updates
across 228 GB. The content viewer runs that scan on a worker thread behind an
overlay and the status-bar busy bar; a 73 MB internal file extracts in a few
seconds.

## Ordering guarantees

The content-viewer destructor waits for its load worker before the drives it
reads are freed. `HelperClient::start()` does not busy-spin when called from a
thread without an event loop. `DeviceIO::ReadBytes` rejects reads past the
device end instead of letting `lseek` failure return data from a previous
offset (see [Hardening and audit](Hardening-and-Audit)).
