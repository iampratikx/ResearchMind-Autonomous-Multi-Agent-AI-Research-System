# ResearchMind - Autonomous Multi-Agent AI Research System

ResearchMind is an AI-powered multi-agent research system that automates web research and generates structured research reports using specialized AI agents and Large Language Models (LLMs).

The system uses LangChain and OpenAI GPT-4o-mini to search for relevant information, extract webpage content, generate research reports, and evaluate report quality.

## Features

- Search Agent: Searches the web for relevant information using Tavily Search API.
- Reader Agent: Extracts and processes webpage content using BeautifulSoup and Requests.
- Writer Chain: Generates structured research reports.
- Critic Chain: Evaluates generated reports and provides quality scores and feedback.
- Automated Workflow: Coordinates the research process from information gathering to report evaluation.
- Interactive Interface: Provides a Streamlit-based interface for conducting research.
- Report Download: Allows users to download generated research reports in Markdown format.

## Tech Stack

- Programming Language: Python
- LLM: OpenAI GPT-4o-mini
- Framework: LangChain
- Web Search: Tavily Search API
- Web Scraping: BeautifulSoup, Requests
- Frontend: Streamlit
- Environment Management: Python Dotenv

## Project Architecture

The system follows a sequential multi-agent workflow:

1. Search Agent: Finds relevant information and URLs related to the research topic.
2. Reader Agent: Extracts detailed webpage content from relevant URLs.
3. Writer Chain: Generates structured research reports using collected information.
4. Critic Chain: Reviews the generated report, assigns a quality score, and provides feedback.

## Project Structure

```text
ResearchMind/
│
├── agents.py
├── app.py
├── pipeline.py
├── tools.py
├── requirements.txt
├── .env
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/iampratikx/ResearchMind-Autonomous-Multi-Agent-AI-Research-System.git

cd ResearchMind-Autonomous-Multi-Agent-AI-Research-System
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

Windows:

```bash
venv\Scripts\activate
```

Linux or macOS:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory and add your API keys.

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Do not upload your API keys to GitHub.

### 5. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## Workflow

```text
Research Topic
      |
      v
Search Agent
(Tavily API)
      |
      v
Reader Agent
(BeautifulSoup and Requests)
      |
      v
Writer Chain
(OpenAI LLM)
      |
      v
Critic Chain
(Quality Evaluation)
      |
      v
Final Research Report
      |
      v
Download as Markdown
```

## Environment Variables

| Variable | Description |
|---|---|
| OPENAI_API_KEY | OpenAI API authentication |
| TAVILY_API_KEY | Tavily Search API authentication |

## Learning Outcomes

- Understanding multi-agent AI architecture.
- Building LLM-powered workflows using LangChain.
- Integrating external search APIs with AI agents.
- Extracting information from web pages using web scraping.
- Generating and evaluating AI-powered research reports.
- Developing interactive applications using Streamlit.

## Author

Pratik Shivaji Chavan

GitHub: https://github.com/iampratikx

LinkedIn: https://www.linkedin.com/in/iampratikx/

