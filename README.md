# CandleDesk

A trading chart app in the style of a classic charting terminal, with live prices from Binance (futures and spot).

Open it here: https://soon295hub.github.io/candledesk/

On a phone, open the link in Chrome and choose "Add to Home screen" or "Install app" to keep it like a normal app.

Everything is in `index.html`. The page loads candles from Binance's public market data and streams every trade over WebSocket. No API key is needed.

## Pine Script

The Pine Editor tab (bottom panel, or "Pine" on a phone) runs TradingView Pine Script versions 4, 5 and 6 on the chart's Binance candles: indicators, strategies with the strategy tester, request.security() for other timeframes and symbols, drawings (lines, labels, boxes, tables), inputs and alerts. Open the Help button in the editor for the list of what is supported.

## BTC long / short

The "BTC L/S" button (right edge on a computer, bottom bar on a phone) opens a side panel for BTCUSDT perpetual with live Binance data: whether most traders are long or short, what the biggest traders hold, funding, taker buying and selling, liquidations, open interest and the biggest walls in the order book. It only runs while the panel is open.

## Profiles

Indicators → Profiles: Time Price Opportunity, Session Time Price Opportunity, Auto Anchored, Fixed Range, Periodic, Session, Session HD and Visible Range volume profiles. They follow TradingView's published rules (rows, up/down volume, value area, lower-timeframe tables) and use lower-timeframe candles loaded from Binance, kept live with kline streams.

## Derivatives

Indicators → Derivatives: Crypto Open Interest (candles), Crypto Funding Rate and Crypto Liquidations for the chart's Binance perpetual, in coins, USDT or USDC. Open interest history is Binance's 30 days of snapshots and the forming bar updates every 2 seconds; funding shows each period's settled rate and the live estimate; liquidations come from Binance's live stream (the largest one each second, no public history), and what is collected is kept on the device for 30 days.

## Layouts

The layout button in the top bar puts 1, 2, 3 or 4 charts on the screen (19 arrangements), each with its own symbol, interval and indicators. "Sync in layout" can keep the symbol, the interval and the crosshair the same on every chart.
