# Two journeys

## One question

```mermaid
sequenceDiagram
    participant V as Visitor
    participant C as Chat store
    participant G as Gemini
    V->>C: Writes a question, or adds a photo
    C->>G: The limits first, then the chat so far, then the question
    G->>C: An answer
    C->>V: The answer, typed out on the screen
    Note over V: Copy, rate, save, or ask again
```

If Gemini does not reply, the visitor sees a short apology and can send the question again.

## One comment on an article

```mermaid
flowchart LR
    A[Reader writes a comment] --> B[It is saved as pending]
    B --> C{Someone from the team reads it}
    C -->|Approved| D[It shows under the article]
    C -->|Not approved| E[Nobody else sees it]
```
