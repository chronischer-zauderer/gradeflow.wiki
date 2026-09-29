# Módulos (C4 Nivel 3)
 
Los módulos de dominio, organizados como módulos Gradle independientes dentro del backend. Cada `app-*` solo arranca y conecta los módulos que necesita; la lógica de negocio vive en los módulos, no en las apps.
 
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
 
---
 
## Responsabilidad de cada módulo
 
| Módulo | Usado por | Responsabilidad | Datos que posee |
|---|---|---|---|
| **shared** | Todos | Excepciones, configuración común, utilidades — sin lógica de negocio | Ninguno (sin estado propio) |
| **identity** | app-api | Autenticación y roles (docente/estudiante) | Usuarios, credenciales, roles |
| **assignments** | app-api | CRUD de asignaciones (enunciado, casos de prueba, rúbrica) | Assignment, TestCase, Rubric |
| **submissions** | app-api | Recibe entregas, encola el trabajo, expone el estado | Submission, SubmissionStatus |
| **sandbox** | app-worker | Ejecuta el código del estudiante en Docker, aislado y con límites de recursos | ExecutionResult (stdout/stderr, exit code) |
| **ai-evaluation** | app-worker | Construye el prompt, llama al LLM y valida la salida (JSON Schema) contra la rúbrica | Evaluation (puntajes por criterio, comentarios) |
| **grading** | app-worker | Combina resultado de tests + evaluación IA en el reporte final | Report, Annotation |
 
> **Regla de propiedad de datos:** cada módulo es dueño exclusivo de sus tablas. Si `grading` necesita datos de `submissions`, los consulta a través de un método público del módulo, nunca haciendo un JOIN directo a su tabla.
 
---
 
## Estructura interna de un módulo típico
 
La mayoría de los módulos usa capas simples (Controller/Consumer → Service → Repository), sin hexagonal completo:
 
```
assignments/
├── controller/
│   └── AssignmentController.java
├── service/
│   └── AssignmentService.java
├── repository/
│   └── AssignmentRepository.java
└── model/
    ├── Assignment.java
    ├── TestCase.java
    └── Rubric.java
```
 
**Excepción — `sandbox` y `ai-evaluation`:** son los únicos módulos que hablan con algo externo que podría cambiar (Docker → otro runtime; OpenAI → otro LLM). Ahí sí se abstrae con una interfaz mínima:
 
```
sandbox/
├── SandboxExecutor.java
├── DockerSandboxExecutor.java
└── service/
    └── RunSubmissionService.java
```
 
---
 
## Cómo se comunican los módulos
 
| Origen → Destino | Mecanismo | Ejemplo |
|---|---|---|
| Dentro de la misma app (`assignments` ↔ `submissions`) | Llamada directa a un método público del Service | `submissionService.create()` valida el `assignmentId` llamando a `assignmentService.exists()` |
| Entre `app-api` y `app-worker` | Mensaje en la cola, nunca llamada directa | `submissions` publica un evento; `sandbox` lo consume |
| `sandbox` → `ai-evaluation` (dentro de `app-worker`) | Llamada directa, secuencial | Al terminar los tests, se invoca la evaluación IA con el mismo `submissionId` |
| `ai-evaluation` / `sandbox` → `grading` | Llamada directa al finalizar cada etapa | `grading` combina ambos resultados y persiste el reporte |
 
---
 
## Dependencias permitidas
 
```mermaid
flowchart LR
    Identity --> Shared
    Assignments --> Shared
    Submissions --> Shared
    Sandbox --> Shared
    AIEval[ai-evaluation] --> Shared
    Grading --> Shared
    Grading -.consulta resultado.-> Sandbox
    Grading -.consulta resultado.-> AIEval
```
 
**Reglas explícitas:**
 
- `assignments`, `submissions` e `identity` **nunca** dependen de `sandbox` ni de `ai-evaluation` — la única vía entre `app-api` y `app-worker` es la cola de mensajes.
- `sandbox` **no depende de** `ai-evaluation` ni de `grading` — solo ejecuta y expone su resultado.
- `grading` es el único módulo autorizado a leer resultados de **ambos**, `sandbox` y `ai-evaluation`.
- `shared` no depende de ningún otro módulo.
**Por qué esto no es solo convención:** al ser módulos Gradle separados, cada `build.gradle` declara sus dependencias explícitamente. Si `assignments` intenta `import com.gradeflow.sandbox.*`, el build **falla en compilación** — la regla queda forzada por la herramienta, no por disciplina del equipo.
 
---
 
## Qué NO es un módulo aquí
 
- **No hay un módulo por historia de usuario** — varias historias viven dentro del mismo módulo (ej. #1 y parte de #4 en `assignments`).
- **`shared` no es un "cajón de sastre"** — solo entra lo que no tiene dueño de negocio. Si dos módulos repiten lógica de negocio, se extrae un módulo nuevo con nombre propio, no se mete en `shared`.
- **Analítica agregada del curso** (si se agrega después) sería un módulo nuevo (`analytics`), no una extensión de `grading` — `grading` es el reporte de *una* entrega, no estadísticas globales.
 