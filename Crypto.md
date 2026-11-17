# Crypto (STFS, XEX, profiles)

The kernel implements the primitives in `XeCrypt*`/`XeKeys*`. Our backend uses
Botan for the same primitives and the keyvault for the console private key.

## Console signatures (STFS CON)

Confirmed on three real CON saves and in the kernel:

- RSA-1024, PKCS#1 v1.5, SHA-1.
- Signed range: `[0x22C, 0x344)` (`0x118` bytes: license block + header hash +
  header size). PEC range is `[0x23C, 0x1000)` (`0xDC4`), inferred.
- The digest block is the standard `30 21 30 09 06 05 2B 0E 03 02 1A 05 00
  04 14 || SHA1` form.
- The modulus in the keyvault/certificate is stored in 8-byte groups
  little-endian; the signature on disk is **fully byte-reversed**.
- Signature location: certificate offset `0x1A8` (file offset `0x1AC`).

Our `ResignHeader` reproduces this; the test script decrypts the stored
signature with the certificate modulus and matches the PKCS#1 block and the
header hash for all three corpus saves.

## Other hashes and ciphers

- `XeCryptSha` = SHA-1. Used for header hashes, STFS block/table hashes and
  avatar data.
- `XeCryptHmacSha` = HMAC-SHA1. Used by the profile `Account` envelope with RC4
  keyed from the first 16 bytes; our `Account` implementation matches.
- `XeCryptAesCbc` = AES-128-CBC, block-aligned, caller-carried IV; XEX image
  data. STFS uses no AES.
- LIVE/PIRS packages carry a different **0x100-byte package signature** at
  `0x004`, built by `XeCryptBnQwBeSigFormat` (zeros + `0x01` + a 10-byte id +
  `0xBC` + SHA-1, RC4-obfuscated and byte-reversed). We currently copy it
  through and do not verify it.

## Fixes and consequences

- **Rehash is CON-only.** It rewrites the header hash; a LIVE/PIRS package
  signature covers that hash and cannot be recomputed without Microsoft's key.
  `StfsPackage::Rehash` and `SVOD::Rehash` now refuse non-CON packages instead
  of silently invalidating them.
- **Certificate header is preserved byte-for-byte.** The 17-byte
  part/reserved/privileges block was truncated at its first NUL and zero-filled
  on write, which would break the Microsoft certificate signature if the
  keyvault had non-zero privileges. The resign path reads the full console-type
  dword and keeps all 17 bytes.
- **Hash-table build** no longer reads one byte past the 20-byte hash field
  (`memcpy(..., 0x15)` on `blockHash[0x14]`).
- The mirrored (female) hash-table copy is still not rewritten by `Rehash`.

## What is still open

1. Verify LIVE/PIRS package signatures (`XeCryptBnQwBeSigFormat/Verify`); this
   needs the 10-byte id and the RSA-2048 key descriptors.
2. Add the second fallback modulus for PIRS in `XeKeys::VerifyRSASignature`.
3. Verify STFS/XEX hashes on load so silent corruption is reported instead of
   accepted.
4. Verify the console certificate's Microsoft signature when importing a
   keyvault (not required for normal resigning).
