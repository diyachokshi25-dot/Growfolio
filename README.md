# HDFC mutual fund FAQ assistant

A facts-only FAQ prototype for five HDFC mutual-fund pages, with a client-side SIP illustration calculator and a relative scheme-category risk display. The Vercel deployment uses a FastAPI API, a static browser UI, Groq `openai/gpt-oss-20b` for answer generation, and a bundled TF-IDF vector index. It does not need a hosted vector database, does not provide investment advice, and does not save questions and answers.

**GitHub:** [diyachokshi25-dot/Growfolio](https://github.com/diyachokshi25-dot/Growfolio) · **Live prototype:** [growfolio-orcin.vercel.app](https://growfolio-orcin.vercel.app/)

## Source list

The assistant indexes only the five Groww pages below. It does not follow links from those pages. The HDFC Mutual Fund website is listed as a reference only and is not scraped or indexed. See the [source CSV](sources.csv) for machine-readable details.

| Page | Scope | URL |
| --- | --- | --- |
| HDFC Mutual Fund overview | Indexed | [groww.in](https://groww.in/mutual-funds/amc/hdfc-mutual-funds) |
| HDFC Large Cap Fund Direct Growth | Indexed | [groww.in](https://groww.in/mutual-funds/hdfc-large-cap-fund-direct-growth) |
| HDFC Flexi Cap Direct Plan Growth | Indexed | [groww.in](https://groww.in/mutual-funds/hdfc-equity-fund-direct-growth) |
| HDFC ELSS Tax Saver Fund Direct Plan Growth | Indexed | [groww.in](https://groww.in/mutual-funds/hdfc-elss-tax-saver-fund-direct-plan-growth) |
| HDFC Mid Cap Fund Direct Growth | Indexed | [groww.in](https://groww.in/mutual-funds/hdfc-mid-cap-fund-direct-growth) |
| HDFC Mutual Fund official website | Reference only; not indexed | [hdfcfund.com](https://www.hdfcfund.com/) |

## Sample Q&A

These examples reflect source data fetched on **2026-11-17**. Scheme details may since have changed; follow the citation for current information. More examples are in [sample_qa.md](sample_qa.md).

1. **What is the expense ratio of HDFC Large Cap Fund Direct Growth?**
   The displayed expense ratio is 1.00%. [Source](https://groww.in/mutual-funds/hdfc-large-cap-fund-direct-growth) · Last updated from sources: 2026-11-17
2. **What is the minimum SIP for HDFC Flexi Cap?**
   The minimum SIP shown is ₹100. [Source](https://groww.in/mutual-funds/hdfc-equity-fund-direct-growth) · Last updated from sources: 2026-11-17
3. **What is the exit load for HDFC Mid Cap Fund?**
   The page states an exit load of 1% if units are redeemed within one year. [Source](https://groww.in/mutual-funds/hdfc-mid-cap-fund-direct-growth) · Last updated from sources: 2026-11-17
4. **Does HDFC ELSS Tax Saver Fund have a lock-in?**
   The page labels the scheme “ELSS • 3Y Lock-in”; it also states that the exit load is nil. [Source](https://groww.in/mutual-funds/hdfc-elss-tax-saver-fund-direct-plan-growth) · Last updated from sources: 2026-11-17
5. **What riskometer does HDFC Flexi Cap show?**
   The page labels it “Very High Risk.” [Source](https://groww.in/mutual-funds/hdfc-equity-fund-direct-growth) · Last updated from sources: 2026-11-17
6. **What is HDFC Large Cap Fund's benchmark?**
   The page lists NIFTY 100 Total Return Index as its benchmark. [Source](https://groww.in/mutual-funds/hdfc-large-cap-fund-direct-growth) · Last updated from sources: 2026-11-17
7. **How do I download a mutual fund statement?**
   The five indexed pages do not provide statement-download steps, so this assistant cannot confirm them. [Source](https://groww.in/mutual-funds/amc/hdfc-mutual-funds) · Last updated from sources: 2026-11-17
8. **Which fund should I buy?**
   I can provide scheme facts, but not investment recommendations or advice. [Source](https://groww.in/mutual-funds/amc/hdfc-mutual-funds) · Last updated from sources: 2026-11-17

## Deploy on Vercel

1. In Vercel, import `diyachokshi25-dot/Growfolio` from GitHub. Use the repository root and a Python 3.11+ runtime. The root `app.py` exports the FastAPI `app`; `public/index.html` is the browser UI.
2. In **Project Settings → Environment Variables**, add this as a **Secret** value for Production (and Preview if you use preview deployments):

   | Name | Value |
   | --- | --- |
   | `GROQ_API_KEY` | Groq API key. Required for `openai/gpt-oss-20b` answer generation. |

   Do not add a `NEXT_PUBLIC_` prefix, paste keys into source files, or commit `.env`.
   Create a key in the [Groq Console](https://console.groq.com/team/default/api-keys). Groq's Free plan is for building and testing and has account-specific rate limits; check the [rate limits](https://console.groq.com/docs/rate-limits) for your organization. Never submit personal information.
3. Before deploying, generate the bundled index from a trusted local machine:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   python ingest.py
   ```

   Ingestion fetches only the five allowlisted Groww pages, creates sparse TF-IDF vectors without an external model or API key, and writes stage artifacts under ignored `data/pipeline/`. It also creates `deployment_index.py`; commit that generated file and push it so Vercel has the corpus.
4. Deploy. Vercel's Python runtime detects the FastAPI `app` in `app.py`; static files are served from `public/`.
5. Visit the Vercel deployment URL and ask a factual question. Groq `openai/gpt-oss-20b` is the only answer model. When Groq reports the daily request quota is exhausted, the API responds: “Limit for the day reached. Please try again after the daily quota resets.” Short-term rate limits receive a retry-soon message.

The API health check is `/api/health`. If Vercel environment variables change, redeploy so the new values are available to the deployment.

## Local options

- Run only the API locally with `uvicorn app:app --reload`; it does not serve the browser UI. For a full local UI-and-API test, run `vercel dev` from the repository root and open its URL. Do not open `public/index.html` directly, because its relative API requests need to use the same origin.
- The previous Streamlit prototype remains in `streamlit_app.py`. To run it locally, install `requirements-streamlit.txt`, set its configured local embedding model and `GROQ_API_KEY`, then run `streamlit run streamlit_app.py`. Its ChromaDB index is separate from the bundled Vercel index.

## Scope and limits

- Only the five URLs in `config.yaml` are scraped; links found on those pages are not followed.
- Scheme-specific answers are limited to HDFC Large Cap, Flexi Cap, ELSS, and Mid Cap. Other HDFC scheme questions are refused even if the AMC overview contains summary text about them.
- Ingestion and retrieval use the same local TF-IDF vocabulary and sparse vectors. This lexical method is lightweight and deterministic, but less semantic than a neural embedding model. Regenerate and deploy `deployment_index.py` whenever the corpus or vectorization changes.
- Groq `openai/gpt-oss-20b` is the sole answer model. Groq Free plan model availability and limits are account-specific.
- Vercel reads the bundled, read-only `deployment_index.py`; there is no hosted database, database credential, model download, or external vector service.
- The source corpus does not explain statement downloads; the assistant declines to invent steps.
- The SIP calculator uses each scheme page’s 3-year annualised historical return as listed on 18 Nov 2026. These are static snapshots, not live rates or forecasts; past returns do not predict future results. The illustration excludes taxes and expenses, and calculator inputs stay in the browser rather than being sent to the API.
- The risk display is a non-official, category-based relative estimate for the four listed schemes, not a measured risk score. The source pages currently label each scheme “Very High Risk”; see each linked page for its published label.
- This is a demo, not a production financial-support service. Review source freshness, security, cost, rate limits, privacy, and provider terms before public use.
- Configure Vercel Firewall rate limits before sharing the public URL; visitors consume Vercel compute and Groq usage.

## Disclaimer

> Facts only. This assistant is for general scheme information and does not provide investment, legal, or tax advice, make recommendations, or compare performance. Scheme details can change; verify them on the linked source page. Do not enter PAN, Aadhaar, account numbers, OTPs, email addresses, or phone numbers.

The calculator is **indicational only**: it illustrates a calculation using a historical return and is not a forecast or guarantee. The category-based risk comparison is non-official and does not predict returns. Neither feature provides investment advice or recommendations.
