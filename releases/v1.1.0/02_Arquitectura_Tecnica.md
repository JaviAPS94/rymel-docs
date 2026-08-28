# DOC-02 — Documento de Arquitectura Técnica

**Proyecto:** Plataforma Rymel
**Cliente:** Rymel
**Versión:** 1.1.0
**Autor:** Alex Pinaida
**Fecha:** 2026-08-28

---

## 1. Introducción

### 1.1 Propósito

Este documento describe la arquitectura técnica de la **Plataforma Rymel**: sus componentes, sus tecnologías, su modelo de datos, sus integraciones, sus mecanismos de seguridad y su estrategia de despliegue. Sirve como referencia para los equipos de desarrollo, operaciones e integración.

### 1.2 Alcance

Cubre los seis componentes técnicos del sistema: cuatro desplegables y dos paquetes compartidos que se consumen como dependencia.

| Componente | Tipo | Puerto por defecto | Repositorio |
|------------|------|---------------------|-------------|
| `project-back` | API REST (NestJS) | `3000` | `Rymel/project-back` |
| `project-front` | SPA Web (React + Vite) | `5173` (dev) | `Rymel/project-front` |
| `project-admin` | SPA Web (React + Vite) | `5174` (dev) | `Rymel/project-admin` |
| `secure-function-engine-api` | Microservicio (NestJS) | `5000` | `Rymel/secure-function-engine-api` |
| `@rymel/formula-engine` | Paquete compartido (TypeScript) | — | `JaviAPS94/rymel-formula-engine` |
| `@rymel/design-template` | Paquete compartido (TypeScript) | — | `JaviAPS94/rymel-design-template` |

Los dos paquetes no se despliegan: se instalan en los componentes que los necesitan. Su incorporación es el cambio arquitectónico más relevante desde la versión 1.0.0 del paquete documental y se detalla en §2, §3.5, §3.6 y ADR-06.

---

## 2. Estilo arquitectónico

La plataforma adopta una arquitectura **cliente-servidor con segregación funcional, un microservicio especializado y un núcleo de cálculo compartido**:

- **Frontend** desacoplado en dos SPAs con responsabilidades distintas (operación vs administración).
- **Backend monolítico modular** organizado por dominio (NestJS), que actúa como Backend-for-Frontend único.
- **Microservicio dedicado** a operaciones criptográficas y evaluación de fórmulas, aislando un dominio sensible.
- **Paquetes compartidos** que concentran el cálculo de fórmulas y el contrato de las plantillas de diseño, de modo que los tres componentes que los usan produzcan el mismo resultado.
- **Base de datos relacional** central (MSSQL).
- **Integración con catálogo externo** de Kompass Labs vía REST.

### 2.1 Núcleo de cálculo compartido

Hasta la versión 1.0.0 el motor de fórmulas de las hojas de diseño vivía duplicado dentro de `project-front`. La consecuencia práctica es que un diseño recalculado en el servidor podía dejar de coincidir con lo que el usuario había visto en pantalla, sin que ninguno de los dos resultados fuera más confiable que el otro.

Ese motor se extrajo a **`@rymel/formula-engine`** y el contrato de las plantillas a **`@rymel/design-template`**. La regla que gobierna ambos paquetes es que **el resultado numérico forma parte del contrato**: un cambio que altere el valor de una fórmula ya válida se publica como versión mayor, aunque no modifique ninguna firma pública.

Los paquetes se distribuyen por repositorio Git y **se instalan fijados a un tag inmutable**, nunca a una rama:

```json
"@rymel/formula-engine": "github:JaviAPS94/rymel-formula-engine#v1.8.0",
"@rymel/design-template": "github:JaviAPS94/rymel-design-template#v2.0.0"
```

Cada consumidor fija su propia versión y actualiza cuando decide hacerlo. Una publicación no debe cambiarle el resultado a un repositorio que no la pidió.

| Consumidor | `@rymel/formula-engine` | `@rymel/design-template` |
|------------|------------------------|--------------------------|
| `project-back` | v1.6.0 | v2.0.0 |
| `project-front` | v1.8.0 | v2.0.0 |
| `project-admin` | v1.8.0 | v2.0.0 |

`project-back` permanece en v1.6.0 de forma deliberada: las versiones posteriores solo añaden utilidades de interfaz —la construcción de fórmulas señalando celdas— que el servidor no utiliza.

```mermaid
graph TB
    subgraph Cliente
        U1[Usuario Operación]
        U2[Administrador]
    end

    subgraph Capa de Presentación
        F[project-front<br/>React 19 + Vite + Redux Toolkit]
        AD[project-admin<br/>React 19 + Vite + Zustand]
    end

    subgraph Capa de Aplicación
        BE[project-back<br/>NestJS 10 + TypeORM]
        FE[secure-function-engine-api<br/>NestJS 11 + crypto-js + mathjs]
    end

    subgraph Paquetes compartidos
        MOT["@rymel/formula-engine<br/>motor de fórmulas"]
        CON["@rymel/design-template<br/>contrato de plantillas"]
    end

    subgraph Capa de Datos
        DB[(MSSQL Server)]
    end

    subgraph Servicios Externos
        KL[Kompass Labs<br/>rymelapi.kompasslabs.com]
        SAP[Sistema SAP<br/>referencias de elementos]
    end

    U1 --> F
    U2 --> AD
    F -- REST/JSON + JWT --> BE
    AD -- REST/JSON + JWT --> BE
    BE -- TypeORM --> DB
    BE -- REST interno --> FE
    BE -- HTTPS + API Key --> KL
    BE -. referencia SAP .-> SAP

    F -.- MOT
    AD -.- MOT
    BE -.- MOT
    F -.- CON
    AD -.- CON
    BE -.- CON
```

---

## 3. Stack tecnológico consolidado

### 3.1 `project-back` (núcleo del sistema)

| Categoría | Tecnología | Versión |
|-----------|------------|---------|
| Framework | NestJS | 10.x |
| Lenguaje | TypeScript | 5.x |
| ORM | TypeORM | 0.3.x |
| Base de datos | Microsoft SQL Server | 2019+ |
| Autenticación | `@nestjs/jwt`, `@nestjs/passport`, `passport-jwt` | — |
| Hashing | bcrypt | 6.x |
| Validación | class-validator, class-transformer | — |
| Documentación API | `@nestjs/swagger` + Swagger UI | 7.x |
| Cliente HTTP | `@nestjs/axios` (Axios) | — |
| Subida de archivos | multer | 1.4.x |
| Pruebas | Jest, supertest | 29.x |

### 3.2 `project-front` (aplicación de operación)

| Categoría | Tecnología | Versión |
|-----------|------------|---------|
| Framework | React | 19.x |
| Build | Vite | 5.x |
| Lenguaje | TypeScript | 5.x |
| Estado global | Redux Toolkit + RTK Query | 2.x |
| Routing | React Router DOM | 6.x |
| Estilos | Tailwind CSS | 3.x |
| Visualización | Chart.js + react-chartjs-2 | 4.x / 5.x |
| Cálculo cliente | mathjs | 14.x |
| Decodificación JWT | jwt-decode | 4.x |
| Lectura de documentos | mammoth | 1.x |
| Iconografía | lucide-react, react-icons | — |

### 3.3 `project-admin` (consola administrativa)

| Categoría | Tecnología | Versión |
|-----------|------------|---------|
| Framework | React | 19.x |
| Build | Vite | 7.x |
| Lenguaje | TypeScript | 5.9 |
| Estado global | Zustand | 5.x |
| Estado servidor | TanStack React Query | 5.x |
| Routing | wouter | 3.x |
| HTTP | Axios + interceptores | 1.x |
| Estilos | Tailwind CSS v4 | 4.x |
| Notificaciones | sonner | 2.x |
| Iconografía | @tabler/icons-react | 3.x |

### 3.4 `secure-function-engine-api` (motor seguro de funciones)

| Categoría | Tecnología | Versión |
|-----------|------------|---------|
| Framework | NestJS | 11.x |
| Lenguaje | TypeScript | 5.7 |
| Cifrado | crypto-js, node-forge | 4.x / 1.3 |
| Evaluación matemática | mathjs | 14.x |
| HTTP | node-fetch | 2.x |
| Configuración | dotenv | 16.x |

### 3.5 `@rymel/formula-engine` (motor de fórmulas)

| Categoría | Tecnología | Versión |
|-----------|------------|---------|
| Lenguaje | TypeScript | 5.9 |
| Dependencias de runtime | ninguna | — |
| Formatos de distribución | ESM + CommonJS | — |
| Pruebas | Vitest | 4.x |
| Versión vigente | — | 1.8.0 |

Dos restricciones gobiernan el paquete y se verifican en cada compilación con `npm run check:deps`:

1. **Cero dependencias de runtime y ninguna API de Node ni del navegador.** El mismo código tiene que dar el mismo número en el servidor y en el navegador.
2. **Nada de `eval` ni `new Function`.** Las fórmulas se analizan —tokenización, notación polaca inversa, evaluación sobre pila—, no se ejecutan como JavaScript. Una fórmula puede provenir de un `.xlsx` cargado por un usuario.

Responsabilidades:

- Evaluación de fórmulas de hoja de cálculo, con funciones incorporadas en español y su alias en inglés (`SUMA/SUM`, `SI/IF`, `BUSCARV/VLOOKUP`, trigonométricas, redondeo, texto).
- Grafo de dependencias entre celdas y orden de recálculo, con detección de ciclos.
- Referencias entre hojas (`Hoja1!A1`) y entre instancias de un mismo diseño (`costos:Hoja1!A1`).
- Reconocimiento, ordenación y **agrupación por lote** de las llamadas a fórmulas de diseño cifradas, cuya resolución se delega en un puerto que inyecta el consumidor.
- Análisis estático de una hoja sin evaluarla (`analyzeSheet`): sintaxis, hojas inexistentes, funciones desconocidas, aridad incorrecta y ciclos.
- Máquina de estados para construir fórmulas señalando celdas, compartida por el diseñador y el editor de plantillas.

Dos particularidades documentadas del motor, heredadas del evaluador anterior y conservadas para no alterar el resultado de los diseños ya guardados:

- Los argumentos se separan con `,` **o con `;`**, indistintamente. El `;` es lo que produce Excel en la configuración regional en la que se escriben las plantillas.
- En `BUSCARV`, el cuarto argumento **está invertido respecto de Excel**: `TRUE` significa búsqueda exacta. Alinearlo cambiaría números ya calculados, de modo que es una decisión con verificación en sombra por delante, no una corrección pendiente.

### 3.6 `@rymel/design-template` (contrato de plantillas)

| Categoría | Tecnología | Versión |
|-----------|------------|---------|
| Lenguaje | TypeScript | 5.9 |
| Dependencias de runtime | ninguna | — |
| Pruebas | Vitest | 4.x |
| Versión vigente | — | 2.0.0 |

Define la forma canónica de una plantilla de diseño —`TemplateDocument`, `TemplateSheet`, `TemplateCell`— y las funciones que traducen entre esa forma y la persistida en base de datos (`readTemplate` / `writeTemplate`, `readSheet` / `writeSheet`).

Concentra además:

- **Validación** de un documento antes de publicarlo: hojas sin nombre o repetidas, celdas fuera de la rejilla de 250 × 50, fórmulas inválidas.
- **Diagnósticos** por celda, apoyados en el análisis estático del motor.
- **Normalización de decimales con coma**, que el motor trunca dentro de una fórmula.
- **Celdas de gráfico** (`DRAW:`), que no son fórmulas y no registran precedentes.

La versión 2.0.0 retiró cuatro campos espejo que duplicaban información ya presente en el documento. El paquete mantiene un mecanismo explícito de campos obsoletos (`DEPRECATED_FIELDS` / `RETIRED_FIELDS`) que declara en qué versión desaparece cada uno.

---

## 4. Vista de componentes

```mermaid
graph LR
    subgraph project-front
        FP[Pages<br/>Login / Norms / Designs]
        FC[Context<br/>Auth, Norm]
        FS[Store<br/>RTK Query APIs]
        FSS[SpreadSheet<br/>diseñador tipo Excel]
    end

    subgraph project-admin
        AP[Pages<br/>Users / Fórmulas / Plantillas<br/>Fantasmas / BOM / Reglas de código]
        AS[Services<br/>api.ts + servicios por dominio]
        AZ[Zustand authStore]
        AG[Editor de plantillas<br/>rejilla virtualizada]
    end

    subgraph project-back
        AUTH[AuthModule]
        USR[UsersModule]
        CO[CountryModule]
        NM[NormModule]
        EL[ElementModule]
        TY[TypeModule]
        ST[SubTypeModule]
        FD[FieldModule]
        DS[DesignModule]
        CT[CostsModule]
        AC[AccesoryModule]
        SF[SemiFinishedModule]
        PH[PhantomItemModule]
        BOM[BillOfMaterialsModule]
        DCR[DesignCodeRulesModule]
    end

    subgraph secure-function-engine-api
        FENGINE[FunctionEngineModule]
    end

    subgraph Paquetes compartidos
        MOT["@rymel/formula-engine"]
        CON["@rymel/design-template"]
    end

    FP --> FS
    FS --> AUTH
    FS --> NM
    FS --> EL
    FS --> DS
    FS --> CO
    FS --> TY
    FSS -.- MOT
    FSS -.- CON

    AP --> AS
    AS --> AUTH
    AS --> USR
    AS --> DS
    AS --> PH
    AS --> BOM
    AS --> DCR
    AZ --- AS
    AG -.- MOT
    AG -.- CON

    DS --> FENGINE
    DS -.- MOT
    DS -.- CON
    AC --> KOMP[Kompass Labs API]
```

`DesignModule` concentra el dominio de diseño y expone tres superficies distintas: la de operación que consume `project-front`, la de administración de fórmulas de diseño (`admin/design-functions`) y la de administración de plantillas (`admin/templates`), ambas restringidas al rol `ADMIN`.

---

## 5. Modelo de datos

### 5.1 Diagrama Entidad-Relación

```mermaid
erDiagram
    USER ||--o{ USER_AUDIT : "se registra como"
    COUNTRY ||--o{ NORM : "regula"
    NORM ||--o{ NORM_SPECIFICATION : "detalla"
    NORM ||--o{ ELEMENT : "incluye"
    FIELD ||--o{ TYPE : "agrupa"
    TYPE ||--o{ SUBTYPE : "clasifica"
    SUBTYPE ||--o{ ELEMENT : "tipifica"
    ELEMENT }o--|| TYPE : "pertenece"
    ELEMENT }o--|| SUBTYPE : "pertenece"
    DESIGN ||--o{ DESIGN_TYPE : "categoriza"
    DESIGN_TYPE ||--o{ DESIGN_SUBTYPE : "subdivide"
    DESIGN ||--o{ DESIGN_ELEMENT : "compone"
    DESIGN ||--o{ DESIGN_FUNCTION : "calcula"
    DESIGN_SUBTYPE ||--o{ DESIGN_SUBTYPE_FUNCTION : "asocia"
    DESIGN ||--o{ SUB_DESIGN : "desglosa"
    DESIGN ||--o{ TEMPLATE : "documenta"
    TEMPLATE ||--o{ SHEET : "compone"
    DESIGN ||--o{ COST : "valoriza"
    COST ||--o{ SUB_COST : "desglosa"
    DESIGN ||--o{ SPECIAL_ITEM : "incluye"
    DESIGN ||--o{ SEMI_FINISHED : "incorpora"

    USER {
        uuid id PK
        string email UK
        string passwordHash
        string name
        string roles
        boolean isActive
        timestamp createdAt
        timestamp updatedAt
    }
    COUNTRY {
        uuid id PK
        string code UK
        string name
    }
    NORM {
        uuid id PK
        uuid countryId FK
        string code
        string name
        string filePath
    }
    NORM_SPECIFICATION {
        uuid id PK
        uuid normId FK
        string description
    }
    FIELD {
        uuid id PK
        text name
    }
    TYPE {
        uuid id PK
        uuid fieldId FK
        string name
    }
    SUBTYPE {
        uuid id PK
        uuid typeId FK
        string code
        string specification
        string name
    }
    ELEMENT {
        uuid id PK
        uuid normId FK
        uuid typeId FK
        uuid subTypeId FK
        string sapReference
        string code
        string description
        string unit
    }
    DESIGN {
        uuid id PK
        string code
        string name
    }
    DESIGN_TYPE {
        uuid id PK
        uuid designId FK
        string name
    }
    DESIGN_SUBTYPE {
        uuid id PK
        uuid designTypeId FK
        string name
    }
    DESIGN_ELEMENT {
        uuid id PK
        uuid designId FK
        uuid elementId FK
        decimal quantity
    }
    DESIGN_FUNCTION {
        uuid id PK
        uuid designId FK
        string code
        text encryptedFunction
        json constants
    }
    DESIGN_SUBTYPE_FUNCTION {
        uuid id PK
        uuid designSubTypeId FK
        uuid designFunctionId FK
    }
    SUB_DESIGN {
        uuid id PK
        uuid designId FK
        json data
    }
    TEMPLATE {
        uuid id PK
        uuid designSubTypeId FK
        string code
        string type
        string description
        string status
        int version
        string contractVersion
    }
    SHEET {
        uuid id PK
        uuid templateId FK
        string content
    }
    TEMPLATE_DRAFT {
        uuid id PK
        uuid templateId FK
        string document
        timestamp updatedAt
    }
    TEMPLATE_REVISION {
        uuid id PK
        uuid templateId FK
        int version
        string document
        timestamp createdAt
    }
    COST {
        uuid id PK
        uuid designId FK
        decimal total
    }
    SUB_COST {
        uuid id PK
        uuid costId FK
        string concept
        decimal amount
    }
    SPECIAL_ITEM {
        uuid id PK
        uuid designId FK
        string description
    }
    SEMI_FINISHED {
        uuid id PK
        string code
        string description
    }
    USER_AUDIT {
        uuid id PK
        uuid userId FK
        string field
        string oldValue
        string newValue
        timestamp changedAt
    }
    DESIGN_FUNCTION_VERSION {
        uuid id PK
        uuid designFunctionId FK
        int version
        string expression
        string variables
        string constants
        bool isCurrent
        string createdBy
    }
    DESIGN_FUNCTION_ACCESS_LOG {
        uuid id PK
        uuid designFunctionId FK
        uuid designFunctionVersionId FK
        uuid userId FK
        string userEmail
        string outcome
        timestamp createdAt
    }
    DESIGN_SUBTYPE_FUNCTION {
        uuid id PK
        uuid designSubtypeId FK
        uuid designFunctionId FK
    }
    SUB_DESIGN_RECALCULATION {
        uuid id PK
        uuid subDesignId FK
        timestamp recalculatedAt
        string outcome
    }
    PHANTOM_ITEM {
        uuid id PK
        string itemCode
        string finishedProductType
        string workInProcessType
        string phantomRootCode
        string kvaRatingStandard
        string reference
        string itemDescription
        string shortDescription
        string unitOfMeasure
        int referenceLengthLimit
        string formulaOverrides
    }
    PHANTOM_ITEM_COMPONENT {
        uuid id PK
        uuid phantomItemId FK
        int sortOrder
        string componentItemCode
        string description
        decimal baseQuantity
        decimal requiredQuantity
        decimal requiredQuantityPerUnit
        string componentUnitOfMeasure
        decimal wastePercentage
        string consumptionWarehouse
        string formulaOverrides
    }
    BILL_OF_MATERIALS {
        uuid id PK
        string name
        string description
    }
    BILL_OF_MATERIALS_NODE {
        uuid id PK
        uuid billOfMaterialsId FK
        uuid parentId FK
        uuid semiFinishedId FK
        decimal quantity
    }
    DESIGN_CODE_POWER_LETTER {
        uuid id PK
        string letter
        decimal rangeFrom
        decimal rangeTo
    }
    DESIGN_CODE_SAP_SEGMENT_MAPPING {
        uuid id PK
        string segmentName
        string value
    }
    DESIGN_CODE_SUFFIX_FORMAT {
        uuid id PK
        string pattern
    }

    TEMPLATE ||--o| TEMPLATE_DRAFT : "tiene borrador"
    TEMPLATE ||--o{ TEMPLATE_REVISION : "conserva instantáneas"
    DESIGN_FUNCTION ||--o{ DESIGN_FUNCTION_VERSION : versiona
    DESIGN_FUNCTION ||--o{ DESIGN_FUNCTION_ACCESS_LOG : audita
    DESIGN_FUNCTION ||--o{ DESIGN_SUBTYPE_FUNCTION : "se asigna a"
    PHANTOM_ITEM ||--o{ PHANTOM_ITEM_COMPONENT : contiene
    BILL_OF_MATERIALS ||--o{ BILL_OF_MATERIALS_NODE : contiene
    BILL_OF_MATERIALS_NODE ||--o{ BILL_OF_MATERIALS_NODE : "se anida en"
```

> **Nota:** El esquema se ha derivado del análisis de las migraciones de TypeORM presentes en `project-back/src/db/migrations/`. Algunos campos auxiliares se omiten para legibilidad.

Tres observaciones sobre el modelo introducido después de la v1.0.0:

- **Las longitudes de un ítem fantasma no se almacenan.** `PHANTOM_ITEM` guarda la referencia y las descripciones; sus tres longitudes derivadas se calculan al leer. Persistir un valor derivado significa que puede quedar en desacuerdo con la fórmula que lo produce.
- **El documento de una plantilla vive en `TEMPLATE_DRAFT` mientras se edita.** Las filas de `TEMPLATE` y `SHEET` son siempre la versión publicada, lo que permite que un administrador trabaje sin que los diseñadores vean cambios a medias (§9.4).
- **`DESIGN_FUNCTION_ACCESS_LOG` no contiene la expresión**, ni cifrada ni en claro. Registra que hubo acceso y quién lo hizo (§7.3).

### 5.2 Migraciones versionadas

El proyecto cuenta con un historial completo y trazable de migraciones:

```
1725400986639-initial.ts                   → Esquema base
1731034188496-subtype.ts                    → Adición de SubType
1734228374747-semifinished.ts               → Catálogo de semielaborados
1734303557223-country-code.ts               → Código ISO de país
1735256664271-subtype-code-specification.ts → Campos code y specification en SubType
1735330413350-special-item.ts               → Items especiales
1735330608577-sap-reference.ts              → Referencia SAP en Element
1742269102879-norm-file.ts                  → Adjunto de archivo en Norm
1745805671356-design.ts                     → Módulo de diseño
1748477764697-design-function-code.ts       → Código de función de diseño
1748898299167-design-function-constants.ts  → Constantes en funciones
1752537428010-templates.ts                  → Plantillas de diseño
1752621506601-template-description.ts       → Descripción en plantilla
1753134579961-sub-design-data.ts            → Datos de subdiseño
1753474504294-design-with-subtype.ts        → Relación diseño-subtipo
1759807970227-subtype-design-type-relations → Relaciones cruzadas
1764034622905-auth-user.ts                  → Refuerzo de autenticación
1764901127685-user-audit-fields.ts          → Auditoría de usuarios
1768097892882-costs.ts                      → Módulo de costos
1771559492573-template-sheets.ts            → Hojas de plantilla
1780272000000-bill-of-materials.ts          → Listas de materiales y sus nodos
1784086342226-design-code-rules.ts          → Catálogos de reglas del código de diseño
1785300000000-design-code-rules-range.ts    → Rangos en las letras de potencia y tensión
1786000000000-fantasma.ts                   → Ítems fantasma y sus componentes
1786100000000-phantom-item-english-naming.ts→ Normalización de nombres a inglés
1787000000000-design-function-versions.ts   → Versionado de fórmulas de diseño
1787100000000-design-function-access-log.ts → Bitácora de accesos a expresiones
1787200000000-sub-design-recalculation.ts   → Registro de recálculo de sub-diseños
1788000000000-template-publication.ts       → Estado, versión y versión de contrato
1788100000000-sheet-nvarchar.ts             → Hojas a nvarchar(max)
1788200000000-template-normalization.ts     → Normalización del documento persistido
1788300000000-template-draft.ts             → Borrador de plantilla
1788400000000-retire-mirror-fields.ts       → Retiro de los cuatro campos espejo
```

Las migraciones posteriores a `1780272000000` corresponden a las funcionalidades incorporadas después de la línea base documental v1.0.0.

**Reversibilidad byte a byte.** Las migraciones que transforman datos —`template-normalization`, `retire-mirror-fields`— se validaron con un ensayo previo sobre una copia de la base que compara el resultado de revertir contra el contenido original. Una migración de datos que no se puede deshacer sin pérdida no es reversible aunque tenga método `down`.

---

## 6. Vista de despliegue

### 6.1 Topología de referencia (entorno productivo)

```mermaid
graph TB
    subgraph Internet
        UA[Usuarios autenticados]
    end

    subgraph DMZ
        LB[Reverse Proxy<br/>Nginx / Traefik]
    end

    subgraph Aplicación
        FRONT[project-front<br/>activos estáticos]
        ADMIN[project-admin<br/>activos estáticos]
        BACK[project-back<br/>Node.js LTS<br/>contenedor]
        FUNC[secure-function-engine-api<br/>Node.js LTS<br/>contenedor]
    end

    subgraph Datos
        DB[(MSSQL<br/>Servidor dedicado)]
    end

    subgraph Externo
        KL[Kompass Labs API]
    end

    UA -->|HTTPS 443| LB
    LB -->|/| FRONT
    LB -->|/admin| ADMIN
    LB -->|/api| BACK
    BACK --> FUNC
    BACK --> DB
    BACK -->|HTTPS| KL
```

### 6.2 Variables de entorno relevantes

| Componente | Variable | Propósito |
|------------|----------|-----------|
| `project-back` | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Conexión a MSSQL |
| `project-back` | `JWT_SECRET`, `JWT_EXPIRES_IN` | Firma y vigencia de tokens |
| `project-back` | `FUNCTION_ENGINE_URL` | URL del microservicio de funciones |
| `project-back` | `KOMPASS_API_URL`, `KOMPASS_API_KEY` | Integración externa |
| `project-back` | `CORS_ORIGINS` | Orígenes web autorizados |
| `secure-function-engine-api` | `ENCRYPTION_KEY` | Clave simétrica de cifrado |
| `project-front` | `VITE_REACT_APP_API_URL` | URL del backend |
| `project-admin` | `VITE_API_URL` | URL del backend |

> **Recomendación de seguridad:** rotar las claves y secretos al menos cada 90 días y mantenerlos en un gestor de secretos (Azure Key Vault, AWS Secrets Manager o HashiCorp Vault).

---

## 7. Seguridad

### 7.1 Autenticación

- Esquema **stateless** basado en JWT firmado con HS256.
- Login expone únicamente `POST /auth/login`; resto de endpoints exigen `Authorization: Bearer <token>`.
- El frontend almacena el token en `localStorage`; el cliente HTTP (Axios o RTK Query) inyecta la cabecera automáticamente.
- El interceptor de respuestas trata el código `401` redirigiendo al login.

### 7.2 Autorización (RBAC)

```mermaid
flowchart LR
    R[Solicitud HTTP] --> J[JwtAuthGuard]
    J -->|JWT inválido| X[401 Unauthorized]
    J -->|JWT válido| RG[RolesGuard]
    RG -->|Rol no autorizado| Y[403 Forbidden]
    RG -->|Rol autorizado| C[Controlador del módulo]
```

| Rol | Acceso |
|-----|--------|
| **ADMIN** | Total. |
| **NORM** | Módulos de Country, Norm, Element, Type, SubType, Field. |
| **DESIGN** | Módulos de Design, Cost, Element (lectura), SubType (lectura). |

### 7.3 Cifrado de funciones de diseño

- Las fórmulas se cifran con cifrado simétrico (AES vía `crypto-js`).
- La clave se gestiona como variable de entorno en `secure-function-engine-api`.
- Las fórmulas viajan cifradas entre `project-back` y `secure-function-engine-api`.
- El microservicio descifra solo en memoria, evalúa con `mathjs` y retorna el resultado numérico.
- En logs y trazas no se expone la fórmula descifrada.

**Superficie de descifrado.** Existe un único punto en `project-back` capaz de obtener el texto plano de una expresión: el método `revealExpression` del servicio de versiones, que atiende el detalle de edición (`GET admin/design-functions/:id`). Ninguna otra respuesta de la API devuelve la expresión: ni el listado, ni el historial de versiones, ni el cálculo.

**Bitácora de accesos.** Cada intento de lectura escribe una fila en `design_function_access_log`, incluso cuando el descifrado falla: saber que alguien intentó leer una fórmula interesa tanto como saber que la leyó.

| Se registra | No se registra |
|-------------|----------------|
| Fórmula y versión consultadas | La expresión, ni cifrada ni en claro |
| Identificador y correo del usuario | — |
| Resultado (`lectura` / `fallo`) | — |
| Fecha y hora | — |

La expresión queda deliberadamente fuera: una bitácora que la incluyera anularía el cifrado, porque las bitácoras acaban en sistemas con menos control que la propia tabla.

### 7.4 Otros controles

- **CORS** restringido a los orígenes legítimos (`localhost:5173`, `localhost:5174` en desarrollo; dominios productivos en operación).
- **Validación de entrada** mediante DTOs con `class-validator` en todos los controladores.
- **Hashing** de contraseñas con bcrypt.
- **Auditoría** de usuarios (createdBy, updatedBy, timestamps).

---

## 8. Integraciones externas

### 8.1 Kompass Labs (catálogo de inventario)

| Atributo | Valor |
|----------|-------|
| Base URL | `https://rymelapi.kompasslabs.com` |
| Endpoint principal | `POST /api/DocumentInbox/getItems` |
| Autenticación | API Key en cabecera |
| Caso de uso | Consulta de accesorios y componentes para enriquecer el catálogo interno. |
| Patrón | Fachada en `AccesoryModule` del backend; el frontend nunca llama directamente. |

### 8.2 SAP (referencia)

- Los elementos contienen el atributo `sapReference` que actúa como puente lógico hacia el ERP del cliente.
- No se realiza integración en línea con SAP en la fase actual; está prevista como evolución (ver DOC-04 §6).

### 8.3 Function Engine (interno)

| Atributo | Valor |
|----------|-------|
| Base URL | `http://function-engine:5000` (resolución por DNS interno) |
| Endpoints | `POST /function-engine/encrypt`, `POST /function-engine/evaluate-function` |
| Patrón | Sidecar/microservicio detrás de la red privada; no expuesto a Internet. |

---

## 9. Vista de procesos (interacciones clave)

### 9.1 Inicio de sesión

```mermaid
sequenceDiagram
    participant U as Usuario
    participant FE as Frontend (front/admin)
    participant BE as project-back
    participant DB as MSSQL

    U->>FE: Email + contraseña
    FE->>BE: POST /auth/login {email, password, app}
    BE->>DB: SELECT user WHERE email = ?
    DB-->>BE: Usuario + hash + roles + isActive
    BE->>BE: bcrypt.compare()
    alt credenciales válidas e isActive
        BE-->>FE: 200 OK { token JWT }
        FE->>FE: Persiste token + decodifica roles
        FE-->>U: Redirección al panel
    else credenciales inválidas
        BE-->>FE: 401 Unauthorized
        FE-->>U: Mensaje de error
    end
```

### 9.2 Creación de diseño con función cifrada

```mermaid
sequenceDiagram
    participant U as Ingeniero
    participant FE as project-front
    participant BE as project-back
    participant FN as function-engine
    participant DB as MSSQL

    U->>FE: Define diseño y fórmula
    FE->>BE: POST /design (cabecera + función plana)
    BE->>FN: POST /function-engine/encrypt {plainTextFunction}
    FN-->>BE: { encrypted }
    BE->>DB: INSERT design, design_function (cifrada)
    DB-->>BE: OK
    BE-->>FE: 201 Created (sin fórmula plana)
    FE-->>U: Confirmación
```

### 9.3 Evaluación de función cifrada

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as project-back
    participant FN as function-engine
    participant DB as MSSQL

    FE->>BE: GET /design/:id/evaluate?params=...
    BE->>DB: SELECT design_function WHERE designId
    DB-->>BE: { encryptedFunction, constants }
    BE->>FN: POST /function-engine/evaluate-function
    FN->>FN: Descifra y evalúa con mathjs
    FN-->>BE: { result }
    BE-->>FE: 200 OK { result }
```

### 9.4 Publicación de una plantilla de diseño

```mermaid
sequenceDiagram
    actor A as Administrador
    participant AD as project-admin
    participant BE as project-back
    participant DB as MSSQL
    participant F as project-front

    A->>AD: Edita celdas, formatos y hojas
    Note over AD: Valida en el navegador con<br/>@rymel/design-template (sin red)
    AD->>BE: PUT admin/templates/:id/sheets (estructura)
    AD->>BE: PUT admin/templates/:id/sheets/:name (contenido)
    BE->>DB: Escribe el documento en template_draft
    Note over DB: template y sheet siguen<br/>conteniendo lo publicado

    A->>AD: Publicar
    AD->>BE: POST admin/templates/:id/publish
    BE->>BE: Vuelve a validar el documento
    alt Hay diagnósticos
        BE-->>AD: 400 con la lista de problemas
    else Documento válido
        BE->>DB: Guarda instantánea en template_revision
        BE->>DB: Vuelca el borrador a template y sheet
        BE->>DB: version + 1, status = PUBLISHED
        BE-->>AD: Publicada
        F->>BE: GET de la biblioteca de plantillas
        BE-->>F: Solo plantillas publicadas
    end
```

La validación ocurre dos veces a propósito. La del navegador es inmediata y no gasta red; la del servidor es la que decide, porque el navegador no es la autoridad sobre lo que entra a la base de datos.

---

## 10. Calidad y observabilidad

| Aspecto | Práctica adoptada |
|---------|-------------------|
| Pruebas unitarias | Jest + ts-jest, umbral 80% en backend (configurado en `jest.coverageThreshold`). |
| Pruebas E2E | supertest (estructura preparada en `test/`). |
| Linting | ESLint con configuración compartida en cada proyecto. |
| Formato | Prettier en backends y ESLint en frontends. |
| Migraciones | Versionadas y reproducibles vía TypeORM CLI (`npm run migration:run`). |
| Documentación viva | Swagger UI expuesto en `/api/docs` del backend. |
| Logs | Logger nativo de NestJS; recomendado integración futura con ELK/Datadog. |
| Pruebas de los paquetes compartidos | Vitest. `@rymel/formula-engine`: 189 pruebas, incluidas las de compatibilidad contra una plantilla real de producción. `@rymel/design-template`: 96 pruebas, con un volcado literal de la tabla `template` como fixture. |
| Verificación de portabilidad | `npm run check:deps` en cada paquete compartido: falla la compilación si aparece una dependencia de runtime, una API de Node o del navegador, o un `eval`. |
| Scripts de verificación contra datos reales | `project-back/src/db/scripts/` contiene comprobaciones de solo lectura que se ejecutan contra la base: ensayo de migraciones, reversibilidad byte a byte, integridad de la bitácora de accesos y coherencia del filtro de fórmulas por subtipo. |

**Verificación contra el entorno real.** Varias afirmaciones del sistema no se pueden comprobar leyendo código —qué funciones acepta el motor cifrado, si la bitácora de accesos se está escribiendo, si el filtro por subtipo devuelve lo asignado— y se comprueban con scripts que interrogan al servicio o a la base. Una promesa de auditoría que no se cumple es peor que no hacerla.

---

## 11. Decisiones arquitectónicas registradas (ADR resumido)

| ADR | Decisión | Razón |
|-----|----------|-------|
| **ADR-01** | Frontend dividido en dos SPAs (operación vs admin) | Aislar superficie de ataque del módulo administrativo y permitir despliegues independientes. |
| **ADR-02** | Microservicio dedicado para cifrado y evaluación de funciones | Limitar el alcance de la clave criptográfica y permitir endurecimiento independiente. |
| **ADR-03** | Persistencia centralizada en MSSQL | Compatibilidad con la infraestructura del cliente y disponibilidad de TypeORM como ORM probado. |
| **ADR-04** | RTK Query en `project-front`, React Query + Zustand en `project-admin` | El equipo administrativo es más reciente; se eligió un stack más liviano para reducir overhead. Se mantiene RTK Query en `project-front` por la complejidad de su caché de catálogos. |
| **ADR-05** | Migraciones versionadas obligatorias | Trazabilidad completa del esquema y reproducibilidad de despliegues. |
| **ADR-06** | Motor de fórmulas y contrato de plantillas en paquetes compartidos, consumidos por tag inmutable | Con el motor duplicado, un diseño recalculado en el servidor podía dejar de coincidir con lo que el usuario vio en pantalla. El tag inmutable evita que una publicación cambie el resultado de un repositorio que no la pidió. |
| **ADR-07** | Cero dependencias de runtime y prohibición de `eval` en los paquetes compartidos | El mismo código corre en navegador y en servidor, y una fórmula puede provenir de un archivo cargado por un usuario. Se verifica en cada compilación. |
| **ADR-08** | El resultado numérico es parte del contrato: alterarlo exige versión mayor | Un cambio de valor en una fórmula ya válida afecta a diseños guardados. Debe ser una decisión explícita, no un efecto colateral de una corrección. |
| **ADR-09** | El borrador de una plantilla se guarda como documento completo, aparte de lo publicado | Permite editar sin que los diseñadores vean estados intermedios, y hace que publicar sea un volcado atómico en vez de una secuencia de escrituras parciales. |
| **ADR-10** | Las longitudes derivadas de un ítem fantasma no se persisten | Un valor derivado almacenado puede quedar en desacuerdo con la fórmula que lo produce, y el desacuerdo no se nota hasta que alguien compara. |

---

## 12. Roadmap técnico (alto nivel)

Se desarrolla con detalle en DOC-04 §6. Resumen:

1. **Fase de endurecimiento:** secret manager, rotación de claves, hardening de CORS, observabilidad centralizada.
2. **Fase de integraciones:** conector SAP en línea, sincronización bidireccional con Kompass Labs.
3. **Fase de escalabilidad:** caché distribuido (Redis), separación de motores de lectura/escritura, contenerización completa.
4. **Fase de evolución funcional:** versionado de normas y diseños, flujos de aprobación, reportería avanzada.

---

## 13. Control de versiones del documento

| Versión | Fecha | Autor | Descripción del cambio |
|---------|-------|-------|------------------------|
| 1.0.0 | 2026-05-06 | Alex Pinaida | Línea base inicial: estilo arquitectónico, stack consolidado, modelo de datos, vista de despliegue, seguridad, integraciones, ADRs y roadmap técnico. |
| 1.1.0 | 2026-08-28 | Alex Pinaida | Incorporación de los dos paquetes compartidos (`@rymel/formula-engine`, `@rymel/design-template`) al alcance, con su política de consumo por tag inmutable (§1.2, §2.1, §3.5, §3.6). Vista de componentes actualizada con los módulos añadidos. Modelo de datos ampliado con borrador y revisiones de plantilla, versionado y bitácora de fórmulas de diseño, ítems fantasma, listas de materiales y reglas del código de diseño. Nueva secuencia de publicación de plantilla (§9.4). Bitácora de accesos documentada en §7.3. ADR-06 a ADR-10. |
