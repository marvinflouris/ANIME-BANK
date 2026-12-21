# ANIME-BANK Memory — Persistent State & Progress Tracker

This file tracks completed downloads, active background jobs, verified `-S` search mappings, and the secured storage inventory for the ANIME-BANK library.

## Media Buckets

- **Anime** — Japanese animation
- **Donghua** — Chinese animation

Use `library/<Category>/<Title>/<Season>/` for new downloads.

---

## 📦 Secured Storage Inventory

| Anime Title | Season / Part | Audio | Secured Episodes | Expected | Status | Storage Path |
|-------------|---------------|-------|------------------|----------|--------|--------------|
| **Attack on Titan** | Season 1 | Dub | 25 / 25 (1-25) | 25 | ✅ Complete | library/Attack on Titan/Season 1/ |
| **Attack on Titan** | Season 2 | Dub | 12 / 12 (1-12) | 12 | ✅ Complete | library/Attack on Titan/Season 2/ |
| **Attack on Titan** | Season 3 Part 1 | Dub | 12 / 12 (1-12) | 12 | ✅ Complete | library/Attack on Titan/Season 3 Part 1/ |
| **Attack on Titan** | Season 3 Part 2 | Dub | 5 / 10 (1-5) | 10 | ⚠️ Partial | library/Attack on Titan/Season 3 Part 2/ |

---

## Completed Downloads

| Anime | Season / Part | Episodes | Language | `-S` Index | Location |
|-------|---------------|----------|----------|------------|----------|
| Attack on Titan | Season 1 | 1-25 | English Dub | `-S 1` | `library/Attack on Titan/Season 1/` |
| Attack on Titan | Season 2 | 1-12 | English Dub | `-S 3` | `library/Attack on Titan/Season 2/` |
| Attack on Titan | Season 3 Part 1 | 1-12 | English Dub | `-S 4` | `library/Attack on Titan/Season 3 Part 1/` |

---

## Verification Tracker

| Anime / Part | Source / Provider | Episodes Tested | Date | Status | Tool Version | Notes |
|--------------|------------------|-----------------|------|--------|--------------|-------|
| Attack on Titan / Season 1 | ani-cli (provider not recorded) | 1-25 | 2026-12-12 | ✅ Verified working | Not recorded | 25 MP4s secured. |
| Attack on Titan / Season 2 | ani-cli (provider not recorded) | 1-12 | 2026-12-12 | ✅ Verified working | Not recorded | 12 MP4s secured after retrying curl exit 28 failures. |
| Attack on Titan / Season 3 Part 1 | ani-cli (provider not recorded) | 1-12 | 2026-12-18 | ✅ Verified working | Not recorded | 12 MP4s secured on first attempt. |
| Attack on Titan / Season 3 Part 2 | ani-cli scraper and HLS hosts | 1-10 | 2026-12-21 | ⚠️ Partial | ani-cli 5.2.4 | Episodes 1-5 secured. Earlier retries failed at search; the Dec 20 resume is still running on Episode 6, with HLS timeouts. Its 223488 KiB MP4 is incomplete (`moov atom not found`); do not count it as secured. Episodes 7-10 have not started. See `logs/download_20261219_141008.log`, `logs/download_20261219_222928.log`, and `logs/download_20261220_233818.log`. |

### Known Issues / To Fix

- **Attack on Titan / Season 3 Part 2, episodes 6-10:** Earlier scraper/search attempts failed (curl exit 28; direct `miruro.cx/search` probe returned HTTP 403). A later resume reached Episode 6, but the HLS hosts timed out and FFmpeg has not finalized its MP4. Resume/repair from episode 6 only after confirming the active worker has exited; do not count or overwrite completed episodes 1-5.

## In Progress / Active Jobs

- **Attack on Titan / Season 3 Part 2, Episodes 6-10 (English Dub, `-S 5`):** Worker started 2026-12-20 23:38. At 2026-12-21 10:57 it was still running, with FFmpeg stalled on Episode 6 after HLS connection timeouts. Episode 6 is not a valid MP4 yet; Episodes 7-10 have not started. Log: `logs/download_20261220_233818.log`.

---

## Verified `-S` Search Mappings

### Attack on Titan (English Dub)
| Season / Part | Search Entry Title | `-S` Index | Episode Range | Status |
|---------------|-------------------|------------|---------------|--------|
| Season 1 | `1 Attack on Titan` | **1** | 1-25 | Completed |
| Season 2 | `3 Attack on Titan Season 2` | **3** | 1-12 | Completed |
| Season 3 Part 1 | `4 Attack on Titan Season 3` | **4** | 1-12 | Completed |
| Season 3 Part 2 | `5 Attack on Titan Season 3 Part 2` | **5** | 1-10 | Pending |
| Final Season Part 1 | `6 Attack on Titan: Final Season, Part 1` | **6** | 1-16 | Pending |
| Final Season Part 2 | `7 Attack on Titan: Final Season, Part 2` | **7** | 1-12 | Pending |
| Final Season Part 3 | `8 Attack on Titan: The Final Season Part 3` | **8** | 1-2 (or 1-7) | Pending |

### Optional Spin-Offs / OVAs (Same Search Query)
| Title | `-S` Index | Episode Range | Status |
|-------|------------|---------------|--------|
| Attack on Titan: No Regrets | **9** | 1-2 | Pending |
| Attack on Titan OVA | **10** | 1-3 | Pending |
| Attack on Titan: Lost Girls | **11** | 1-3 | Pending |
| Attack on Titan: Junior High | **12** | 1-12 | Pending |

> **Note:** `-S 2` is the compilation movie *The Last Attack* - skip for seasonal downloads.

---

## Update Log

- **2026-12-12**: Initialized ANIME-BANK structure. Season 1 (Episodes 1-25, English Dub, `-S 1`) moved to `library/Attack on Titan/Season 1/`. Cleaned up `.vtt` files. Created `queue.md`, `scripts/download_anime.sh`, `scripts/verify_anime.sh`, `scripts/verify_anime.py`, and updated `agents.md`/`README.md` with new library paths.
- **2026-12-12**: Season 2 (Episodes 1-12, English Dub, `-S 3`) downloaded to `library/Attack on Titan/Season 2/` — 12/12 MP4s (5.6 GB). Required 3 attempts (curl exit 28 on attempts 1-2, recovered via 60s cooldown retry loop). Output-based timeout detection in `download_anime.sh` worked as designed.
- **2026-12-18**: Season 3 Part 1 (Episodes 1-12, English Dub, `-S 4`) downloaded to `library/Attack on Titan/Season 3 Part 1/` — 12/12 MP4s. Completed successfully on attempt 1.
- **2026-12-19**: Season 3 Part 2 Episodes 1-5 (English Dub, `-S 5`) secured; attempts to continue through Episode 10 failed after scraper timeouts. `ani-cli` was updated from 5.1.8 to 5.2.4. See the Verification Tracker and linked logs; Episodes 6-10 remain blocked.
- **2026-12-20**: Expanded agent handoff rules to require dated records, verification status, focused commits, and GitHub pushes when configured. Added ignore rules for downloaded media and raw logs, and made `verify_anime.sh` resolve its Python helper relative to the clone. The GitHub repository lookup timed out; local Git is now initialized, but no remote/push is configured yet.
- **2026-12-21**: Added **Donghua** to the project’s anime bucket categories. Donghua downloads belong under `library/Donghua/<Title>/<Season>/`; Japanese animation remains under `library/Anime/<Title>/<Season>/`.
- **2026-12-21**: Resumed Season 3 Part 2 Episodes 6-10. The run reached Episode 6 but HLS hosts timed out; at 10:57+03:00 FFmpeg was still running and the unfinished Episode 6 MP4 failed validation (`moov atom not found`). The inventory remains 5/10; see `logs/download_20261220_233818.log`.

---

## 📝 Agent Notes & Discoveries

- **2026-12-12:** Jikan v4 API (api.jikan.moe) timed out during initial verification test; verify network access or add AniList GraphQL fallback if Jikan remains unreachable.
- **2026-12-12 (AoT Season 2):** Season-long downloads (~12 eps, 5.6 GB) reliably hit `curl exit 28` mid-run even within a single `ani-cli` invocation; the 60s-cooldown retry loop in `scripts/download_anime.sh` resumes cleanly (`yt-dlp` re-fetches already-merged episodes quickly). Expect 2-3 attempts for a 12-episode season; keep `MAX_ATTEMPTS=3`.
- **2026-12-19:** Fixed `scripts/download_anime.sh` to default `ANIME_BANK_ROOT` to the project directory instead of a separate `$HOME/Downloads/ANIME-BANK` copy; `ANIME_BANK_ROOT` can still override it explicitly.
- **2026-12-19:** `ani-cli` upgraded from 5.1.8 to 5.2.4. The Season 3 Part 2 resume reached `miruro.cx` but received curl exit 28 across 3 attempts; direct reachability returned HTTP 403. Episodes 1-5 remain complete and episodes 6-10 are pending.