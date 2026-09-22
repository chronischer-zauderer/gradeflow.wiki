# 🔄 Flujo Crítico (MVP v0.1)

El camino mínimo que prueba la propuesta de valor. Todo lo demás es secundario para esta versión.

```mermaid
flowchart TD
    A["Docente crea asignación<br/>(enunciado + tests + rúbrica)"] --> B["Estudiante sube código<br/>(archivo/zip)"]
    B --> C["Sandbox ejecuta código<br/>y corre los tests"]
    C --> D["IA evalúa código vs rúbrica<br/>(salida JSON estricta)"]
    D --> E["Generar reporte<br/>nota + anotaciones por línea"]
    E --> F["Docente y estudiante<br/>ven el reporte"]

    style A fill:#4c6ef5,color:#fff
    style B fill:#4c6ef5,color:#fff
    style C fill:#f59f00,color:#fff
    style D fill:#f59f00,color:#fff
    style E fill:#2f9e44,color:#fff
    style F fill:#2f9e44,color:#fff
```

##  Fuera de alcance en v0.1

- Detección de plagio semántico
- Colas de alta escala
- Integración con repositorios Git
- Dashboards de analítica