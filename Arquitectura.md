### Decisión base: monolito modular + worker

No se usan microservicios. Se construye un **monolito modular** en Spring Boot que se despliega como **dos procesos** desde el mismo código:

- **app-api**: expone HTTP (REST).
- **app-worker**: consume la cola y ejecuta el pipeline de evaluación.

Así el worker escala de forma independiente ante los picos de la fecha límite, sin la complejidad operativa de microservicios.

### Principio de diseño

La IA **complementa, no reemplaza**. La aprobación funcional la determina la ejecución real en el sandbox. La IA aporta la evaluación cualitativa de la rúbrica y las anotaciones, y cada anotación se valida contra el archivo original antes de guardarse.

### Estructura del monorepo

```text
autograder/
├── apps/
│   └── web/                      # Next.js
├── backend/                      # Gradle multi-módulo (Java 21 + Spring Boot 3.x)
│   ├── shared-kernel/
│   ├── identity/
│   ├── assignments/
│   ├── submissions/
│   ├── sandbox-execution/
│   ├── ai-evaluation/
│   ├── grading/
│   ├── plagiarism/
│   ├── evaluation-orchestrator/
│   ├── app-api/                  # Spring Boot app #1 (HTTP)
│   └── app-worker/               # Spring Boot app #2 (consumidor de colas)
├── packages/
│   ├── api-contract/             # openapi.yaml (fuente de verdad del contrato)
│   └── api-client/               # cliente TS generado desde OpenAPI
├── infra/
│   ├── docker-compose.yml
│   ├── sandbox-image/            # Dockerfiles de runners por lenguaje
│   └── ci/                       # pipelines
└── docs/                         # ADRs, diagramas C4
```

**Herramientas del monorepo:** Gradle (backend), pnpm workspaces (JS, opcionalmente Turborepo) y un único repositorio Git.

### Diagrama de arquitectura (vista de contenedores)

```mermaid
flowchart LR
    U["Docente / Estudiante"]

    subgraph Frontend
        WEB["web<br/>Next.js"]
    end

    subgraph Backend["Backend (mismo código, dos procesos)"]
        API["api<br/>Spring Boot"]
        WK["worker<br/>Spring Boot"]
    end

    subgraph Datos
        PG[("PostgreSQL")]
        S3[("Object Storage<br/>MinIO / S3")]
        RD[("Redis<br/>caché y rate limit")]
    end

    MQ{{"RabbitMQ<br/>cola + DLQ"}}
    SB["Sandbox runners<br/>Docker efímero"]
    LLM["LLM provider<br/>(externo)"]

    U --> WEB
    WEB -->|"REST + JWT"| API
    API --> PG
    API --> S3
    API -->|"SubmissionReceived"| MQ
    MQ --> WK
    WK --> PG
    WK --> S3
    WK --> RD
    WK -->|"docker-java"| SB
    WK -->|"HTTPS"| LLM
```

### Flujo de una entrega

```mermaid
sequenceDiagram
    autonumber
    actor E as Estudiante
    participant W as web (Next.js)
    participant A as api
    participant Q as RabbitMQ
    participant K as worker
    participant S as Sandbox
    participant L as LLM
    participant D as PostgreSQL

    E->>W: Sube código o repo Git
    W->>A: POST /submissions
    A->>D: Guarda entrega (QUEUED)
    A->>Q: Publica SubmissionReceived
    A-->>W: 202 Accepted
    Q->>K: Entrega mensaje
    K->>D: Estado RUNNING
    K->>S: ExecutionRequest (código, límites)
    S-->>K: ExecutionResult (tests, tiempo)
    K->>L: Prompt + JSON Schema
    L-->>K: Rúbrica + anotaciones
    K->>K: Valida línea, archivo y fragmento
    K->>K: Calcula nota final
    K->>D: Guarda reporte (GRADED)
    W->>A: GET /submissions/{id} (polling o SSE)
    A-->>W: Reporte con anotaciones
```

### Estados de una entrega

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> RUNNING: worker toma el mensaje
    RUNNING --> GRADED: pipeline completo
    RUNNING --> RETRYING: fallo transitorio
    RETRYING --> RUNNING: reintento
    RETRYING --> FAILED: reintentos agotados (DLQ)
    RUNNING --> FAILED: error no recuperable
    GRADED --> [*]
    FAILED --> [*]
```

---


## Toda esta arquitectura fue basada en el siguiente esquema definido por el Equipo
---
![Base Arquitectura](https://raw.githubusercontent.com/chronischer-zauderer/gradeflow/main/img/ARQUI.png)