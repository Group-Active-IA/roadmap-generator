# CHANGES Template — Plantilla completa de `CHANGES.md`

Esta es la **estructura exacta** que tenés que generar en la raíz del proyecto. Adaptá nombres y contenido al dominio, pero respetá el orden y el formato.

---

```markdown
# CHANGES — Secuencia de Implementación

> Índice canónico de todos los changes del proyecto **{NombreProyecto}**.
> Cada change es atómico: un agente puede implementarlo en una sesión (~4-6 horas).
> **Leer este archivo antes de empezar un item.**

---

## Cómo usar este documento

1. Identificar el item a implementar y verificar que sus dependencias figuran completas en este roadmap.
2. Leer los docs de la knowledge-base indicados en "Leer antes".
3. Acordar el alcance y los criterios de aceptación del item.
4. Implementar, verificar los criterios acordados y registrar la evidencia.
5. Marcar el checkbox `[x]` en este archivo al completar la verificación técnica.

Conservá los IDs de las fichas al editar o reordenar. Si el proyecto usa ClickUp,
este roadmap conserva el alcance y las dependencias. Consultá el responsable y el estado operativo
en ClickUp y el último dato confirmado en `.active-stack/roadmap-state.json`.

## Revisión de PR en equipo

En modo equipo, al abrir un PR solicitá revisión al responsable de la siguiente
ficha elegible según el orden de este roadmap. Saltá fichas con cierre u omisión
confirmados. Si no hay ficha siguiente, su responsable no está confirmado,
es el autor o no está disponible, el equipo aprueba un revisor independiente
y registra su identidad en el PR.

El revisor comprueba el SHA actual y los checks requeridos. Si todo está
correcto, aprueba y fusiona el PR tras cumplir las revisiones y checks exigidos.
Si encuentra errores, solicita cambios y devuelve el PR abierto al autor.
El autor actualiza la misma rama y pide otra revisión del nuevo SHA.

---

## Árbol de dependencias

```
C-01 foundation-setup
  └── C-02 core-models
        └── C-03 auth                          ← desbloquea TODO lo demás
              │
              ├── C-04 menu-catalog
              │     ├── C-05 allergens
              │     └── C-06 sectors-tables
              │
              ├── C-07 ingredients             ← paralelo con C-04
              │
              └── C-08 dashboard-shell         ← solo necesita C-03
                    └── C-09 dashboard-pages   ← + C-04 + C-05
```

### Paralelismo por fase

> Cada "gate" es un punto de sincronización. Los changes dentro de un grupo pueden ejecutarse en paralelo.

```
GATE 0: ninguna
  → C-01 (solo)

GATE 1: C-01 ✓
  → C-02 (solo)

GATE 2: C-02 ✓
  → C-03 (solo)

GATE 3: C-03 ✓                     ← PRIMER FORK (3 paralelos)
  → C-04 menu-catalog              [Agente A]
  → C-07 ingredients               [Agente B]
  → C-08 dashboard-shell           [Agente C]

GATE 4: C-04 ✓
  → C-05 allergens                 [Agente B]
  → C-06 sectors-tables            [Agente A]

GATE 5: C-08 + C-04 + C-05 ✓
  → C-09 dashboard-pages           [Agente C]
```

### Camino crítico (5 changes — mínimo irreducible)

```
C-01 → C-02 → C-03 → C-04 → C-09
```

### Plan óptimo con 3 agentes

```
Paso │ Agente A (Backend Core) │ Agente B (Backend Aux) │ Agente C (Frontend)
─────┼─────────────────────────┼────────────────────────┼─────────────────────────
  1  │ C-01 foundation-setup   │         —              │         —
  2  │ C-02 core-models        │         —              │         —
  3  │ C-03 auth               │         —              │         —
  4  │ C-04 menu-catalog       │ C-07 ingredients       │ C-08 dashboard-shell
  5  │ C-06 sectors-tables     │ C-05 allergens         │         —
  6  │         —               │         —              │ C-09 dashboard-pages
```

---

## FASE 0 — Cimientos

### [C-01] `foundation-setup`
- **Estado**: `[ ]` pendiente
- **Scope**: Scaffolding completo del monorepo + infraestructura base
  - Estructura de directorios: `backend/`, `frontend/`, `docs/`, `knowledge-base/`
  - `backend/`: FastAPI app mínima con health check `/api/health`, Alembic inicializado, `shared/` con settings, logger, db, exceptions
  - `frontend/`: Vite + React + TypeScript scaffolding, Zustand instalado, Tailwind
  - `.env.example` en cada sub-proyecto
  - GitHub Actions CI: jobs paralelos para backend y frontend
  - Variables sensibles via `${VAR}` sin defaults hardcodeados
- **Dependencias**: ninguna
- **Governance**: BAJO
- **Leer antes**:
  - `knowledge-base/01_vision_y_objetivos.md` (qué es el sistema y por qué existe)
  - `knowledge-base/02_descripcion_general.md` §Stack
  - `knowledge-base/08_arquitectura_propuesta.md` §Estructura de directorios

---

### [C-02] `core-models`
- **Estado**: `[ ]` pendiente
- **Scope**: Modelos base + migraciones iniciales + seed mínimo
  - Modelos: `Tenant`, `User`, `Role`, `UserRole`
  - `AuditMixin` con `is_active`, `created_at`, `updated_at`, `deleted_at`
  - `BaseRepository[T]`, `UnitOfWork`
  - Migración 001: tablas core
  - Seed mínimo: 1 tenant, 1 usuario ADMIN
- **Dependencias**: C-01
- **Governance**: CRITICO
- **Leer antes**:
  - `knowledge-base/04_modelo_de_datos.md` §entidades core
  - `knowledge-base/08_arquitectura_propuesta.md` §Patrones (Repository, UoW)
  - `knowledge-base/09_decisiones_y_supuestos.md` (decisiones de modelado)

---

## FASE 1A — Autenticación

### [C-03] `auth`
- **Estado**: `[ ]` pendiente
- **Scope**: Sistema completo de autenticación JWT con RBAC
  - `POST /api/auth/login` — JWT access + refresh, rate limiting 5/60s por IP+email
  - `POST /api/auth/refresh` — rotación de refresh token, blacklist del anterior
  - `POST /api/auth/logout` — blacklist del access token
  - `GET /api/auth/me` — info del usuario actual
  - `PermissionContext`: `require_role()`, `require_admin()`
  - Campos JWT: `sub`, `tenant_id`, `roles`, `email`, `jti`, `type`, `iat`, `exp`
  - Refresh token en cookie HttpOnly (secure, samesite=lax)
  - Migración 002: tablas auth
  - Tests: login correcto, token expirado, rate limit, refresh rotation
- **Dependencias**: C-02
- **Governance**: CRITICO
- **Leer antes**:
  - `knowledge-base/03_actores_y_roles.md`
  - `knowledge-base/05_reglas_de_negocio.md` §Autenticación
  - `knowledge-base/07_flujos_principales.md` §Auth flow

---

## FASE 1B — Dominio principal

> Los changes C-04, C-05 y C-07 pueden proponerse en paralelo. C-04 debe archivarse antes de C-06.

### [C-04] `menu-catalog`
- **Estado**: `[ ]` pendiente
- **Scope**: Catálogo del menú con endpoints admin y públicos
  - Modelos: `Category`, `Subcategory`, `Product`
  - Endpoints admin CRUD (`/api/admin/categories`, `/subcategories`, `/products`)
  - Endpoint público: `GET /api/public/menu` — cacheado en Redis (TTL 5 min)
  - Paginación, precios en centavos, validación anti-SSRF en URLs de imagen
  - Migración 003: tablas catálogo
  - Tests: CRUD, aislamiento multi-tenant, cache invalidation
- **Dependencias**: C-03
- **Governance**: BAJO
- **Leer antes**:
  - `knowledge-base/04_modelo_de_datos.md` §Catálogo
  - `knowledge-base/07_flujos_principales.md` §Catálogo público
  - `knowledge-base/05_reglas_de_negocio.md` §Catálogo

---

### [C-{NN}] `{nombre-change}`
- **Estado**: `[ ]` pendiente
- **Scope**: ...
- **Dependencias**: ...
- **Governance**: BAJO | MEDIO | ALTO | CRITICO
- **Leer antes**:
  - ...

---

### [C-{NN}] `{nombre-change}` (modo equipo: el proyecto tiene `.active-stack/team.json`)
- **Estado**: `[ ]` pendiente
- **Resultado**: {qué queda funcionando y cómo se comprueba}
- **Scope**: ...
- **Depende de**: ninguna | `C-NN` | `C-NN, #PR` | `#PR@SHA` (solo PR abierto; máximo 2 encadenados)
- **Zona**: `{ruta/}`, `{paquete}`
- **Requiere**: claude o codex · windows y linux
- **Modo**: odd | sdd
- **Responsable**: {id de team.json; lo escribe el reparto aprobado}
- **Governance**: BAJO | MEDIO | ALTO | CRITICO
- **Leer antes**:
  - ...

---

## FASE {M} — {Nombre semántico}

(seguir el patrón hasta cubrir todos los changes del proyecto)
```

---

## Checklist de validación al cerrar

Antes de devolver el archivo al usuario, verificá:

- [ ] El header dice "CHANGES — Secuencia de Implementación".
- [ ] La sección "Cómo usar este documento" tiene los 5 pasos numerados.
- [ ] El "Árbol de dependencias" usa ASCII art con `└──` y `│`.
- [ ] Hay al menos un GATE por cada fork de paralelismo detectado.
- [ ] El camino crítico tiene una flecha lineal sin ramas.
- [ ] La tabla de "Plan óptimo con 3 agentes" tiene 3 columnas y los pasos enumerados.
- [ ] Cada change tiene exactamente 5 campos: Estado, Scope, Dependencias, Governance, Leer antes. En modo equipo suma Resultado, Zona, Requiere, Modo y Responsable, y `Depende de` reemplaza a Dependencias.
- [ ] La sección «Revisión de PR en equipo» fija el responsable por orden del roadmap y el respaldo independiente.
- [ ] En modo equipo, `fichas.sh|fichas.bat verify` termina con `ok: true`.
- [ ] Cada "Leer antes" tiene 1 a 5 archivos KB que existen, con sección cuando aplique.
- [ ] El Scope tiene bullets operacionales (modelos, endpoints, migraciones, tests).
- [ ] Cada Governance tiene uno de los 4 niveles: BAJO, MEDIO, ALTO, CRITICO.
- [ ] Los changes están agrupados en FASES con nombres semánticos (no "Fase 1, 2, 3" pelados).
