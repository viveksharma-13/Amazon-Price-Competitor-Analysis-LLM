# Amazon Price Competitor Analysis

**AI-powered Amazon price intelligence platform** — scrape product data, analyze competitors, and generate LLM-powered pricing insights.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Streamlit-00D4AA?style=for-the-badge&logo=streamlit)](https://amazon-price-analyzer.streamlit.app)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/viveksharma-13/Amazon-Price-Competitor-Analysis-LLM)

---

## Overview

Enter an ASIN and get comprehensive competitor analysis with AI-generated pricing strategies. Built with Streamlit for rapid deployment and TinyDB for lightweight persistence.

### Key Capabilities

- **Product Scraping** — Oxylabs API integration for Amazon product data (title, price, images, brand, availability)
- **Competitor Discovery** — Automatic competitor search by parent ASIN
- **LLM Analysis** — GPT-powered pricing strategy recommendations
- **Historical Tracking** — TinyDB persistence for scraped products and competitors
- **Multi-Domain** — Supports Amazon.com, .ca, .co.uk, .de, .fr, .it, .ae
- **Geo-Location** — Postal code based pricing variations

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Streamlit (Python) |
| **Backend** | Python 3.11+, Oxylabs API, OpenAI API |
| **Database** | TinyDB (file-based, zero-config) |
| **AI/ML** | LangChain, OpenAI GPT-4o-mini |
| **Deployment** | Streamlit Cloud / Render |

---

## Architecture

```
┌─────────────────┐
│    Streamlit    │
│     Web UI      │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐ ┌──────────────┐
│TinyDB │ │  Oxylabs API │
│(Local)│ │  (Scraping)  │
└───────┘ └──────┬───────┘
                 │
          ┌──────┴──────┐
          ▼             ▼
    ┌──────────┐  ┌──────────┐
    │ OpenAI   │  │ Competitor│
    │  (LLM)   │  │  Search  │
    └──────────┘  └──────────┘
```

---

## Quick Start

### Prerequisites

- Python 3.11+
- Oxylabs API credentials (for scraping)
- OpenAI API key (for LLM analysis)

### 1. Clone & Configure

```bash
git clone https://github.com/viveksharma-13/Amazon-Price-Competitor-Analysis-LLM.git
cd Amazon-Price-Competitor-Analysis-LLM/AmazonPriceCompetitorAnalysisLLM-main

cp .env.example .env
# Edit .env with your credentials:
# OXYLABS_USERNAME=your_username
# OXYLABS_PASSWORD=your_password
# OPENAI_API_KEY=your_openai_key
```

### 2. Install Dependencies

```bash
# Using uv (recommended)
uv sync

# Or pip
pip install -e .
```

### 3. Run

```bash
streamlit run main.py
```

Open http://localhost:8501

---

## Project Structure

```
AmazonPriceCompetitorAnalysisLLM-main/
├── main.py              # Streamlit app entry point
├── pyproject.toml       # Project config & dependencies
├── uv.lock              # Locked dependencies
├── .env.example         # Environment template
├── .env                 # Your credentials (gitignored)
├── src/
│   ├── __init__.py
│   ├── db.py            # TinyDB wrapper
│   ├── llm.py           # OpenAI/LangChain analysis
│   ├── oxylabs_client.py # Oxylabs API client
│   └── services.py      # Business logic
└── README.md
```

---

## Usage

1. **Enter ASIN** — Amazon Standard Identification Number (e.g., `B0CX23VSAS`)
2. **Set Location** — Postal code and Amazon domain (.com, .co.uk, .de, etc.)
3. **Scrape Product** — Fetch product details, price, images, brand
4. **Find Competitors** — Auto-discover competing products
5. **LLM Analysis** — Generate AI-powered pricing strategy report

---

## Demo Mode

Without API keys, the app runs in **demo mode**:
- UI fully functional with mock data
- Scraping returns sample product data
- LLM analysis returns template response
- Perfect for UI exploration

---

## Deployment

### Streamlit Cloud (Recommended - Free)

1. Push to GitHub
2. Connect repository at [share.streamlit.io](https://share.streamlit.io)
3. Set main file path: `AmazonPriceCompetitorAnalysisLLM-main/main.py`
4. Add secrets in Streamlit Cloud dashboard:
   ```
   OXYLABS_USERNAME = "your_username"
   OXYLABS_PASSWORD = "your_password"
   OPENAI_API_KEY = "your_openai_key"
   ```
5. Deploy

### Render (Alternative)

1. Create **Web Service** from repository
2. Root directory: `AmazonPriceCompetitorAnalysisLLM-main`
3. Build command: `pip install -e .`
4. Start command: `streamlit run main.py --server.port $PORT --server.address 0.0.0.0`
5. Add environment variables from `.env.example`

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `OXYLABS_USERNAME` | Yes* | Oxylabs residential proxy username |
| `OXYLABS_PASSWORD` | Yes* | Oxylabs residential proxy password |
| `OPENAI_API_KEY` | Yes* | OpenAI API key for GPT analysis |

*Required for live scraping/analysis; demo mode works without

---

## License

MIT License

---

## Author

**Vivek Sharma** — Full Stack Engineer · AI Engineer · Generative AI · AI Automation

- GitHub: [@viveksharma-13](https://github.com/viveksharma-13)
- LinkedIn: [vivek-sharma-ai](https://linkedin.com/in/vivek-sharma-ai)
- Email: vivek.sharma227777@gmail.com