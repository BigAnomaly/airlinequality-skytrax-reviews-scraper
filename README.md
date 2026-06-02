[Airlinequality Skytrax Reviews Scraper](https://apify.com/knagymate/airlinequality-skytrax-reviews-scraper?fpr=data)

# AirlineQuality (Skytrax) Reviews Scraper | Apify Actor

Scrape **airline, airline seat, airline lounge, and airport reviews** from **AirlineQuality.com**, the official consumer review platform operated by **Skytrax**.

This Apify Actor lets you collect **clean, structured, and up-to-date aviation reviews** at scale for **market research, sentiment analysis, competitive benchmarking, and AI-driven travel applications**.

---

## ✈️ What is AirlineQuality vs Skytrax?

- **Skytrax** is the company and global aviation rating authority.
- **AirlineQuality.com** is Skytrax’s **public review platform**, where passengers submit reviews.

---

## ✅ Supported review types

The scraper supports **all major review categories** available on AirlineQuality.com:

- ✈️ **Airline reviews**
- 💺 **Airline seat reviews**
- 🛋️ **Airline lounge reviews**
- 🏢 **Airport reviews**

Simply provide a review page URL — the Actor automatically detects the review type.

---

## ⚙️ Input configuration

### Required input

| Field | Description |
| --- | --- |
| `startUrl` | AirlineQuality.com review page URL **or** a free-text airline/airport search term |
| You can either: |  |

- ✅ Paste a **full AirlineQuality.com review page URL**, or
- 🔍 Enter a **search term** (airline or airport name)

If a search term is provided, the Actor automatically:

1. Performs a search on AirlineQuality.com
2. Selects the most relevant result
3. Starts scraping reviews from that page

**Example:**

```
https://www.airlinequality.com/airline-reviews/american-airlines
```

---

### Optional input

| Field | Description |
| --- | --- |
| `sortBy` | Sort reviews by `latest_reviews`, `best_rating`, or `recommended` |
| `maxReviews` | Maximum number of reviews to scrape |
| `cutoffDate` | Only return reviews newer than this date (YYYY-MM-DD) |

---

## 📦 Output dataset

Each scraped review is returned as a structured dataset item.

### Fields

| Field | Description |
| --- | --- |
| `rating` | Numeric rating (typically 1–10) |
| `title` | Review title |
| `comment` | Full review text |
| `country` | Reviewer country |
| `date_published` | Review publication date |
| `is_verified` | Whether the review is marked as verified |

---

### Example output

```
{
  "rating": 9,
  "title": "The meals were solid",
  "country": "United States",
  "date_published": "2025-07-09",
  "is_verified": false,
  "comment": "I flew with them from JFK to Delhi..."
}
```

---

## 🚀 Common use cases

- 📊 **Airline & airport sentiment analysis**
- 📈 **Competitive benchmarking**
- 🧠 **AI / LLM training datasets**
- 🧳 Travel-tech & aviation startups
- 🏷️ Brand monitoring & reputation tracking
- 📝 Academic and industry research

---

## ⚡ Why use this Actor?

- ✅ Fully automated pagination & sorting
- ✅ Structured, analysis-ready output
- ✅ Supports all AirlineQuality review categories
- ✅ Optimized for Apify datasets & pipelines
- ✅ Production-ready and scalable

---

## ⚠️ Disclaimer

This scraper extracts **publicly available data** from AirlineQuality.com.

You are responsible for ensuring compliance with **Skytrax terms of service** and applicable laws.

---

Built with ❤️ for the Apify ecosystem.