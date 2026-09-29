## 1. Decisiones arquitectónicas (ADR resumidas)

| ADR | Decisión | Motivo | Alternativa descartada |
|---|---|---|---|
| 001 | Monolito modular + worker (dos procesos, un código) | Escala el pico de entregas sin costo operativo de microservicios | Microservicios |
| 002 | Monorepo (Gradle + pnpm) | Un solo PR cambia backend, contrato y frontend | Un repo por app |
| 003 | Procesamiento asíncrono con RabbitMQ (Spring AMQP) | Absorbe picos de la fecha límite, reintentos y DLQ | Procesar dentro del request; Redis + Celery |
| 004 | Sandbox con Docker efímero (sin red, límites, timeout) | Aísla código no confiable | Ejecutar en el proceso del worker |
| 005 | La IA no decide aprobación; solo rúbrica y anotaciones | Evita alucinaciones sobre lo funcional | IA como juez único |
| 006 | Salida de IA con JSON Schema + validación de línea/archivo/fragmento | Formato determinista y anotaciones verificables | Texto libre |
| 007 | Contrato OpenAPI como fuente de verdad; cliente TS generado | Front y back siempre sincronizados | Tipos escritos a mano |
| 008 | JPA + Flyway (jOOQ solo si hace falta) | Estándar de Spring, migraciones versionadas | Solo SQL nativo |
| 009 | Límites entre módulos verificados con Spring Modulith / ArchUnit | El build falla si se rompe la arquitectura | Convención informal |
| 010 | Hexagonal ligera: dominio sin Spring ni JPA | Dominio testeable y desacoplado | Anotaciones JPA en el dominio |

### Gráfico de decisiones

```mermaid
flowchart LR
    subgraph Estilo
        A1["ADR-001<br/>Monolito modular"]
        A2["ADR-002<br/>Monorepo"]
        A9["ADR-009/010<br/>Límites verificados<br/>Hexagonal"]
    end

    subgraph Ejecucion["Ejecución y pipeline"]
        A3["ADR-003<br/>RabbitMQ asíncrono"]
        A4["ADR-004<br/>Sandbox Docker"]
    end

    subgraph IA
        A5["ADR-005<br/>IA no decide aprobación"]
        A6["ADR-006<br/>JSON Schema + validación"]
    end

    subgraph Integracion["Integración y datos"]
        A7["ADR-007<br/>OpenAPI como contrato"]
        A8["ADR-008<br/>JPA + Flyway"]
    end

    A1 --> A3
    A1 --> A9
    A2 --> A7
    A3 --> A4
    A4 -->|"resultado real"| A5
    A5 --> A6
    A1 --> A8
```

### Riesgo → decisión que lo cubre

| Riesgo | ADR |
|---|---|
| Código malicioso | 004 |
| Alucinaciones o formato variable de la IA | 005, 006 |
| Colapso en la fecha límite y rate limits | 003 |
| Comentarios mal mapeados a líneas | 006 |
| Desincronización front/back | 007 |
| Erosión de la arquitectura | 009 |

---

## 2. Contrato de operaciones

Base: `/api/v1`. Auth con JWT (`Authorization: Bearer <token>`). Roles: `ADMIN`, `TEACHER`, `STUDENT`. El contrato vive en `packages/api-contract/openapi.yaml`.

### 2.1 API REST

| Método | Ruta | Rol | Descripción | Respuesta |
|---|---|---|---|---|
| POST | `/auth/login` | público | Autenticación | `200` `{accessToken, expiresIn}` |
| GET | `/me` | todos | Usuario actual | `200` |
| POST | `/courses` | TEACHER | Crea curso | `201` |
| GET | `/courses` | todos | Lista cursos | `200` |
| POST | `/courses/{courseId}/assignments` | TEACHER | Crea asignación (enunciado, lenguaje, límites) | `201` |
| GET | `/assignments/{id}` | todos | Detalle de asignación | `200` |
| PUT | `/assignments/{id}/test-cases` | TEACHER | Define casos de prueba | `200` |
| PUT | `/assignments/{id}/rubric` | TEACHER | Define rúbrica y pesos | `200` |
| POST | `/assignments/{id}/submissions` | STUDENT | Sube archivos (multipart) o `{repoUrl, ref}` | **`202 Accepted`** `{submissionId, status}` |
| GET | `/submissions/{id}` | STUDENT/TEACHER | Estado de la entrega | `200` `{status}` |
| GET | `/submissions/{id}/report` | STUDENT/TEACHER | Reporte final | `200` / `409` si aún no está `GRADED` |
| GET | `/assignments/{id}/submissions` | TEACHER | Entregas del grupo | `200` (paginado) |
| GET | `/assignments/{id}/plagiarism` | TEACHER | Similitudes detectadas (fase posterior) | `200` |

**Convenciones**

- `POST .../submissions` acepta el header `Idempotency-Key` para evitar duplicados por reintentos del cliente.
- Errores con formato `application/problem+json` (RFC 7807).
- Códigos: `400` validación, `401/403` auth, `404`, `409` estado inválido, `413` archivo muy grande, `429` límite de tasa.

**Ejemplo: crear entrega**

```http
POST /api/v1/assignments/a1/submissions
Content-Type: multipart/form-data
Idempotency-Key: 6f1c...

files[]=main.py
```

```json
HTTP/1.1 202 Accepted
{ "submissionId": "s-123", "status": "QUEUED" }
```

**Ejemplo: reporte**

```json
{
  "submissionId": "s-123",
  "status": "GRADED",
  "finalScore": 4.2,
  "tests": { "passed": 8, "total": 10, "durationMs": 1830 },
  "rubric": [
    { "criterion": "Manejo de excepciones", "score": 4, "max": 5, "comment": "..." }
  ],
  "annotations": [
    {
      "file": "main.py",
      "line": 14,
      "category": "LOGIC_ERROR",
      "snippet": "for i in range(n+1):",
      "suggestion": "El rango excede el índice; usa range(n)."
    }
  ]
}
```

### 2.2 Estados de la entrega

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> RUNNING
    RUNNING --> GRADED
    RUNNING --> RETRYING: fallo transitorio
    RETRYING --> RUNNING
    RETRYING --> FAILED: agotó reintentos (DLQ)
    RUNNING --> FAILED
    GRADED --> [*]
    FAILED --> [*]
```

### 2.3 Contratos internos (eventos y puertos)

| Contrato | Tipo | Productor → Consumidor | Contenido |
|---|---|---|---|
| `SubmissionReceived` | Evento / mensaje RabbitMQ | submissions → orchestrator | `submissionId`, `assignmentId`, `storageKey`, `language` |
| `ExecutionRequest` | Puerto | orchestrator → sandbox-execution | `image`, `sourceRef`, `testCases`, `limits {cpu, memMb, timeoutSec}` |
| `ExecutionResult` | Puerto | sandbox-execution → orchestrator | `exitCode`, `stdout`, `stderr`, `testsPassed`, `testsTotal`, `durationMs`, `timedOut` |
| `AiEvaluationRequest` | Puerto | orchestrator → ai-evaluation | código normalizado, enunciado, rúbrica |
| `AiEvaluationResult` | Puerto | ai-evaluation → orchestrator | `rubricScores[]`, `annotations[]` (ya validadas) |
| `GradeCalculated` | Evento | grading → orchestrator | `finalScore`, desglose |

**Colas:** `submissions.evaluate` (principal), `submissions.evaluate.retry` (con TTL) y `submissions.evaluate.dlq`.

**JSON Schema de la salida de IA (resumen)**

```json
{
  "rubricScores": [
    { "criterion": "string", "score": "number", "max": "number", "comment": "string" }
  ],
  "annotations": [
    {
      "file": "string",
      "line": "integer",
      "category": "PERFORMANCE | STYLE | LOGIC_ERROR | SECURITY",
      "snippet": "string",
      "suggestion": "string"
    }
  ]
}
```

Una anotación se descarta si `file`, `line` y `snippet` no coinciden con el archivo original.

---