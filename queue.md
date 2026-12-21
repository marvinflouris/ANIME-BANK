# ANIME-BANK Download Queue

Markdown checklist for upcoming anime/season downloads. Check items as they are completed and update `memory.md` accordingly.

---

## Attack on Titan (English Dub)

- [x] **Season 2** — Episodes 1-12, `-S 3` → `library/Attack on Titan/Season 2/` *(✅ Completed 2026-12-12 — 12/12 MP4s, 5.6 GB)*
- [x] **Season 3 Part 1** — Episodes 1-12, `-S 4` → `library/Attack on Titan/Season 3 Part 1/` *(✅ Completed 2026-12-18 — 12/12 MP4s)*
- [ ] **Season 3 Part 2** — Episodes 1-10, `-S 5` → `library/Attack on Titan/Season 3 Part 2/` *(⚠️ Partial — episodes 1-5 secured; unofficial-source resume stopped after Episode 6 HLS timeouts; use a licensed provider for episodes 6-10. Log: `logs/download_20261220_233818.log`)*
- [ ] **Final Season Part 1** — Episodes 1-16, `-S 6` → `library/Attack on Titan/Final Season Part 1/`
- [ ] **Final Season Part 2** — Episodes 1-12, `-S 7` → `library/Attack on Titan/Final Season Part 2/`
- [ ] **Final Season Part 3** — Episodes 1-2 (or 1-7), `-S 8` → `library/Attack on Titan/Final Season Part 3/`

### Optional Spin-Offs / OVAs
- [ ] **No Regrets** — Episodes 1-2, `-S 9` → `library/Attack on Titan/No Regrets/`
- [ ] **OVA** — Episodes 1-3, `-S 10` → `library/Attack on Titan/OVA/`
- [ ] **Lost Girls** — Episodes 1-3, `-S 11` → `library/Attack on Titan/Lost Girls/`
- [ ] **Junior High** — Episodes 1-12, `-S 12` → `library/Attack on Titan/Junior High/`

---

## Other Anime (Add as Needed)

- [ ] *[Anime Title]* — Season X, Episodes Y-Z, `-S N` → `library/<Anime>/Season X/`

## Donghua (Add as Needed)

- [ ] *[Donghua Title]* — Season X, Episodes Y-Z, `-S N` → `library/Donghua/<Donghua Title>/Season X/`

---

## Usage

1. Pick the next unchecked item from the queue.
2. Run the download via `scripts/download_anime.sh` (see script for usage).
3. On completion, check the box above and update `memory.md` with the new entry under **Completed Downloads**.