# GEMINI Context: The London Travel Company

This application is a generative AI-powered travel assistant structured as a Vue 3 frontend and a FastAPI backend powered by the Google Agent Development Kit (ADK). Its purpose is to provide tailored travel information for London using a hierarchical agent pattern.

## Major Architectural Patterns
- **Frontend-Backend separation**: A modern Vue 3 SPA frontend that calls a Python backend using HTTP REST/FastAPI.
- **Hierarchical Agents**: A "root agent" ("Lyla") that orchestrates and delegates tasks to specialized sub-agents (e.g., the "Search Agent").
- **Hybrid Search**: The backend uses an LLM-powered SQL Generator for filtering structured constraints (price, duration) and combines it with the Text Embedding 005 model for semantic vector search over activities.
- **Observability**: OpenTelemetry is instrumented natively through all backend components, actively pushing generative AI metric traces and logging to Google Cloud Operations.

## Directory Layout
- `agents/`: Python-based FastAPI backend and ADK agent logic, containing all routing, prompts, tools, and sub-agents.
- `frontend/`: Vue 3, Vite, and Tailwind CSS frontend application.
- `data_london/`: Includes the SQLite database initialized with vector data and mock travel activities.
- `deploy/`: Terraform configurations for deploying the application to multiple Google Cloud environments (e.g., Qwiklabs serverless deployment or CI/CD central artifact registry).
- `agy/`: Architecture specifications, task lists, and this documentation describing the generative AI process and design.

## External Dependencies
- **Cloud Infrastructure (GCP)**: Cloud Run, Artifact Registry, App Hub, Cloud Logging, Cloud Trace, and Vertex AI.
- **Python**: FastAPI, Uvicorn, SQLAlchemy, Google Generative AI SDK, OpenTelemetry.
- **Node.js**: Vue 3, Vite build tool, Tailwind CSS ecosystem.
- **Database**: SQLite (local development) and PostgreSQL with pgvector (production deployments).

## Manual Verfication
You will boot the full application stack in background shell processes
We will use the browser subagent to navigate to the frontend running on localhost and execute any defined Critical User Journeys (CUJs).
The browser agent will capture the interactions and we will verify the chat responses correspond correctly to any logic.


## Skills Required

To successfully rebuild and maintain this project, an engineer (or group of developers) will require proficiency across several domains and technologies:

### 1. Programming Languages
- **Python (3.10+)**: Core orchestration, backend web serving, scripting, and data manipulation.
- **JavaScript / Node.js**: Front-end logic, asynchronous HTTP integration, DOM reactive modeling.
- **SQL**: Database querying, defining table schemas, writing `WHERE` constraint logic algorithms for PostgreSQL/SQLite.

### 2. Cloud & Artificial Intelligence (Vertex AI / Gemini)
- **Google GenAI SDK**: Direct manipulation of Gemini Large Language Models and generating text embeddings.
- **Google Agent Development Kit (ADK)**: Building hierarchical agents, defining prompt constraints, formatting tool definitions, and managing multi-agent interaction flow.
- **RAG & Hybrid Search Methodology**: Understanding the math and theory behind combining vector similarity algorithms with standard relational SQL lookups.

### 3. Backend & Core Frameworks
- **FastAPI**: Knowledge of asynchronous path operators, dependency injection, and Pydantic validation.
- **OpenTelemetry Tracking**: Instrumenting spans, adding metrics, and natively tracing complex AI tool loops.

### 4. Frontend Ecosystem
- **Vue 3**: Composition API, refs, dynamic rendering lifecycles, and component-based structure.
- **Vite & Tailwind CSS**: Bundling optimizations and utility-first styling methodologies to create aesthetic user flows.

### 5. DevOps & Infrastructure as Code
- **Docker & Docker Compose**: Multi-container declarative orchestration and image compilation.
- **Google Cloud Platform (GCP)**: Cloud Run for scaling stateless, event-driven containers, Cloud Trace/Logging for monitoring, Artifact Registry for storage, Identity and Access Management (roles and Workload Identity), App Hub for enterprise classification.
- **Terraform (HCL)**: Writing immutable, version-controlled scripts to provision the specified GCP architectural resources.