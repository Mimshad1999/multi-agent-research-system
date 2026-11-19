# ResearchMind — Multi-Agent AI Research System

ResearchMind is a Streamlit application that uses specialized AI components to research a topic, gather web sources, draft a report, and critique the draft.

## How it works

The current pipeline runs these stages in sequence:

1. **Search agent** — uses Tavily search to find up to five web results for the requested topic.
2. **Reader agent** — selects a relevant URL from the search results and uses the scraping tool to extract page text.
3. **Writer chain** — combines search results and scraped content into a structured report with an introduction, key findings, conclusion, and source URLs.
4. **Critic chain** — reviews the generated report and returns a score, strengths, areas to improve, and a short verdict.

The Streamlit interface is titled **ResearchMind · AI Research Agent** and presents the workflow and report in a dark-themed UI.

## Architecture

```text
Topic
  |
  v
Tavily Search Agent
  |
  v
Web Reader Agent (URL scraping)
  |
  v
Writer Chain (structured research report)
  |
  v
Critic Chain (score + feedback)
  |
  v
Research report and critique
```

The agents are created with LangChain's `create_agent` and use a Groq chat model. The writer and critic are prompt chains built with LangChain Expression Language.

## Tech stack

- Python
- Streamlit
- LangChain and LangChain Core
- LangChain Groq integration
- Groq model: `openai/gpt-oss-120b`
- Tavily Search API
- Requests and BeautifulSoup for page scraping
- python-dotenv for local environment configuration
- Rich for terminal output

## Project files

| File | Purpose |
|---|---|
| `app.py` | Streamlit user interface |
| `agents.py` | Search and reader agents, writer and critic chains |
| `tools.py` | Tavily web search and URL scraping tools |
| `pipeline.py` | Sequential research pipeline for terminal use |
| `requirements.txt` | Python dependencies |

## Getting started

### Prerequisites

- Python 3.10+
- A Groq API key
- A Tavily API key

### 1. Clone the repository

```bash
git clone https://github.com/Mimshad1999/multi-agent-research-system.git
cd multi-agent-research-system
```

### 2. Create and activate a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure API keys

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Get keys from the [Groq Console](https://console.groq.com/keys) and [Tavily](https://tavily.com/). Keep the real `.env` file private; never commit API keys.

### 5. Run the Streamlit application

```bash
streamlit run app.py
```

### Run the terminal pipeline

```bash
python pipeline.py
```

Enter a research topic when prompted.

## Important limitations

- The workflow is sequential, not a parallel multi-agent graph.
- Search results and scraped page text are external inputs; always verify important claims and original sources.
- The scraper extracts up to 3,000 characters from a page and may not work with sites that block automated requests or render content client-side.
- The critic provides LLM-generated feedback; its score is not an objective factuality or quality metric.
- API keys and third-party service availability are required for a complete run.

## Author

**Mimshad Alam** · [GitHub](https://github.com/Mimshad1999) · [LinkedIn](https://www.linkedin.com/in/mimshad-alam-995a20230/)
