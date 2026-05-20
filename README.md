🚀 # OmniMemory: The Free Agnostic Agentic Memory Vault 
Never lose the persistency of your memory. 

## 1. Overview

**OmniMemory** is a pluggable persistent memory module for **OmniRoute**, allowing storage, retrieval, and organization of knowledge in a structured way, interoperable with agnostic agents. It integrates the best of three systems:

1. **MeMPalace** – episodic memory and embeddings
2. **LLM Wiki (Karpathy)** – knowledge synthesis and live wiki
3. **Obsidian** – human interface, visualization, and curation

This architecture creates a **persistent brain**, cloud-first, multi-LLM, and accessible via MCP/API, enabling both automatic agent queries and human review.

---

## 2. Conceptual Architecture

```text
                 ┌─────────────────┐
                 │    Humans       │
                 │   Obsidian      │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │   OmniMemory    │
                 │ Knowledge Core  │
                 └────────┬────────┘
                          │
          ┌───────────────┼────────────────┐
          │               │                │
          ▼               ▼                ▼
    Markdown Wiki    Episodic Mem     Vector Memory
      (LLM Wiki)      (MeMPalace)      Embeddings
          │               │                │
          └───────────────┼────────────────┘
                          ▼
                 ┌─────────────────┐
                 │   MCP Gateway   │
                 └────────┬────────┘
                          ▼
                 ┌─────────────────┐
                 │    OmniRoute    │
                 │ Routing/RTK     │
                 └────────┬────────┘
                          ▼
                Agents / LLMs / Tools
```

### Layers

1. **Obsidian (Human Interface)**

   * Curation, review, and note creation
   * Knowledge graph visualization
   * Versioning and merge via Git

2. **LLM Wiki (Knowledge Core)**

   * Synthesizes information from multiple sources
   * Creates Markdown pages per topic, project, or decision
   * Detects duplication and generates links

3. **MeMPalace (Operational Memory)**

   * Stores conversations, history, reasoning traces
   * Maintains episodic memory and embeddings
   * Optimizes semantic searches and retrieval

4. **MCP/API Layer**

   * Interface for agents and tools
   * Event hooks: `onRequestStart`, `onPromptPrepared`, `onAfterCompression`, `onConversationEnd`

---

## 3. OmniMemory Functions

* **Before model call:** retrieve relevant context
* **After response:** save useful memory, update embeddings
* **Periodic:** consolidate memories into wiki, generate summaries
* **On-demand:** expose memory to agents via MCP
* **Smart compression:** use RTK/Caveman to save tokens

### Operating Modes

| Mode  | Storage                     | Use                        |
| ----- | --------------------------- | -------------------------- |
| Light | Local SQLite                | Individual, testing        |
| Cloud | Postgres/Mongo + S3/B2      | Multi-agent, cloud-first   |
| Team  | Multi-tenant + Obsidian/Git | Departments, collaboration |

---

## 4. Integration with OmniRoute

* Optional plugin, does not couple the core
* Hooks to intercept prompts and responses
* Allows retrieval of summarized and detailed memory as needed
* Reduces token consumption and preserves OmniRoute performance
* Agents first query summarized wiki; details via episodic memory

---

## 5. Design Benefits

* **Human-in-the-loop:** continuous human review
* **Token efficiency:** RTK/Caveman and selective context
* **Portability:** Markdown, Git, Obsidian
* **Scalability:** multi-tenant, cloud-first
* **Agent integration:** MCP Gateway, APIs, hooks
* **Security & audit:** versioning and logs

---
