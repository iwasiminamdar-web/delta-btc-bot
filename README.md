# Delta BTCUSD Swing Paper Bot (Android PWA)

## What this is

A mobile-friendly **paper-trading simulator**, not a Delta Exchange-connected trading app. It never sends orders or needs API keys. It uses public BTC/USD reference prices from CoinGecko and keeps the simulated balance/trade history in the browser on the device.

## Strategy used

- Aggregates hourly public price observations into 4-hour close candles.
- LONG when EMA(20) > EMA(50) and RSI(14) is 50–70.
- SHORT when EMA(20) < EMA(50) and RSI(14) is 30–50.
- Illustrative 1× paper notional: ₹250; starting balance ₹500.
- Stop: 2%; target: 4%; time exit: 7 days; opposite signal exits.
- Approximate planned loss at stop is ₹5 before costs. P/L uses a simplified INR-denominated notional model and does not represent actual Delta inverse-contract P/L.

## Install on Android

A PWA must be served over HTTPS to install as an app:

1. GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root → Save.
2. Open the published HTTPS Pages URL in Chrome on Android.
3. Chrome menu (⋮) → **Install app** or **Add to Home screen**.
4. Open the installed app.

## Notes / limitations

- CoinGecko public API availability/rate limits may interrupt data refresh.
- The app is a simulator; no Delta credentials, API connection, or real trading.
- No strategy is guaranteed profitable.
