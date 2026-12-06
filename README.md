# 👋 Welcome to dev-agentic-ai

Hands-on examples for building **AI agents** with Python, LangChain and LangGraph, along with backend services in **FastAPI** and **Spring Boot**.

Each project is small and works on its own, so you can clone it, run it and see how it works. They are meant for learning and for use as starting templates.

---

## 📦 Repositories

| Repository | Language | What's inside |
|---|---|---|
| [**agentic-ai-example**](https://github.com/dev-agentic-ai/agentic-ai-example) | Python | Agent patterns (tool-calling loop, reflection, reflexion), a CI triage agent, a FastAPI CRUD service and Python basics |
| [**student-app**](https://github.com/dev-agentic-ai/student-app) | Java | Spring Boot REST API for managing students, with JPA, H2 and Swagger UI |

---

## 🤖 agentic-ai-example

The projects build on each other, from Python basics up to a multi-tool agent:

| Project | Pattern | Highlights |
|---|---|---|
| `python-basic/` | Python fundamentals | Loops, conditionals, lists, dictionaries, functions, classes, exception handling, file handling |
| `agent-loop/` | Tool-calling agent loop | LangChain tool calling with Gemini / OpenAI, traced with LangSmith |
| `reflaction-agent/` | Reflection | A LangGraph loop where one chain generates a draft and another critiques it |
| `reflexion-agent/` | Reflexion | Draft → research with Tavily search → revise, built as a LangGraph state machine |
| `ci-triage-agent/` | Multi-tool ReAct agent | A LangGraph agent that looks into CI failures with **Jenkins**, **GitHub** and **email** tools; includes unit and integration tests |
| `fastapi-example/` | REST API | FastAPI + SQLModel CRUD for `/items`, with pytest tests |

**Stack:** Python 3.12+ · [uv](https://github.com/astral-sh/uv) · LangChain · LangGraph · Google Gemini · OpenAI · Tavily · FastAPI · SQLModel

```bash
git clone https://github.com/dev-agentic-ai/agentic-ai-example.git
cd agentic-ai-example/<project>
cp .env.example .env     # if present: add your API keys
uv sync
uv run python main.py    # or the entry point named in the project
```

---

## 🎓 student-app

A layered Spring Boot service (Controller → Service → DAO → Entity) that exposes `/student` endpoints for listing, fetching and creating students.

**Stack:** Java 21 · Spring Boot 4 · Spring Data JPA · H2 · Lombok · springdoc OpenAPI

```bash
git clone https://github.com/dev-agentic-ai/student-app.git
cd student-app
./mvnw spring-boot:run
```

Once it's running, open Swagger UI at `http://localhost:8080/swagger-ui.html` to try the API. Data is kept in an in-memory H2 database.

---

## 🧠 Topics covered

`agentic-ai` · `langchain` · `langgraph` · `llm-agents` · `tool-calling` · `reflection` · `reflexion` · `gemini` · `fastapi` · `spring-boot` · `rest-api`

## 🤝 Contributing

Issues and pull requests are welcome. If you add a new agent pattern, put it in its own folder with a `pyproject.toml` and a short README.

---

⭐ If these examples help you, please star the repo!
