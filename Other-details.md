## Architecture
MVVM architecture. 

```mermaid
---
title: MVVM Flow 
---

flowchart LR

    REPO[Repository]
    REPLRDS[RemoteDataSource]
    VIEWMODEL[ViewModel]
    VIEW[View]
    
    REPLRDS --> REPO --> VIEWMODEL --> VIEW
```