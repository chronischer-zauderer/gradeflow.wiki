
Vista de más alto nivel: quién usa GradeFlow y con qué sistemas externos interactúa. No muestra la estructura interna, solo el sistema como una caja negra.

```mermaid
flowchart TB
    Docente(("👩‍🏫 Docente<br/>Crea asignaciones,<br/>revisa reportes"))
    Estudiante(("🧑‍💻 Estudiante<br/>Sube código,<br/>consulta su calificación"))

    GradeFlow["📦 GradeFlow<br/>Plataforma de autocalificación<br/>de tareas de programación"]

    LLM["🌐 Proveedor LLM<br/>(OpenAI/Anthropic API)<br/>Evalúa calidad del código"]

    Docente -->|Define enunciado,<br/>tests y rúbrica| GradeFlow
    Estudiante -->|Entrega código<br/>para evaluación| GradeFlow
    GradeFlow -->|Consulta evaluación<br/>cualitativa del código| LLM
    GradeFlow -->|Reporte con nota<br/>y anotaciones| Docente
    GradeFlow -->|Reporte con nota<br/>y anotaciones| Estudiante

    style GradeFlow fill:#4c6ef5,color:#fff
    style LLM fill:#868e96,color:#fff
```

## Actores

| Actor | Rol |
|---|---|
| **Docente** | Define asignaciones (enunciado, casos de prueba, rúbrica) y consulta los reportes de sus estudiantes |
| **Estudiante** | Sube su código como entrega y consulta su propia calificación y retroalimentación |

## Sistemas externos

| Sistema | Relación con GradeFlow |
|---|---|
| **Proveedor LLM** (OpenAI/Anthropic) | GradeFlow le envía el código + resultados de tests para obtener una evaluación cualitativa estructurada (JSON Schema) contra la rúbrica |

## Fuera de alcance en este nivel

El diagrama de Contexto **no** muestra: API, Worker, cola de mensajes, base de datos, ni módulos internos — eso corresponde a los niveles de Contenedores (C4 nivel 2) y Módulos (C4 nivel 3), documentados en la página [Arquitectura](Arquitectura).