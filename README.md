🌐 **English** | [Русский](README.ru.md) | [中文](README.zh.md)


# KletkaGigaBase

Ready-to-use chess database for [Kletka](https://github.com/AndreyKhrypach/Kletka) 2.0+
in the `.kba` format (a zstd-compressed `.kbf` database archive).

## File

| | |
|---|---|
| File | `KletkaGigaBase2026-IV.kba` |
| Size | 2,022,498,678 bytes (1.88 GiB), single part |
| SHA-256 | `b5a3d9527c751153e373477e462b110d9e9e0cfaf1b9f78033f5abb8a08b5628` |
| Games | 13,479,096 |
| Source | Lumbra's Gigabase OTB Complete, version 2026-12-01 (downloaded 2026-12-26) |
| Content | `.kbf` 7.52 GiB after VACUUM, zstd level 22, compression ratio ×4.18 |
| License | CC BY-NC 4.0 — non-commercial use only, attribution: Lumbra |
| Changes | PGN → .kbf: header normalization, VACUUM, zstd; games themselves unchanged |

## Usage

1. Download `KletkaGigaBase2026-IV.kba` from [Releases](../../releases).
2. Verify SHA-256:
   - Linux/macOS: `sha256sum -c KletkaGigaBase2026-IV.kba.sha256`
   - Windows: `certutil -hashfile KletkaGigaBase2026-IV.kba SHA256`
   - expected: `b5a3d9527c751153e373477e462b110d9e9e0cfaf1b9f78033f5abb8a08b5628`
3. Kletka → "Database" menu → "Unpack database…" → produces a `.kbf` file
   (~7.6 GiB of free disk space required) → open it in Kletka.

## License

Data: CC BY-NC 4.0 (Lumbra's Gigabase). Non-commercial use only; attribution to the
data author is required. See [LICENSE-DATA](LICENSE-DATA).

The database is not bundled into Kletka distributions (exe/deb/rpm) and is
distributed from this repository only.