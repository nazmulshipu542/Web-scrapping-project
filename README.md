Before running the project, go to cell 3 and change the +http://yourwebsite.com with your own website.
This is how you can find your website:
Go to https://www.whatismybrowser.com
then click the detect my setting
Scroll down and look for -> What is my user agent?
You'll find a something like this -> Mozilla/5.0 ***********************************.36 Edg/142.0.0.0
Then copy it and paste it over -> +http://yourwebsite.com with your own website.
Then run the code.

| Package | Version | Purpose                     |
| ------- | ------- | --------------------------- |
| Scrapy  | 2.11.1  | Main web scraping framework |
| Python  | ≥3.8    | Programming language        |

✅ Features Implemented
Automatic Pagination: Loops through pages until 500 books are collected.
Request Delay: time.sleep(1.5) between requests + exponential backoff on errors.
Error Handling: Try/except with 3 retries per page.
Robots.txt: Uses a respectful User-Agent and delays.
Data Cleaning: Strips currency symbols, converts rating to int.
Progress Tracking: Visual progress bar with tqdm.
Export: CSV with proper encoding.
