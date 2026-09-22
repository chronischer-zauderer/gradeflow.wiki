# 📌 MoSCoW

```mermaid
pie title Distribución por prioridad
    "Must" : 7
    "Should" : 1
    "Could" : 1
    "Won't" : 1
```

## 🔴 Must Have

| # | Historia | Funcionalidad relacionada |
|---|---|---|
| 1 | Como docente o estudiante, quiero iniciar sesión según mi rol, para acceder de forma segura a las funcionalidades que me corresponden. | **FEAT-1.1** |
| 2 | Como docente, quiero crear una asignación con enunciado, casos de prueba y rúbrica, para definir qué debe realizar el estudiante y cómo será evaluado. | **FEAT-1.2** |
| 3 | Como estudiante, quiero subir mi código fuente mediante un archivo o ZIP, para que el sistema pueda evaluarlo. | **FEAT-1.3** |
| 4 | Como docente, quiero que el código de los estudiantes se ejecute en un entorno aislado con límites de CPU, memoria y tiempo, para proteger el servidor y evitar que una entrega afecte a otras. | **FEAT-2.1 / FEAT-2.2** |
| 5 | Como docente, quiero que el sistema ejecute los casos de prueba y compare la salida obtenida con la salida esperada, para calcular automáticamente el porcentaje de funcionalidad correcta. | **FEAT-2.3** |
| 6 | Como docente, quiero que el sistema analice el código y los resultados de las pruebas mediante un LLM con una respuesta estructurada en JSON Schema, para obtener una evaluación cualitativa alineada con la rúbrica. | **FEAT-3.1 / FEAT-3.2** |
| 7 | Como docente o estudiante, quiero consultar un reporte con la calificación desglosada, los resultados de las pruebas y los comentarios de la evaluación, para comprender qué se hizo correctamente y qué debe mejorarse. | **FEAT-4.1 / FEAT-4.2** |

## 🟡 Should Have

| # | Historia | Funcionalidad relacionada |
|---|---|---|
| 8 | Como estudiante, quiero consultar el estado de mi entrega —pendiente, procesando, completa o con error— mientras el sistema la procesa mediante una cola asíncrona, para saber cuándo estará disponible mi resultado. | **FEAT-5.1 / FEAT-5.2** |

## 🟢 Could Have

| # | Historia | Funcionalidad relacionada |
|---|---|---|
| 9 | Como estudiante, quiero conectar un repositorio Git en lugar de subir un archivo, para entregar mi código de forma más rápida y automatizada. | **FEAT-6.1** |

## ⚪ Won't Have (v0.1)

| # | Historia | Funcionalidad relacionada |
|---|---|---|
| 10 | Como docente, quiero que el sistema detecte similitudes semánticas entre las entregas, incluso cuando se cambien los nombres de las variables, para identificar posibles casos de plagio. | **FEAT-6.2** |