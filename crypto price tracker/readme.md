1. Live cryptocurrency prices
The script fetches real-time market data from the CoinGecko API.
For the top 10 cryptocurrencies by market cap, you get:

coin["id"] → coin name (e.g., bitcoin, ethereum)
coin["current_price"] → current price in USD

📌 Example:
bitcoin - $64210
ethereum - $3150



2. Timestamped historical price data
Each time you run the script, it appends new rows to crypto_prices.csv.
Stored fields:

timestamp → when data was fetched
coin → cryptocurrency ID
price → price at that time

📄 Example CSV data:
CSVtimestamp,coin,price2026-04-30 05:20:12,bitcoin,642102026-04-30 05:20:12,ethereum,3150
✅ Over time, this becomes a price history dataset.



3. Price trend graph for any stored coin
By entering a coin name (e.g. bitcoin) when prompted, you get:

A line chart
X-axis → time
Y-axis → price

This lets you visually analyze:

Price movements
Short-term trends
Volatility (ups & downs)


From this code, you can grab:
✅ Live crypto prices
✅ Historical price data with timestamps
✅ Visual price trends
✅ Experience with APIs, CSVs, and plotting