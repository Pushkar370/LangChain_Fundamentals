# 🔗 LangChain Fundamentals — Runnables, Chains & Tool Calling

A set of small, focused scripts exploring **LCEL (LangChain Expression Language) composition** and the **basics of tool calling** — the building blocks behind larger projects like [RAG-1](https://github.com/Pushkar370/RAG-1) and the [City Assistant Agent](https://github.com/Pushkar370/<agent-repo-name>).

This is a **concepts repo**, not a finished product — each file isolates one idea so it's easy to see exactly what it demonstrates.

---

## 📂 Files

### Runnables & Chains

| File | Concept | What it does |
|---|---|---|
| `paralleRunnables.py` | `RunnableParallel` | Runs two independent prompt → LLM chains side by side — one gives a short explanation, one gives a detailed one |
| `runnablePassThrough.py` | `RunnablePassthrough` + `RunnableParallel` | Chains a code-generation step into a second step that both passes the code through untouched *and* explains it, in parallel |
| `newssummarizer.py` | `prompt \| llm \| parser` | Applies the same chain pattern to a real task — pulls live AI news via Tavily search and summarizes it into bullet points |

### Tool Calling Basics

| File | Concept | What it does |
|---|---|---|
| `owntools.py` | `@tool` decorator | Defines a minimal custom tool and inspects its name, description, and args schema |
| `toolcalling.py` | `bind_tools` + manual handling | Binds a tool to the LLM, detects when the model requests a tool call, executes it, and feeds the result back for a final answer |

---

## 🧠 Tech Stack

- `langchain`, `langchain-core`, `langchain-community`
- `langchain-mistralai` — LLM: `mistral-small-2506`
- `langchain-community` Tavily search tool (`newssummarizer.py`)
- `python-dotenv`, `rich`

---

## 🔀 How It Works

**Runnables & Chains:**

```mermaid
flowchart TD
    subgraph Parallel["paralleRunnables.py"]
        A1[Topic input] --> A2[RunnableParallel runs two chains at once]
        A2 --> A3[Short prompt → LLM → parser]
        A2 --> A4[Detailed prompt → LLM → parser]
        A3 --> A5[Both results returned together]
        A4 --> A5
    end

    subgraph PassThrough["runnablePassThrough.py"]
        B1[Coding task input] --> B2[code_prompt → LLM → parser generates code]
        B2 --> B3[RunnableParallel: pass code through + explain it]
        B3 --> B4[Original code]
        B3 --> B5[explain_prompt → LLM → parser produces explanation]
    end

    subgraph News["newssummarizer.py"]
        C1[Tavily search: latest AI news] --> C2[Raw search results]
        C2 --> C3[Summarize prompt → LLM → parser]
        C3 --> C4[Bullet-point summary printed]
    end
```

**Tool Calling Basics:**

```mermaid
flowchart TD
    subgraph Custom["owntools.py"]
        D1[Define get_greeting with @tool] --> D2[Invoke it directly with .invoke]
        D2 --> D3[Inspect .name, .description, .args]
    end

    subgraph Manual["toolcalling.py"]
        E1[User message] --> E2[LLM with bound tool decides if a tool call is needed]
        E2 --> E3{Tool call requested?}
        E3 -->|Yes| E4[Manually execute the tool]
        E4 --> E5[Tool result appended to messages]
        E5 --> E6[LLM called again with the result to produce final answer]
        E3 -->|No| E6
    end
```

---

## 📦 Installation

```bash
git clone https://github.com/Pushkar370/<repo-name>.git
cd <repo-name>

python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

pip install -r requirements.txt
```

Create a `.env` file with:

```
MISTRAL_API_KEY=your_mistral_api_key
TAVILY_API_KEY=your_tavily_api_key
```

(Only `newssummarizer.py` needs `TAVILY_API_KEY`; the rest only need `MISTRAL_API_KEY`.)

---

## 🚀 Usage

```bash
python paralleRunnables.py
python runnablePassThrough.py
python newssummarizer.py
python owntools.py
python toolcalling.py
```

---

## ⚠️ Known Limitations

- **This is a fundamentals/concepts repo, not a finished project** — each script is a small, isolated demo rather than something meant to be deployed or extended.
- **`paralleRunnables.py` has a small inconsistency:** a `topic = "Machine Learning"` variable is set but never actually used — the two parallel branches are invoked with different topics ("Machine Learning" for the short explanation, "Deep Learning" for the detailed one) rather than the same topic explained two ways.
- **`newssummarizer.py` uses `TavilySearchResults` from `langchain_community.tools.tavily_search`**, which is being superseded by newer Tavily integration classes in recent LangChain versions — may show a deprecation warning depending on your installed version.
- **`toolcalling.py` only handles the first tool call** (`result.tool_calls[0]`) — if the model requests multiple tool calls in one turn, the rest are silently ignored.
- None of these scripts persist state or handle errors from the underlying APIs — they're meant to isolate one LangChain concept at a time, not to be production-ready.

---

## 📄 License

Add your preferred license here (e.g., MIT).
