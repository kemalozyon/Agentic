# Agentic AI — LangGraph Learning Journey

A hands-on exploration of [LangGraph](https://github.com/langchain-ai/langgraph), building intuition for the core primitives used to construct stateful, agentic AI applications.

## Why LangGraph?

LLM applications face three fundamental challenges:

| Challenge | Solution |
|-----------|----------|
| Latency (seconds, not ms) | Parallelization + Streaming |
| Long-running agents that fail mid-task | Checkpointing — resume instead of restart |
| Non-deterministic AI needs oversight | Human-in-the-loop interrupts |

LangGraph addresses all three through a graph-based execution model built on **State**, **Nodes**, and **Edges**.

## Core Concepts

```
State   → shared data (a TypedDict passed between nodes)
Node    → a Python function that reads and updates State
Edge    → control flow between nodes (serial, parallel, or conditional)
```

## Notebooks

### `LangGraphEssentials/LanggraphEssentials.ipynb`

A progressive walkthrough of LangGraph from the ground up:

1. **State & Nodes** — define a typed state schema, write a node function, wire it into a single-node graph, invoke it
2. **Parallel Edges** — fan out from one node to multiple branches that run concurrently (super-steps), then fan back in; use `operator.add` as a reducer to merge list state
3. **Conditional Edges** — route execution dynamically at runtime using `add_conditional_edges` or the `Command` / `goto` pattern
4. **Memory** *(coming soon)*
5. **Human-in-the-Loop / Interrupts** *(coming soon)*

## Setup

This project uses [uv](https://github.com/astral-sh/uv) for environment and dependency management.

```bash
# Install dependencies
uv sync

# Launch Jupyter
uv run jupyter notebook
```

Requires Python **3.11+**.

## Dependencies

| Package | Purpose |
|---------|---------|
| `langgraph` | Graph-based agent framework |
| `notebook` / `ipykernel` / `ipython` | Jupyter environment |
| `numpy` | Numerical utilities |

## Project Structure

```
Agentic/
├── LangGraphEssentials/
│   └── LanggraphEssentials.ipynb   # Main learning notebook
├── pyproject.toml                  # Project metadata & dependencies (uv)
└── README.md
```
