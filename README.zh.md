🌐 [English](README.md) | [Русский](README.ru.md) | **中文**

# KletkaGigaBase

适用于 [Kletka](https://github.com/AndreyKhrypach/Kletka) 2.0+ 的现成国际象棋数据库，
格式为 `.kba`（zstd 压缩的 `.kbf` 数据库归档）。

## 文件

| | |
|---|---|
| 文件 | `KletkaGigaBase2026-IV.kba` |
| 大小 | 2,022,498,678 字节（1.88 GiB），单分卷 |
| SHA-256 | `b5a3d9527c751153e373477e462b110d9e9e0cfaf1b9f78033f5abb8a08b5628` |
| 对局数 | 13,479,096 |
| 来源 | Lumbra's Gigabase OTB Complete，版本 2026-12-01（下载于 2026-12-26） |
| 内容 | VACUUM 后的 `.kbf` 7.52 GiB，zstd 22 级，压缩比 ×4.18 |
| 许可 | CC BY-NC 4.0 — 仅限非商业使用，须署名：Lumbra |
| 改动 | PGN → .kbf：规范化标签（头部）、VACUUM、zstd；对局内容未修改 |

## 使用方法

1. 从 [Releases](../../releases) 下载 `KletkaGigaBase2026-IV.kba`。
2. 校验 SHA-256：
   - Linux/macOS：`sha256sum -c KletkaGigaBase2026-IV.kba.sha256`
   - Windows：`certutil -hashfile KletkaGigaBase2026-IV.kba SHA256`
   - 应为：`b5a3d9527c751153e373477e462b110d9e9e0cfaf1b9f78033f5abb8a08b5628`
3. Kletka → 菜单 "Database"（База）→ "Unpack database…" → 得到 `.kbf` 文件
   （需要约 7.6 GiB 可用空间）→ 在 Kletka 中打开。

## 许可

数据：CC BY-NC 4.0（Lumbra's Gigabase）。仅限非商业使用，必须署名数据作者。
详见 [LICENSE-DATA](LICENSE-DATA)。

本数据库不包含在 Kletka 的发布包（exe/deb/rpm）中，仅通过本仓库分发。