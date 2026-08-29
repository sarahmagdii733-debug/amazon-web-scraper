# amazon-web-scraper
Python web scraper for Amazon product price tracking with email alerts and CSV storage
# Automated Amazon Price Tracker & Alert System 🛒📊

An end-to-end Python web scraping and data logging pipeline built to monitor product price updates, maintain continuous historical records, and trigger automated email alerts for price drops.

## 📌 Key Features
* **Web Scraping:** Parses HTML elements dynamically using `requests` and `BeautifulSoup4`.
* **Automated Data Logging:** Stores timestamped pricing data directly into a CSV dataset (`AmazonWebScraperDataset.csv`).
* **Price Alert System:** Integrated `smtplib` notification workflow to issue automated email updates when prices hit specified thresholds.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, BeautifulSoup4, Requests, CSV, SMTPLib

## 📂 Project Structure
* `Amazon_Web_Scraper.ipynb` - Primary notebook containing data extraction and automation pipelines.
* `AmazonWebScraperDataset.csv` - Logged dataset containing recorded product titles, prices, and timestamps.
