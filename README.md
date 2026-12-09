# Google ADK: Learning Log

My daily notes while learning the **Google Agent Development Kit (ADK)**.
A new entry is added at the bottom for each day of learning.

## Project structure

```
google-ADK/
├── .venv/            # Python virtual environment
├── miana_bot/        # My first agent (created with `adk create`)
│   ├── __init__.py
│   ├── agent.py      # Defines `root_agent`
│   └── .env          # API keys (never commit this)
└── README.md         # This learning log
```

## Quick commands

| Task                       | Command                                   |
| -------------------------- | ----------------------------------------- |
| Activate virtual env       | `source .venv/bin/activate`               |
| Create a new agent         | `adk create <agent_name>`                 |
| Chat in the terminal       | `adk run miana_bot`                       |
| Open the web UI            | `adk web` (opens http://localhost:8000)  |
| Start the REST API server  | `adk api_server`                          |

---

# Daily Log

## Day 1: 2026-12-09 | Building a basic agent with Google ADK

### 1. Project setup
- Created a virtual environment and installed ADK:
  ```bash
  python -m venv .venv
  source .venv/bin/activate
  pip install google-adk
  ```

### 2. Creating an agent
- Used `adk create miana_bot` to scaffold a root agent.
- Got a Gemini API key from **Google AI Studio** and saved it in `miana_bot/.env`:
  ```env
  GOOGLE_GENAI_USE_VERTEXAI=FALSE
  GOOGLE_API_KEY=your-api-key-here
  ```
- The generated `agent.py`:
  ```python
  from google.adk.agents.llm_agent import Agent

  root_agent = Agent(
      model="gemini-3.5-flash",
      name="root_agent",
      description="A helpful assistant for user questions.",
      instruction="Answer user questions to the best of your knowledge",
  )
  ```
- **Key idea:** ADK looks for a variable named `root_agent`. This is the entry point of the agent.

### 3. Three ways to run the agent
| Method   | Command          | What it gives you                                                  |
| -------- | ---------------- | ------------------------------------------------------------------ |
| Terminal | `adk run miana_bot` | Simple chat in the CLI                                         |
| Web GUI  | `adk web`        | Browser chat UI with sessions, events and traces for debugging     |
| REST API | `adk api_server` | A FastAPI service, so other apps can call the agent over HTTP      |

- Sessions are stored locally (e.g. `miana_bot/.adk/session.db`), so conversation history is kept per session.
- Run `adk web` / `adk api_server` from the **parent folder** of the agent, not inside it.

### 4. Swapping models with LiteLLM
- ADK is not locked to Gemini. Using **LiteLLM**, the same agent can run on OpenAI (GPT-4o) and other providers.
  ```bash
  pip install litellm
  ```
  ```python
  from google.adk.agents.llm_agent import Agent
  from google.adk.models.lite_llm import LiteLlm

  root_agent = Agent(
      model=LiteLlm(model="openai/gpt-4o"),
      name="root_agent",
      instruction="Answer user questions to the best of your knowledge",
  )
  ```
- Add `OPENAI_API_KEY=...` to `.env`. Model name format: `provider/model`.

### 5. Hyperparameters
- Model settings are passed through `generate_content_config`:
  ```python
  from google.genai import types

  root_agent = Agent(
      ...,
      generate_content_config=types.GenerateContentConfig(
          temperature=0.2,        # lower = focused, higher = creative
          max_output_tokens=500,  # limits the length of the reply
      ),
  )
  ```
- **Temperature:** controls randomness (close to 0 for factual answers, higher for creative ones).
- **Max output tokens:** caps how long the response can be.

### Key takeaways
- `adk create`, then `.env` with API key, then `adk run` / `adk web` / `adk api_server`.
- `root_agent` is the required entry point.
- LiteLLM makes the agent model-agnostic.
- `generate_content_config` tunes the model's behaviour.

---

<!-- Template for the next day: copy, fill in, and append below
## Day N: YYYY-MM-DD | Topic

### What I learned
-

### Code / commands
```
```

### Key takeaways
-
-->
