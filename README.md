# CandleDesk

A trading chart app in the style of a classic charting terminal, with live prices from Binance (futures and spot).

Open it here: https://soon295hub.github.io/candledesk/

On a phone, open the link in Chrome and choose "Add to Home screen" or "Install app" to keep it like a normal app.

Everything is in `index.html`. The page loads candles from Binance's public market data and streams every trade over WebSocket. No API key is needed.

## Pine Script

The Pine Editor tab (bottom panel, or "Pine" on a phone) runs TradingView Pine Script versions 4, 5 and 6 on the chart's Binance candles: indicators, strategies with the strategy tester, request.security() for other timeframes and symbols, drawings (lines, labels, boxes, tables), inputs and alerts. Open the Help button in the editor for the list of what is supported.
