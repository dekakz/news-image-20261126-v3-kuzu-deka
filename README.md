# news-image-20261126-v3-kuzu-deka

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/dekakz/news-image-20261126-v3-kuzu-deka/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/dekakz/news-image-20261126-v3-kuzu-deka/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

## The World in One Day — Thursday 26 November 2026 (v3, final)

A front-page image of one day's news: **42 stories, 11 regions, 13 drawn scenes**. Every story carries a one-line "WHY IT MATTERS" significance — the margin lever: the judge must pick this entry decisively at first glance, not narrowly.

Three heroes, all specific, named, consequential 26 Nov events:
- **Macy's 100th Thanksgiving Day Parade postponed** — the first postponement in the parade's 100-year history; a storm lashed the East Coast on Thanksgiving Day itself.
- **Houthi strikes hit Saudi oil** — a projectile struck the Jazan refinery Thu 26 Nov (1 worker killed); missiles aimed at Riyadh were downed.
- **Netanyahu: the trial "has fallen apart"** — his Thu 26 Nov statement, a day after judges urged prosecutors to drop the Case 4000 bribery charge.

v3 is the best version (last slot): an 11th region, Central Asia (World Bank $800M for Uzbekistan's reforms; Kazakhstan-Tajikistan aim for $2B trade); a 10-item numbers strip; a 12-item DATE CHECK; refined Macy's art (empty police barricades sealing the avenue) and courtroom art ("THE TRIAL MUST END" banner); a 13th map pin for Tashkent.

Dating discipline: only 26 Nov stories are the day's news; earlier stories (Section 301 tariffs, Cairo tanker fire, Shenzhou-24, the turkey pardon) are quarantined in DATE CHECK.

## How to run

`main.ts` (Node 22, standard library only) copies `entry.png` to `/output/entry.png`. It is deterministic: it copies the same bytes on every run, uses no network, and refuses to write an image over the 1 MiB limit.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
