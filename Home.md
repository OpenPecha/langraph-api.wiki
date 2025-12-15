# LangGraph Buddhist Text Translation API

[![API Version](https://img.shields.io/badge/API-v2.0.0-blue.svg)](./API-Reference)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](https://www.apache.org/licenses/LICENSE-2.0)

Welcome to the comprehensive documentation for the **LangGraph Buddhist Text Translation API** — a sophisticated, multi-stage pipeline for translating, analyzing, and standardizing Tibetan Buddhist texts.

---

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/OpenPecha/langraph-api.git
cd langraph-api

# Install dependencies
pip install -r requirements.txt

# Configure API keys in .env
echo "ANTHROPIC_API_KEY=your-key" > .env

# Start the server
uvicorn src.translation_api.api:app --reload --port 8001
```

- **Web UI**: http://localhost:8001/
- **Swagger Docs**: http://localhost:8001/docs

---

## 📖 Documentation

| Document | Description |
|----------|-------------|
| **[Architecture](./Architecture)** | System design, LangGraph workflow, multi-stage pipeline |
| **[Concepts & Terminology](./Concepts-and-Terminology)** | Buddhist terms, UCCA, Gloss, technical concepts |
| **[API Reference](./API-Reference)** | Complete endpoint documentation with examples |
| **[Model Router](./Model-Router)** | Multi-provider LLM configuration (Anthropic, OpenAI, Google) |
| **[Workflow System](./Workflow-System)** | Combo-key based translation workflows |
| **[Streaming Guide](./Streaming-Guide)** | SSE patterns and real-time events |
| **[Installation](./Installation)** | Setup, configuration, deployment |
| **[Usage Guide](./Usage-Guide)** | Examples, tutorials, best practices |

---

## ✨ Key Features

### 🔄 Modular Three-Stage Pipeline

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────┐
│   Translation   │ →  │    Glossary     │ →  │  Standardization    │
│    Service      │    │    Service      │    │     Service         │
└─────────────────┘    └─────────────────┘    └─────────────────────┘
```

Each service is independent, giving you full control over your translation workflow.

### 📡 Streaming First

Real-time Server-Sent Events (SSE) for all long-running operations:
- Watch translations appear as they complete
- Monitor glossary extraction progress
- Track standardization updates live

### 🤖 Multi-Model Support

| Provider | Models |
|----------|--------|
| **Anthropic** | Claude Sonnet 4, Claude 4.5, Claude Opus |
| **Google** | Gemini 2.5 Pro, Gemini 2.5 Flash |
| **OpenAI** | GPT-4, GPT-4 Turbo |
| **Dharmamitra** | Specialized Buddhist translation |

### 🧠 Advanced Features

- **UCCA Generation**: Universal Conceptual Cognitive Annotation graphs
- **Gloss Analysis**: Word-by-word breakdown with standardization
- **Commentary Integration**: Use up to 3 commentaries for context
- **Sanskrit Parallel**: Cross-reference with Sanskrit sources
- **Custom Prompts**: Full template customization with placeholders

---

## 🏗️ Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                         FastAPI Server                           │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐ │
│  │ Translation│  │  Glossary  │  │   UCCA     │  │   Gloss    │ │
│  │ Endpoints  │  │ Endpoints  │  │ Endpoints  │  │ Endpoints  │ │
│  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘ │
│        │               │               │               │        │
│        └───────────────┴───────────────┴───────────────┘        │
│                              │                                   │
│                    ┌─────────▼─────────┐                        │
│                    │   Model Router    │                        │
│                    │  (Multi-Provider) │                        │
│                    └─────────┬─────────┘                        │
│                              │                                   │
│           ┌──────────────────┼──────────────────┐               │
│           ▼                  ▼                  ▼               │
│    ┌────────────┐     ┌────────────┐     ┌────────────┐        │
│    │ Anthropic  │     │   Google   │     │  OpenAI    │        │
│    │   Claude   │     │   Gemini   │     │   GPT-4    │        │
│    └────────────┘     └────────────┘     └────────────┘        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 📊 API Endpoints at a Glance

| Category | Endpoints | Description |
|----------|-----------|-------------|
| **Translation** | `/translate`, `/translate/stream` | Batch & streaming translation |
| **Glossary** | `/glossary/extract`, `/glossary/extract/stream` | Term extraction |
| **Standardization** | `/standardize/analyze`, `/standardize/apply` | Consistency enforcement |
| **UCCA** | `/ucca/generate`, `/ucca/generate/stream` | Semantic graph generation |
| **Gloss** | `/gloss/generate`, `/gloss/generate/stream` | Word analysis |
| **Workflow** | `/workflow/run`, `/workflow/run/batch` | Combo-key workflows |
| **Editor** | `/editor/comment`, `/editor/comment/stream` | Grounded commentary |
| **Proxy** | `/dharmamitra/*` | Dharmamitra integration |

---

## 🔗 Links

| Resource | URL |
|----------|-----|
| **Repository** | https://github.com/OpenPecha/langraph-api |
| **OpenPecha** | https://openpecha.org |
| **LangGraph** | https://langchain-ai.github.io/langgraph/ |

---

## 📄 License

This project is licensed under the Apache 2.0 License.

---

*Built with ❤️ by [OpenPecha](https://openpecha.org)*

