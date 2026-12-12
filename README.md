# Campus Mart Assistant (HCCDA-AI Final Lab 2)

**Name:** Ghulam Habib

A customer assistant for the Campus Mart supermarket, built with LangChain.

- **`search_policy` (RAG):** searches the store policy (`data/store_policy.txt`): hours, returns, refunds, delivery, payment, loyalty points, damaged items. The policy is split into 300-character chunks (50 overlap), embedded, and kept in an in-memory vector store.
- **`check_stock` (MCP tool):** served by `stock_server.py` (FastMCP). Returns live stock, size and price for a product.
- **Agent:** picks the right tool, both tools, or no tool. If neither tool can answer, it replies exactly:
  `I don't know. Please ask at the customer counter.`

## Project structure

```
data/store_policy.txt   RAG source (not edited)
stock_server.py         MCP server with the check_stock tool
agent.py                RAG tool + agent + 5 test questions
screenshots/            output screenshots
README.md               this file
```

## Setup

1. Install Python 3.10+ and the packages:

   ```bash
   pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama langchain-google-genai numpy
   ```

2. Embeddings use Ollama, so install [Ollama](https://ollama.com) and pull the model:

   ```bash
   ollama pull nomic-embed-text
   ```

3. The chat model is Gemini. Get a free API key from <https://aistudio.google.com/apikey> and set it as an environment variable. **Never put the key in the code or commit it.**

   ```bash
   export GOOGLE_API_KEY="your-key-here"
   ```

   To use a local Ollama chat model instead, change `CHAT_MODEL` and `CHAT_PROVIDER` at the top of `agent.py` (for example `qwen3.5:4b` and `ollama`).

## Run

Run everything from inside this folder.

Test the MCP server on its own (press Ctrl+C to stop):

```bash
python stock_server.py
```

Run the agent with the 5 test questions:

```bash
python agent.py
```

## Test questions and expected tools

| # | Question | Expected tools |
|---|----------|----------------|
| 1 | Can I return an opened packet of biscuits? | `search_policy` |
| 2 | Is rice in stock, and what is its price? | `check_stock` |
| 3 | My order is Rs. 2,500. Is home delivery free? | `search_policy` |
| 4 | Is milk available, and can I pay with JazzCash? | `check_stock` and `search_policy` |
| 5 | Who is the owner of Campus Mart? | none ("I don't know...") |

## Results

Screenshots of the output are in the `screenshots/` folder: `01.jpg` shows the FastMCP server starting, and `02.jpg` shows the five questions with the tools used and the answers.

## Troubleshooting

- `connection refused` on embeddings: Ollama is not running. Start it and run again.
- `No such file` for `store_policy.txt`: run `python agent.py` from inside this folder.
- The agent never calls `check_stock`: check that the system prompt has the stock rule and that `tools=[...]` includes the MCP tools.
- `cosine_similarity requires numpy`: run `pip install numpy`.
