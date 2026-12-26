# VANTAGE — spot-only deployment

Signals-only Binance global spot dashboard. No API key, account access, trading orders, futures, or backend are needed. The site requests public Binance spot data directly from the user's browser; the location of the browser, network, and exchange availability affect access. BTC, ETH, SOL and BNB USDT spot markets are listed. RIVER is not included because this edition does not substitute a futures market for spot.

## Upload to GitHub

1. Unzip the package and create a GitHub repository.
2. Upload `public/index.html`, `public/spot-feed-test.html`, and this README, preserving the folder structure. Do not commit credentials or private keys.
3. Commit the files to your desired branch.

## Deploy to Render

1. In the Render dashboard, choose **New → Static Site**, then connect your GitHub repository and branch.
2. Root directory: leave blank; Build command: `echo "No build required"`; Publish directory: `public`; environment variables: none.
3. Deploy. Render provides an HTTPS URL; updates can redeploy from the connected branch.

Render documentation: https://render.com/docs/static-sites

## Test Binance spot in your browser

1. Open `https://YOUR-RENDER-ADDRESS/spot-feed-test.html`, replacing the domain with your deployed URL. If testing before deploying, open `public/spot-feed-test.html` locally; browser policies may differ.
2. Click **Run connection test**, wait up to about 24 seconds, and inspect all four results: exchange time, candle history, live 5m candle stream, and live last-trade quote stream. PASS only means a valid, recent response was received during that test, not perpetual availability or guaranteed accuracy.
3. For VANTAGE, open the site's main URL, select **Live**, and check its **Feed connection** panel. Use **Reconnect feed** if needed. Multi-timeframe research checks require 5m chart and continuously updated data across 4h, 1h, 15m and 5m.
4. Switch pairs, test monitoring, and compare spot prices and candle timestamps against Binance. Alerts run only while the browser page is open and can be delayed or missed. Regional/network restrictions or temporary exchange outages can block data.

## Important limitations

LONG and SHORT are market-direction research labels, not trade instructions. A short label does not execute or create a short position on spot. No trades are executed. The multi-timeframe method approximates subjective chart patterns and is not backtested or validated. Fees, fills, spread, borrowing and slippage are not modeled; prices may be delayed. Signal checks may fail or miss setups. Live WebSocket connectivity was not verified from the preparation environment. Use simulated data and independent validation before relying on results.
