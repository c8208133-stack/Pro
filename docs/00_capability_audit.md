# Phase 0 — Capability Audit & Research Plan
Date: 2026-11-27

## 1. Capability audit (tested, not assumed)
| Capability | Result | How tested |
|---|---|---|
| Watch video (pixels/audio) | **No.** I cannot play or perceive video/audio streams. Even with access, I can only analyse still frames or transcripts. | — |
| youtube.com pages (channel, video pages, captions API) | **Blocked** — proxy returns 403; web-fetch tool gets DNS failure. | curl + web-fetch, 2026-11-27 |
| i.ytimg.com (thumbnails) | **Blocked** (same network allowlist). | — |
| Third-party stats (Social Blade, Playboard, NoxInfluencer) | **Blocked.** | web-fetch |
| Invidious mirrors (e.g. yewtu.be) | **Blocked.** | web-fetch |
| yt-dlp (metadata/caption extractor) | Installable from PyPI, but useless while YouTube is blocked. | pip download |
| Web search | **Works.** Returns search-engine snippets incl. some youtube.com titles. No page bodies. | 5 queries |
| GitHub pages | **Works.** | web-fetch |
| Images/PDF/text files the user uploads | **Works** — I can read screenshots, thumbnails, exported CSVs, pasted transcripts. | — |
| Writing & versioning project documents | **Works** — this git repo. | — |

Environment changes to allow YouTube were proposed twice this session and declined; I will not re-propose them.

## 2. What this means
Right now the only route to the channel is search-engine snippets — mostly *other* channels reacting to or crediting Low Poly Shorts. That yields topic clues, not scripts, structures, durations or metrics. **A real inventory and script forensics are not possible from this alone.** Anything I wrote about hooks, pacing or structure today would be guesswork; I won't present it as research.

## 3. Legitimate routes, best first
| Route | Unlocks | Effort for owner |
|---|---|---|
| **A. Owner allows `www.youtube.com` + `i.ytimg.com`** (environment settings, or approve the prompt) | Full catalogue listing, titles, dates, durations, view counts, descriptions, auto-captions via yt-dlp, thumbnails. Coverage could approach 100% of public uploads. | 1 minute |
| **B. Owner supplies data**: channel URL; a list of video URLs (copy from the Shorts tab); transcripts (YouTube "Show transcript" → paste, or any transcript site); screenshots of thumbnails/key frames | Same analysis, at the scale supplied. Frames give E1 visual evidence. | Medium |
| **C. Owner runs yt-dlp on own PC** and uploads output: `yt-dlp --flat-playlist -J https://www.youtube.com/@LowPolyShorts/shorts > lps.json` and `yt-dlp --skip-download --write-auto-subs --sub-langs en --sub-format vtt -o "%(id)s" <url>` | Full metadata + captions for the whole catalogue in two files. | Low–medium |
| **D. Search-only (current)** | Partial topic inventory from secondhand references. | None |

## 4. Methodology (applies whichever route)
1. **Inventory pass** — every public video: id, title, date, duration, views (E3). Stored in `research/video_database.csv`.
2. **Stratified sample for depth** — top 20% by views, bottom 20%, and a spread across time and topic categories, so conclusions aren't drawn only from hits.
3. **Transcript forensics** in batches of 10: hook (0–3 s, 0–10 s in words), premise, escalation beats, turn, ending, payoff; tagged E2.
4. **Frame analysis** where frames are available (E1): visual hook, camera, captions.
5. **Cross-video comparison** only after ≥30 transcripts; every pattern carries its count ("seen in 17/30") and tier.
6. **Separation rule** — research files never contain creative recommendations; those live in the Part 2+ documents.
7. **Originality rule** — I extract principles, never reuse their premises, characters or lines.

## 5. Coverage plan
| Batch | Content | Needs |
|---|---|---|
| 00 | Search-based secondhand reference sweep | Done |
| 01 | Full catalogue inventory (metadata) | Route A or C |
| 02–0N | Transcripts, 10 per batch, stratified order | A, B or C |
| Final | Cross-video synthesis → Creative Intelligence Report | ≥30 transcripts |

Completion is reported as "N of M public videos inventoried; K transcripts analysed".
