# API Conventions

## Core API Design
- **REST-like Architecture**: Built using **`fastapi==0.115.12`**.
- **Data Validation & Serialization**: Uses **`pydantic==2.11.5`** to enforce strongly typed request/response schemas.
- **Asynchronous Operations**: Uses `async` and `await` keywords so that external LLM queries running on Vertex AI do not block the **`uvicorn==0.34.2`** workers. 

## Communication Structure
- The API primarily consumes conversational context directly from the frontend interface and feeds the current turn to the root ADK agent.
- Reponses are dispatched seamlessly; however, structured formats (like Markdown) are returned directly for visual rendering within the client application.

## Best Practice Conventions
- **Dependency Injection**: Best practice is to use FastAPI's `Depends` for providing database sessions or initialized agent instances into routes.
- **Type Hinking**: Always use strict Python type hints (e.g., `dict`, `list`, `str`) for automatic Pydantic validation and interactive API documentation generation (Swagger/OpenAPI).
- **Graceful Error Handling**: Use FastAPI's `HTTPException` to catch and return standardized semantic HTTP status codes.

## Endpoints
- **Agent Processing Routes**: Default routes typically configured through Google ADK for executing the chat cycle with the agent.
- **Health Checks**: A simple `/health` route is mandated by the Cloud Run environment and Docker Compose to assess readiness and liveness without querying the language models.
