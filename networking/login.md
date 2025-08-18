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
    Login-->>Client: VLP Response
    Client->>Login: SCS Request
    Login-->>Client: CS Response
```

Packet Links
- [VLP](packet.md#vlp)
- [SCS](packet.md#scs)
- [CS](packet.md#cs)