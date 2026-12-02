# Arquitectura de software — OstrixAI

**Versión documental:** 1.0 · **Fecha:** 2026-12-02  
**Estado:** documentación de la arquitectura registrada, pendiente de revisión del propietario.

## 1. Contexto y objetivos

OstrixAI es una PWA educativa offline-first para estudiantes de secundaria rural del Perú. Integra diario académico, tutor de IA, evaluaciones, memoria pedagógica y repaso espaciado. Prioriza continuidad educativa, privacidad, mantenibilidad y autonomía frente a conectividad limitada.

## 2. Arquitectura lógica

```mermaid
flowchart TD
    U[Estudiante] --> P[Angular 20 / PrimeNG PWA]
    P --> SW[Service Worker: recursos estáticos]
    P --> D[Diario y memoria pedagógica]
    P --> T[Tutor y contexto autorizado]
    P --> I[Identidad local y Web Crypto]
    I --> DB[(IndexedDB cifrado)]
    D --> I
    T --> AI[Firebase AI Logic]
    AI -->|Inferencia local| N[Chrome Built-in AI / Gemini Nano]
    AI -->|Inferencia autorizada| C[Gemini Cloud]
    T --> E[Modo esencial determinista]
    P --> S[SyncService]
    S -->|Identidad individual y consentimiento| API[Flask REST API]
    API --> M[(MySQL)]
```

## 3. Componentes y responsabilidades

| Componente | Responsabilidad |
|---|---|
| Angular 20, TypeScript, PrimeNG | Presentación y navegación |
| Service Worker | Caché del shell y recursos públicos; no datos privados |
| LocalIdentityService | Identidad local, derivación de claves y aislamiento por estudiante |
| LearningDiaryService | Registro de apuntes, dudas, Eureka y repasos |
| LearningMemoryService | Estados de aprendizaje, evaluación determinista y SM-2 |
| TutorContextService | Contexto académico acotado y autorizado |
| TutorConversationService | Gestión de conversaciones |
| OstrixAiService | Selección de inferencia y verificación de su origen |
| SyncService | Sincronización autorizada con el backend |
| Flask | Controladores, servicios y repositorios |
| MySQL | Persistencia central, transacciones y revisiones |

## 4. Arquitectura por capas

```mermaid
flowchart TD
    A[Presentación Angular] --> B[Servicios de aplicación]
    B --> C[Adaptadores de IA y persistencia local]
    B --> D[API REST /api/v1]
    D --> E[Controllers]
    E --> F[Services: reglas y validación]
    F --> G[Repositories]
    G --> H[(MySQL)]
```

El backend separa controladores, servicios, repositorios y modelos/migraciones. El frontend encapsula responsabilidades mediante servicios. La integración de IA y la persistencia local no requieren que toda consulta atraviese Flask.

## 5. Registro de decisiones arquitectónicas (ADR)

Los siguientes registros reconstruyen decisiones reflejadas en el repositorio; las alternativas y consecuencias constituyen una justificación técnica propuesta, no actas históricas de aprobación.

### ADR-001 — PWA offline-first
- **Contexto:** conectividad intermitente y distribución sencilla.
- **Decisión:** Angular PWA con Service Worker e IndexedDB.
- **Alternativas:** aplicación exclusivamente web en línea; aplicación nativa.
- **Consecuencias:** continuidad tras la primera carga; dependencia del almacenamiento y compatibilidad del navegador.

### ADR-002 — Inferencia híbrida
- **Contexto:** disponibilidad desigual de hardware e Internet.
- **Decisión:** Firebase AI Logic con `ONLY_ON_DEVICE`, `PREFER_ON_DEVICE` y `ONLY_IN_CLOUD`; fallback remoto sujeto a autorización.
- **Alternativas:** IA exclusivamente local o exclusivamente remota.
- **Consecuencias:** flexibilidad y privacidad; mayor complejidad de pruebas y políticas de inferencia.

### ADR-003 — Persistencia local cifrada
- **Contexto:** equipos compartidos y datos académicos privados.
- **Decisión:** IndexedDB, PBKDF2-SHA256 y AES-GCM-256, con aislamiento por cuenta y datos autenticados asociados al registro.
- **Alternativas:** almacenamiento sin cifrar; persistencia exclusivamente remota.
- **Consecuencias:** confidencialidad local reforzada; necesidad de gestionar desbloqueo, claves y recuperación. No protege por sí sola frente a código malicioso ejecutado en una sesión desbloqueada.

### ADR-004 — Backend N-Capas y MySQL
- **Contexto:** sincronización y persistencia central opcionales.
- **Decisión:** Flask REST con controladores, servicios y repositorios; MySQL relacional.
- **Alternativas:** acceso directo desde el cliente a la base; backend monolítico sin separación interna.
- **Consecuencias:** responsabilidades claras y transacciones; mantenimiento de API, esquema y migraciones.

### ADR-005 — Identidad y sincronización autorizadas
- **Contexto:** evitar mezcla de datos entre estudiantes y reintentos duplicados.
- **Decisión:** Firebase Authentication, App Check, aislamiento por UID verificado, identificadores estables, idempotencia y revisiones.
- **Alternativas:** sincronización anónima; sobrescritura sin control de versiones.
- **Consecuencias:** integridad reforzada; sincronización privada requiere conexión, identidad y autorización.

### ADR-006 — Asistencia determinista complementaria
- **Contexto:** la IA generativa puede no estar disponible o equivocarse.
- **Decisión:** modo esencial, recursos curriculares, RAG, verificación matemática seleccionada y SM-2.
- **Alternativas:** dependencia exclusiva de respuestas generativas.
- **Consecuencias:** continuidad y verificabilidad parcial; cobertura limitada al contenido y reglas disponibles.

### ADR-007 — Separación del despliegue
- **Contexto:** distribución web y ejecución independiente del backend.
- **Decisión:** Firebase Hosting y Railway; Docker Compose para desarrollo local.
- **Alternativas:** servidor único autogestionado.
- **Consecuencias:** separación operativa; dependencia de proveedores, configuración de red y costos.

## 6. Política de inferencia

| Estrategia | Comportamiento |
|---|---|
| ONLY_ON_DEVICE | Generación local si está disponible; sin fallback Cloud |
| PREFER_ON_DEVICE | Prioriza local; fallback Cloud únicamente autorizado |
| ONLY_IN_CLOUD | Generación remota con conectividad y autorización |
| Modo esencial | Funciones no generativas disponibles sin LLM |

La aplicación distingue `ON_DEVICE`, `IN_CLOUD` y asistencia determinista. El modelo local requiere Chrome compatible y descarga previa. La versión exacta del modelo que atiende cada respuesta no se expone necesariamente.

## 7. Flujo de sincronización

```mermaid
sequenceDiagram
    actor E as Estudiante
    participant P as PWA
    participant L as IndexedDB
    participant F as Firebase Auth / App Check
    participant A as Flask
    participant M as MySQL
    E->>P: Guarda sesión académica
    P->>L: Persiste registro cifrado y cambio pendiente
    E->>P: Autoriza sincronización con conexión
    P->>F: Obtiene identidad y atestación
    P->>A: POST /api/v1/diary/sync
    A->>A: Verifica tokens, UID y payload
    A->>M: Transacción y control de revisión
    M-->>A: Resultado
    A-->>P: Confirmación o conflicto/error
    P->>L: Actualiza estado según resultado
```

## 8. Calidad y limitaciones

| Atributo | Mecanismo | Límite |
|---|---|---|
| Disponibilidad | PWA y modo esencial | Requiere preparación inicial |
| Privacidad | Cifrado y consentimiento | Depende del entorno y gestión de claves |
| Integridad | Transacciones y revisiones | Conflictos requieren tratamiento |
| Mantenibilidad | Servicios y capas | Requiere pruebas de regresión |
| Accesibilidad lingüística | Español, inglés y quechua experimental | Quechua requiere validación humana |
| Fiabilidad pedagógica | RAG y verificaciones seleccionadas | No garantiza exactitud general de la IA |

## 9. Referencias del proyecto

- [README](https://github.com/231175-hub/OstrixAI/blob/main/README.md)
- [Arquitectura existente](https://github.com/231175-hub/OstrixAI/blob/main/docs/ARQUITECTURA.md)
- [Configuración](https://github.com/231175-hub/OstrixAI/blob/main/docs/CONFIGURATION.md)
- [Infraestructura complementaria](INFRAESTRUCTURA.md)
