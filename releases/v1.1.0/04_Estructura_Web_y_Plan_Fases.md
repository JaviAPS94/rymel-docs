# DOC-04 — Estructura de la Aplicación Web y Plan de Fases

**Proyecto:** Plataforma Rymel
**Cliente:** Rymel
**Versión:** 1.1.0
**Autor:** Alex Pinaida
**Fecha:** 2026-08-28

---

## 1. Introducción

Este documento describe:

1. La **estructura general de la aplicación web** (mapa de navegación, jerarquía de pantallas, flujos de usuario, capa de presentación).
2. La **organización de procesos** y el **roadmap por fases** para el desarrollo subsiguiente.

Su objetivo es servir como guía formal para el equipo de desarrollo y como compromiso de entregables ante el cliente.

---

## 2. Estructura general de la solución web

La plataforma Rymel se distribuye en **dos aplicaciones web independientes** que comparten el mismo backend:

```mermaid
graph TB
    subgraph "Plataforma Web Rymel"
        FRONT[project-front<br/><i>Aplicación de Operación</i><br/>Roles: ADMIN, NORM, DESIGN]
        ADMIN[project-admin<br/><i>Consola Administrativa</i><br/>Roles: ADMIN, NORM, DESIGN]
    end
    BACK[project-back<br/>API REST central]
    PKG["Paquetes compartidos<br/>@rymel/formula-engine<br/>@rymel/design-template"]
    FRONT -->|REST + JWT| BACK
    ADMIN -->|REST + JWT| BACK
    FRONT -.- PKG
    ADMIN -.- PKG
    BACK -.- PKG
```

| Aspecto | `project-front` | `project-admin` |
|---------|-----------------|------------------|
| Propósito | Operación de ingeniería (normas, diseños) | Autoría del conocimiento de ingeniería (fórmulas, plantillas, catálogos) y administración del sistema |
| Audiencia | Especialistas de normas e ingenieros de diseño | Administradores; con acceso parcial de normas y diseño a ítems fantasma y listas de materiales |
| Stack | React 19 + Vite 5 + Redux Toolkit + RTK Query + React Router | React 19 + Vite 7 + Zustand + React Query + Wouter + Axios |
| Estilos | Tailwind CSS v3 | Tailwind CSS v4 |
| Notificaciones | Inline / modales | Toasts (sonner) |
| URL dev | `http://localhost:5173` | `http://localhost:5174` |

---

## 3. Mapa de navegación — `project-front`

### 3.1 Diagrama general de rutas

```mermaid
flowchart LR
    LOGIN[/login/] --> N1{¿Rol?}
    N1 -- ADMIN/NORM --> NL[/Listado de Normas/]
    N1 -- DESIGN --> DW[/Workspace de Diseño/]
    NL --> NN[/Crear Norma/]
    NL --> NE[/Editar Norma/]
    DW --> ED[/Composición de Elementos/]
    DW --> DL[/Listado de Diseños/]
    DL --> DD[/Detalle de Diseño/]
    NL -.no autorizado.-> FB[/Forbidden/]
    DW -.no autorizado.-> FB
```

### 3.2 Inventario de pantallas

| # | Pantalla | Ruta | Roles | Componentes clave |
|---|----------|------|-------|-------------------|
| 1 | Login | `/login` | público | Form, AuthContext |
| 2 | Listado de normas | `/` | ADMIN, NORM | Tabla paginada, filtros, NormProvider |
| 3 | Crear norma | `/norms/new` | ADMIN, NORM | Formulario, selector de país, adjuntos |
| 4 | Editar norma | `/norms/edit/:id` | ADMIN, NORM | Formulario, asociación de elementos |
| 5 | Workspace de diseño | `/design` | ADMIN, DESIGN | Lienzo de composición, selector de tipo/subtipo |
| 6 | Composición de elementos | `/elements/design` | ADMIN, DESIGN | Drag-and-drop / selección, panel de elementos |
| 7 | Listado de diseños | `/design/list` | ADMIN, DESIGN | Tabla paginada, búsqueda |
| 8 | Detalle de diseño | `/design/:id/details` | ADMIN, DESIGN | Vista lectura, Chart.js para visualizaciones |
| 9 | Forbidden | `/forbidden` | cualquier | Mensaje de control de acceso |

### 3.3 Layout y componentes core

- **Navbar superior** con identificación de usuario, rol y botón de cierre de sesión.
- **Componente `ProtectedRoute`** que valida JWT vigente y rol autorizado.
- **Skeletons** durante peticiones asíncronas.
- **Sistema de alertas** centralizado (`useAlertError`).

---

## 4. Mapa de navegación — `project-admin`

### 4.1 Diagrama de rutas

```mermaid
flowchart LR
    L[/login/] --> P{Autenticado}
    P -- no --> L
    P -- sí --> D[/dashboard/]
    D --> U[/users/]
    D --> B[/bom/]
    B --> BD[/bom/:id/]
    D --> PH[/phantom-items/]
    PH --> PHD[/phantom-items/:id/]

    D --> A{Rol ADMIN}
    A --> R[/design-code-rules/]
    A --> FM[/formulas/]
    A --> T[/templates/]
    T --> TE[/templates/:id/]
```

### 4.2 Inventario de pantallas

| # | Pantalla | Ruta | Roles | Componentes clave |
|---|----------|------|-------|-------------------|
| 1 | Login | `/login` | público | LoginForm, authStore |
| 2 | Dashboard | `/dashboard` | autenticado | Layout, métricas, accesos rápidos |
| 3 | Usuarios | `/users` | autenticado | Tabla paginada, UserFormModal, toggle de estado |
| 4 | Listas de materiales | `/bom` | autenticado | Listado con búsqueda |
| 5 | Detalle de lista | `/bom/:id` | autenticado | Árbol de nodos de semielaborados |
| 6 | Reglas del código | `/design-code-rules` | ADMIN | Cinco catálogos con edición en línea |
| 7 | Fórmulas | `/formulas` | ADMIN | Listado, `FormulaEditorModal`, `FormulaTester`, versiones, impacto |
| 8 | Plantillas | `/templates` | ADMIN | Listado, estado, publicar, duplicar, revisiones |
| 9 | Editor de plantilla | `/templates/:id` | ADMIN | `TemplateGrid`, `FormulaBar`, `FormulaModeBar`, `FormatToolbar`, paneles |
| 10 | Ítems fantasma | `/phantom-items` | ADMIN, NORM, DESIGN | Listado, importación, exportación |
| 11 | Editor de fantasma | `/phantom-items/:id` | ADMIN, NORM, DESIGN | Cabecera + rejilla A–T con fórmulas |

### 4.3 Layout

- **Navbar lateral o superior** con marca, nombre del administrador y logout.
- **Layout maestro** que envuelve todas las páginas autenticadas.
- **Componente `ProtectedRoute`** verifica autenticación y, cuando la ruta lo exige, el rol.

### 4.4 Anatomía del editor de plantillas

Es la pantalla de mayor densidad de la consola y merece detalle propio.

```
┌──────────────────────────────────────────────────────────────┐
│ Cabecera: nombre, código, versión              [Guardar]     │
├──────────────────────────────────────────────────────────────┤
│ Barra de formato: negrita, colores, bordes, decimales, …     │
├──────────────────────────────────────────────────────────────┤
│ Barra de fórmulas:  Hoja1!D7  │  =QUADRATIC(5)      = …      │
├──────────────────────────────────────────────────────────────┤
│ Modo fórmula (solo si el contenido empieza por «=»)          │
│  Cursor · Funciones · Agregar celda · Rango · Salir          │
├───────────────────────────────────────┬──────────────────────┤
│                                       │ Problemas            │
│   Rejilla 250 × 50 virtualizada       │ Regiones             │
│   con paneles inmovilizados           │ Celda                │
│                                       │ Vista previa         │
├───────────────────────────────────────┴──────────────────────┤
│ Hoja1 │ Hoja2 │ +          [Vista previa]      [Publicar]    │
└──────────────────────────────────────────────────────────────┘
```

| Zona | Función |
|------|---------|
| Barra de formato | Formato de la selección; el color abre el selector nativo. |
| Barra de fórmulas | Controlada: refleja lo que se escribe en la celda y admite escritura directa. |
| Modo fórmula | Aparece solo al teclear `=`. Permite señalar una celda para insertar su referencia y marcar dos extremos para formar un rango. El catálogo ofrece las fórmulas de diseño del subtipo. |
| Rejilla | Solo pinta lo visible más las filas y columnas inmovilizadas. |
| Panel lateral | Problemas del documento, regiones de semielaborados y tablas de catálogo, vinculación de celda a campo del elemento, y vista previa con las fórmulas de diseño resueltas. |
| Pestañas de hoja | Añadir, renombrar, reordenar y eliminar hojas del borrador. |

---

## 5. Flujos de usuario clave

### 5.1 Flujo: gestión de una norma (rol NORM)

```mermaid
sequenceDiagram
    participant U as Especialista NORM
    participant FE as project-front
    participant BE as project-back

    U->>FE: Inicia sesión
    FE->>BE: POST /auth/login
    BE-->>FE: JWT (rol NORM)
    U->>FE: Navega a /
    FE->>BE: GET /norm?country=...
    BE-->>FE: Lista de normas
    U->>FE: Crear norma
    FE->>BE: POST /norm
    BE-->>FE: 201 Created
    U->>FE: Adjuntar archivo
    FE->>BE: POST /norm/:id/file
    BE-->>FE: 200 OK
    U->>FE: Asociar elementos
    FE->>BE: POST /element (con normId)
    BE-->>FE: 201 Created
```

### 5.2 Flujo: creación de diseño con función calculada (rol DESIGN)

```mermaid
sequenceDiagram
    participant U as Ingeniero DESIGN
    participant FE as project-front
    participant BE as project-back
    participant FN as function-engine

    U->>FE: Login y selección de tipo de diseño
    FE->>BE: GET /design/types
    BE-->>FE: Tipos y subtipos
    U->>FE: Compone diseño con elementos
    FE->>BE: POST /design (cabecera + DesignElement[])
    U->>FE: Define fórmula (texto plano)
    FE->>BE: POST /design/:id/functions {plainTextFunction}
    BE->>FN: POST /function-engine/encrypt
    FN-->>BE: { encrypted }
    BE->>BE: Persiste encrypted en DesignFunction
    BE-->>FE: 201 Created
    U->>FE: Ejecuta cálculo con parámetros
    FE->>BE: GET /design/:id/evaluate?params=...
    BE->>FN: POST /function-engine/evaluate-function
    FN-->>BE: { result }
    BE-->>FE: { result }
    FE-->>U: Visualización (Chart.js)
```

### 5.3 Flujo: alta de usuario (rol ADMIN)

```mermaid
sequenceDiagram
    participant A as ADMIN
    participant AD as project-admin
    participant BE as project-back

    A->>AD: Login en /login
    AD->>BE: POST /auth/login {app: "ADMIN"}
    BE-->>AD: JWT
    AD->>AD: Persiste en Zustand + localStorage
    A->>AD: Navega a /users
    AD->>BE: GET /users?page=1&limit=20
    BE-->>AD: Lista paginada
    A->>AD: Abre UserFormModal
    AD->>BE: POST /users {email, name, password, roles}
    BE-->>AD: 201 Created
    AD-->>A: Toast de confirmación
```

---

### 5.4 Flujo: autoría y publicación de una plantilla de diseño (rol ADMIN)

Es el flujo que conecta las dos aplicaciones: lo que un administrador publica aquí es exactamente lo que un ingeniero carga como base de sus cálculos.

```mermaid
flowchart TD
    A[Entrar a /templates] --> B{¿Plantilla nueva?}
    B -- sí --> C[Crear: nombre, código, subtipo]
    B -- no --> D[Abrir la existente]
    C --> E[Editor /templates/:id]
    D --> E
    E --> F[Añadir hojas y escribir celdas]
    F --> G[Aplicar formato, regiones y vinculaciones]
    G --> H{¿Panel de problemas vacío?}
    H -- no --> I[Corregir lo señalado]
    I --> F
    H -- sí --> J[Vista previa: resuelve fórmulas de diseño]
    J --> K{¿Los números son los esperados?}
    K -- no --> F
    K -- sí --> L[Publicar]
    L --> M{¿El servidor valida?}
    M -- no --> N[Se muestran los diagnósticos<br/>y no se publica nada]
    N --> F
    M -- sí --> O[Instantánea + volcado + versión + 1]
    O --> P[project-front sirve la nueva versión]
```

**Puntos de decisión que conviene entender:**

| Momento | Qué ocurre |
|---------|-----------|
| Mientras se escribe | La validación es local e inmediata; no consulta al servidor ni gasta una petición por fórmula. |
| Vista previa | Es el único momento en que las fórmulas de diseño se resuelven contra el motor cifrado. Fuera de ella, esas celdas se muestran como pendientes. |
| Publicar | El servidor vuelve a validar. Si hay problemas no se publica nada: la plantilla sigue en borrador y lo que ven los diseñadores no cambia. |
| Después de publicar | La versión anterior queda como instantánea recuperable. |

---

## 6. Roadmap de procesos por fases

A continuación se presenta la **organización de procesos** propuesta para las próximas fases del desarrollo, partiendo del estado actual del avance.

### 6.1 Línea de tiempo macro

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title Roadmap del Proyecto Rymel
    section Fase 0 — Línea base
    Documentación funcional y técnica          :done, p0a, 2026-04-15, 2026-05-06
    Auditoría de código y deuda técnica        :active, p0b, 2026-05-07, 14d
    section Fase 1 — Estabilización
    Cobertura de pruebas (umbral 80%)          : p1a, 2026-05-21, 21d
    Endurecimiento de seguridad (secrets, CORS): p1b, 2026-05-21, 14d
    Observabilidad (logs centralizados)        : p1c, 2026-06-04, 14d
    section Fase 2 — Completitud funcional
    Estados de diseño y aprobaciones           : p2a, 2026-06-18, 28d
    Versionado de normas y diseños             : p2b, 2026-07-02, 28d
    Reportería y exportación PDF/Excel         : p2c, 2026-07-16, 21d
    section Fase 3 — Integraciones
    Conector SAP en línea                      : p3a, 2026-08-06, 35d
    Sincronización Kompass Labs bidireccional  : p3b, 2026-08-20, 21d
    section Fase 4 — Escalabilidad y operación
    Contenerización y CI/CD                    : p4a, 2026-09-10, 21d
    Caché distribuido (Redis)                  : p4b, 2026-09-24, 14d
    Hardening producción y go-live             :crit, p4c, 2026-10-08, 21d
```

### 6.2 Fase 0 — Línea base documental (en cierre)

| Proceso | Descripción | Entregable | Estado |
|---------|-------------|------------|--------|
| Inventario funcional y técnico | Análisis de los 4 proyectos y documentación formal. | Paquete documental v1.0 (DOC-01 a DOC-04). | **Completado** |
| Auditoría de código y deuda técnica | Identificación de gaps, deuda y riesgos. | Reporte de hallazgos. | En curso |

### 6.2.1 Trabajo ejecutado entre v1.0.0 y v1.1.0

Entre la línea base documental y esta versión se incorporaron cinco áreas funcionales y un cambio arquitectónico de fondo. Se recogen aquí porque adelantan parte de lo previsto para las fases 1 y 2.

| Entrega | Descripción | Estado |
|---------|-------------|--------|
| Extracción del motor de fórmulas | `@rymel/formula-engine`: el motor deja de vivir duplicado en `project-front` y pasa a ser un paquete compartido con cero dependencias de runtime, sin `eval` y con 189 pruebas. | **Completado** (v1.8.0) |
| Contrato de plantillas | `@rymel/design-template`: forma canónica del documento, serialización, validación y diagnósticos, con 96 pruebas. | **Completado** (v2.0.0) |
| Administración de plantillas de diseño | Autoría, validación, publicación, versionado y revisiones, con editor tipo hoja de cálculo en `project-admin`. Migración de `project-front` al contrato. | **Completado** |
| Ciclo de vida de las fórmulas de diseño | Versionado, asignación a subtipos, análisis de impacto, recálculo explícito y bitácora de accesos a expresiones. | **Completado** |
| Ítems fantasma | Catálogo con rejilla A–T, longitudes derivadas e importación/exportación `.xlsx`. | **Completado** |
| Listas de materiales y reglas del código de diseño | Árboles de semielaborados y catálogos de composición del código. | **Completado** |

Dos consecuencias sobre las fases siguientes:

- **La fase 1 pierde parte de su alcance en pruebas.** Los paquetes compartidos y la administración de plantillas nacieron con pruebas y con scripts de verificación contra la base real. El esfuerzo restante se concentra en los módulos anteriores a esta versión.
- **La fase 2 gana una dependencia.** El versionado de normas y diseños debería reutilizar el modelo borrador–publicación ya probado en plantillas (DOC-03 §3.13.1) en vez de resolverlo de nuevo.

### 6.3 Fase 1 — Estabilización (4–6 semanas)

| Proceso | Descripción | Entregable |
|---------|-------------|------------|
| Pruebas automatizadas | Llevar la cobertura del backend al umbral configurado (80%) y agregar pruebas E2E mínimas en frontends. | Reporte de cobertura, suites de Jest y supertest, plan de E2E. |
| Endurecimiento de seguridad | Migrar secretos a un gestor (Azure Key Vault u otro), rotar JWT y `ENCRYPTION_KEY`, restringir CORS por entorno. | Documento de configuración de seguridad. |
| Observabilidad | Logs estructurados, métricas básicas y alertas (latencia, errores 5xx). | Stack de observabilidad operativo. |
| Validación de DTOs | Auditar todos los DTOs y reforzar `class-validator`. | Diff de validaciones reforzadas. |

### 6.4 Fase 2 — Completitud funcional (6–8 semanas)

| Proceso | Descripción | Entregable |
|---------|-------------|------------|
| Estados de diseño y aprobaciones | Implementar flujo Borrador → En revisión → Aprobado (DOC-03 §3.9). | Máquina de estados, endpoints de transición, UI de aprobación. |
| Versionado de normas y diseños | Mantener historial inmutable y revisiones publicables. | Módulo de versionado, migraciones y UI. |
| Reportería | Exportación de diseños y costos a PDF/Excel; tableros comparativos. | Servicio de reportes, plantillas. |
| UX de composición | Mejorar el lienzo de composición de elementos (drag-and-drop, validaciones inline). | Componentes refactorizados. |

### 6.5 Fase 3 — Integraciones (4–6 semanas)

| Proceso | Descripción | Entregable |
|---------|-------------|------------|
| Integración SAP | Conector en línea para sincronizar referencias y precios. | Microservicio o módulo `sap-connector`. |
| Sincronización Kompass Labs | Pasar de consulta puntual a sincronización periódica/bidireccional. | Job programado, conciliación de catálogo. |
| Webhooks y notificaciones | Notificar a sistemas externos eventos de aprobación/cierre. | Mecanismo de webhooks firmados. |

### 6.6 Fase 4 — Escalabilidad y operación (6–8 semanas)

| Proceso | Descripción | Entregable |
|---------|-------------|------------|
| Contenerización | Dockerfile y `docker-compose` para los 4 componentes. | Imágenes versionadas. |
| CI/CD | Pipelines de build, pruebas y despliegue por entorno. | Workflows (GitHub Actions / GitLab CI). |
| Caché distribuido | Redis para catálogos de alta lectura. | Capa de caché con invalidación controlada. |
| Hardening productivo | Pruebas de carga, plan de respaldo y recuperación. | Plan DRP, runbooks. |
| Go-live y soporte | Despliegue final y plan de soporte hipercare. | Acta de go-live. |

---

## 7. Procesos de gobernanza

### 7.1 Gestión de cambios

```mermaid
flowchart LR
    S[Solicitud de cambio] --> A[Análisis de impacto]
    A --> P{¿Aprobado?}
    P -- No --> R[Rechazado / archivado]
    P -- Sí --> D[Planificación en sprint]
    D --> I[Implementación]
    I --> Q[QA + UAT]
    Q --> X{¿Aprobado por cliente?}
    X -- No --> I
    X -- Sí --> M[Merge + despliegue]
    M --> C[Cierre de cambio + actualización docs]
```

### 7.2 Gestión de releases

| Tipo | Periodicidad | Contenido | Aprobación |
|------|--------------|-----------|------------|
| **Mayor** | Cierre de fase | Funcionalidad nueva | Cliente |
| **Menor** | Bisemanal | Mejoras y ajustes | PM + Tech Lead |
| **Hotfix** | Bajo demanda | Correcciones críticas | Tech Lead |

### 7.2.1 Gestión de los paquetes compartidos

Los paquetes compartidos tienen su propio ciclo, distinto del de las aplicaciones, porque su público son otros repositorios y no un usuario final.

| Regla | Detalle |
|-------|---------|
| Distribución | Repositorio Git, instalado con `github:JaviAPS94/<repo>#vX.Y.Z`. |
| Consumo | **Siempre por tag inmutable.** Ningún componente apunta a una rama. |
| Actualización | Cada consumidor decide cuándo sube de versión. Una publicación no debe cambiarle el resultado a un repositorio que no la pidió. |
| Versión mayor | Obligatoria si cambia el resultado numérico de una fórmula ya válida, aunque no cambie ninguna firma pública. Las notas de la versión declaran la divergencia. |
| Verificación previa a publicar | `npm run verify`: portabilidad, tipos, pruebas y compilación. La portabilidad falla si aparece una dependencia de runtime, una API de entorno o un `eval`. |

Este es el punto de gobernanza más delicado del sistema: un cambio aparentemente inocuo en el motor de fórmulas puede alterar números de diseños ya guardados. De ahí que el criterio de versión mayor no sea la firma pública sino el resultado.

### 7.3 Gestión de calidad

- **Definition of Ready** (DoR): historia con criterios de aceptación, mockups y dependencias resueltas.
- **Definition of Done** (DoD): código mergeado, pruebas pasando, cobertura no degradada, documentación de API actualizada, revisado por par.
- **UAT** por proceso de negocio antes de cada cierre de fase.

### 7.4 Gestión documental

- Toda nueva funcionalidad debe actualizar al menos uno de los documentos del paquete (`DOC-01` a `DOC-04`).
- Las versiones del paquete se incrementan en cada cierre de fase.
- El cliente firma la versión al cierre de cada fase.

---

## 8. Riesgos identificados y mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|:------------:|:-------:|------------|
| Filtración de la `ENCRYPTION_KEY` del Function Engine | Baja | Alto | Gestión por secret manager, rotación y aislamiento de red. |
| Inconsistencia entre referencias SAP locales y ERP del cliente | Media | Medio | Conector SAP en línea (Fase 3) y job de conciliación. |
| Crecimiento del catálogo (>10⁵ elementos) afectando rendimiento | Media | Medio | Indexación, paginación estricta, caché Redis (Fase 4). |
| Cambios normativos por país que rompan diseños existentes | Media | Alto | Versionado de normas (Fase 2) y advertencia visible en diseños afectados. |
| Pérdida de fórmulas si se pierde la clave de cifrado | Baja | Crítico | Custodia segura de claves y respaldos cifrados independientes. |

---

## 9. Indicadores de avance (KPIs propuestos)

| KPI | Meta | Frecuencia |
|-----|------|------------|
| Cobertura de pruebas backend | ≥ 80 % | Quincenal |
| Tiempo medio de respuesta API (P95) | ≤ 500 ms | Semanal |
| Disponibilidad mensual | ≥ 99,5 % | Mensual |
| Tickets de soporte críticos resueltos < 24h | ≥ 95 % | Mensual |
| Documentación actualizada por release | 100 % | Por release |

---

## 10. Cierre

Este paquete documental establece la **línea base v1.0** del avance funcional y técnico de la Plataforma Rymel y define la organización de procesos para las fases subsiguientes. Cualquier modificación posterior se gestionará a través del proceso de control de cambios descrito en §7.1, con actualización formal de los documentos correspondientes.

| Aprobación | Nombre | Cargo | Fecha | Firma |
|------------|--------|-------|-------|-------|
| Por el Cliente | | | | |
| Por el Equipo de Ingeniería | | | | |

---

## 11. Control de versiones del documento

| Versión | Fecha | Autor | Descripción del cambio |
|---------|-------|-------|------------------------|
| 1.0.0 | 2026-05-06 | Alex Pinaida | Línea base inicial: estructura web de las dos aplicaciones, mapas de navegación, flujos de usuario, roadmap por fases (0–4), gobernanza, riesgos y KPIs. |
| 1.1.0 | 2026-08-28 | Alex Pinaida | Mapa de navegación de `project-admin` ampliado a once pantallas, con la anatomía del editor de plantillas (§4.4). Nuevo flujo de autoría y publicación de una plantilla (§5.4). Registro del trabajo ejecutado entre v1.0.0 y v1.1.0 y su efecto sobre las fases siguientes (§6.2.1). Gobernanza de los paquetes compartidos (§7.2.1). |
