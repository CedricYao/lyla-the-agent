# Testing Strategy

## Current State
- The application currently prioritizes **End-to-End Visual QA** and manual inference verification.
- There are no embedded automated testing frameworks (such as `pytest` or `Jest/Vitest`) natively running inside the core continuous integration scripts for isolated unit checking.

## Recommended Future State
- **Backend Testing**: Add **`pytest==8.0.0`** and **`pytest-asyncio`** mock testing capabilities around the `GoogleGenAiSdkInstrumentor` and sub-agent `@agent_tool` responses to independently test that SQL Generation outputs expected parameters without running up external Vertex AI inference costs.
- **Frontend Testing**: Embed Vue Test Utils with **`vitest`** to quickly test reactive updates in component structures.
- **End-to-end Integration**: Adopt **`cypress`** or **`playwright`** specifically handling the conversational flow between making an API call and reviewing the dynamically generated markdown from the frontend UI.

## Testing Best Practices
- **Arrange-Act-Assert**: Structure all unit tests into setup, execution, and verification steps clearly.
- **Mock External Boundaries**: When testing AI applications, the LLM itself should be stubbed out during CI/CD to prevent flakey prompt variances and cut overhead cost. Only test actual LLM responses via a dedicated staging/end-to-end pipeline.
- **Visual Regression Tests**: Since the frontend depends heavily on Tailwind utility classes, snapshot testing provides high-confidence assurance that design changes do not unwittingly break adjacent layouts.
