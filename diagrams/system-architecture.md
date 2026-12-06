
# System Architecture

This diagram presents a high-level view of Scriber 2.0 and its major application components.

```mermaid
flowchart TD
    A["User"] --> B["React Frontend"]
    B --> C["FastAPI Backend"]

    C --> D["RFP Document Processing"]

    D --> E["Requirement and Metadata Extraction"]

    E --> F["RAG Pipeline"]

    F --> G["Document Processing"]
    G --> H["Embeddings"]
    H --> I["Vector Retrieval"]

    I --> J["Relevant Company Information"]

    J --> K["Agent-Based Proposal Workflow"]

    K --> L["Requirement Analysis"]
    K --> M["Proposal Section Generation"]
    K --> N["Document Assembly"]

    O["AWS Bedrock"] --> K

    C --> P["PostgreSQL"]

    C --> Q["Supporting Services"]
    Q --> R["Redis"]
    Q --> S["Celery"]

    N --> T["Generated Proposal"]
    T --> U["Human Review"]
```

## Architecture Components

| Component | Responsibility |
|---|---|
| React Frontend | User-facing application |
| FastAPI | Backend application |
| RFP Processing | Processing proposal requirements and metadata |
| RAG Pipeline | Retrieving relevant company information |
| Embeddings | Representing document content |
| Vector Retrieval | Finding relevant document information |
| Agent-Based Workflow | Supporting proposal preparation |
| AWS Bedrock | LLM integration |
| PostgreSQL | Application database |
| Redis | Supporting application service |
| Celery | Background processing |
| Human Review | Review of generated proposal content |

Note: This is a conceptual reconstruction. It does not assert the exact production topology, database schema, vector-store implementation, or internal agent routing.
```
