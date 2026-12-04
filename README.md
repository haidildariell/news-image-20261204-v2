# News Image — Friday, 4 December 2026

[![make.fun](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/haidildariell/news-image-20261204-v2/rank.svg)](https://make.fun/bounty/news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/haidildariell/news-image-20261204-v2/reward.svg)](https://make.fun/bounty/news-image-20261204)

Entry for the [news-image-20261204](https://make.fun/bounty/news-image-20261204) bounty:
a one-day newspaper front page for **Friday, 4 December 2026** — 31 stories
(13 illustrated cards + 18 briefs), a day-in-numbers strip, a phased timeline,
a world map with numbered pins, and a DATE CHECK strip listing the big
near-miss stories that were deliberately left out because they did not
happen on 4 December.

Every fact on the page was checked against a named source on 4 December 2026;
status chips (CONFIRMED / REPORTED / OFFICIAL / TODAY / FORECAST / CLAIM)
are defined in the footer.

## Run

```sh
python3 main.py
```

Writes `entry.png` (1024×1024, PNG) to `/output/entry.png` first, then a
best-effort local copy. Pure Python 3 standard library — no third-party
packages, no network, no external files at render time. Fonts are embedded
as compressed subsets inside `main.py` and parsed from memory.

## License

MIT — see `LICENSE`.
