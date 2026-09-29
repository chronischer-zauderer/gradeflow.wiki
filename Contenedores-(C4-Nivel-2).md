
Las piezas que se despliegan por separado. Cada una es un proceso independiente que corre en su propio contenedor Docker.

```mermaid
flowchart TB
    Docente(("👩‍🏫 Docente"))
    Estudiante(("🧑‍💻 Estudiante"))

    subgraph GradeFlow["📦 GradeFlow"]
        Web["Web App<br/>Next.js"]
        AppApi["app-api<br/>Spring Boot REST"]
        AppWorker["app-worker<br/>Spring Boot / Consumer"]
        Queue[("Cola de mensajes<br/>Redis/RabbitMQ")]
        DB[("Base de datos<br/>PostgreSQL")]
        SandboxRuntime["Entorno Sandbox<br/>Docker efímero"]
    end

    LLM["🌐 Proveedor LLM<br/>(API externa)"]

    Docente --> Web
    Estudiante --> Web
    Web -->|REST| AppApi
    AppApi --> DB
    AppApi -->|encola trabajo| Queue
    Queue --> AppWorker
    AppWorker --> SandboxRuntime
    AppWorker --> DB
    AppWorker -->|evalúa código| LLM

    style GradeFlow fill:#1a1b1e,stroke:#4c6ef5
```

## Contenedores

| Contenedor | Tecnología | Responsabilidad |
|---|---|---|
| **Web App** | Next.js | Interfaz para docente y estudiante |
| **app-api** | Java / Spring Boot | Expone la REST API, recibe asignaciones y entregas, encola trabajo |
| **app-worker** | Java / Spring Boot | Consume la cola, ejecuta el código en sandbox y llama al LLM |
| **Cola de mensajes** | Redis/RabbitMQ | Desacopla la API del procesamiento pesado (evita bloqueos) |
| **Base de datos** | PostgreSQL | Persiste asignaciones, entregas, resultados y reportes |
| **Entorno Sandbox** | Docker efímero | Ejecuta código no confiable, aislado y sin acceso a red |

## Por qué `app-api` y `app-worker` están separados

`app-api` nunca ejecuta código de estudiantes ni habla con el LLM — solo recibe peticiones y las encola. `app-worker` es el único que toca el sandbox y el proveedor externo. Si `app-worker` se cae o se satura en fecha de entrega, `app-api` sigue respondiendo con normalidad.

---

# Módulos (C4 Nivel 3)

Los módulos de dominio, organizados como módulos Gradle independientes dentro del backend. Cada `app-*` solo arranca y conecta los módulos que necesita; la lógica de negocio vive en los módulos.

```mermaid
flowchart TB
    subgraph AppApi["app-api"]
        direction TB
    end
    subgraph AppWorker["app-worker"]
        direction TB
    end

    Shared[shared]
    Identity[identity]
    Assignments[assignments]
    Submissions[submissions]
    Sandbox[sandbox]
    AIEval[ai-evaluation]
    Grading[grading]

    AppApi --> Identity
    AppApi --> Assignments
    AppApi --> Submissions
    AppWorker --> Sandbox
    AppWorker --> AIEval
    AppWorker --> Grading

    Identity --> Shared
    Assignments --> Shared
    Submissions --> Shared
    Sandbox --> Shared
    AIEval --> Shared
    Grading --> Shared

    style Shared fill:#868e96,color:#fff
    style AppApi fill:#1a1b1e,stroke:#4c6ef5
    style AppWorker fill:#1a1b1e,stroke:#f59f00
```

## Responsabilidad de cada módulo

| Módulo | Usado por | Responsabilidad |
|---|---|---|
| **shared** | Todos | Excepciones, configuración común, utilidades — sin lógica de negocio |
| **identity** | app-api | Autenticación y roles (docente/estudiante) |
| **assignments** | app-api | CRUD de asignaciones (enunciado, casos de prueba, rúbrica) |
| **submissions** | app-api | Recibe entregas, encola el trabajo, expone el estado |
| **sandbox** | app-worker | Ejecuta el código del estudiante en Docker, aislado y con límites de recursos |
| **ai-evaluation** | app-worker | Construye el prompt, llama al LLM y valida la salida (JSON Schema) contra la rúbrica |
| **grading** | app-worker | Combina resultado de tests + evaluación IA en el reporte final |

## Regla de dependencias

`assignments`, `submissions` e `identity` **nunca** dependen de `sandbox` ni de `ai-evaluation` — la comunicación entre `app-api` y `app-worker` pasa siempre por la cola, nunca por una llamada directa entre módulos. Esto no es solo convención: al ser módulos Gradle separados, si alguien intenta `import` uno de `sandbox` dentro de `assignments`, el build falla porque la dependencia no está declarada.