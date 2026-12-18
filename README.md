# 🧠 ResearchMind: Autonomous Multi-Agent AI Research System

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-LCEL-1C3C3C)
![OpenAI](https://img.shields.io/badge/LLM-GPT--4o--mini-412991?logo=openai&logoColor=white)
![Tavily](https://img.shields.io/badge/Search-Tavily-0A66C2)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)

ResearchMind is an autonomous multi-agent AI research assistant built with **LangChain**, **LCEL**, **Tavily**, **BeautifulSoup4** and **Streamlit**. Instead of relying on a single LLM's static memory, it coordinates specialized agents and chains through a shared state dictionary. They search the live web, scrape source pages, write a structured report, and then critique their own output.

---

## ✨ Features

- **Autonomous multi-stage research**: searching, scraping, drafting and critiquing in one pipeline.
- **Live web search**: finds recent, relevant sources with the Tavily API instead of relying on stale model knowledge.
- **Clean content extraction**: scrapes readable text from discovered URLs with `requests` and BeautifulSoup4.
- **Structured report writing**: an LCEL chain turns the collected material into a factual research report.
- **Automated quality review**: a Critic chain scores the report and gives strengths, areas to improve and a verdict.
- **Live progress tracking**: follow each agent's progress in the Streamlit dashboard.
- **Transparency**: inspect the raw search results and scraped content next to the final report.
- **Markdown download**: save the generated report as a `.md` file.

---

## 🏗️ Architecture & Workflow

The system runs a four-stage sequential pipeline, orchestrated through a shared `state` dictionary:

```text
Research Topic
      │
      ▼
 Search Agent  ──►  Tavily API  ──►  relevant URLs + snippets
      │
      ▼
 Reader Agent  ──►  requests + BeautifulSoup4  ──►  clean page text
      │
      ▼
 Writer Chain  ──►  prompt | llm | parser  ──►  structured report
      │
      ▼
 Critic Chain  ──►  score, strengths, improvements, verdict
      │
      ▼
 Final report  ──►  view in Streamlit / download as Markdown
```

1. **Search Agent (`web_search`)**: uses the Tavily API to find relevant, recent resources and URLs.
2. **Reader Agent (`scrape_url`)**: visits the discovered URLs and extracts clean, readable text.
3. **Writer Chain (LCEL)**: a `prompt | llm | output_parser` pipeline that combines search results and scraped content into a structured report.
4. **Critic Chain (LCEL)**: reviews the report like a senior researcher and returns a score, strengths, areas for improvement and a final verdict.

---

## 🧰 Tech Stack

| Area | Tools |
|---|---|
| Language | Python |
| Agent & chain orchestration | LangChain (`create_agent`, `langchain-core`, LCEL runnables, `StructuredOutputParser`) |
| LLM | OpenAI `gpt-4o-mini` via `langchain-openai` |
| Live web search | Tavily API (`tavily-python`) |
| Web scraping | `requests`, `beautifulsoup4` |
| Frontend | Streamlit |
| Environment & tooling | `python-dotenv`, `rich`, `uv` (optional) |

---

## 📁 Project Structure

```text
ResearchMind-Autonomous-Multi-Agent-AI-Research-System/
├── app.py             # Streamlit web interface
├── pipeline.py        # Orchestrates the 4-stage pipeline and shared state
├── agents.py          # Search Agent, Reader Agent, Writer Chain, Critic Chain
├── tools.py           # Custom @tool functions (web_search, scrape_url)
├── requirements.txt   # Project dependencies
├── .env               # API keys (not committed to Git)
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- An [OpenAI API key](https://platform.openai.com/api-keys)
- A [Tavily API key](https://app.tavily.com/)

### 1. Clone the repository
```bash
git clone https://github.com/iampratikx/ResearchMind-Autonomous-Multi-Agent-AI-Research-System.git
cd ResearchMind-Autonomous-Multi-Agent-AI-Research-System
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```
*(Prefer `uv`? Use `uv venv` and `uv pip install -r requirements.txt` instead.)*

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure environment variables
Create a `.env` file in the project root:
```env
OPENAI_API_KEY=your_openai_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```
> ⚠️ Never commit your `.env` file. Add it to `.gitignore` before pushing.

### 5. Run the app
```bash
streamlit run app.py
```
The app opens in your browser.

---

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | OpenAI API authentication |
| `TAVILY_API_KEY` | Tavily Search API authentication |

---

## 💡 Usage

1. Enter a research topic in the Streamlit interface.
2. Watch the Search, Reader, Writer and Critic stages run one after another.
3. Read the final report, then check the Critic's score and feedback.
4. Inspect the raw search results and scraped content if you want to verify sources.
5. Download the report as Markdown.

---

## 📚 What I Learned

- Designing a multi-agent architecture with a shared state.
- Building LLM workflows with LangChain and LCEL.
- Connecting external search APIs to AI agents.
- Extracting information from web pages by scraping.
- Generating and evaluating AI-written reports.
- Building interactive apps with Streamlit.

---

## 🙏 Credits

Based on the tutorial **Build a Multi-Agent AI Research System with LangChain (Full Project)** by *Sheryians AI School*: [Watch on YouTube](YOUR_YOUTUBE_LINK_HERE)

---

## 👤 Author

**Pratik Shivaji Chavan**
GitHub: [@iampratikx](https://github.com/iampratikx) · LinkedIn: [iampratikx](https://www.linkedin.com/in/iampratikx/)

⭐ If you found this project useful, consider giving it a star!
