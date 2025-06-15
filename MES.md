Welcome to the Kenda wiki!
```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;

sequenceDiagram
    actor A as Alice
    box White Group 
    participant B as Ben
    participant J as John
    end
    A->>J: Hello John, how are you?
    J->>A: Great!
```