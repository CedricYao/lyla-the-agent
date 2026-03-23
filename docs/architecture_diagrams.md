# Architecture Diagrams

## 1. Core System Architecture

This diagram illustrates the hierarchical agent pattern and system data flow:

```mermaid
graph TD
    User([User]) <--> Frontend[Vue 3 Frontend]
    Frontend <--> API["FastAPI Backend (Google ADK)"]
    
    subgraph "Vertex AI"
        LLM[Gemini Models]
        Embed[Text Embedding 005]
    end

    subgraph "Hierarchical Agents"
        API <--> RootAgent["Root Agent (Lyla)"]
        RootAgent <--> SearchAgent["Search Agent (Sub-Agent)"]
    end
    
    RootAgent --> LLM
    SearchAgent --> LLM
    SearchAgent --> Embed

    subgraph "Data & Tools"
        SearchAgent --> SQL[SQL Generator]
        SearchAgent --> Vector[Embedding API]
        SQL --> DB[(Database: SQLite / PostgreSQL)]
        Vector --> DB
    end
    
    subgraph "Observability"
        API -.-> OTel[OpenTelemetry Exporter]
        RootAgent -.-> OTel
        SearchAgent -.-> OTel
        OTel -.-> GCP[Google Cloud Observability]
    end
```

## 2. Interaction Flow Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant F as Vue Frontend
    participant API as FastAPI Backend
    participant R as Root Agent (Lyla)
    participant S as Search Agent
    participant DB as SQLite/PostgreSQL
    
    U->>F: "Find me cheap museum tours"
    F->>API: POST /chat {"message": "..."}
    API->>R: Process User Intent
    R->>R: Evaluates constraints via LLM
    R->>S: call_db_agent(query attributes)
    S->>S: Embed query semantics
    S->>S: Generate strict SQL filters
    S->>DB: Execute combined Query (SQL + Vector)
    DB-->>S: Return activities details
    S-->>R: Search Results Context
    R->>R: Format conversational response
    R-->>API: LLM Response String
    API-->>F: API JSON Response
    F-->>U: Synthesized travel recommendation
```

## 3. Testing Architecture (Zero-Mock Strategy)

The factory strictly prohibits mocking of the database or language models inside test environments to validate exact model responses and parsing logic.

```mermaid
graph TD
    subgraph "CI Build & Integration Runner"
        TestEnv[Test Suite Framework]
        
        TestEnv -->|Spec-Driven Acceptance| E2E[Playwright / E2E Tests]
        TestEnv -->|Backend Full Integration| API_Test[FastAPI TestClient]
        
        E2E -->|Simulates User| API_Test
    end
    
    subgraph "Ephemeral Local Infrastructure (No Mocks)"
        API_Test --> App["Local FastAPI Runtime"]
        App -.->|Genuine DB Driver Call| RealDB[(Ephemeral SQLite/Postgres Seeded Data)]
        App -.->|Genuine Network Call| RealLLM["Actual Vertex AI LLM Engine"]
    end
```
