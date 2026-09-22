# Backlog

Funcionalidades agrupadas por área técnica.

```mermaid
mindmap
  root((GradeFlow MVP))
    Backend Core
      Autenticación docente/estudiante
      Crear asignación
      Subir código
    Ejecución
      Sandbox Docker aislado
      Límites CPU/RAM/tiempo
      Ejecutar test cases
    IA
      Evaluación cualitativa vía LLM
      JSON Schema estricto
    Reportes
      Generación de reporte
      Anotaciones por línea
      Visualización docente/estudiante
    Infraestructura
      Estado de la entrega
      Cola asíncrona
    Futuro
      Integración Git
      Detección de plagio
```

## Checklist

- [ ] Autenticación básica (docente / estudiante)
- [ ] Crear asignación (enunciado, casos de prueba, rúbrica)
- [ ] Subir código (archivo/zip)
- [ ] Motor de ejecución en sandbox (Docker)
- [ ] Ejecutar test cases y capturar resultados
- [ ] Evaluación cualitativa vía LLM con JSON Schema
- [ ] Generación de reporte (nota + anotaciones)
- [ ] Visualización del reporte
- [ ] Estado de la entrega (pendiente/procesando/completo)
- [ ] Cola de procesamiento asíncrono
- [ ] Conexión con repositorio Git
- [ ] Detección de plagio semántico