
# Application Architecture

This diagram represents the main application technology layers.

```mermaid
flowchart TD
    A["User"] --> B["React + TypeScript Frontend"]

    B --> C["FastAPI Backend"]

    C --> D["AI Application Components"]

    D --> E["AWS Bedrock"]

    D --> F["LangChain / LangGraph / OpenAI Agents SDK"]

    C --> G["PostgreSQL"]

    C --> H["Redis"]

    C --> I["Celery Background Processing"]

    J["Docker"] -.-> B
    J -.-> C

    K["Vite"] -.-> B

    L["Tailwind CSS"] -.-> B
```

## Application Components

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI |
| AI Integration | AWS Bedrock |
| Agent Frameworks | LangChain, LangGraph, OpenAI Agents SDK |
| Database | PostgreSQL |
| Supporting Services | Redis, Celery |
| Containerization | Docker |

Note: The diagram shows the documented technology layers and does not claim exact service-to-service connections or deployment topology.
```
