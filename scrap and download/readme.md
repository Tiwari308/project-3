What this code actually fetches
1. Book titles (text data)

It reads the title of each book from:
<article class="product_pod">    <h3><a title="Book Title"></a></h3></article>

Stored in:
title = book.h3.a['title']

So you are extracting human‑readable book names.



2. Book cover image URLs

It extracts the ... for each book cover:
relative_img = book.find("img")["src"]img_url = urljoin(BASE_URL, relative_img)

This gives you the absolute URL of each book cover image.



3. Book cover image files (binary data)

It downloads the images and saves them locally:
images/Book_Title.jpg

✅ Result:
10 book cover images
Stored in the local folder:
images/


What files you get after running it
After execution, you will have:
images/
├── A_Light_in_the_Attic.jpg
├── Tipping_the_Velvet.jpg
├── Soumission.jpg
├── Sharp_Objects.jpg
├── Sapiens.jpg
└── ... (total 10 images)

So the output data is:
✔️ Image files
✔️ Book titles embedded in filenames


You can learn or reuse this code to:

✅ Web scraping with BeautifulSoup
✅ HTTP requests with requests
✅ Secure HTTPS requests using certifi
✅ Handling relative vs absolute URLs
✅ Downloading binary files (images)
✅ Filename sanitization for OS safety
✅ Basic scraping limits (only first 10 items)



This script lets you scrape the first 10 book titles and download their cover images locally from books.toscrap.com in a clean and SSL-safe way.