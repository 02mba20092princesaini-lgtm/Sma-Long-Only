Simple Moving Average (SMA) Crossover Strategy
This is a basic trend-following strategy that:

Calculates a 12-period SMA - Takes the average of the last 12 closing prices to smooth out price noise
Generates Buy Signals - When the current price is above the SMA, it takes a position (buys and holds)
Generates Exit Signals - When the price falls below the SMA, it exits (goes to cash)

The Logic:

Price above SMA = uptrend → Stay in the market
Price below SMA = downtrend → Stay out of the market

Key Points:

It's a long-only strategy (only buys, never shorts)
Uses 5-minute intervals over 50 days of NSEI stock data
The shift(1) ensures you're trading on the next period after the signal (avoiding look-ahead bias)
