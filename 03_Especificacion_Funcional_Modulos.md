# DOC-03 — Especificación Funcional y Módulos del Sistema

**Proyecto:** Plataforma Rymel
**Cliente:** Rymel
**Versión:** 1.1.0
**Autor:** Alex Pinaida
**Fecha:** 2026-08-28

---

## 1. Introducción

Este documento detalla la **especificación funcional** de la Plataforma Rymel a nivel de módulo. Para cada módulo se describen su responsabilidad, sus entidades de dominio, sus operaciones expuestas, sus reglas de negocio y sus dependencias.

El sistema se organiza en **doce módulos de negocio** en el backend, dos **aplicaciones frontend** y un **microservicio criptográfico**.

---

## 2. Mapa funcional general

```mermaid
graph TB
    subgraph Núcleo de Seguridad
        M1[1 · Autenticación y Autorización]
        M2[2 · Usuarios]
    end

    subgraph Catálogos Maestros
        M3[3 · Países]
        M4[4 · Normas]
        M5[5 · Campos / Tipos / Subtipos]
        M6[6 · Elementos]
        M7[7 · Accesorios]
        M8[8 · Semielaborados]
    end

    subgraph Diseño y Producción
        M9[9 · Diseños]
        M10[10 · Plantillas y Hojas]
        M11[11 · Costos]
        M14[14 · Ítems fantasma]
        M15[15 · Listas de materiales]
    end

    subgraph Administración avanzada
        M13[13 · Administración de plantillas]
        M16[16 · Reglas del código de diseño]
        M17[17 · Ciclo de vida de fórmulas]
    end

    subgraph Servicios Especializados
        M12[12 · Function Engine]
    end

    M1 --> M2
    M3 --> M4
    M4 --> M6
    M5 --> M6
    M9 --> M6
    M9 --> M12
    M9 --> M10
    M9 --> M11
    M9 --> M16
    M13 --> M10
    M17 --> M12
    M15 --> M8
    M14 --> M9
```

---

## 3. Módulos del backend

### 3.1 Módulo 1 — Autenticación y Autorización (`auth`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Validar credenciales, emitir JWT y aplicar control de acceso por rol (RBAC) globalmente. |
| **Entidad principal** | `User` (compartida con Módulo 2) |
| **Dependencias** | `bcrypt`, `@nestjs/jwt`, `passport-jwt` |
| **Acceso** | Endpoint público (`/auth/login`); resto del sistema requiere JWT. |

**Operaciones expuestas**

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/auth/login` | Autentica al usuario, retorna `{ token }`. Recibe `{ email, password, app }`. El parámetro `app` distingue contexto (`ADMIN` para `project-admin`, `USER` para `project-front`). |

**Reglas de negocio**

- RN-AUTH-01: La validación es estricta (`isActive = true` obligatorio).
- RN-AUTH-02: El JWT contiene `sub`, `email`, `roles[]`, `exp`.
- RN-AUTH-03: Los `RolesGuard` y `JwtAuthGuard` aplican como guardas globales.

---

### 3.2 Módulo 2 — Usuarios (`users`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Gestión del ciclo de vida de los usuarios y sus roles. |
| **Entidad principal** | `User` |
| **Roles autorizados** | `ADMIN` |

**Operaciones expuestas**

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/users` | Crea un usuario con uno o más roles. |
| GET | `/users` | Lista paginada con filtros. |
| GET | `/users/:id` | Detalle de usuario. |
| PUT | `/users/:id` | Actualiza nombre, correo y roles. |
| PATCH | `/users/:id/toggle-status` | Activa/desactiva sin borrar. |
| DELETE | `/users/:id` | Eliminación lógica (si aplica). |

**Atributos de la entidad**

| Campo | Tipo | Notas |
|-------|------|-------|
| `id` | UUID | Clave primaria |
| `email` | string | Único |
| `passwordHash` | string | bcrypt |
| `name` | string | — |
| `roles` | enum[] | `ADMIN`, `NORM`, `DESIGN` |
| `isActive` | boolean | — |
| `createdBy`, `createdAt`, `updatedBy`, `updatedAt` | auditoría | Migración `1764901127685` |

**Reglas**

- RN-USR-01: No se permiten correos duplicados.
- RN-USR-02: Las contraseñas se hashean antes de persistir.
- RN-USR-03: Los campos de auditoría son obligatorios y los completa el sistema.

---

### 3.3 Módulo 3 — Países (`country`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Catálogo de países que actúan como ámbito territorial de las normas. |
| **Entidad principal** | `Country` |
| **Roles autorizados** | `ADMIN`, `NORM` |

**Operaciones**

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/country` | Crear país. |
| GET | `/country` | Listar países. |
| PUT | `/country/:id` | Actualizar. |
| DELETE | `/country/:id` | Eliminar (con validación de dependencias). |

**Atributos**

| Campo | Tipo |
|-------|------|
| `id` | UUID |
| `code` | string ISO único |
| `name` | string |

**Reglas**

- RN-CO-01: No se permite eliminar un país con normas asociadas (RN-09 del SRS).

---

### 3.4 Módulo 4 — Normas (`norm`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Gestionar normas eléctricas: especificaciones, archivos adjuntos y elementos asociados. |
| **Entidades** | `Norm`, `NormSpecification` |
| **Roles autorizados** | `ADMIN`, `NORM` |

**Operaciones**

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/norm` | Crear norma. |
| GET | `/norm` | Listar (paginado). |
| GET | `/norm/:id` | Detalle. |
| PUT | `/norm/:id` | Actualizar. |
| DELETE | `/norm/:id` | Eliminar. |
| POST | `/norm/:id/file` | Adjuntar archivo (multer). |

**Atributos clave**

| Entidad | Campo | Notas |
|---------|-------|-------|
| `Norm` | `countryId` | FK obligatoria |
| `Norm` | `code`, `name` | identificación |
| `Norm` | `filePath` | adjunto opcional |
| `NormSpecification` | `description` | detalle textual |

**Reglas**

- RN-NM-01: Una norma debe estar siempre asociada a un país (RN-02).
- RN-NM-02: Los elementos de una norma deben pertenecer al mismo país (RN-01).

---

### 3.5 Módulo 5 — Campos / Tipos / Subtipos (`field`, `type`, `subtype`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Modelar la jerarquía de clasificación de elementos eléctricos: Field → Type → SubType. |
| **Entidades** | `Field`, `Type`, `SubType` |
| **Roles autorizados** | `ADMIN`, `NORM` |

**Operaciones (por entidad)**

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST/GET/PUT/DELETE | `/field` | CRUD de Field |
| POST/GET/PUT/DELETE | `/type` | CRUD de Type (FK a Field) |
| POST/GET/PUT/DELETE | `/subtype` | CRUD de SubType (FK a Type, con `code` y `specification`) |

**Reglas**

- RN-FT-01: La jerarquía Field → Type → SubType es estricta y obligatoria (RN-08).
- RN-FT-02: Un SubType posee `code` y `specification` (migración `1735256664271`).

---

### 3.6 Módulo 6 — Elementos (`element`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Catálogo central de componentes eléctricos parametrizados con referencia SAP. |
| **Entidad principal** | `Element` |
| **Roles autorizados** | `ADMIN`, `NORM` (gestión); `DESIGN` (lectura). |

**Operaciones**

| Método | Endpoint |
|--------|----------|
| POST/GET/PUT/DELETE | `/element` |

**Atributos**

| Campo | Tipo | Notas |
|-------|------|-------|
| `id` | UUID | — |
| `normId` | UUID FK | obligatoria |
| `typeId` | UUID FK | obligatoria |
| `subTypeId` | UUID FK | obligatoria |
| `sapReference` | string | referencia ERP |
| `code` | string | código interno |
| `description` | text | descripción larga |
| `unit` | string | unidad de medida |

**Reglas**

- RN-EL-01: El elemento debe pertenecer a una Norma, un Type y un SubType existentes y consistentes.
- RN-EL-02: La referencia SAP debe ser única dentro del catálogo activo.

---

### 3.7 Módulo 7 — Accesorios (`accesory`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Consultar inventario externo (Kompass Labs) y exponer accesorios al frontend. |
| **Entidad principal** | No persiste; actúa como fachada. |
| **Roles autorizados** | `ADMIN`, `DESIGN` |
| **Dependencias** | Cliente HTTP autenticado a `https://rymelapi.kompasslabs.com`. |

**Operaciones**

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/accesory?keyword=...&type=...` | Proxy hacia `POST /api/DocumentInbox/getItems` con autenticación API Key. |

**Reglas**

- RN-ACC-01: La API Key se obtiene exclusivamente de variable de entorno.
- RN-ACC-02: El frontend nunca llama directamente a Kompass Labs.

---

### 3.8 Módulo 8 — Semielaborados (`semi-finished`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Gestionar componentes semielaborados utilizables en diseños. |
| **Entidad principal** | `SemiFinished` |
| **Roles autorizados** | `ADMIN`, `NORM`, `DESIGN` (lectura). |

**Atributos**

| Campo | Tipo |
|-------|------|
| `id` | UUID |
| `code` | string |
| `description` | string |

**Operaciones**

| Método | Endpoint |
|--------|----------|
| POST/GET/PUT/DELETE | `/semi-finished` |

---

### 3.9 Módulo 9 — Diseños (`design`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Núcleo de la operación de ingeniería: crear, componer y mantener diseños eléctricos. |
| **Entidades** | `Design`, `DesignType`, `DesignSubType`, `DesignElement`, `DesignFunction`, `DesignSubTypeFunction`, `SubDesign`, `SpecialItem` |
| **Roles autorizados** | `ADMIN`, `DESIGN` |

**Operaciones principales**

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/design` | Crear cabecera de diseño. |
| GET | `/design` | Listar diseños (con paginación). |
| GET | `/design/:id` | Detalle completo (incluye elementos, funciones, plantillas, costos). |
| PUT | `/design/:id` | Actualizar diseño. |
| DELETE | `/design/:id` | Eliminar diseño. |
| POST | `/design/:id/elements` | Asociar elementos. |
| POST | `/design/:id/functions` | Asociar función (solicita cifrado al Function Engine). |
| POST | `/design/:id/subdesigns` | Crear subdiseño. |

**Estados del diseño (sugeridos)**

```mermaid
stateDiagram-v2
    [*] --> Borrador: crear
    Borrador --> EnComposicion: agregar elementos
    EnComposicion --> Calculado: agregar funciones
    Calculado --> EnRevisión: enviar a revisión
    EnRevisión --> Aprobado: aprobar
    EnRevisión --> EnComposicion: solicitar ajustes
    Aprobado --> [*]
```

> Estos estados son una propuesta funcional para la próxima fase; ver DOC-04 §6.

**Reglas**

- RN-DS-01: Un diseño debe tener tipo y subtipo antes de aceptar funciones (RN-05).
- RN-DS-02: Las funciones se almacenan **siempre cifradas** (RN-04).
- RN-DS-03: Modificar elementos o funciones invalida los costos previos (deben recalcularse — RN-06).

---

### 3.10 Módulo 10 — Plantillas y Hojas (`design.template`, `design.sheet`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Gestionar plantillas documentales asociadas a diseños y sus hojas componentes. |
| **Entidades** | `Template`, `Sheet` |
| **Roles autorizados** | `ADMIN`, `DESIGN` |

**Operaciones**

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/design/:id/templates` | Crear plantilla (tipo `DESIGN` u otros). |
| GET | `/design/:id/templates` | Listar plantillas. |
| POST | `/templates/:id/sheets` | Agregar hojas. |

**Reglas**

- RN-TPL-01: Las hojas pertenecen a una plantilla; eliminar plantilla elimina sus hojas en cascada.
- RN-TPL-02: La biblioteca que consume `project-front` devuelve **únicamente plantillas publicadas**. El comportamiento es reversible mediante la variable `TEMPLATE_LIBRARY_PUBLISHED_ONLY`.

> La autoría de las plantillas se administra desde `project-admin` y se describe en §3.13.

---

### 3.11 Módulo 11 — Costos (`costs`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Registrar y desglosar los costos asociados a un diseño. |
| **Entidades** | `Cost`, `SubCost` |
| **Roles autorizados** | `ADMIN`, `DESIGN` |

**Operaciones**

| Método | Endpoint |
|--------|----------|
| POST/GET/PUT/DELETE | `/cost` |
| POST | `/cost/:id/sub-costs` |

**Reglas**

- RN-CO-01: Cada SubCost se asocia a un Cost padre.
- RN-CO-02: La suma de SubCost debe coincidir con el total del Cost (validación de consistencia).
- RN-CO-03: Los costos se invalidan al modificar elementos o funciones del diseño asociado.

---

### 3.12 Módulo 12 — Function Engine (microservicio independiente)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Cifrar fórmulas de diseño y evaluarlas con parámetros y constantes. |
| **Componente** | `secure-function-engine-api` |
| **Tecnología** | NestJS, `crypto-js`, `node-forge`, `mathjs` |
| **Acceso** | Solo desde `project-back`, en red privada. |

**Operaciones**

| Método | Endpoint | Entrada | Salida |
|--------|----------|---------|--------|
| POST | `/function-engine/encrypt` | `{ plainTextFunction: string }` | `{ encrypted: string }` |
| POST | `/function-engine/evaluate-function` | `{ encryptedFunction, parameters, constants }` | `{ result }` |

**Reglas**

- RN-FN-01: Las fórmulas no se persisten en este microservicio.
- RN-FN-02: La clave de cifrado se gestiona por variable de entorno `ENCRYPTION_KEY`.
- RN-FN-03: La evaluación usa `mathjs` con un alcance restringido (parámetros + constantes), evitando ejecución arbitraria.

---

### 3.13 Módulo 13 — Administración de plantillas de diseño (`design.template-admin`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Autoría, validación, publicación y versionado de las plantillas que `project-front` usa como base de los cálculos de diseño. |
| **Entidades** | `Template`, `Sheet`, `TemplateDraft`, `TemplateRevision` |
| **Roles autorizados** | `ADMIN` |
| **Prefijo** | `admin/templates` |

#### 3.13.1 Modelo borrador–publicación

Las filas de `template` y `sheet` contienen **siempre la versión publicada**. Mientras se edita, el documento completo vive en `template_draft`. De ahí se derivan tres propiedades:

- Un administrador puede trabajar durante días sin que los diseñadores vean estados intermedios.
- Publicar es un volcado atómico del borrador, no una secuencia de escrituras parciales que pueda quedar a medias.
- Descartar los cambios es borrar una fila, no reconstruir el estado anterior.

```mermaid
stateDiagram-v2
    [*] --> Borrador: crear
    Borrador --> Borrador: editar hojas y celdas
    Borrador --> Publicada: publicar (si valida)
    Publicada --> Borrador: editar de nuevo
    Borrador --> Publicada: descartar borrador
    Publicada --> [*]: baja lógica
```

#### 3.13.2 Operaciones

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `admin/templates` | Listado con búsqueda y filtros. |
| GET | `admin/templates/:id` | Detalle: el borrador si lo hay, y si no, lo publicado. |
| POST | `admin/templates` | Crear una plantilla, que nace en borrador. |
| PUT | `admin/templates/:id` | Actualizar metadatos. |
| DELETE | `admin/templates/:id` | Baja lógica; su código queda libre. |
| POST | `admin/templates/:id/sheets` | Añadir una hoja al borrador. |
| PUT | `admin/templates/:id/sheets` | Fijar la lista de hojas y su orden. |
| PUT | `admin/templates/:id/sheets/:name` | Guardar el contenido de una hoja. |
| DELETE | `admin/templates/:id/sheets/:name` | Quitar una hoja del borrador. |
| POST | `admin/templates/:id/publish` | Validar y publicar; no publica si hay diagnósticos. |
| DELETE | `admin/templates/:id/draft` | Descartar los cambios sin publicar. |
| POST | `admin/templates/:id/duplicate` | Copiar la plantilla como borrador, con código nuevo. |
| GET | `admin/templates/:id/revisions` | Instantáneas guardadas. |
| POST | `admin/templates/:id/revisions/:revisionId/restore` | Traer una instantánea al borrador, sin tocar lo publicado. |

`PUT admin/templates/:id/sheet-order` se conserva como alias obsoleto de `PUT admin/templates/:id/sheets`.

#### 3.13.3 Reglas

- RN-TPA-01: Una plantilla sin hojas no se puede publicar.
- RN-TPA-02: El código de una plantilla es único entre las no dadas de baja.
- RN-TPA-03: Publicar guarda antes una instantánea de lo que se sustituye, de modo que toda versión publicada es recuperable.
- RN-TPA-04: El servidor vuelve a validar el documento al publicar. La validación del navegador es inmediata y no gasta red, pero no es la autoridad sobre lo que entra a la base.
- RN-TPA-05: Restaurar una instantánea la deja en el borrador; lo publicado no cambia hasta que se publique de nuevo.

#### 3.13.4 Editor de plantillas (`project-admin`)

Réplica funcional de la hoja de cálculo del diseñador, sobre la misma rejilla de **250 filas × 50 columnas**:

| Capacidad | Detalle |
|-----------|---------|
| Rejilla virtualizada | Solo se pinta lo visible más las filas y columnas inmovilizadas. |
| Paneles inmovilizados | Respeta `freezeRow` / `freezeColumn` de la hoja. |
| Barra de fórmulas | Controlada: refleja lo que se escribe en la celda y viceversa. |
| Modo fórmula | Se enciende solo al escribir `=`. Permite insertar la referencia de una celda señalándola y formar rangos marcando sus dos extremos. |
| Catálogo de funciones | Ofrece **las fórmulas de diseño asignadas al subtipo**, las mismas que ve el diseñador, con sus variables como marcadores. |
| Formato | Negrita, color de texto, color de fondo, bordes y decimales. |
| Regiones y vinculaciones | Zonas de semielaborados, tablas de catálogo y enlaces de celda a campos del elemento. |
| Diagnósticos | Panel permanente con los problemas del documento, sin consultar al servidor. |
| Vista previa | Resuelve las fórmulas de diseño contra el servidor, bajo demanda. |
| Historial | Deshacer y rehacer sobre instantáneas del documento. |
| Decimales con coma | Detecta las celdas afectadas y las normaliza. |

---

### 3.14 Módulo 14 — Ítems fantasma (`phantom-item`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Mantener el catálogo de ítems fantasma —agrupadores de materiales que SAP consume como una sola referencia— con sus componentes. |
| **Entidades** | `PhantomItem`, `PhantomItemComponent` |
| **Roles autorizados** | `ADMIN`, `DESIGN`, `NORM` (lectura); `ADMIN` (escritura) |

#### 3.14.1 Estructura de la rejilla

El módulo reproduce la plantilla de trabajo del cliente: una rejilla de columnas **A a T** donde conviven tres ámbitos distintos.

| Ámbito | Columnas | Naturaleza |
|--------|----------|------------|
| Cabecera | A–F, H, J, L | Un solo valor por ítem, repetido visualmente en cada fila. Editar en cualquier fila actualiza todas. |
| Longitud | G, I, K | **Calculadas, nunca almacenadas.** Miden la referencia y las dos descripciones. |
| Componente | M–T | Una fila por material del ítem. |

Las columnas derivadas traen una fórmula por defecto: la referencia se compone como `="F-"&A&"-"&B&"-"&C&D`, la descripción corta como `="FANTASMA "&C`, y las longitudes con `=LARGO(...)`. El usuario puede sustituir cualquiera de ellas; la sustitución se guarda en `formula_overrides` y solo entonces existe.

#### 3.14.2 Operaciones

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `phantom-items` | Listado paginado. |
| GET | `phantom-items/:id` | Detalle con sus componentes. |
| POST | `phantom-items` | Crear con sus componentes. |
| PUT | `phantom-items/:id` | Editar; si se envían componentes, reemplaza la lista. |
| DELETE | `phantom-items/:id` | Baja lógica del ítem y sus componentes. |
| POST | `phantom-items/:id/components` | Añadir un componente al final. |
| PUT | `phantom-items/components/:componentId` | Editar un componente. |
| DELETE | `phantom-items/components/:componentId` | Baja lógica de un componente. |
| GET | `phantom-items/columns` | Columnas esperadas por la plantilla de importación. |
| GET | `phantom-items/template` | Descarga la plantilla vacía en `.xlsx`. |
| GET | `phantom-items/export` | Exporta el catálogo en el formato de la plantilla. |
| POST | `phantom-items/import` | Importa un `.xlsx` (máximo 10 MB). |

La importación admite dos modos: **`create`**, que reporta como omitido el ítem que ya existe, y **`upsert`**, que lo actualiza y reemplaza sus componentes.

#### 3.14.3 Reglas

- RN-FAN-01: El código del ítem (`item_code`) es su identificador de negocio y es único.
- RN-FAN-02: Un componente sin código de componente no se guarda: esa columna es su identidad.
- RN-FAN-03: Las longitudes nunca se persisten. Se calculan al leer, midiendo el campo que indique la fórmula del registro o, si no la hay, el campo por defecto de la columna.
- RN-FAN-04: La referencia tiene un límite de longitud configurable por registro (40 o 50); las descripciones tienen límites fijos de 40 y 20.

---

### 3.15 Módulo 15 — Listas de materiales (`bill-of-materials`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Definir listas de materiales como árboles de semielaborados con su cantidad, las familias de fantasmas que cuelgan de ellos y los Tipos PT que soporta cada estructura. |
| **Entidades** | `BillOfMaterials`, `BillOfMaterialsNode`, `BillOfMaterialsNodePhantomFamily`, `BillOfMaterialsProductType` |
| **Roles autorizados** | `ADMIN`, `NORM` (escritura); `DESIGN` (lectura) |

**Operaciones**

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `bill-of-materials` | Listado. |
| GET | `bill-of-materials/search` | Búsqueda. |
| GET | `bill-of-materials/:id` | Detalle con su árbol de nodos. |
| POST | `bill-of-materials` | Crear. |
| PATCH | `bill-of-materials/:id` | Editar cabecera. |
| DELETE | `bill-of-materials/:id` | Baja lógica. |
| POST | `bill-of-materials/:id/nodes` | Añadir un nodo. |
| PATCH | `bill-of-materials/nodes/:nodeId` | Editar un nodo. |
| DELETE | `bill-of-materials/nodes/:nodeId` | Quitar un nodo. |
| POST | `bill-of-materials/nodes/:nodeId/phantom-families` | Colgar familias de fantasmas de un semielaborado. |
| DELETE | `bill-of-materials/node-phantom-families/:id` | Quitar una familia del árbol. |
| PUT | `bill-of-materials/:id/product-types` | Fijar los Tipos PT que soporta la estructura. |
| GET | `bill-of-materials/:id/phantom-families/:familyId/items` | Fantasmas de una familia que ofrece la estructura. |
| GET | `phantom-items/product-types` | Tipos PT existentes en los fantasmas, con su cuenta. |

**Reglas**

- RN-BOM-01: Cada nodo apunta a un semielaborado y puede tener un nodo padre, lo que permite anidar la lista a cualquier profundidad.
- RN-BOM-02: Eliminar un nodo con hijos elimina la rama completa, con las familias de fantasmas que colgaban de ella.
- RN-BOM-03: Una familia de fantasmas cuelga de un semielaborado, es hoja y no se repite bajo el mismo nodo. El detalle la devuelve en `phantomFamilies`, aparte de `children`, para que quien solo lee semielaborados no cambie.
- RN-BOM-04: Una familia ofrece sus fantasmas cuyo Tipo PT coincide con uno de la estructura; una estructura sin tipos ofrece todos.
- RN-BOM-05: Un proceso de fantasmas con familias en una estructura no se puede dar de baja.

---

### 3.16 Módulo 16 — Reglas del código de diseño (`design-code-rules`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Mantener los catálogos con los que se compone automáticamente el código de un diseño. |
| **Entidades** | `DesignCodePowerLetter`, `DesignCodePrimaryTensionLetter`, `DesignCodeSecondaryTensionLetter`, `DesignCodeSapSegmentMapping`, `DesignCodeSuffixFormat` |
| **Roles autorizados** | `ADMIN` |

El código se ensambla en un orden fijo:

```
fase + letra de potencia + letra de tensión primaria + letra de tensión secundaria
     + año + [token de desambiguación] + MO + material de devanado
     + "-" + país + " " + segmento final
```

Cada catálogo expone el mismo juego de operaciones (`GET`, `POST`, `PUT/:id`, `DELETE/:id`) bajo `design-code-rules/`:

| Catálogo | Recurso |
|----------|---------|
| Letras de potencia | `power-letters` |
| Letras de tensión primaria | `primary-tension-letters` |
| Letras de tensión secundaria | `secondary-tension-letters` |
| Mapeo de segmentos SAP | `sap-segment-mappings` |
| Formatos de sufijo | `suffix-formats` |

**Reglas**

- RN-DCR-01: Las letras de potencia y de tensión se asignan por rango: un valor cae en un único tramo.
- RN-DCR-02: El segmento final proviene de la referencia SAP del elemento, descompuesta por guiones.

---

### 3.17 Módulo 17 — Ciclo de vida de las fórmulas de diseño (`design.design-function-admin`)

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Autoría, versionado, asignación y auditoría de las fórmulas de diseño cifradas. |
| **Entidades** | `DesignFunction`, `DesignFunctionVersion`, `DesignSubTypeFunction`, `DesignFunctionAccessLog`, `SubDesignRecalculation` |
| **Roles autorizados** | `ADMIN` |
| **Prefijo** | `admin/design-functions` |

**Operaciones**

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `admin/design-functions` | Listado. **No incluye la expresión en ninguna forma.** |
| GET | `admin/design-functions/:id` | Detalle para editar, con la expresión en claro. Cada lectura queda auditada. |
| GET | `admin/design-functions/:id/impact` | A cuántos subtipos, diseños y sub-diseños alcanza un cambio. |
| GET | `admin/design-functions/:id/versions` | Historial de versiones. |
| POST | `admin/design-functions` | Crear una fórmula con su versión 1. |
| PUT | `admin/design-functions/:id` | Cambiar nombre, código, descripción o tipo. No publica versión. |
| POST | `admin/design-functions/:id/versions` | Publicar una versión nueva de la expresión. |
| POST | `admin/design-functions/:id/versions/:version/restore` | Recuperar una versión anterior. |
| POST | `admin/design-functions/test` | Evaluar una expresión con valores de prueba, sin guardar nada. |
| PUT | `admin/design-functions/:id/subtypes` | Dejar la fórmula asignada exactamente a estos subtipos. |
| DELETE | `admin/design-functions/:id` | Baja lógica. |
| POST | `admin/design-functions/:id/restore` | Deshacer la baja lógica. |
| GET | `admin/design-functions/stale/sub-designs` | Sub-diseños calculados con una versión que ya no es la vigente. |
| POST | `admin/design-functions/recalculate` | Recalcular sub-diseños desactualizados. |
| GET | `admin/design-functions/sub-designs/:subDesignId/last-recalculation` | Último recálculo de un sub-diseño. |

**Reglas**

- RN-FUN-01: La expresión solo sale del servidor por el detalle de edición, y esa lectura queda registrada con usuario, versión, resultado y fecha.
- RN-FUN-02: La expresión se valida y se cifra antes de guardarse. La validación comprueba la forma `y = …` y que la sintaxis sea analizable, **no que las funciones invocadas existan**.
- RN-FUN-03: Publicar una versión no recalcula los sub-diseños existentes. El recálculo es una operación explícita, precedida por la consulta de impacto.
- RN-FUN-04: Dos códigos de fórmula no pueden ser ambiguos entre sí dentro de un mismo subtipo; el catálogo rechaza de entrada los que colisionarían al analizar una celda.
- RN-FUN-05: Las funciones disponibles dentro de una expresión son las de `mathjs`, no las de la hoja de cálculo. `SUMA`, `SI`, `REDONDEAR` y `RAIZ` no existen en ese contexto.

---

## 4. Aplicaciones frontend

### 4.1 `project-front` — Aplicación de operación

#### 4.1.1 Responsabilidades funcionales

- Autenticar usuarios con roles `ADMIN`, `NORM`, `DESIGN`.
- Permitir gestión de normas y elementos asociados.
- Permitir creación, edición y consulta de diseños eléctricos.
- Componer visualmente los diseños con elementos y funciones.
- Visualizar costos y resultados calculados.

#### 4.1.2 Estructura de pantallas

| Pantalla | Ruta | Roles | Propósito |
|----------|------|-------|-----------|
| Login | `/login` | público | Autenticación |
| Listado de normas | `/` | ADMIN, NORM | Catálogo |
| Crear norma | `/norms/new` | ADMIN, NORM | Alta |
| Editar norma | `/norms/edit/:id` | ADMIN, NORM | Edición |
| Workspace de diseño | `/design` | ADMIN, DESIGN | Composición |
| Composición de elementos | `/elements/design` | ADMIN, DESIGN | Selección de elementos |
| Listado de diseños | `/design/list` | ADMIN, DESIGN | Catálogo |
| Detalle de diseño | `/design/:id/details` | ADMIN, DESIGN | Vista de solo lectura |
| Acceso denegado | `/forbidden` | cualquier | Mensaje de control de acceso |

#### 4.1.3 Estado y caché

- **Redux Toolkit** mantiene estado global (sesión, selección actual de norma/diseño).
- **RTK Query** cachea respuestas REST por endpoint (`authApi`, `normApi`, `elementApi`, `typeApi`, `countryApi`, `designApi`).
- **Contextos React** (`AuthContext`, `NormProvider`) encapsulan la sesión y el contexto normativo activo.

---

### 4.2 `project-admin` — Consola administrativa

#### 4.2.1 Responsabilidades funcionales

La consola dejó de ser una herramienta de usuarios y roles para convertirse en el lugar donde se administra el **conocimiento de ingeniería** de la plataforma:

- Gestión completa de usuarios.
- **Autoría de las fórmulas de diseño**: expresión cifrada, variables, constantes, versiones, asignación a subtipos, análisis de impacto y recálculo.
- **Autoría de las plantillas de diseño**: el editor tipo hoja de cálculo que produce lo que `project-front` carga como base de los cálculos.
- **Ítems fantasma**: catálogo con su rejilla A–T, importación y exportación en `.xlsx`.
- **Listas de materiales**: árboles de semielaborados.
- **Reglas del código de diseño**: los catálogos con los que se compone automáticamente el código.

#### 4.2.2 Estructura de pantallas

| Pantalla | Ruta | Roles | Propósito |
|----------|------|-------|-----------|
| Login | `/login` | público | Autenticación |
| Dashboard | `/dashboard` | autenticado | Métricas generales |
| Usuarios | `/users` | autenticado | CRUD + activación |
| Listas de materiales | `/bom` | autenticado | Catálogo de listas |
| Detalle de lista | `/bom/:id` | autenticado | Árbol de semielaborados |
| Reglas del código | `/design-code-rules` | ADMIN | Catálogos de composición del código |
| Fórmulas | `/formulas` | ADMIN | Ciclo de vida de las fórmulas de diseño |
| Plantillas | `/templates` | ADMIN | Listado, publicación y duplicado |
| Editor de plantilla | `/templates/:id` | ADMIN | Edición tipo hoja de cálculo |
| Ítems fantasma | `/phantom-items` | ADMIN, DESIGN, NORM | Catálogo, importación y exportación |
| Editor de fantasma | `/phantom-items/:id` | ADMIN, DESIGN, NORM | Cabecera y rejilla de componentes |

#### 4.2.3 Estado

- **Zustand** persiste sesión en `localStorage` (claves de token y datos de usuario).
- **TanStack React Query** gestiona el estado servidor.
- **Axios interceptors** inyectan token y manejan respuesta 401 → redirección al login.
- El editor de plantillas mantiene su propio estado de documento con historial de deshacer y rehacer, un único libro plano indexado por referencia calificada (`Hoja!A1`) y un único grafo de dependencias para toda la plantilla.

#### 4.2.4 Paquetes compartidos que consume

| Paquete | Uso en la consola |
|---------|-------------------|
| `@rymel/formula-engine` | Cálculo de la rejilla de plantillas y de la de ítems fantasma, grafo de dependencias, análisis estático y construcción de fórmulas señalando celdas. |
| `@rymel/design-template` | Lectura y escritura del documento de plantilla, validación previa a la publicación y normalización de decimales. |

---

### 4.3 Consumo de los paquetes compartidos

Los tres componentes que calculan fórmulas lo hacen con el mismo código. La tabla recoge qué usa cada uno:

| Componente | Uso |
|------------|-----|
| `project-front` | Hoja de cálculo del diseñador: evaluación, recálculo por dependencias, referencias entre hojas e instancias, y carga de plantillas a través del contrato. |
| `project-admin` | Editor de plantillas y rejilla de ítems fantasma. |
| `project-back` | Recálculo de diseños en el servidor y validación de una plantilla al publicarla. |

La consecuencia buscada es que un diseño recalculado en el servidor y el mismo diseño abierto en el navegador den el mismo número. Antes de la extracción no había forma de garantizarlo.

---

## 5. Matriz funcional consolidada (módulo × rol)

| Módulo | ADMIN | NORM | DESIGN |
|--------|:-----:|:----:|:------:|
| Auth | ✔ | ✔ | ✔ |
| Usuarios | ✔ | — | — |
| Países | ✔ | ✔ | — |
| Normas | ✔ | ✔ | — |
| Field/Type/SubType | ✔ | ✔ | lectura |
| Elementos | ✔ | ✔ | lectura |
| Accesorios | ✔ | — | ✔ |
| Semielaborados | ✔ | ✔ | lectura |
| Diseños | ✔ | — | ✔ |
| Plantillas | ✔ | — | ✔ |
| Costos | ✔ | — | ✔ |
| Function Engine | (interno) | (interno) | (interno) |
| Administración de plantillas | ✔ | — | — |
| Ítems fantasma | ✔ | lectura | lectura |
| Listas de materiales | ✔ | ✔ | lectura |
| Reglas del código de diseño | ✔ | — | — |
| Ciclo de vida de fórmulas | ✔ | — | — |

---

## 6. Interfaces y contratos transversales

### 6.1 Estructura de respuesta REST estándar

```json
{
  "data": { /* payload */ },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 134
  }
}
```

### 6.2 Estructura de error estándar (NestJS)

```json
{
  "statusCode": 400,
  "message": ["email must be an email"],
  "error": "Bad Request"
}
```

### 6.3 JWT esperado

```json
{
  "sub": "uuid-del-usuario",
  "email": "user@cliente.com",
  "roles": ["ADMIN"],
  "exp": 1746345600
}
```

---

## 7. Trazabilidad SRS → Módulo

| Requerimiento (DOC-01) | Módulo |
|------------------------|--------|
| RF-001 .. RF-006 | M1 |
| RF-010 .. RF-015 | M2 |
| RF-020 .. RF-022 | M3 |
| RF-030 .. RF-035 | M4 |
| RF-040 .. RF-044 | M5, M6, M7, M8 |
| RF-050 .. RF-057 | M9, M10 |
| RF-060 .. RF-063 | M11 |
| RF-070 .. RF-074 | M12 |
| RF-080 .. RF-082 | M7 |
| RF-090 .. RF-093 | `project-admin` |
| RF-100 .. RF-104 | `project-front` |
| RF-105 .. RF-113 | M13 |
| RF-114 .. RF-120 | M14 |
| RF-121 .. RF-123 | M15 |
| RF-124 .. RF-126 | M16 |
| RF-127 .. RF-133 | M17 |

---

## 8. Control de versiones del documento

| Versión | Fecha | Autor | Descripción del cambio |
|---------|-------|-------|------------------------|
| 1.0.0 | 2026-05-06 | Alex Pinaida | Línea base inicial: especificación funcional de los 12 módulos backend, las 2 aplicaciones frontend y el microservicio Function Engine, con matriz de roles y trazabilidad SRS. |
| 1.1.0 | 2026-08-28 | Alex Pinaida | Cinco módulos nuevos: administración de plantillas de diseño (M13), ítems fantasma (M14), listas de materiales (M15), reglas del código de diseño (M16) y ciclo de vida de las fórmulas de diseño (M17). Reescritura de §4.2 (`project-admin`), que pasa de consola de usuarios a consola de autoría de ingeniería. Nueva §4.3 sobre el consumo de los paquetes compartidos. Mapa funcional, matriz de roles y trazabilidad actualizados. |
