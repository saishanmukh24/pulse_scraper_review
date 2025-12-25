## Pulse Coding Assignment – Review Scraper

## Objective:-

Grab product reviews from G2 or Capterra by company name and date range, then save everything as JSON.


## Tech Stack:-

- Python 3
- requests
- BeautifulSoup


## How to Install:-

pip install -r requirements.txt


## Scraping Note:-

Some review sites hide their content behind dynamic loads or block scraping. When that happens, the script switches to sample data, so you still get a working demo with the right structure and output.


## To run the program

python scraper.py --company "company-name" --start "YYYY-MM-DD" --end "YYYY-MM-DD" --source "g2 or capterra"

