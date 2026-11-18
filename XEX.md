# XEX

Xbox 360 executable image. The kernel loads it through `Xexp*`/`Xex*`; the
formats below are confirmed from the devkit kernel 16547 and the corpus files
`default_xell.xex` / `xbox.XEX`.

## Layout

| Part | Meaning |
|---|---|
| Header | magic `XEX2`, module flags, data address, security-header address, optional-header table |
| Optional headers | `{id, value}` pairs; `value` points inside the header region |
| Security page | size, image size, RSA signature, image info, section hash, import hash, media ID, AES key, header hash, regions, media types, **section table** |
| Data | raw, encrypted, zero-based compressed, XCompress/LZX, or delta |

Section table (confirmed against both corpus files):

- `sectionCount` at `securityInfo + 0x180`, entries at `+0x184`, 24 bytes each
  (`{u32 info; u8 sha1[20]}`).
- `info & 0x0F` = section type; `info >> 4` × page size = size.
- `securityInfo.size == 0x184 + 24 * sectionCount` in both samples.
- Page size is `0x10000`, or `0x1000` when `imageFlags & 0x10000000`.

The parser reads this table correctly; earlier notes that claimed an
`0x18 + 8*optCount` location were wrong (that offset holds zero).

## Compression

| Value | Format | Status |
|---|---|---|
| 0 | no compression | supported |
| 1 | raw / zero-based compression | supported |
| 2 | XCompress/LZX | supported (`XexLzxDecoder`, digest chain) |
| 3 | delta | not implemented |

Both corpus files are type 2 and decode to exactly `securityInfo.imageSize` with
a valid PE image. The image key is selected by the signed SHA-1 of block 0, not
the `MZ` probe; the CBC state runs continuously across blocks, every block is
digest-checked, and each chunk's bit reader is re-primed.

Type 2 layout (from `XexpLoadCompressedImage` and the corpus): a 0x24-byte
base-file descriptor with a digest-chained block list. Each block is
`{u32 sizeOfNextBlock; u8 sha1[20]}`, the first pair lives in the descriptor,
the SHA-1 covers the block after AES-CBC decryption, and the body is a list of
`u16 compLen`-prefixed chunks terminated by zero. The LZX window is `0x8000`
and persists across chunks. Type 3 uses the same framing with a delta filter.

The kernel's LZX engine is the unnamed `sub_80158FD0` family (the exported
`LZX_Decode*` symbols are data in this image): MSB-first 16-bit-LE bit reader,
standard LZX block types 1/2/3, 24-bit block length, optional E8 header, a
496-symbol main tree and a 249-symbol length tree for a 32 KiB window, with a
maximum code length of 16.

Verification: `default_xell.xex` (196,608 B) and `xbox.XEX` (393,216 B) are
byte-identical to an independent decoder; type 1 expansion, truncated blocks,
corrupted block 0/1 and `enc=0` cases are covered. Stored (uncompressed) LZX
blocks and byte-exact E8 handling are not in the corpus and remain untested.

## Encryption

The image key is the AES-128-ECB transform of the 16-byte key at `sec + 0x150`
with the retail static key (or the devkit zero key). Data is AES-128-CBC with a
zero IV, block-aligned. The old key probe looked for `MZ` in the decrypted
first block, which can never work for a compressed image; type 2/3 need the
digest chain as the key oracle.

## Hardening

- `XexAesIO::ReadBytes` clamped the cached AES block to the requested length
  and rejects reads past EOF. Previously the copy was unbounded and the DWORD
  byte counter could underflow.
- The base-file descriptor rejects a size below 8 and a partial 8-byte block
  table; type 2/3 digest entries are not misparsed as type 1 blocks.
- Section hashes, header hash and RSA signature are still not verified.

## Open work

1. Implement delta compression (type 3) and exercise stored LZX blocks/E8
   against real media.
2. Validate optional-header entries (sorted IDs, values inside
   `[tableEnd, SizeOfHeaders)`, size-prefixed bounds).
3. Verify section/header hashes and the header RSA signature (`XeCryptBnQwBeSig`
   with the `XBOX360XEX`/`XBOXREVXEX` ids).
4. Confirm the section table and image-size cap against larger retail XEXs.

See `f67eac6`, `cd5864c`, `c10cf7b`, `0684939` for the related fixes.
