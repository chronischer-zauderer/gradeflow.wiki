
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