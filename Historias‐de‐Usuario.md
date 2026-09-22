# 📌 Historias de Usuario (MoSCoW)

```mermaid
pie title Distribución por prioridad
    "Must" : 6
    "Should" : 2
    "Could" : 1
    "Won't" : 1
```

## 🔴 Must Have

| # | Historia |
|---|---|
| 1 | Como docente, quiero crear una asignación con enunciado, casos de prueba y rúbrica, para que el sistema sepa qué evaluar y los estudiantes qué se espera. |
| 2 | Como estudiante, quiero subir mi código fuente (archivo/zip), para que el sistema pueda evaluarlo. |
| 3 | Como sistema, quiero ejecutar el código en un entorno aislado con límites de tiempo y recursos, para evitar que código malicioso o defectuoso afecte el servidor. |
| 4 | Como sistema, quiero comparar la salida del código contra los casos de prueba esperados, para calcular automáticamente el porcentaje de funcionalidad correcta. |
| 5 | Como sistema, quiero enviar el código y los resultados de los tests a un LLM con salida estructurada (JSON Schema), para obtener una evaluación cualitativa alineada a la rúbrica del docente. |
| 6 | Como docente/estudiante, quiero ver un reporte con la calificación desglosada y comentarios línea por línea, para entender qué se hizo bien y qué mejorar. |

## 🟡 Should Have

| # | Historia |
|---|---|
| 7 | Como estudiante, quiero consultar el estado de mi entrega (pendiente/procesando/completo), para saber cuándo estará lista sin refrescar constantemente. |
| 8 | Como docente, quiero que las entregas se procesen en una cola asíncrona, para que el sistema no colapse cuando muchos estudiantes entregan cerca de la fecha límite. |

## 🟢 Could Have

| # | Historia |
|---|---|
| 9 | Como estudiante, quiero conectar mi repositorio Git en lugar de subir un archivo, para entregar más rápido. |

## ⚪ Won't Have (v0.1)

| # | Historia |
|---|---|
| 10 | Como docente, quiero que el sistema detecte plagio semántico entre entregas, para identificar copias con variables renombradas. |