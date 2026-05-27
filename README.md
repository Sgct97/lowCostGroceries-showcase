# PriceFighter Grocery Price Comparison

Full-stack grocery price comparison platform. Users build a cart, the backend scrapes local store prices, and results come back ranked by cost.

Includes a Python API backend and a JavaScript frontend called PriceFighter.

## What it does

- **Cart-based search:** Submit a list of grocery items and a zip code
- **Multi-store scraping:** Playwright scrapers pull live pricing from grocery sites
- **Fallback strategies:** HTTP scrapers and SerpAPI when browser automation hits blocks
- **AI clarification:** Optional OpenAI service helps disambiguate vague item names ("milk" to specific product options)
- **Distributed workers:** Background workers process search jobs asynchronously
- **Client-ready API:** Documented endpoints for frontend and third-party integration

## Tech stack

**Backend**
- Python, FastAPI
- Playwright with stealth and proxy support
- Background worker queue
- Deployed on cloud droplets

**Frontend**
- JavaScript, HTML, CSS
- PriceFighter branding and responsive UI
- Cart builder and results display

## Architecture

```
PriceFighter Frontend
        |
        v
Grocery API (FastAPI)
        |
        +-- AI clarification service
        +-- Playwright scrapers
        +-- Worker queue
        |
        v
Ranked price results
```

## Note

This is a portfolio summary. Production code, server configs, and API keys live in private repositories.
