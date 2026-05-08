What data this code grabs
For each book, the script extracts two fields:

Title
Taken from the title attribute of the <a> tag

Price
Taken from the <p class="price_color"> element

Example of one scraped book:
{  "title": "A Light in the Attic",  "price": "£51.77"}


How much data it grabs

Scrapes books page by page
Follows the “Next” pagination link
Stops when:

70 books are collected, OR
There are no more pages

So the final output contains exactly 70 books (unless the site has fewer available).



Where the data is saved

File name: books_data.json
Format: JSON array
Encoding: UTF‑8

Structure:
[  { "title": "...", "price": "..." },  { "title": "...", "price": "..." }]



Your current code grabs:
✔ Book titles
✔ Book prices
✔ From multiple pages
✔ Saves results as JSON
✔ Stops at 70 books