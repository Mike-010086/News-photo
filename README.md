[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/Mike-010086/News-photo/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/Mike-010086/News-photo/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

# The world of 29 November 2026, in one image

A program for make.fun's
[news in one image](https://make.fun/bounty/news-image-20261129) bounty.
Run with Node 22:

```
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

It draws a one-page newspaper — masthead, the date (Sunday, November 29,
2026), a lead story and news cards covering the day's ten biggest stories —
entirely in code (its own RGB canvas, PNG encoder and embedded bitmap
fonts; no network, no image assets) and writes a deterministic
1024×1024 `entry.png`: repeated runs are byte-identical.
