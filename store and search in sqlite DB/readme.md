What this code does
It lets you:

Fetch live cryptocurrency prices
Store them in a local SQLite database
Retrieve the latest stored price for a specific coin



What data you can grab from it
1. Top 10 cryptocurrencies (by market cap)
From the CoinGecko API, you fetch:

Coin ID (e.g., bitcoin, ethereum)
Current price in USD

This comes from:
fetch_crypto_data()


Latest stored price for a coin
Using:
Pythonsearch_coin("bitcoin")
You can retrieve:

✅ The most recent price
✅ The timestamp when it was recorded

Example output:
RESULT RAW ('2026-04-30 06-00-12', 64321.54)


 What’s inside your database (crypto.db)
Your table:
SQLcrypto_prices
Structure:
Plain Textid | timestamp | coin | price
This allows you to later query:

Price trends
First recorded price
Last recorded price
Prices at specific times



What this code is good for
You can use it to:

✅ Track crypto prices over days/weeks
✅ Build a simple crypto price history dataset
✅ Practice API + database integration
✅ Extend into analytics or plotting


From this code, you can grab:

✅ Live crypto prices
✅ Timestamped historical records
✅ Latest stored price per coin
✅ A foundation for a crypto tracking app