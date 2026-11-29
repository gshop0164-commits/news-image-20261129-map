# Latent Atlas — 29 November 2026

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/gshop0164-commits/news-image-20261129-map/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/gshop0164-commits/news-image-20261129-map/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

A stylised world map summing up Sunday 29 November 2026's world news in one
image: six numbered markers pinned to where the day's most consequential
stories happened, with a legend naming each story and its place.

The six stories, all reported on 29 November 2026:

1. **Madrid, Spain** — Spain votes in a snap election; the People's Party
   leads the polls and may need the far-right Vox to govern.
2. **Strait of Hormuz** — Two oil tankers hit mines as the US blockade of
   Iranian ports continues.
3. **Kyiv, Ukraine** — Russia says it downed 1,246 Ukrainian drones overnight,
   a record count; Zelenskyy warns of a major attack on the power grid.
4. **Asadabad, Afghanistan** — A blast near a school kills 10 students and
   wounds 110.
5. **Mobye, Myanmar** — Airstrikes kill more than 60 people, including at a
   wedding venue.
6. **The Hague, Netherlands** — Former Philippine president Rodrigo Duterte's
   ICC trial begins.

## How it is made

`draw_map.py` draws `entry.png` (1024×1024) with Python PIL: a date banner, a
world map in equirectangular projection from simplified continent outlines,
numbered markers, and a legend. `main.ts` copies `entry.png` to the output
directory. See `research.md` for the sources behind each story.
