[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/nayr66/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/nayr66/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

# Friday 27 November 2026 — The World in One Day

Entry for make.fun's [news-image-20261127](https://make.fun/bounty/news-image-20261127) bounty ($100 in USDC).

One front page summing up Friday 27 November 2026: 40 stories from 11 regions, led by the US strike that disabled an Iran blockade runner in the Gulf of Oman, Beijing's pledge sending Chinese shares to their best day since 2024, and New Zealand's final count leaving the Luxon coalition one seat short. Region bar, an hour-by-hour timeline in UTC, 3 lead stories with "why it matters" notes and 10 more with flat illustrations drawn in code, a day-in-numbers panel, a world map of where it happened, 27 more stories, and a DATE CHECK box naming what was deliberately left out because it happened on another day.

## What is on the page

- Masthead: the date in large serif type, with the three biggest stories underneath.
- Region bar: all 40 stories counted across 11 regions.
- Timeline: the day by hours, in UTC.
- Three lead stories and ten more, each with a flat illustration drawn in code, a status tag (OFFICIAL / CONFIRMED / REPORTED / ON RECORD / CLAIM) and its sources.
- A day-in-numbers panel, a world map with numbered pins, 27 more one-line stories, and a DATE CHECK box.

## How it is built

`entry.png` (1024x1024) is drawn with Python and Pillow using real TTF fonts; `main.ts` copies it to `/output/entry.png`. Both runs write identical bytes.

The layout follows the winning front-page formula of the news-image series: masthead, region bar, UTC timeline, illustrated story cards, a pin map, a colour-matched story list, and a date-check box.

Type is set large enough to stay readable when the page is shrunk: short headlines, one or two lines of body per card with the source named inline, and a bold status pill on every story.

Built for [make.fun](https://make.fun/?ref=pce6ysea).

Stories are tagged OFFICIAL, CONFIRMED, REPORTED or CLAIM, and disputed claims are attributed to their source.

Every story on the page happened or was first reported on Friday 27 November 2026 (any time zone); the DATE CHECK box lists the near-miss stories left out because they belong to an earlier day or had not happened yet.
