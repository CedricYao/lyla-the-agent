# Product Requirements Document (PRD): The London Travel Company
## 1. Product Overview
The London Travel Company is a generative AI-powered travel assistant. It acts as a specialized conversational agent ("Lyla") that helps users plan trips to London by interpreting natural language requests, autonomously extracting exact user constraints, and performing hybrid searches against a travel SQL database to return tailored itineraries and curated recommendations.
## 2. Target Audience
- **The Explorer**: Travelers looking for highly personalized trip planning beyond generic top-10 lists.
- **The Conversational User**: Users who prefer intuitive chat interfaces over traditional form-based, checkbox-heavy search engines.
- **The Specific Planner**: People wanting exact recommendations that combine abstract semantic vibes (e.g., "hidden gems", "romantic evening") with hard limits (e.g., "under 20 pounds", "wheelchair accessible").
## 3. Core Capabilities
- **Conversational Intake**: Processes open-ended natural language inputs, recognizing conversational nuances.
- **Intent Refinement & Clarification**: Proactively queries the user to extract unresolved travel parameters (e.g., duration of trip, budget limitations, group demographics) before attempting a search.
- **Hybrid Data Retrieval (Vector + SQL)**: Autonomously combines semantic vector similarity search (using Vertex AI `text-embedding-005`) with dynamic structured SQL generation (e.g., `WHERE price < 50`) to provide high-precision responses from the database.
- **Markdown Response Formatting**: Dynamically generates readable, styled rich-text structures (headers, bolding, lists) for final visual rendering in the UI.
- **Contextual Session Memory**: Maintains conversational context across a session, enabling users to iteratively dial in and refine their itinerary without needing to repeat previous context.
---
## 4. Critical User Journeys (CUJs)
### CUJ 1: Discovery through Natural Language (Semantic Search)
**Actor**: The Explorer
**Goal**: Find activities matching a specific subjective "vibe" without knowing specific attraction names or using exact keyword matches.
**Flow**:
1. The user opens the Vue 3 web application and is greeted enthusiastically by the chat interface.
2. The user inputs a vague or atmospheric request about London (e.g., *"I want to explore artsy neighborhoods in East London and hidden historical sites near the Tower."*).
3. The Root Agent understands the request's semantic intent and delegates the task to the Search Agent.
4. The Search Agent utilizes the Embedding API to convert the text into numerical vectors and executes a semantic similarity search against the database.
5. The UI renders a curated list of recommendations logically mapping to the subjective "hidden historical artsy" description.
### CUJ 2: Constraint-Based Filtering (SQL Generation)
**Actor**: The Budget or Time-Constrained Traveler
**Goal**: Ensure recommended activities fit entirely within strict parameters (e.g., price caps, duration limits, kid-friendly flags).
**Flow**:
1. The user requests activities with specific guardrails (e.g., *"Find me family-friendly museum tours under 50 pounds total for today."*).
2. The Root Agent parses the hard constraints and hands them off to the Search Agent.
3. The Search Agent utilizes its LLM SQL Generator tool to autonomously construct a hard SQL `WHERE` clause (e.g., `price < 50 AND category='museum' AND family_friendly=true`).
4. The backend executes the SQL payload against the dataset.
5. The chat UI explicitly returns only the activities that strictly adhere to the user's hard logistical constraints, validating those parameters in the chat response.
### CUJ 3: Iterative Conversation and Itinerary Refinement
**Actor**: The Detailed Planner
**Goal**: Build, adjust, and refine an itinerary organically over multiple conversational turns.
**Flow**:
1. The user asks for *"Top 3 things to do near the Thames."*
2. The system provides 3 initial results via the UI.
3. The user responds with *"Actually, replace the second one with something cheaper, and make sure it only takes 2 hours."*
4. The backend retrieves the session connection map from the SQLite database, recalling the context of the exact previous 3 items.
5. The Root Agent formulates a contextualized action plan incorporating the historical memory alongside the new constraints.
6. The system updates the conversational chat window with an intelligently refined recommendation without repeating the rejected items.
