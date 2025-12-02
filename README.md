# Web Scraper Node

A Node.js web scraper using Puppeteer to extract book data from [Books to Scrape](https://books.toscrape.com), a website that allows web scraping. Written in JavaScript for simplicity.

## Features

Extracts book information including title, price, stock status, rating, and URL. Output is saved to `books.json`.

## Installation

```bash
npm install
```

## Usage

```bash
node scrape-example.js
```

## Dependencies

- **puppeteer** - Headless browser automation
- **prettier** - Code formatting

## Note on Web Scraping

This project uses [Books to Scrape](https://books.toscrape.com), which explicitly allows web scraping for educational purposes. Always verify that web scraping is permitted before scraping any website. Respect robots.txt files, rate limits, and terms of service.

For more information on web scraping legality, see: https://blog.apify.com/is-web-scraping-legal/
