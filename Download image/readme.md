1. Book titles
For each book on the homepage, the code extracts:
title = book.h3.a['title']Show more lines
✅ This gives you the full book title (even if it’s truncated visually on the website).



2. Book cover image URLs
The code fetches:
relative_img = book.find("img")["src"]img_url = urljoin(BASE_URL, relative_img)
✅ This gives you:

The relative image path from HTML
Converted into a complete absolute image URL

Example:
https://books.toscrap.com/media/cache/xx/yy/bookcover.jpg



3. Downloads book cover images
The main output of this script is:
✅ Book cover images downloaded as .jpg files
✅ Stored locally in the images/ directory
✅ One image per book
✅ Limited to the first 10 books on the homepage



4. Clean, valid filenames
The function:
sanitize_filename(title)
✅ Removes invalid characters
✅ Replaces spaces with underscores
✅ Prevents OS filename errors



5. Handles SSL and network safety
Your code safely:

Uses certifi.where() to avoid SSL errors
Sets timeouts
Catches download errors gracefully

✅ This makes it robust for real-world scraping



This code scrapes the first 10 book titles from the homepage of books.toscrap.com and downloads their cover images to your local machine with clean filenames.