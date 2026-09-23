Welcome to the Merchant-AI-Assistant-2.0 wiki!

# Merchant Assistant v2

AI Merchant Assistant is an AI inventory assistant for ecommerce sellers. You can ask it in plain language about inventory health, restock recommendations and what-if scenarios.

![AI Merchant Assistant v2 home screen](images/merchant-assistant-v2.jpeg)

*The home screen, with the chat box and quick-action cards for Inventory Health, What-If Scenario, Sales Trends and How It Works.*

## What's new in v2

- **Knowledge base search (RAG).** Answers draw on a ChromaDB vector store, so questions about fees and policies come from real source documents instead of guesses.
- **Google Docs and web ingestion.** Content is pulled in automatically from Google Docs and static websites listed in `config/knowledge-sources.json` (see `scripts/ingest-urls.ts`).
- **Persistent vector store.** ChromaDB data is kept in a Docker volume, so it survives restarts.
- **More reliable answers.** The system prompts now require `search_knowledge()` for fee questions, which cuts down on hallucinations.
- **Better tables and a wider chat layout.**
- **Fixes.** SKU lookup ignores case, missing (null) values in function results are handled, and the chat no longer returns empty (`content: null`) responses.

## Core features

| Feature | Description |
|---------|-------------|
| Inventory Health | Stock levels and status: Healthy / Low / Critical / Out of Stock |
| Restock Recommendations | Restock amounts calculated with the standard formula |
| What-If Scenarios | Change lead time, safety days and other inputs to see the effect on restock needs |
| Sales Trends | Top-selling SKUs and sales patterns |
| Knowledge Base Q&A | Answers backed by uploaded documents, Google Docs and web sources |

## Restock formula

```
Restock Amount = (Daily_Sales x (Lead_Time + Safety_Days + Restock_Cadence)) - Current_Inventory
```

| Status | Days of Stock |
|--------|---------------|
| Healthy | > 30 days |
| Low | 15–30 days |
| Critical | < 15 days |
| Out of Stock | 0 units |

## Example prompts

- "Show me my inventory health"
- "What if lead time increases to 14 days for SKU-001?"
- "Which SKUs are critical or out of stock?"

## Tech stack

Next.js 14 (App Router) · SQLite (better-sqlite3) · ChromaDB · OpenAI GPT-4 function calling · Axios + Cheerio for web scraping

See the [README](https://github.com/Sherif-Y/Merchant-AI-Assistant-2.0#readme) for setup instructions.
