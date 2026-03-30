# C Trace

> Interactive C code visualizer and AI tutoring platform for Computer Science students.

## What It Does

Paste any C code → hit Run → watch execution step-by-step with:
- **Live memory visualization** (stack & heap blocks)
- **Full call stack tracing** (enters user functions, shows recursion depth)
- **AI Socratic Tutor** (asks guiding questions, never gives answers)
- **Beginner Mode** (plain-English explanations for every step)

## Tech Stack

| Layer | Tech |
|-------|------|
| Backend | Python 3 / FastAPI / pygdbmi (GDB Machine Interface) |
| Frontend | React 18 / Tailwind CSS / Monaco Editor / Zustand |
| AI | OpenAI API (gpt-4o-mini, streaming) |
| Tracer | GCC + GDB with breakpoint-based tracing |

## Prerequisites

- **Python 3.10+**
- **Node.js 18+** and **Yarn**
- **GCC** and **GDB**

```bash
# Ubuntu/Debian
sudo apt install gcc gdb python3 python3-pip nodejs yarn

# macOS (GDB needs code-signing on macOS — use Linux/WSL2 if possible)
brew install gcc gdb node yarn
```

## Quick Start

### 1. Backend

```bash
cd backend

# Create your .env
cp .env.example .env
# Edit .env and add your OpenAI API key (optional — tracer works without it)

# Install dependencies
pip install -r requirements.txt

# Start server
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

### 2. Frontend

```bash
cd frontend

# Create your .env
cp .env.example .env

# Install dependencies
yarn install

# Start dev server
yarn start
```

### 3. Open

Go to **http://localhost:3000**

## Environment Variables

### backend/.env
```
OPENAI_API_KEY=sk-...       # Optional. AI tutor won't work without it, but tracer still works.
CORS_ORIGINS=*              # Allowed CORS origins
```

### frontend/.env
```
REACT_APP_BACKEND_URL=http://localhost:8001
```

## Project Structure

```
├── backend/
│   ├── server.py           # FastAPI app — GDB tracer + AI chat endpoint
│   ├── requirements.txt    # Python dependencies
│   ├── .env.example        # Template for env vars
│   └── .env                # Your local config (git-ignored)
│
├── frontend/
│   ├── src/
│   │   ├── App.js                    # Main layout (4-quadrant grid)
│   │   ├── store/traceStore.js       # Zustand state management
│   │   └── components/
│   │       ├── CodeEditor.js         # Monaco editor with line highlighting
│   │       ├── MemoryVisualization.js # Stack/heap visual blocks
│   │       ├── ExplanationPanel.js   # Step explanations + beginner mode
│   │       ├── StepTimeline.js       # Clickable execution timeline
│   │       ├── PlaybackControls.js   # Run/Play/Pause/Step controls
│   │       └── ChatBot.js            # AI tutor chat window
│   ├── .env.example
│   └── package.json
│
└── README.md
```

## How The Tracer Works

1. Your C code is written to a temp file
2. Compiled with `gcc -g -O0` (debug symbols, no optimization)
3. GDB is spawned via pygdbmi (GDB Machine Interface)
4. Breakpoints are set on every executable line in your code
5. `-exec-continue` jumps between breakpoints
6. At each stop: frame info, call stack, and local variables are extracted
7. The full trace is returned as a JSON array of execution states

## Notes

- **No database required** — the tracer is stateless, chat history lives in localStorage
- **No authentication** — it's a tool, not a platform
- **GDB is required** — the entire tracer depends on it. On macOS, GDB needs code-signing which can be complex. Use Linux or WSL2 for easiest setup.
- **Recursive code** — deep recursion (fib(10)+) may take 20+ seconds. A 25-second timeout returns partial results gracefully.

## License

MIT
