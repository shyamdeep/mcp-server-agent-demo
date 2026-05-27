# MCP Demo with LangChain & LangGraph

A small demo that connects a LangGraph ReAct agent to two [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers:

- **Math server** (`mathserver.py`) — tools over **stdio** (started automatically by the client)
- **Weather server** (`weather.py`) — tools over **streamable HTTP** (must be started separately)

The client (`client.py`) loads tools from both servers via `MultiServerMCPClient`, then uses a Groq chat model to answer questions that may call those tools.

## Architecture

```
┌─────────────────┐     stdio          ┌──────────────┐
│    client.py    │◄──────────────────►│ mathserver.py│
│  (LangGraph +   │                    │  add, multiple│
│   Groq LLM)     │     HTTP :8000     └──────────────┘
│                 │◄──────────────────►┌──────────────┐
└─────────────────┘   /mcp             │  weather.py  │
                                       │ get_weather  │
                                       └──────────────┘
```

| Component | Transport | How it runs |
|-----------|-----------|-------------|
| Math MCP | `stdio` | Spawned by the client when `get_tools()` runs |
| Weather MCP | `streamable-http` | You start `python weather.py` first (listens on port 8000) |

## Prerequisites

- Python **3.12+**
- A [Groq API key](https://console.groq.com/)

## Setup

1. **Clone or open the project** and create a virtual environment:

   ```powershell
   cd mcpdemolangchain
   python -m venv .venv
   .venv\Scripts\activate
   ```

2. **Install dependencies:**

   ```powershell
   pip install -r requirements.txt
   pip install python-dotenv
   ```

   Or with [uv](https://github.com/astral-sh/uv):

   ```powershell
   uv sync
   ```

3. **Configure environment variables** — create a `.env` file in the project root:

   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

## Running

You need **two terminals** (with the venv activated in both).

### Terminal 1 — Weather MCP server

```powershell
.venv\Scripts\activate
python weather.py
```

Leave this running. The server listens at `http://127.0.0.1:8000/mcp`.

### Terminal 2 — Client (agent)

```powershell
.venv\Scripts\activate
python client.py
```

Expected output (example):

```
Math response: 96
Weather response: The weather in Tokyo is sunny
```

## Project structure

```
mcpdemolangchain/
├── client.py        # Multi-server MCP client + LangGraph ReAct agent
├── mathserver.py    # MCP math tools (add, multiple) — stdio
├── weather.py       # MCP weather tool (get_weather) — HTTP
├── requirements.txt
├── pyproject.toml
└── .env             # GROQ_API_KEY (not committed)
```

## MCP tools

| Server | Tool | Description |
|--------|------|-------------|
| Math | `add` | Add two integers |
| Math | `multiple` | Multiply two integers |
| Weather | `get_weather` | Return weather for a location (demo stub) |

## Configuration notes

- **Class name:** Use `MultiServerMCPClient` (capital `S` in Server), not `MultiserverMCPClient`.
- **Weather URL:** Must match the running server, e.g. `http://127.0.0.1:8000/mcp` in `client.py`.
- **Groq model:** Set in `client.py` (e.g. `openai/gpt-oss-120b`). Use a model available on your Groq account.
- **Async agent calls:** Use `await agent.ainvoke(...)` inside `async def main()`, not `await agent.invoke(...)` (`invoke` is synchronous).

## Troubleshooting

| Error | Cause | Fix |
|-------|--------|-----|
| `ModuleNotFoundError: langchain_mcp_adapters` | System Python used instead of venv | Activate `.venv` before running |
| `httpx.ConnectError: All connection attempts failed` | Weather server not running | Start `python weather.py` in another terminal first |
| `SyntaxError: 'await' outside function` | `await` at module level | Keep async code inside `async def main()` and run with `asyncio.run(main())` |
| `ImportError: MultiserverMCPClient` | Wrong class name | Import `MultiServerMCPClient` |
| `TypeError: object dict can't be used in 'await'` | `await` on sync `invoke()` | Use `await agent.ainvoke(...)` or drop `await` for `invoke()` |
| `LangGraphDeprecatedSinceV10` warning | `create_react_agent` moved in LangGraph 1.x | Warning only; code still runs. Future: `from langchain.agents import create_agent` |

## Dependencies

Main packages (see `requirements.txt` / `pyproject.toml`):

- `langchain-mcp-adapters` — MCP client adapters for LangChain
- `langgraph` — agent graph (`create_react_agent`)
- `langchain-groq` — Groq chat model
- `mcp` — MCP SDK (FastMCP servers)
- `python-dotenv` — load `.env` (used by `client.py`)

## License

Demo / learning project.
