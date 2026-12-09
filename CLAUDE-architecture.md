# Arquitectura y organización del proyecto

Proyecto Android multimódulo con arquitectura por capas (Clean Architecture simplificada).
Este documento describe únicamente cómo se divide el proyecto y qué responsabilidad tiene cada capa.

## Stack base
- Kotlin, Jetpack Compose, Navigation Compose.
- Coroutines + Flow / StateFlow.
- Retrofit + OkHttp + kotlinx.serialization.
- Sin Hilt: inyección de dependencias manual en el módulo `app`.
- Versiones centralizadas en `gradle/libs.versions.toml`; módulos declarados en `settings.gradle.kts`.

## Estructura de módulos
Los módulos viven en la raíz, al mismo nivel que `app` (nunca dentro de `app`).

```
/
├── app            # Android application. Composition root. Sin UI
├── domain         # Kotlin/JVM puro. Modelos, contratos y casos de uso
├── data           # API, DTOs, mappers, caché e implementación de repositorios
└── presentation   # Android library (Compose). ViewModels, pantallas, tema y navegación
```

## Regla de dependencias (no romperla)
```
app ──► presentation ──► domain ◄── data
 │                         ▲          ▲
 └─────────────────────────┴──────────┘
```
- `presentation` → `domain`
- `data` → `domain`
- `app` → `presentation`, `data`, `domain`
- `presentation` NUNCA depende de `data`.
- `data` NUNCA depende de `presentation`.
- `domain` NUNCA depende de nadie (ni de Android).

## Responsabilidad de cada capa

### `domain` (Kotlin/JVM puro)
Núcleo del negocio. Sin dependencias Android ni de frameworks de red/UI.
- Modelos de dominio (data classes inmutables).
- Contratos (interfaces) de repositorios y de servicios que implementan otras capas.
- Casos de uso: una clase por acción, con `operator fun invoke`.
- Resultados del dominio modelados con `sealed interface` en lugar de lanzar excepciones.
- Tests: JUnit puro, usando repositorios fake escritos a mano.

Paquetes sugeridos: `model`, `repository`, `usecase`.

### `data` (librería JVM; Android solo si es imprescindible)
Implementa los contratos del dominio y gestiona el origen de los datos.
- API remota (Retrofit) y DTOs con kotlinx.serialization.
- Mappers DTO → modelo de dominio.
- Caché y abstracciones auxiliares (por ejemplo, reloj inyectable para poder testear tiempo).
- Implementaciones de los repositorios definidos en `domain`.
- Los DTOs y detalles de red NO salen de este módulo: hacia fuera solo se exponen tipos del dominio.
- Tests: JUnit con fakes de API/reloj (sin red real).

Paquetes sugeridos: `remote` (api + dto), `mapper`, `cache`, `repository`.

### `presentation` (Android library, Compose)
Toda la UI y su lógica de estado. Solo conoce `domain`.
- ViewModels: exponen un único `StateFlow<UiState>`.
- `UiState` como `sealed interface`.
- Pantallas Compose (stateless donde sea posible: reciben estado y callbacks).
- Tema (colores, tipografía, formas).
- Navegación (NavHost y rutas) — vive aquí, no en `app`.
- Recibe los casos de uso por constructor (vía factory), nunca construye dependencias de `data`.
- Tests: ViewModel con repositorio/caso de uso fake y dispatcher de test; UI con Compose test.

Paquetes sugeridos: `<feature>/` (screen, viewmodel, uistate), `navigation`, `theme`, `components`.

### `app` (Android application, composition root)
Único módulo que conoce todas las capas. Sin UI propia.
- `Application` y `Activity` (la Activity solo monta el contenido de `presentation`).
- Inyección de dependencias manual: crea Retrofit/OkHttp, API, caché, repositorios, casos de uso y las factories de ViewModel.
- Cablea implementaciones de `data` con los contratos de `domain` que consume `presentation`.
- Manifest y configuración de la aplicación.

Paquetes sugeridos: `di` (contenedor manual de dependencias).

## Flujo de datos
```
UI (Compose) → ViewModel → UseCase → Repository (interfaz, domain)
                                          ▲
                                 RepositoryImpl (data) → API / caché
```
Los datos suben como modelos de dominio; los eventos del usuario bajan como llamadas a ViewModel.

## Convenciones de organización
- Un módulo = una responsabilidad; no se crean módulos adicionales sin necesidad.
- `domain` y `data` son librerías JVM salvo que necesiten APIs de Android (tests más rápidos).
- Los tipos se exponen hacia fuera con la mínima visibilidad posible (`internal` para lo que no forma parte del contrato del módulo).
- Cada módulo tiene sus propios tests en `src/test` (y `src/androidTest` solo en `presentation`/`app` cuando haga falta).
- Nada de lógica de negocio en `presentation` ni en `app`; nada de UI ni de Android en `domain` o `data`.
- Formato de código con ktfmt (`ktfmtCheck` / `ktfmtFormat`).
