# SELENE Observer

Public Solana market observations for [SELENE Genesis](https://github.com/hzpwe/selene-genesis). Data by [CoinGecko](https://www.coingecko.com/en/api) through the SELENE server.

[Run history](https://github.com/hzpwe/selene-observer/actions/workflows/observe.yml) · [Latest snapshot](.selene/observer.json)

One GitHub Actions run scans every four to five minutes for about five and a half hours and publishes a snapshot roughly every ten minutes. Each run starts the next one until 22 December 2026. Gaps are possible when GitHub delays it. No paid API key, personal data, wallet connection or trade execution is required.

The worker samples eligible pump.fun and PumpSwap pools quoted in SOL within their first hour. It revisits a pending pool when due. For each closed signal candle it compares 1, 5 and 10 minute holds from the next open, deducting 1% on each side. Missing minutes do not count. Overlapping outcomes are observations, not portfolio returns.

The current snapshot retains up to 2,000 outcomes from the latest 24 hours. Previous snapshots remain in public Git history. On failure the previous snapshot stays intact. SELENE excludes shared data from live decisions after 30 minutes without a successful scan.

## Live evolution

Every pass also records new memecoins, trades the current champion genome on paper and evolves the population. [evolution.json](.selene/evolution.json) holds the genomes, lineage, lessons and the forward paper account. The candles the genomes learn from stay in the private cache of the run. The commit history follows the generations. [How it works](https://github.com/hzpwe/selene-genesis#live-evolution).
