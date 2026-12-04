# Architecture diagrams

Diagrams for the presentation *Lightweight Java REST APIs with Javalin and SQL vs NoSQL*.
They use [Mermaid](https://mermaid.js.org/) and render directly on GitHub.

## 1. Layers of the Javalin REST API

```mermaid
flowchart LR
    C[Client] -->|HTTP + JSON| H[Controller<br/>Javalin handlers]
    H --> S[Service<br/>business rules]
    S --> R[(TaskRepository<br/>interface)]
    R --> D[(Database)]
```

## 2. Request lifecycle in Javalin

```mermaid
flowchart LR
    Rq[Request] --> B[before handlers]
    B --> E[Endpoint handler]
    E --> A[after handlers]
    A --> Rs[Response]
    E -. throws .-> X[exception mapper]
    X --> A
```

## 3. Relational model (SQL)

```mermaid
erDiagram
    CATEGORIES ||--o{ TASKS : contains
    CATEGORIES {
        int id PK
        string name UK
    }
    TASKS {
        int id PK
        string title
        string status
        int category_id FK
    }
```

## 4. Document model (MongoDB): embedded vs referenced

```mermaid
flowchart TB
    subgraph Embedded
        T1["task document<br/>title, status<br/>category: { name }<br/>tags: [..]"]
    end
    subgraph Referenced
        T2["task document<br/>title, status<br/>categoryId"] -->|lookup| K2["category document<br/>_id, name"]
    end
```

## 5. Swappable persistence behind one interface

```mermaid
flowchart TB
    Svc[TaskService] --> Repo{{interface TaskRepository}}
    Repo --> J[JdbcTaskRepository] --> P[(PostgreSQL)]
    Repo --> M[MongoTaskRepository] --> G[(MongoDB)]
    Repo --> F[InMemoryTaskRepository<br/>tests]
```
