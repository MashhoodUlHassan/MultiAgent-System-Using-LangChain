# 🔬 ResearchMind — Multi-Agent AI Research System

ResearchMind is a multi-agent research pipeline that takes a single topic and automatically **searches the web, scrapes the most relevant source, drafts a structured report, and critiques its own output** — all orchestrated through LangChain agents and chains, with a Streamlit UI on top.

---

## Overview

Give ResearchMind a topic, and it runs a 4-agent pipeline end-to-end:

1. **Search Agent** — queries the web via Tavily and returns titles, URLs, and snippets.
2. **Reader Agent** — picks the most relevant result and scrapes it for deeper content.
3. **Writer Chain** — synthesizes the search + scraped data into a structured research report (Introduction, Key Findings, Conclusion, Sources).
4. **Critic Chain** — reviews the report and returns a score out of 10, strengths, areas to improve, and a one-line verdict.

The pipeline can be run either through the **Streamlit web app** or directly from the **command line**.

---

## Architecture

```
                ┌─────────────────┐
   topic  ───▶  │   Search Agent   │  (web_search tool → Tavily)
                └────────┬─────────┘
                         │ search results
                         ▼
                ┌─────────────────┐
                │   Reader Agent   │  (scrape_url tool → requests + BeautifulSoup)
                └────────┬─────────┘
                         │ scraped content
                         ▼
                ┌─────────────────┐
                │  Writer Chain    │  (prompt | llm | StrOutputParser)
                └────────┬─────────┘
                         │ draft report
                         ▼
                ┌─────────────────┐
                │  Critic Chain    │  (prompt | llm | StrOutputParser)
                └────────┬─────────┘
                         ▼
                  final report + feedback
```

Both agents are built with LangChain's `create_agent` and are backed by **Groq's `llama-3.3-70b-versatile`** model via `langchain_groq.ChatGroq`. The Writer and Critic stages are plain LCEL chains (`prompt | llm | StrOutputParser`) rather than tool-using agents.

---

## Project Structure

```
MultiAgent_System/
├── app.py              # Streamlit UI — runs the full pipeline interactively
├── agents.py           # Agent + chain definitions (search, reader, writer, critic)
├── pipeline.py          # CLI entry point — runs the pipeline end-to-end
├── tools.py             # LangChain tools: web_search (Tavily), scrape_url (BS4)
├── requirements.txt     # Python dependencies
└── .env                 # API keys (not committed)
```

---

## Features

- **Multi-agent orchestration** — dedicated agents for search and scraping, plus separate writer/critic chains for drafting and self-review.
- **Live web search** — powered by the Tavily Search API, returning titles, URLs, and content snippets.
- **Web scraping** — pulls clean article text from any URL using `requests` + `BeautifulSoup`, stripping scripts, styles, nav, and footers.
- **Self-critiquing reports** — every report is automatically scored and reviewed by a critic chain before being shown to the user.
- **Streamlit interface** — a dark, glassmorphic UI with live step-by-step pipeline status (`waiting → running → done`), expandable raw outputs, and a one-click Markdown download of the final report.
- **CLI mode** — run the same pipeline from the terminal via `pipeline.py` for quick testing or scripting.

---

## Tech Stack

| Layer            | Technology                                      |
|-------------------|--------------------------------------------------|
| LLM               | Groq — `llama-3.3-70b-versatile` (via `langchain_groq`) |
| Agent framework   | LangChain (`create_agent`, LCEL chains)          |
| Web search        | Tavily API                                        |
| Web scraping      | `requests` + `BeautifulSoup4`                     |
| UI                | Streamlit                                         |
| Config            | `python-dotenv`                                   |

---

## Setup & Installation

### 1. Clone and enter the project
```bash
git clone <your-repo-url>
cd MultiAgent_System
```

### 2. Create a virtual environment
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

> **Note:** `requirements.txt` currently lists `langchain-openai`, but the agents are actually built with **`langchain_groq.ChatGroq`**, and `app.py` requires **`streamlit`**. Make sure to also install:
> ```bash
> pip install langchain-groq streamlit
> ```

### 4. Configure environment variables
Create a `.env` file in the project root:
```env
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

---

## Usage

### Run the Streamlit app
```bash
streamlit run app.py
```
Enter a research topic, click **⚡ Run Research Pipeline**, and watch the four pipeline stages complete live. The final report and critic feedback render inline, with a **Download Report (.md)** button.

### Run from the command line
```bash
python pipeline.py
```
You'll be prompted to enter a topic, and the search results, scraped content, report, and critic feedback will be printed to the console.

---

## Example Flow

**Input:** `"Impact of quantum computing on cryptography"`

1. Search Agent finds 5 recent, relevant sources on the topic.
2. Reader Agent scrapes the most relevant URL for deeper context.
3. Writer Chain produces a structured report with an introduction, 3+ key findings, a conclusion, and a sources list.
4. Critic Chain scores the report (e.g. `Score: 8/10`) with strengths, improvement areas, and a one-line verdict.

---

## Roadmap Ideas

- [ ] Let the user pick which search result the Reader Agent scrapes, instead of always the top one.
- [ ] Add a PDF/Word export option alongside the existing Markdown download.
- [ ] Cache search/scrape results per topic to avoid redundant API calls.
- [ ] Add source citations inline within the generated report.
- [ ] Swap in a configurable model selector (Groq / OpenAI / local) in the UI.

---

## License

This project is currently unlicensed — add a `LICENSE` file if you plan to open-source it.
