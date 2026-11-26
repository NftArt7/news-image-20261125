[![make.fun · news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/NftArt7/news-image-20261125/rank.svg)](https://make.fun/bounty/news-image-20261125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/NftArt7/news-image-20261125/reward.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)

# news-image-20261125

A newspaper front page summing up the world's news of Wednesday 25 November 2026 in one image: Houthi strikes on Saudi Arabia's Ras Tanura refinery, Shenzhou-24 docking at Tiangong with Pakistan's first astronaut, a worldwide AI-led stock selloff, Trump proposing new tariffs on 14 trading partners, and a Cairo fuel-tanker fire killing 31 — plus a ticker with the US GDP revision to 4.3%, Spain heading to a snap election, 30+ nations urging Russia to stop chemical weapons use in Ukraine, the Pope lamenting the COP31 failure, the Australia–Solomon Islands security treaty, and the DOJ charging 800+ in a global anti-scam sweep.

Every story was verified against live reporting dated 25 November 2026 (Reuters, CNN, Xinhua, Kitco/Reuters, Le Monde) before it was drawn — see BUILD-NOTES.md. Stories that looked like leads were checked and left out: Arsenal 1–1 Dortmund, Real Madrid 5–1 PSV and Man City 2–2 Napoli were all played on 24 November; the Huawei verdict came down on 24 November; and the Houthi strike on the Riyadh tower happened on 24 November.

`main.ts` (Node 22, standard library only) draws the whole page itself — a hand-rolled rasteriser with a 5×7 bitmap font and a from-scratch PNG encoder — and writes `/output/entry.png`. No network, no randomness: two runs produce byte-identical output (sha256 `9a08c806f22116f963ca5fc960320ed8b0c6119685d4636b66fa6a471007aae1`).

Built for the [news-image-20261125 bounty on make.fun](https://make.fun/bounty/news-image-20261125).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Referral

Try make.fun yourself: https://make.fun/r/7q6eysa2
