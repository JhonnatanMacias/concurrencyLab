# Concurrency Lab

Proyecto SwiftUI para practicar Swift Concurrency con cargas de datos simuladas.

## Vista previa

<img src="docs/screenshots/concurrency-lab-simulator.png" alt="Concurrency Lab ejecutándose en el simulador iOS" height="300">

## Ejecutar

Abre `ConcurrencyLab/ConcurrencyLab.xcodeproj` en Xcode, selecciona el esquema `ConcurrencyLab` y ejecútalo en un simulador iOS disponible.

## Prácticas incluidas

- **Cargas independientes:** perfil, fotografías y recomendaciones tienen estados separados: pendiente, cargando, listo, error o cancelado.
- **`async` / `await`:** `MockDataService` simula las esperas; no hay networking real.
- **`async let`:** el botón **Cargar todo en paralelo** inicia las tres secciones a la vez.
- **Errores y cancelación:** **Simular error al cargar el perfil** marca esa carga como error. Los controles **Cancelar cargas** y **Cancelar carga** cancelan las tareas en curso.
- **`TaskGroup`:** las fotografías se cargan como tareas hijas y se muestran conforme terminan.
- **`Sendable`:** `LabPhoto` puede transferirse entre las tareas del grupo.
- **`actor`:** `LoadCounter` protege el contador mutable de cargas exitosas cuando varias cargas terminan concurrentemente.

El contador suma una unidad por sección que termina correctamente. La carga de fotografías cuenta como una sección, aunque el `TaskGroup` cree una tarea por foto. Errores y cancelaciones no incrementan el total. El contador vive en memoria y vuelve a cero al reiniciar la app.

## Archivos principales

- `ConcurrencyLab/ContentView.swift`: pantalla y controles del laboratorio.
- `ConcurrencyLab/LabViewModel.swift`: estados y coordinación asíncrona, aislados con `@MainActor`.
- `ConcurrencyLab/MockDataService.swift`: resultados y esperas simulados, incluido el `TaskGroup`.
- `ConcurrencyLab/LabModels.swift`: modelos; `LabPhoto` conforma a `Sendable`.
- `ConcurrencyLab/LoadCounter.swift`: actor que mantiene el total de éxitos.

## Verificación

La app fue ejecutada y probada manualmente en el simulador.

Siguiente tema sugerido: reentrancia de actores, es decir, qué puede ocurrir cuando un método de actor se suspende en un `await`.
