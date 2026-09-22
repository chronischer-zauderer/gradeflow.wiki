# Backlog

Funcionalidades agrupadas por área técnica.

```mermaid
mindmap
  root((GradeFlow MVP))
    mod1["[MOD-1] Backend Core"]
      feat11("FEAT-1.1 Autenticación de usuarios")
      feat12("FEAT-1.2 Gestión de asignaciones")
      feat13("FEAT-1.3 Ingesta de código")
    mod2["[MOD-2] Motor Sandbox"]
      feat21("FEAT-2.1 Contenedores Docker")
      feat22("FEAT-2.2 Control de recursos")
      feat23("FEAT-2.3 Runner de Test Cases")
    mod3["[MOD-3] Capa de IA"]
      feat31("FEAT-3.1 Evaluación LLM")
      feat32("FEAT-3.2 Parseo JSON Schema")
    mod4["[MOD-4] Capa de Presentación"]
      feat41("FEAT-4.1 Consolidación de reporte")
      feat42("FEAT-4.2 UI de anotaciones")
    mod5["[MOD-5] Infraestructura Base"]
      feat51("FEAT-5.1 Cola de tareas asíncrona")
      feat52("FEAT-5.2 Máquina de estados")
    mod6["[MOD-6] Roadmap Futuro"]
      feat61("FEAT-6.1 Webhooks Git")
      feat62("FEAT-6.2 Scanner de plagio")
```

## Checklist

## Checklist

- [ ] **[FEAT-1.1]** Autenticación básica (docente / estudiante)
- [ ] **[FEAT-1.2]** Crear asignación (enunciado, casos de prueba, rúbrica)
- [ ] **[FEAT-1.3]** Subir código (archivo/zip)
- [ ] **[FEAT-2.1]** Motor de ejecución en sandbox (Docker)
- [ ] **[FEAT-2.2]** Definición de límites (CPU / RAM / tiempo)
- [ ] **[FEAT-2.3]** Ejecutar test cases y capturar resultados
- [ ] **[FEAT-3.1]** Evaluación cualitativa vía LLM
- [ ] **[FEAT-3.2]** Estructura de respuesta con JSON Schema
- [ ] **[FEAT-4.1]** Generación de reporte (nota + anotaciones)
- [ ] **[FEAT-4.2]** Visualización del reporte
- [ ] **[FEAT-5.1]** Cola de procesamiento asíncrono
- [ ] **[FEAT-5.2]** Estado de la entrega (pendiente/procesando/completo)
- [ ] **[FEAT-6.1]** Conexión con repositorio Git
- [ ] **[FEAT-6.2]** Detección de plagio semántico