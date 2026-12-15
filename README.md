# SELENE Observer

Public Solana market observations for [SELENE Genesis](https://github.com/hzpwe/selene-genesis/tree/selene-evolution). Data by [CoinGecko](https://www.coingecko.com/en/api) via GeckoTerminal.

[Run history](https://github.com/hzpwe/selene-observer/actions/workflows/observe.yml) · [Latest snapshot](.selene/observer.json)

GitHub Actions requests a scan every five minutes. Runs may be delayed. No paid API key, personal data, wallet connection or trade execution is required.

The worker samples eligible pump.fun and PumpSwap pools quoted in SOL within their first hour. It revisits a pending pool when due. For each closed signal candle it compares 1, 5 and 10 minute holds from the next open, deducting 1% on each side. Missing minutes do not count. Overlapping outcomes are observations, not portfolio returns.

The current snapshot retains up to 2,000 outcomes from the latest 24 hours. Previous snapshots remain in public Git history. On failure the previous snapshot stays intact. SELENE excludes shared data from live decisions after 30 minutes without a successful scan.
