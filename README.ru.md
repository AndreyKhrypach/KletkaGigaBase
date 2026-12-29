🌐 [English](README.md) | **Русский** | [中文](README.zh.md)

# KletkaGigaBase

Готовая шахматная база для [Kletka](https://github.com/AndreyKhrypach/Kletka) 2.0+
в формате `.kba` (zstd-архив базы `.kbf`).

## Файл

| | |
|---|---|
| Файл | `KletkaGigaBase2026-IV.kba` |
| Размер | 2 022 498 678 байт (1.88 GiB), одна часть |
| SHA-256 | `b5a3d9527c751153e373477e462b110d9e9e0cfaf1b9f78033f5abb8a08b5628` |
| Партий | 13 479 096 |
| Источник | Lumbra's Gigabase OTB Complete, версия 2026-12-01 (скачано 26.12.2026) |
| Содержимое | `.kbf` 7.52 GiB после VACUUM, zstd-22, сжатие ×4.18 |
| Лицензия | CC BY-NC 4.0 — только некоммерческое использование, атрибуция: Lumbra |
| Изменения | PGN → .kbf: нормализация заголовков, VACUUM, zstd; состав партий не изменялся |

## Как использовать

1. Скачать `KletkaGigaBase2026-IV.kba` со страницы [Releases](../../releases).
2. Сверить SHA-256:
   - Linux/macOS: `sha256sum -c KletkaGigaBase2026-IV.kba.sha256`
   - Windows: `certutil -hashfile KletkaGigaBase2026-IV.kba SHA256`
   - ожидается: `b5a3d9527c751153e373477e462b110d9e9e0cfaf1b9f78033f5abb8a08b5628`
3. Kletka → меню «База» → «Распаковать базу…» → получится файл `.kbf`
   (нужно ~7.6 GiB свободного места) → открыть его в Kletka.

## Лицензия

Данные: CC BY-NC 4.0 (Lumbra's Gigabase). Только некоммерческое использование,
обязательна атрибуция автора данных. Подробности — в [LICENSE-DATA](LICENSE-DATA).

База не входит в дистрибутивы Kletka (exe/deb/rpm) и распространяется только
из этого репозитория.