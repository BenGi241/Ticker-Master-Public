# Wall Street Analyst – Automated Equity Research Reports
# [ticker-master-alpha.vercel.app
](https://ticker-master-alpha.vercel.app)
**Generate professional-grade Initiation of Coverage reports for any US-listed stock ticker in 3–8 minutes — powered by real SEC filings, earnings transcripts, and financial APIs.**

##  Goal & Vision

This project aims to democratize high-quality equity research.  
It produces detailed, skeptical, Wall Street-style analyst reports (similar to those from Goldman Sachs, Morgan Stanley, JPMorgan) completely automatically — using only official, verifiable sources (no Seeking Alpha, no blogs, no rumors).

The reports follow a strict, professional structure including:
- Executive summary & investment thesis
- Revenue segment analysis (YoY/QoQ/5-yr CAGR)
- TTM financial deep dive (3-statement tables with arrows)
- ROIC / FCF / working capital quality
- Competitive comps & economic moat
- DCF valuation + sensitivity
- Technical health check (RSI, MACD, moving averages, short interest)
- Management & capital allocation
- Final recommendation (Strong Buy / Buy / Hold / Sell)

All with a critical, risk-first tone — exactly as top-tier funds demand.

##  How It Works (High-Level Architecture)

The system supports two orchestration models:
1. **LangGraph V2 (Default)**: A streamlined 4-node graph architecture for faster, more coherent report generation.
2. **V1 8-Agent System**: A legacy parallel system with 8 specialized agents:
   - Data Collector, Financial Modeler, Revenue Analyst, Valuation Specialist, Moat Analyst, Technical Analyst, Management Analyst, Editor/QA.

### Key Features
- **Context-Aware RAG Chatbot**: Chat directly with the generated report. The system resolves context from memory or Google Cloud Storage (GCS) and answers questions based on the specific ticker's analysis.
- **Report Storage & Management**: Automatically saves generated reports to GCS for historical tracking and instant retrieval.
- **SEC Data Proxy**: Automatically fetches and caches SEC company facts and tickers.
- **Robust Caching & Rate Limiting**: Uses `node-cache` and express rate limiting to respect API quotas and speed up redundant requests.
- **Insider Transactions & News Integration**: Aggregates real-time news and insider trading data from Yahoo Finance.

Agents communicate via structured JSON → final PDF/Word report generated.

##  Tech Stack

- **Frontend**      Next.js 15 (App Router) + TypeScript + Tailwind + React  
- **Backend**       Express.js (Node.js) with rate limiting and caching  
- **LLMs**          Gemini 2.5 Pro / Grok-4 (via APIs)  
- **Orchestration** LangGraph (V2) & Custom Promise.allSettled Agents (V1)
- **Data Sources**  SEC EDGAR, Alpha Vantage, Yahoo Finance, Finnhub  
- **Storage**       Google Cloud Storage (GCS) for saving and retrieving reports  
- **Deployment**    Vercel (frontend) + Render / Railway / Fly.io (backend)

## Current Status (February 2026)

**Actively Evolving & Maturing**

- LangGraph V2 architecture is now the default for full report generation.
- Interactive RAG Chatbot is fully functional for loaded reports.
- Comprehensive endpoint coverage including SEC data proxy, real-time quotes, and insider transactions.
- Google Cloud Storage integration for saving/loading reports.
- Next steps involve further refining the frontend UI and adding PDF export options.

This project is actively being developed. Contributions, feedback, and bug reports are very welcome!


# Disclaimer
This is not financial advice.
Reports are generated automatically and may contain errors. Always do your own research and consult licensed professionals before making investment decisions.

Work in progress
The project is still under active development and not yet feature-complete or production-hardened.
I'm sharing it publicly to document the journey and invite feedback — but it's not finished.
(If you're viewing this on my resume/portfolio — yes, this is a serious side project I'm actively building in 2026.)
