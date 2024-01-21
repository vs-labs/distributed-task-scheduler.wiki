# High-level system architecture overview

```mermaid
graph LR
    A{DTS} -- Job Delegation --> B[Worker]
    A{DTS} -- Job Delegation --> C[Worker]
    A{DTS} -- Job Delegation --> D[Worker]
    E((Job Sources)) -- jobs --> A