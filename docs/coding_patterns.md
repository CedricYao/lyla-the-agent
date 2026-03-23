# Coding Patterns

## Backend (Python / FastAPI / Google ADK)
- **Agent Orchestration**: The business logic is driven primarily through **`google-adk==1.1.0`** agents (`london_agent`) instead of traditional MVC service classes. Prompts and tools govern how data is fetched.
- **Tooling Isolation**: Functionality that interacts directly with databases (using **`sqlalchemy==2.0.41`**) or external sources are wrapped as specialized agent tools (e.g., `@agent_tool` decorators).
- **Telemetry-Driven Development**: Because agent workflows can be non-deterministic, the software heavily relies on **`opentelemetry-sdk==1.33.1`**. The `GoogleGenAiSdkInstrumentor` makes observability natively embedded into tool operations.

### Backend Best Practices
- **Strict Typing in Tools**: Always strongly type tool arguments so the LLM generation explicitly aligns with JSON schemas.
- **Avoid Global State**: Use dependency injection inside tools, rather than relying on global database cursor scopes.

## Frontend (Vue 3 / Vite)
- **Composition API**: Uses **`vue==3.5.13`** setup script pattern (`<script setup>`) for concise variable declarations and reactivity.
- **Tailwind Utility Classes**: Relies heavily on rapid utility styling (**`tailwindcss==4.0.0`**) to enforce design aesthetics instead of building custom CSS semantics. Bundled effectively with **`vite==5.4.0`**.
- **Component-based Architecture**: Ensures separation of concerns by pulling out specialized UIs, like `ChatInterface.vue`, away from the `App.vue` entry layer.

### Frontend Best Practices
- **Script Setup**: Default to using `<script setup>` over the traditional Options API for improved Typescript/JS integration and reduced boilerplate.
- **Atomic Components**: Build interface components neutrally so they remain completely decoupled from specific data-fetch logic unless bridging at view layers (e.g., `api.js` is kept separate).
