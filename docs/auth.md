# Authentication & Authorization

## Cloud Application Credentials
- **Local Development environment**: Leverages an explicit `.key.json` file securely downloaded from GCP. This acts as the `GOOGLE_APPLICATION_CREDENTIALS` bridging the local environment to the assigned service account via **`google-auth==2.40.2`**.
- **Production (Cloud Run)**: Relies on native Google Cloud environment-based service roles attached to the compute element for password-less, secure authentication back to Google Generative AI and logging utilities.

## Best Practice Conventions
- **Application Default Credentials (ADC)**: The best practice strictly limits the downloading of raw Service Account keys manually. Instead, leverage gcloud CLI auth plugins `gcloud auth application-default login` for local execution or metadata servers on Cloud Run.
- **IAM Principle of Least Privilege**: The service accounts (such as those interacting with Vertex API and Trace) are scoped specifically using IAM constraints `roles/aiplatform.user` and `roles/telemetry.writer`.

## Application User Authentication
- Currently, **there is no direct user-facing authentication constraint** implemented inside the travel application (e.g., OAuth overlays or JWT bearer tokens).
- Client session persistence currently depends on backend connection mapping stored in a localized `sessions.db` rather than an explicit user-login workflow.
