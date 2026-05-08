What the code does (in simple terms)


Fetches a web page

Uses requests.get() to download the HTML of the Wikipedia page for Python (programming language).
Handles network or HTTP errors safely.



Parses the HTML
Uses BeautifulSoup to read and navigate the page structure.


Finds all <h2> tags
On Wikipedia, <h2> headings represent main sections of an article (e.g., History, Syntax and semantics, Libraries).


Extracts clean text
Removes extra whitespace.
Excludes the "Contents" heading.


Outputs the result
Prints and returns a Python list of section titles.

Example of what you’ll get back
Something like this (simplified):
[  'History',  'Features and philosophy',  'Syntax and semantics',  'Libraries',  'Development']Show more lines
This list represents the main topics covered in the article.



What you can gain from this code
✅ Quick content overview of a long article
✅ Web scraping skills (requests + BeautifulSoup)
✅ Automated document indexing
✅ Foundation for data mining or NLP tasks



This code lets you automatically collect and analyze the main section headings of a web page, giving you a structured overview of its content.