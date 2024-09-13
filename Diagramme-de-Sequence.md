[Documentation Mermaid](https://mermaid.js.org/syntax/sequenceDiagram.html)

```mermaid
sequenceDiagram
    participant C as Controlleur
    participant M as Moteur
    C->>M: Alume le moteur
    create participant D as Dolibarr
    C->>D: Test
    D-->>C: Réponse
    destroy D
    C-xD: Salut
    C->>M: Test 2
```