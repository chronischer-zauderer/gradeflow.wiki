# Walking skeleton

Es la versión más delgada posible que atraviesa **todas las capas de la arquitectura de extremo a extremo**. Objetivo: validar la integración (web, api, cola, worker, sandbox, base de datos) antes de construir funcionalidad.

### Alcance

| Componente | En el skeleton | Se difiere |
|---|---|---|
| web | Login mínimo, formulario de subida, pantalla de estado y reporte | Editor Monaco, UI docente completa |
| api | `POST /submissions` (202), `GET /submissions/{id}`, `GET /report`, JWT básico | CRUD completo de cursos y rúbricas |
| broker | RabbitMQ real con una cola y DLQ | Reintentos con backoff |
| worker | Consume, orquesta, actualiza estados | Idempotencia avanzada |
| sandbox | **Real**: un contenedor Docker efímero, sin red, con timeout, un solo lenguaje (Python) | Otros lenguajes, gVisor |
| ai-evaluation | **Stub**: puerto con implementación que devuelve un JSON fijo válido | Cliente LLM real, prompts few-shot |
| grading | Nota = % de tests aprobados | Ponderación con rúbrica |
| datos | Postgres + Flyway con 3 tablas: `assignment`, `submission`, `report` | Multi-tenant, plagio |
| assignment | **Una asignación sembrada** con 2 casos de prueba fijos | Creación desde la UI |

### Flujo del skeleton

```mermaid
sequenceDiagram
    autonumber
    actor U as Estudiante
    participant W as web
    participant A as api
    participant Q as RabbitMQ
    participant K as worker
    participant S as Sandbox (Docker)
    participant AI as AI stub
    participant D as PostgreSQL

    U->>W: Sube main.py
    W->>A: POST /submissions
    A->>D: INSERT submission (QUEUED)
    A->>Q: SubmissionReceived
    A-->>W: 202 {submissionId}
    Q->>K: mensaje
    K->>D: RUNNING
    K->>S: ejecuta 2 tests (sin red, timeout)
    S-->>K: ExecutionResult
    K->>AI: evalúa (stub)
    AI-->>K: JSON fijo
    K->>D: INSERT report, GRADED
    W->>A: GET /submissions/{id}/report
    A-->>W: reporte
```

### Estructura mínima del repositorio

```text
autograder/
├── apps/web/                    # 3 pantallas: login, subir, reporte
├── backend/
│   ├── shared-kernel/
│   ├── submissions/
│   ├── sandbox-execution/
│   ├── ai-evaluation/           # solo el puerto + StubAiEvaluator
│   ├── grading/
│   ├── evaluation-orchestrator/
│   ├── app-api/
│   └── app-worker/
├── packages/api-contract/       # openapi.yaml con los 3 endpoints
├── infra/
│   ├── docker-compose.yml       # postgres + rabbitmq
│   └── sandbox-image/python/
└── .github/workflows/ci.yml     # build + tests + ArchUnit
```

### Pasos de construcción

1. Monorepo, Gradle multi-módulo, `docker-compose` con Postgres y RabbitMQ, y CI que compile y corra ArchUnit.
2. Migración Flyway con las tablas base y la asignación sembrada.
3. `app-api`: endpoint de subida que persiste, publica el mensaje y responde `202`.
4. `app-worker`: consumidor que cambia estados y persiste un reporte simple.
5. `sandbox-execution`: ejecución real de un contenedor Python efímero con límites.
6. Conectar `grading` y el `StubAiEvaluator`.
7. Generar `api-client` desde OpenAPI y armar las 3 pantallas de Next.
8. Prueba end-to-end automatizada (Testcontainers).

### Definición de terminado

- `docker compose up` levanta la infraestructura y ambos procesos arrancan.
- Subir un `main.py` correcto devuelve `202` y el estado pasa `QUEUED → RUNNING → GRADED`.
- El reporte muestra tests aprobados y la anotación del stub.
- Un `main.py` con `while True: pass` termina por timeout y queda registrado sin afectar al worker.
- El CI está en verde, incluida la verificación de dependencias entre módulos.

### Qué valida este skeleton

| Riesgo | Se valida con |
|---|---|
| Sandbox y aislamiento | Ejecución real con timeout y sin red |
| Pipeline asíncrono | Flujo `202` → cola → worker → estado |
| Contrato front/back | Cliente TS generado desde OpenAPI |
| Límites entre módulos | ArchUnit en CI |

Con el skeleton funcionando, cada sprint posterior reemplaza un stub o amplía un módulo sin rediseñar la arquitectura.