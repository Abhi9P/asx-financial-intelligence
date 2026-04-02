# ASX Financial Intelligence System

A multi-agent RAG pipeline for analysing CBA (Commonwealth Bank of Australia) annual reports, structured financial data, and live web sources — returning cited, analyst-quality answers to plain English questions.

---

## Architecture

```
  User Question
       |
  +----+------------------+
  |      GATEKEEPER        |   gpt-4o-mini   Approves or rejects the question
  +----+------------------+
       | approved
  +----+------------------+
  |       PLANNER          |   gpt-4o        Decides which agents to call
  +----+------------------+
       |
  +----+----------------------------------------------------+
  |                    TOOL EXECUTOR                         |
  |                                                          |
  |  +--------------+  +----------------+  +-------------+  |
  |  |  LIBRARIAN   |  |    ANALYST     |  |    SCOUT    |  |
  |  |              |  |                |  |             |  |
  |  | Searches CBA |  | Queries SQLite |  | Searches    |  |
  |  | annual report|  | table of half- |  | live web    |  |
  |  | PDFs via     |  | year financials|  | via Tavily  |  |
  |  | Qdrant vector|  | using GPT-     |  | API for     |  |
  |  | similarity   |  | generated SQL  |  | current     |  |
  |  | search       |  |                |  | news/prices |  |
  |  +--------------+  +----------------+  +-------------+  |
  +----+----------------------------------------------------+
       |
  +----+------------------+
  |       AUDITOR          |   gpt-4o-mini   Reviews evidence quality and gaps
  +----+------------------+
       |
  +----+------------------+
  |      STRATEGIST        |   gpt-4o        Synthesises a cited final answer
  +----+------------------+
       |
  Final Answer (with source citations)
```

---

## What It Does

The system accepts a plain English question about CBA and routes it through a team of specialised AI agents. The **Gatekeeper** checks that the question is answerable; the **Planner** selects the right combination of tools; the **Tool Executor** runs them — searching PDF chunks, querying a structured database, or fetching live web results; the **Auditor** reviews the collected evidence; and the **Strategist** writes a final answer with citations.

The three specialist agents cover different information types: the **Librarian** retrieves relevant passages from CBA annual reports using semantic (vector) search; the **Analyst** answers precise numerical questions by converting plain English to SQL against a structured table of half-year financials; and the **Scout** fetches live data such as current share prices and recent news via the Tavily search API.

---

## Tech Stack

| Component | Technology | Why |
|-----------|-----------|-----|
| Agent orchestration | [LangGraph](https://github.com/langchain-ai/langgraph) | Stateful multi-agent graphs with clean conditional routing |
| Language models | OpenAI GPT-4o + GPT-4o-mini | GPT-4o for reasoning-heavy nodes (Planner, Strategist); GPT-4o-mini for simple classification tasks to keep costs low |
| Embeddings | [fastembed](https://github.com/qdrant/fastembed) — BAAI/bge-small-en-v1.5 | Runs entirely locally, no API cost, 384-dim vectors with strong performance on dense financial text |
| Vector store | [Qdrant](https://qdrant.tech/) (in-memory) | Purpose-built for vector similarity search; trivial to swap for a persistent server in production |
| Structured data | SQLite + Text-to-SQL | Zero-setup relational store; GPT writes the SQL, Python executes it — no ORM needed |
| Web search | [Tavily](https://tavily.com/) | Returns clean text excerpts with source URLs, purpose-built for feeding LLMs |
| PDF parsing | pypdf | Lightweight, pure-Python, handles CBA's multi-hundred-page reports reliably |
| AI pipeline | [LangChain](https://github.com/langchain-ai/langchain) | LLM wrappers, text splitter, and prompt management |

---

## Project Structure

```
asx-agentic-rag/
├── asx_agentic_rag.ipynb      # Main notebook — all 7 phases, fully documented
├── requirements.txt           # Python dependencies
├── .env                       # API keys (not committed to git)
│
└── data/
    ├── 2025-annual-report.pdf                          # CBA FY2025 Annual Report
    ├── full-year-profit-announcement.pdf               # CBA FY2024 Full Year Results
    ├── CBA-2025-Half-Year-Results-Profit-Announcement.pdf
    ├── CBA 2026 Half Year Results Profit Announcement.pdf
    ├── chunks.json            # Parsed + AI-enriched document chunks (cached)
    ├── cba_financials.csv     # Half-year financial data (2023-2025)
    └── cba_financials.db      # SQLite database loaded from the CSV above
```

---

## Setup and Run

### Prerequisites

- Python 3.10+
- An [OpenAI API key](https://platform.openai.com/api-keys)
- A [Tavily API key](https://tavily.com/) (free tier available)

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/<your-username>/asx-agentic-rag.git
cd asx-agentic-rag
```

**2. Create and activate a virtual environment**
```bash
python -m venv venv

# macOS / Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Create your `.env` file**
```
OPENAI_API_KEY=sk-...
TAVILY_API_KEY=tvly-...
```

**5. Add your CBA PDF reports to `data/`**

Place CBA annual report PDFs in the `data/` folder. The notebook scans the folder automatically — filenames do not matter.

**6. Open the notebook and run all cells in order**
```bash
jupyter notebook asx_agentic_rag.ipynb
```

Run phases 1 through 7 in sequence. Phase 2 (AI enrichment) makes OpenAI API calls — a `SAMPLE_LIMIT` variable caps this to 20 chunks by default during development. Set it to `None` to process all chunks. The resulting `data/chunks.json` is cached so this step only needs to run once.

---

## Example Questions and Outputs

The system handles three types of questions, each routing through a different agent combination.

---

**Type 1 — Numerical query (Analyst + Librarian)**

> *"What was CBA's cash profit in H1 2025?"*

```
  AGENT REASONING
  --------------------------------------------------
  Gatekeeper : APPROVED
  Planner    : will use ['analyst', 'librarian']
  Analyst    : queried SQLite database
  Librarian  : retrieved 5 chunks from Qdrant
  Auditor    : evidence is sufficient

  FINAL ANSWER
  --------------------------------------------------
  According to CBA's structured financial data, cash profit in H1 FY2025
  was $5,127 million, up from $4,990 million in H1 FY2024 (+2.7%).
  The 2025 Half Year Results report confirms net interest income of
  $11,634 million for the same period.

  Key takeaway: CBA's H1 FY2025 result reversed the declining trend
  seen across FY2024, returning profit above the H1 FY2023 level.
```

---

**Type 2 — Qualitative query (Librarian)**

> *"What are CBA's main risks?"*

```
  AGENT REASONING
  --------------------------------------------------
  Gatekeeper : APPROVED
  Planner    : will use ['librarian']
  Librarian  : retrieved 5 chunks from Qdrant
  Auditor    : evidence is sufficient

  FINAL ANSWER
  --------------------------------------------------
  According to CBA's annual reports, the bank identifies four principal
  risk categories: credit risk (loan defaults, particularly in home
  lending), market risk (interest rate and FX exposure), operational
  risk (cyber threats and technology outages), and regulatory risk
  given Australia's evolving financial services legislation.

  Key takeaway: Operational and cyber risk feature prominently in
  recent reports, reflecting CBA's large digital banking footprint.
```

---

**Type 3 — Live data query (Scout)**

> *"What is CBA's current share price on ASX?"*

```
  AGENT REASONING
  --------------------------------------------------
  Gatekeeper : APPROVED
  Planner    : will use ['scout']
  Scout      : fetched 4 web results
  Auditor    : evidence is sufficient

  FINAL ANSWER
  --------------------------------------------------
  Web search results show CBA (ASX: CBA) trading at approximately
  AUD $171.90, based on data from TradingView and HALO Technologies.
  Share prices change continuously during market hours — verify
  directly on the ASX or your broker for real-time accuracy.

  Key takeaway: Live pricing was retrieved from web sources at
  query time; the system does not have a direct market data feed.
```

---

## What I Would Add in Production

| Area | Current approach | Production upgrade |
|------|-----------------|-------------------|
| **Embedding model** | `BAAI/bge-small-en-v1.5` (384-dim, local) | `text-embedding-3-large` (3072-dim) or a finance-tuned model for better retrieval on domain terminology |
| **Vector database** | Qdrant in-memory (lost on restart) | Qdrant as a persistent Docker container or [Qdrant Cloud](https://cloud.qdrant.io/) — zero code changes required |
| **LLM provider** | OpenAI API | [Azure OpenAI](https://azure.microsoft.com/en-au/products/ai-services/openai-service) for data residency, private networking, and enterprise SLAs — LangChain's `AzureChatOpenAI` is a drop-in replacement |
| **Document ingestion** | Manual PDF placement | Automated pipeline: ASX Company Announcements feed → ingestion scheduler → incremental re-embedding of new documents only |
| **Structured data** | Hand-crafted CSV / SQLite | Direct feed from a financial data provider (Refinitiv, FactSet) or CBA investor relations API |
| **Evaluation** | Manual inspection | [RAGAS](https://github.com/explodinggradients/ragas) for automated RAG quality metrics: faithfulness, answer relevancy, context recall |
| **Observability** | Print statements | [LangSmith](https://smith.langchain.com/) for full trace logging, token counts, and latency across every agent node |
| **Deployment** | Local Jupyter notebook | FastAPI service + React frontend, or a Streamlit app for a quick internal tool |

---

## Author

Built by **[Your Name]**
- LinkedIn: [linkedin.com/in/your-profile](https://linkedin.com/in/your-profile)
- GitHub: [github.com/your-username](https://github.com/your-username)

---

*Built with LangGraph · LangChain · OpenAI · Qdrant · fastembed · Tavily · pypdf*
