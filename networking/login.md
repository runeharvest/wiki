---
layout: default
title: Login Flow
---

# Login

```mermaid
sequenceDiagram
    participant Client
    participant Login

    Client->>Login: VCS Request
    Login-->>Client: VCS Response
    Client->>Login: CSD Request
```