
# RFP Analysis and Proposal Generation Workflow

This diagram illustrates the documented functional stages of the proposal-generation process.

```mermaid
flowchart TD
    A["RFP Document"] --> B["Document Processing"]

    B --> C["Requirement and Metadata Extraction"]

    C --> D["Requirement Analysis"]

    D --> E["Retrieve Relevant Company Information"]

    E --> F["RAG-Based Context Retrieval"]

    F --> G["Proposal Section Generation"]

    G --> H["Document Assembly"]

    H --> I["Generated Proposal"]

    I --> J["Human Review"]

    J --> K["Final Proposal Preparation"]
```

## Workflow Description

1. The RFP document is processed.
2. Relevant requirements and metadata are identified.
3. Requirements are analyzed.
4. Relevant company information is retrieved.
5. Retrieved context supports proposal section generation.
6. Generated sections are assembled into a proposal document.
7. Human review is performed before submission.

Note: The diagram represents the documented functional workflow, not a verified sequence of individual agent invocations.
```
