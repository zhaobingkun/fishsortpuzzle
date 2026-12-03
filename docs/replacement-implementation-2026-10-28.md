# Replacement video implementation — 2026-10-28

## Published mapping plan

- Dũng Trịnh compilation `ackz7VhWeEM`: Levels 1–7, 9–10.
- OA GAME `BmYGeGNdnpA`: Level 8. The compilation above jumps from Level 7 to the Level 9 home screen, so it must not be used for Level 8.
- Dũng Trịnh compilation `zplIroqBoYI`: Levels 11–14 in this release.
- OA GAME individual videos: Levels 15–22.
- Dũng Trịnh compilation `LbVHMyOSAio`: Levels 23–24, 26–28, and 30–40 in this release.
- あーるのスマホゲーch individual videos: Levels 25, 44, and 48.
- あーるのスマホゲーch individual videos added 2026-12-02: Levels 54, 58, 62, 66, and 74.
- あーるのスマホゲーch compilation `2rD2ZhjNXdA`: Levels 78, 82, and 86.
- あーるのスマホゲーch compilation `TSBnhAMRCmc`: Levels 90, 94, and 98.
- あーるのスマホゲーch compilation `II9BEEDCGZ0`: Levels 102, 106, 110, and 114.
- Ashwini.R `0AVU4tQCr5I`: Level 29.

The visible game UI matches the mobile Fish Sort version covered by this guide: level header, order bowls, five holding slots, fish artwork, bubbles, and boosters. None of the replacement uploaders supplied a verifiable Android package ID or exact app build, so pages tell users to compare the opening board before following later moves.

## Compilation start times

| Level | Video | Start |
| ---: | --- | ---: |
| 1 | `ackz7VhWeEM` | 0:00 |
| 2 | `ackz7VhWeEM` | 0:25 |
| 3 | `ackz7VhWeEM` | 3:00 |
| 4 | `ackz7VhWeEM` | 10:50 |
| 5 | `ackz7VhWeEM` | 15:50 |
| 6 | `ackz7VhWeEM` | 20:30 |
| 7 | `ackz7VhWeEM` | 25:00 |
| 9 | `ackz7VhWeEM` | 32:30 |
| 10 | `ackz7VhWeEM` | 39:00 |
| 11 | `zplIroqBoYI` | 0:00 |
| 12 | `zplIroqBoYI` | 5:05 |
| 13 | `zplIroqBoYI` | 11:20 |
| 14 | `zplIroqBoYI` | 15:15 |
| 23 | `LbVHMyOSAio` | 3:00 |
| 24 | `LbVHMyOSAio` | 8:50 |
| 26 | `LbVHMyOSAio` | 20:30 |
| 27 | `LbVHMyOSAio` | 25:00 |
| 28 | `LbVHMyOSAio` | 30:00 |
| 30 | `LbVHMyOSAio` | 40:50 |
| 31 | `LbVHMyOSAio` | 46:30 |
| 32 | `LbVHMyOSAio` | 51:40 |
| 33 | `LbVHMyOSAio` | 57:10 |
| 34 | `LbVHMyOSAio` | 1:02:20 |
| 35 | `LbVHMyOSAio` | 1:07:00 |
| 36 | `LbVHMyOSAio` | 1:11:00 |
| 37 | `LbVHMyOSAio` | 1:15:00 |
| 38 | `LbVHMyOSAio` | 1:19:00 |
| 39 | `LbVHMyOSAio` | 1:24:30 |
| 40 | `LbVHMyOSAio` | 1:33:00 |
| 44 | `8rV7zTXt2fw` | 0:00 |
| 48 | `9zvTlCrtLTg` | 0:00 |
| 54 | `iLya22AP8tc` | 0:00 |
| 58 | `jFXzpxqXfzI` | 0:00 |
| 62 | `okfUwdhtFec` | 0:00 |
| 66 | `Io58iPmBaMw` | 0:00 |
| 74 | `bJHQZFcIMag` | 0:00 |
| 78 | `2rD2ZhjNXdA` | 0:00 |
| 82 | `2rD2ZhjNXdA` | 5:05 |
| 86 | `2rD2ZhjNXdA` | 13:08 |
| 90 | `TSBnhAMRCmc` | 0:00 |
| 94 | `TSBnhAMRCmc` | 10:40 |
| 98 | `TSBnhAMRCmc` | 17:18 |
| 102 | `II9BEEDCGZ0` | 0:00 |
| 106 | `II9BEEDCGZ0` | 4:56 |
| 110 | `II9BEEDCGZ0` | 10:56 |
| 114 | `II9BEEDCGZ0` | 16:50 |

These start values point to the level opening or its immediate opening transition. Board-note timestamps may be later when a clearer counter, order portrait, or obstacle state was needed.

## Availability behavior

- Pages render a YouTube player and VideoObject schema only when `entry.available` is true.
- The original Daisy Gaming mappings remain attached to historical notes for Levels without replacements, but the deleted videos are not embedded or linked as playable sources.
- Current playable set: Levels 1–40, 44, 48, 54, 58, 62, 66, 74, 78, 82, 86, 90, 94, 98, 102, 106, 110, and 114 (57 pages).
- Historical-note-only set: 113 pages.

## Verification

- `npm run build`: 192 indexable URLs.
- `npm run check`: 196 HTML pages and 170 level guides passed.
- Site-page iframe checks passed for Dũng Trịnh, OA GAME, あーるのスマホゲーch, and Ashwini.R using `youtube-nocookie.com` with the local guide page as referrer.
- Directly opening an embed URL produced YouTube error 153 because no HTTP Referer was present; the same videos loaded through the actual site page.
- Level 41 is the first historical-note-only page: it must have no iframe or VideoObject and must show the source-unavailable notice.
- Production verification after commit `0bd1434`: `/levels/`, Levels 23, 31, 40, 41, and `sitemap.xml` matched the local build byte for byte. Clicking the Level 40 player created the expected privacy-enhanced embed with `start=5580`.
- Level 44 was followed to the Level 45 home screen and Level 48 to the Level 49 home screen, confirming that both Japanese-language recordings cover their stated levels through completion.
- Production verification after commit `79cc17c`: `/levels/`, Levels 42, 44, 48, and `sitemap.xml` matched the local build byte for byte. Level 48 created the expected privacy-enhanced embed when its player was opened.
