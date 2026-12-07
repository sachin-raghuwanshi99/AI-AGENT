# AI Research Assistant

A command-line research agent built with LangChain. You give it a topic, it searches the web and Wikipedia, then returns a structured summary (topic, summary, sources, tools used). It can also save results to a text file.

## Features

- **Tool-calling agent**: the LLM decides which tool to use for each query
- **Web search** via DuckDuckGo
- **Wikipedia lookup** for background information
- **Save to file**: appends research output to `research_output.txt` with a timestamp
- **Structured output**: responses are parsed into a Pydantic model (`ResearchResponse`)

## Tech Stack

- Python 3.10+
- LangChain (`langchain-core`, `langchain-classic`, `langchain-community`, `langchain-openai`)
- Pydantic
- Gemini API (through its OpenAI-compatible endpoint)

## Project Structure

```
AI Agent/
├── main.py            # Agent setup, prompt, and output parsing
├── tools.py           # Search, Wikipedia, and save-to-file tools
├── .env               # API key (not committed)
├── requirements.txt
└── README.md
```

## Setup

1. **Clone the repo and open the folder**

   ```
   cd "AI Agent"
   ```

2. **Create and activate a virtual environment**

   ```
   python -m venv venv
   venv\Scripts\activate          # Windows
   source venv/bin/activate       # macOS / Linux
   ```

3. **Install dependencies**

   ```
   pip install langchain-core langchain-classic langchain-community langchain-openai python-dotenv pydantic wikipedia ddgs
   ```

4. **Add your API key**

   Create a `.env` file in the project root:

   ```
   GEMINI_API_KEY=your_key_here
   ```

   No quotes, no spaces around `=`. Get a key from [Google AI Studio](https://aistudio.google.com/).

5. **Set a valid model name**

   In `main.py`, set `model=` to a model your key can access. To list available models:

   ```python
   import os, requests
   from dotenv import load_dotenv
   load_dotenv()

   r = requests.get(
       "https://generativelanguage.googleapis.com/v1beta/openai/models",
       headers={"Authorization": f"Bearer {os.getenv('GEMINI_API_KEY')}"},
   )
   print([m["id"] for m in r.json()["data"]])
   ```

## Usage

```
python main.py
```

Enter a topic when prompted:

```
What can i help you research? history of the Maratha empire
```

The agent runs with `verbose=True`, so you can see which tools it calls. The final result is printed as a `ResearchResponse`:

```
topic='...' summary='...' sources=['...'] tools_used=['search', 'wikipedia']
```

## How It Works

1. `main.py` builds a prompt that tells the LLM to answer in the `ResearchResponse` JSON format.
2. `create_tool_calling_agent` connects the LLM to the three tools.
3. `AgentExecutor` runs the loop: the model calls tools, reads results, and produces a final answer.
4. `PydanticOutputParser` validates the final answer against the schema.

## Troubleshooting

| Problem | Fix |
|---|---|
| `ImportError: create_tool_calling_agent` | Install `langchain-classic` and import from `langchain_classic.agents` |
| `ImportError: cannot import name 'Tool'` | Use `from langchain_core.tools import Tool` |
| `Incorrect API key provided` | Check the key prefix and that the right `.env` is loaded (`find_dotenv()`). Don't mix up providers: Groq keys start with `gsk_`, xAI keys with `xai-` |
| 400 / 404 on the model call | The model name is wrong or retired. List available models (see Setup step 5) |
| `Error parsing response` | The model returned text outside the JSON format. Check the raw response printed below the error |
| Wikipedia or DuckDuckGo errors | Run `pip install wikipedia ddgs` |

## Roadmap

- Wrap the agent in a FastAPI backend
- Build a React frontend for the research UI
- Add conversation memory using `chat_history`
- Add more tools (arXiv, news search)

## License

MIT
