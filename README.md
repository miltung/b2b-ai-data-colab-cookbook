# B2B, Finance & AI Research Data — Google Colab Cookbook

Ready-to-run Python & Google Colab notebooks for extracting clean JSON, CSV, and AI/RAG-ready Markdown from public B2B, financial, and research sources—with **zero browser overhead** (256MB HTTP-only APIs).

All notebooks run on Apify's **free $5/month tier** (no credit card required — enough for ~4,500–5,000 records/month).

---

## Notebooks (1-Click Launch in Google Colab)

| Use Case | Launch in Colab | Apify Actor |
| :--- | :---: | :--- |
| **SEC EDGAR Form D Startup Fundraises Tracker** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/miltung/b2b-ai-data-colab-cookbook/blob/main/notebooks/01_sec_edgar_form_d_tracker.ipynb) | [`mirtung/sec-edgar-filings-scraper`](https://apify.com/mirtung/sec-edgar-filings-scraper?utm_source=github&utm_medium=colab&utm_campaign=cookbook) |
| **Unified Academic Papers RAG Pipeline (OpenAlex + arXiv + PubMed)** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/miltung/b2b-ai-data-colab-cookbook/blob/main/notebooks/02_academic_papers_rag_pipeline.ipynb) | [`mirtung/academic-research-papers-scraper`](https://apify.com/mirtung/academic-research-papers-scraper?utm_source=github&utm_medium=colab&utm_campaign=cookbook) |
| **Y Combinator Active & Hiring Startups Analysis** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/miltung/b2b-ai-data-colab-cookbook/blob/main/notebooks/03_yc_startups_hiring_analysis.ipynb) | [`mirtung/y-combinator-startups-directory-scraper`](https://apify.com/mirtung/y-combinator-startups-directory-scraper?utm_source=github&utm_medium=colab&utm_campaign=cookbook) |
| **Podcast Host Email Finder (Apple Podcasts + RSS + DNS MX Verification)** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/miltung/b2b-ai-data-colab-cookbook/blob/main/notebooks/04_podcast_host_emails_outreach.ipynb) | [`mirtung/podcast-directory-host-emails-scraper`](https://apify.com/mirtung/podcast-directory-host-emails-scraper?utm_source=github&utm_medium=colab&utm_campaign=cookbook) |
| **Chrome Web Store Developer Leads & Manifest V3 Audit** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/miltung/b2b-ai-data-colab-cookbook/blob/main/notebooks/05_chrome_web_store_developer_leads.ipynb) | [`mirtung/chrome-web-store-scraper-leads`](https://apify.com/mirtung/chrome-web-store-scraper-leads?utm_source=github&utm_medium=colab&utm_campaign=cookbook) |
| **LangChain & CrewAI Agent Integration (SEC EDGAR + Academic RAG)** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/miltung/b2b-ai-data-colab-cookbook/blob/main/notebooks/06_langchain_crewai_agent.ipynb) | [`mirtung/sec-edgar-filings-scraper`](https://apify.com/mirtung/sec-edgar-filings-scraper?utm_source=github&utm_medium=colab&utm_campaign=langchain-crewai) |
| **EU TED & UK Government Tenders Scanner (Public Procurement)** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/miltung/b2b-ai-data-colab-cookbook/blob/main/notebooks/07_eu_uk_government_tenders_scanner.ipynb) | [`mirtung/eu-uk-tenders-mcp-scanner`](https://apify.com/mirtung/eu-uk-tenders-mcp-scanner?utm_source=github&utm_medium=colab&utm_campaign=cookbook) |

> **For AI Coding Agents (Claude Code, Cursor, Windsurf):** See [`llms.txt`](./llms.txt) for a structured index of all 17 APIs, 3 MIT MCP servers, datasets, and Colab notebooks.

---

## Quick Start (30 Seconds)

1. Click any **Open in Colab** badge above.
2. Grab your free Apify API token at [console.apify.com/account/integrations](https://console.apify.com/account/integrations) *(no credit card required)*.
3. Run all cells — each notebook installs `apify-client`, prompts securely for your token (or reads Colab Secret `APIFY_TOKEN`), displays a `pandas` table + chart, and saves a `.csv` file.

---

## Also Available as Open-Source MCP Servers (Claude Desktop / Cursor / Windsurf)

Prefer querying these datasets conversationally from an AI agent? Use our MIT-licensed 5-in-1 MCP servers:

- **B2B & Research Intel (`npx -y mirtung-b2b-intel-mcp`):** [github.com/miltung/mirtung-b2b-intel-mcp](https://github.com/miltung/mirtung-b2b-intel-mcp)
- **Growth & Sales Intel (`npx -y mirtung-growth-sales-mcp`):** [github.com/miltung/mirtung-growth-sales-mcp](https://github.com/miltung/mirtung-growth-sales-mcp)
- **SEO, PR & Media Intel (`npx -y mirtung-seo-media-mcp`):** [github.com/miltung/mirtung-seo-media-mcp](https://github.com/miltung/mirtung-seo-media-mcp)

## Free Sample Datasets & Live Explorer (Inspect Output Schemas First)
- **Zero-Login 5-Tab Live Explorer (HF Space):** [huggingface.co/spaces/mirtung/b2b-ai-data-explorer](https://huggingface.co/spaces/mirtung/b2b-ai-data-explorer)
- **Hugging Face Collection (5 Datasets + Space):** [huggingface.co/collections/mirtung/open-b2b-and-ai-agent-datasets-live-explorer-2026-6b2f6809c5b850c78e0e29f7](https://huggingface.co/collections/mirtung/open-b2b-and-ai-agent-datasets-live-explorer-2026-6b2f6809c5b850c78e0e29f7)
- **Kaggle:** [kaggle.com/mirtung/datasets](https://www.kaggle.com/mirtung/datasets)
- **Full Apify Store Profile (17 Actors + 68 Published Tasks):** [apify.com/mirtung](https://apify.com/mirtung)

## License
MIT
