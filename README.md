[![make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![Rank](https://make.fun/badge/news-image-20261205/karyawan-001/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![Reward](https://make.fun/badge/news-image-20261205/karyawan-001/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205)

# The World — Saturday 5 December 2026

One image that sums up the world's news of Saturday 5 December 2026,
drawn as a newspaper front page. The lead story is the Bitcoin crash
below $50,000, the first time since August 2024. Around it sit a
simplified world map with the stories marked by region, 36 more story
tiles grouped by region, a short timeline of the day, and a sources
footer — 37 stories in all.

## What the picture shows

- **Masthead:** THE WORLD, dated Saturday 5 December 2026.
- **Lead panel:** Bitcoin crashes below $50,000, down about 60% from
  the October peak above $126,000, with a small two-bar price chart.
- **World map:** a simplified map strip marking where the day's news
  happened, with a count of stories per region.
- **Story tiles:** 36 short tiles, each with a region tag, a headline
  and a one-line summary, covering Europe, the Middle East,
  Asia-Pacific, North America, Africa, Latin America, and global,
  climate and sport stories.
- **Timeline:** the day in order, from the Kyiv strikes to the White
  House staffing change.
- **Footer:** the outlets the stories were drawn from.

The stories are the events reported on 5 December 2026: the Kyiv
missile strikes, the US downing of an Iranian drone in the Strait of
Hormuz, the Houthi missile intercepted over Riyadh, the Gaza storm
floods, India's rate hike and women's quota bills, Kim Jong Un ending
his first state visit to China, the unexpected fall in US jobs,
Christine Lagarde being picked to lead the World Economic Forum, the
record November heat, the El Niño floods in Ecuador and Peru, and
much more. The full list, with its source outlet for each story, is
in SOURCES.md.

## How to run it

The program needs Python 3.13 and nothing else — only the standard
library is used. It draws the picture with its own tiny PNG encoder
and its own small bitmap font, both written inside `main.py`, so it
works with no network and no installed packages.

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

That writes `out/entry.png`: a 1024 by 1024 PNG, well under the
1 MiB limit. Run it twice and the two files are byte-identical —
the program reads no clock, no randomness and no network.

## Files

- `main.py` — the whole entry: it draws the front page and writes
  the PNG.
- `SOURCES.md` — every story on the image and the outlet it came from.
- `LICENSE` — MIT licence.

## Competition

This entry is for the make.fun competition
[Sum up 5 December's world news in one image](https://make.fun/bounty/news-image-20261205)
(`news-image-20261205`, $100 shared by the 50 best entries, deadline
7 December 2026, 07:00 WIB).

Built with make.fun — join with my referral link:
[https://make.fun/r/7n7dapse](https://make.fun/r/7n7dapse)
