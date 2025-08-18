---
layout: default
title: Login Flow
---

# Login

```mermaid
sequenceDiagram
    participant Client
    participant Login

    Client->>Login: VLP Request
    Login-->>Client: VLP Response (fail if reason)
    Client->>Login: CS Request
    Login-->>Welcome: SCS Request (fail if reason)
    Login-->>Welcome: SCS Request (fail if reason)
    Welcome-->>Frontend: SCS Request (fail if reason)
    Frontend->>Login: SCS Request
```