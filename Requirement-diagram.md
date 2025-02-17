```mermaid
---
title: Sequence diagram 1
---


sequenceDiagram
    Student->>+System: Request to take a test
    System->>+Student: Generate 20 question test on-demand, and deliver
    Student->>+System: Submit my answers
    System->>+Student: Return results


}
```