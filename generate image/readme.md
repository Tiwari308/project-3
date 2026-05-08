1. Scrapes quotes from a website

It fetches data from https://quotes.toscrape.com/

Specifically, it extracts:
Quote text
Author name
It only takes the first 5 quotes from the page

("The world as we have created it is a process of our thinking.", "Albert Einstein")



2. Creates quote images
For each quote, the code generates:

An 800 × 400 PNG image
Background color: #f8d77f
Text color: #262626
Quote text wrapped neatly
Author name displayed at the bottom

Each image is saved as:
Textquotes/quote_1.pngquotes/quote_2.png...quotes/quote_5.png



3. Automatically creates an output folder
If the folder quotes/ does not exist, the script:

Creates it automatically
Saves all generated images there



You can grab:

✅ Quotes & authors from a website
✅ Automatically generated quote images
✅ A reusable scraping + image‑generation pipeline