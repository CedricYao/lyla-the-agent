# Cloud Architecture Diagram

The application is deployed to Google Cloud Platform utilizing serverless functions, centralized artifact management, and comprehensive observability tracking. 

## Cloud Infrastructure Diagram

```mermaid
graph TD
    Client([Internet / User]) --> LB[Cloud Load Balancing]
    
    subgraph "Google Cloud Project (App Runtime)"
        LB --> CR[Cloud Run Service: Backend API]
        CR --> VAI[Vertex AI Endpoint]
        
        subgraph "Managed Services"
            VAI_LLM(Gemini Multi-Modal API)
            VAI_Emb(Text Embedding API)
            VAI --> VAI_LLM
            VAI --> VAI_Emb
        end
        
        CR --> CSQL[(Cloud SQL - PostgreSQL)]
        
        subgraph "Observability Suite"
            CR -.-> CT[Cloud Trace]
            CR -.-> CL[Cloud Logging]
            CR -.-> CM[Cloud Monitoring]
        end
        
        CR -.-> AH[App Hub Registration]
    end
    
    subgraph "CI/CD & Artifact Project"
        GitHub[Source Code / GitHub CI] --> CB[Cloud Build]
        CB --> AR[Artifact Registry: Docker Images]
        AR -.-> CR
    end
```

## Infrastructure Components (Terraform provisioned):
1. **Cloud Run**: Serverless compute hosting the Dockerized FastAPI application.
2. **Artifact Registry**: Immutably stores application Docker images.
3. **Cloud Build**: Automates Docker builds triggered from CI pipelines.
4. **App Hub**: Service registry that registers Cloud Run instances for application-level discovery.
5. **Observability components**: Cloud Logging, Monitoring, and Trace receive OpenTelemetry metrics directly from the application runtime.
6. **IAM Service Accounts**: Strict role assignments mapping `roles/aiplatform.user`, `roles/telemetry.writer`, and database connector permissions.
