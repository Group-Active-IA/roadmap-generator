---
name: roadmap-generator
description: >
  Generates CHANGES.md — an operational index of implementation work items for a project, with dependency tree, parallelism gates, critical path, multi-agent plan, and per-change scope, governance level, dependencies and "Leer antes" pointers to the knowledge base. Fire-and-forget, no questions asked.
  Trigger: When user asks to create, build, regenerate, or update CHANGES.md, roadmap, change map, implementation plan; or says "armar CHANGES", "armar roadmap", "crear mapa de changes", "generar plan de implementación", "qué changes necesito", "índice de changes".
license: Apache-2.0
metadata:
  author: gentleman-programming
  version: "2.2"
---

## When to Use

- Generar el **índice canónico** de changes para implementar un sistema desde cero hasta producción.
- Convertir una base de conocimiento estructurada en un plan operativo con paralelización explícita.
- Identificar **camino crítico**, **niveles de governance** y **contratos con la KB** por change.

**Don't use when:**
- No existe `knowledge-base/` en raíz (corré `kb-creator` primero).
- El usuario quiere corregir una sola ficha de un `CHANGES.md` existente (hacé la edición puntual). Para sumar trabajo o cambiar el plan, usá la variante `update`.

---

## Variantes de fundación

La invocación orquestada para la fase `roadmap` trae la variante confirmada del plan. El roadmap local usa Markdown tanto con trabajo directo como con entrega SDD.

- `local-markdown`: generá `CHANGES.md` con la plantilla de esta skill. Si ya existe, conservá el archivo y devolvé el conflicto para resolverlo con el usuario.
- `reuse`: abrí `CHANGES.md`, verificá que identifica trabajo y dependencias y devolvé la ruta y los IDs existentes sin escribir en el archivo. Conservá los IDs de la fuente aunque difieran de C-NN. El orquestador registra la reutilización. Si es un roadmap de equipo previo y la política de revisión no está, informá la diferencia y ofrecé una actualización puntual para agregarla con aprobación.
- `update`: sumá trabajo o cambiá el plan sobre un `CHANGES.md` existente. Ver «Variante `update`».

En uso independiente, generá el roadmap solo si falta. Cuando exista, proponé una revisión puntual y esperá confirmación antes de modificarlo.

Cuando el proyecto tenga ClickUp configurado en `.active-stack/roadmap.json`,
`CHANGES.md` conserva el alcance y las dependencias. ClickUp lleva los
responsables y estados operativos. Derivá la publicación a `active-roadmap`,
que requiere vista previa y confirmación. Generar o reutilizar el roadmap solo
produce resultados locales. Conservá los vínculos y las observaciones
registrados en `.active-stack/roadmap-state.json`.

## Variante `update`

No regenera el roadmap: conserva fichas, IDs y campos existentes.

1. **Impacto, sin escribir.** Leé `CHANGES.md`, el `README.md` de la KB y los archivos que toque el cambio. Listá fichas nuevas, fichas pendientes que cambian o se retiran, fichas en curso afectadas, responsables alcanzados y trabajo hecho que se pierde. Si el orquestador pide solo el impacto, terminá acá.
2. **Aprobación.** Escribí solo lo aprobado y usá un respaldo de `CHANGES.md` antes.
3. **Fichas nuevas** con IDs nuevos, a continuación del mayor que haya existido.
4. **En curso** (`Estado` distinto de `[ ]` y `[x]`): no se tocan. El ajuste va en una ficha nueva que depende de ellas.
5. **Pendientes que cambian:** editá su `Scope` y su `Leer antes`. Las que ya no van se archivan como `retirada` y se ajustan las dependencias que apuntaban a ellas.
6. **Archivar lo terminado.** Copiá cada ficha `[x]` completa a `knowledge-base/archivo/roadmap.md`. En `CHANGES.md` queda, bajo `## Archivadas`, su encabezado `### [C-NN]` y sus campos de una línea, sin `Scope` ni `Leer antes`, con `Estado` en `[x]` archivada y `- **Archivada en**: knowledge-base/archivo/roadmap.md`. Así las dependencias siguen resolviendo.
   **Cierre de ciclo** (por ejemplo, el MVP): si el usuario cierra el ciclo, copiá además el `CHANGES.md` anterior entero a `knowledge-base/archivo/roadmap-<ciclo>.md` y armá el nuevo con `## Archivadas` y las fases del trabajo nuevo. Sin trabajo nuevo, quedan solo las archivadas y una nota de ciclo cerrado. Las fichas sin terminar siguen activas salvo que el usuario las retire.
7. **Recalculá** árbol, gates, camino crítico y plan por agente solo con las fichas sin terminar.
8. **Verificá.** En modo equipo corré `fichas.sh|fichas.bat verify` hasta `ok: true`. Ofrecé el reparto de las fichas nuevas.
9. Actualizá `state.roadmap.changes` con todos los IDs vigentes y archivados.

Si el proyecto usa ClickUp, derivá la publicación a `active-roadmap`. Las fichas archivadas no se vuelven a publicar.

---

## Critical Patterns

### Pre-checks obligatorios

Antes de generar `CHANGES.md`, **validá** estas condiciones. Si alguna falla, **NO generes nada** y devolvé un mensaje claro:

| Check | Si falla |
|-------|----------|
| `knowledge-base/` existe en raíz | "Falta la KB. Corré primero `kb-creator` para generarla." |
| `knowledge-base/` tiene el núcleo: `README.md`, `01`, `02`, `06`, `09`, `10` | "KB incompleta. Faltan: [lista]. Corré `kb-creator` para completarla." |

`03`, `04`, `05`, `07` y `08` son condicionales: su ausencia no es un error. Leé los que existan.

### Output — ubicación

Generá UN archivo: **`CHANGES.md` en la raíz del proyecto**.

Justificación: CHANGES.md es el **índice maestro** del proyecto, debe ser lo primero que ve cualquier persona o agente al entrar al repo. Su lugar es la raíz.

### Input — qué leer de la KB

**Si orquestado** (`.active-orchestrator-state.json` presente, `version >= 2` y `state.kb.files` no vacío):
usá `state.kb.files` como lista autoritativa de paths a leer, en lugar de globbear el directorio.
Usá `state.kb.discovery` como contexto para nombrar/agrupar changes e inferir governance (hint only — los archivos son la fuente de verdad).
Si `state.kb.files` está vacío o ausente, caé al fallback de disco (comportamiento standalone).

**Si standalone** (sin estado o fallback por `state.kb.files` vacío):
corré los pre-checks normales y leé los archivos directamente de `knowledge-base/`.

Leé **siempre que existan** estos 4 canónicos (los más informativos):
1. `04_modelo_de_datos.md` → entidades y relaciones (revela orden de creación de tablas).
2. `06_funcionalidades.md` → US y épicas (la unidad de cada change).
3. `07_flujos_principales.md` → flujos E2E (revela qué changes son atómicos vs compuestos).
4. `08_arquitectura_propuesta.md` → patrones (revela infraestructura previa necesaria).

Leé también `knowledge-base/README.md` y cada archivo temático que describa funcionalidades, pantallas o integraciones. No leas `knowledge-base/archivo/`.

Leé **opcionalmente** estos si están:
- `03_actores_y_roles.md` → para changes de auth + RBAC.
- `05_reglas_de_negocio.md` → para detectar reglas que cruzan changes.
- `10_preguntas_abiertas.md` → para flaggear changes con dependencias inciertas.

---

## Formato obligatorio de CHANGES.md

El archivo SIEMPRE tiene esta estructura. **No agregues ni quites secciones de primer nivel** — son contrato.

### Estructura de alto nivel

```markdown
# CHANGES — Secuencia de Implementación

> Índice canónico de todos los changes del proyecto {NombreProyecto}.
> Cada change es atómico: un agente puede implementarlo en una sesión (~4-6 horas).
> **Leer este archivo antes de empezar un item.**

---

## Cómo usar este documento

(5 pasos numerados: identificar item → verificar dependencias y leer KB → acordar alcance y verificación → verificar resultado → actualizar estado)

---

## Árbol de dependencias

(ASCII art jerárquico con └── y │ mostrando la cadena de dependencias)

### Paralelismo por fase

(GATES numerados desde GATE 0. Cada gate dice qué se desbloqueó y qué se puede ejecutar en paralelo, con [Agente A/B/C] marcando asignaciones sugeridas)

### Camino crítico ({N} changes — mínimo irreducible)

(la cadena más corta para llegar a producción, en flecha)

### Plan óptimo con 3 agentes

(tabla 3 columnas: Paso | Agente A | Agente B | Agente C — qué hace cada uno en cada paso)

---

## FASE {N} — {Nombre semántico de la fase}

> Nota opcional sobre paralelismo dentro de la fase

### [C-{NN}] `{kebab-case-name}`
- **Estado**: `[ ]` pendiente
- **Scope**: descripción densa con bullets (modelos, endpoints, eventos, migraciones, tests)
- **Dependencias**: ninguna | `C-NN` | `C-NN, C-MM`
- **Governance**: BAJO | MEDIO | ALTO | CRITICO
- **Leer antes**:
  - `knowledge-base/0X_archivo.md` §{sección}
  - `knowledge-base/0Y_archivo.md`
```

### Reglas para nombrar changes

- Códigos secuenciales `C-01`, `C-02`, ..., `C-NN`. Padding de 2 dígitos siempre.
- No renumeres IDs existentes al editar, reordenar o renombrar fichas. Al agregar
  trabajo, usá IDs nuevos y evitá reciclar los retirados.
- Nombre kebab-case, descriptivo, **sin prefijos us-NNN-** (en este formato usamos C-NN como ID).
- Si un change cubre varias US, mencionarlas dentro del **Scope**.
- Si es transversal (infra), igual recibe un C-NN normal.

### Reglas para inferir dependencias

Jerarquía obligatoria:

1. **Infra primero solo si falta**: si hace falta scaffolding o infraestructura, priorizá el trabajo pendiente real. En un repo existente, tomá la infraestructura ya operativa como contexto. C-01 es el primer item elegible.
2. **Modelos core antes que features**: el primer item de dominio suele ser core-models (entidades base, mixins, repositorios genéricos).
3. **Auth antes que recursos protegidos**: si un change requiere usuario logueado o roles, depende del change de auth.
4. **Entidad referenciada antes que la que referencia**: ejemplo, `categorias` antes que `productos`.
5. **Backend antes que frontend acoplado**: si una vista frontend consume un endpoint, su change depende del que creó el endpoint.
6. **Integraciones externas / pagos / webhooks al final**: dependen de las entidades del dominio ya creadas.
7. **Admin / dashboards al final**: dependen de los datos que muestran.
8. **Refactors visuales / UI restyle al final del todo**: requieren producto estable.

### Reglas para GATES de paralelismo

Identificá puntos del grafo donde, completado un change, se desbloquean **múltiples** changes que no dependen entre sí. Cada uno de esos puntos es un `GATE N`.

Formato de cada GATE:

```
GATE {N}: {change(s) que se completaron} ✓     {← anotación opcional: PRIMER FORK, etc.}
  → C-XX nombre-del-change             [Agente A]
  → C-YY nombre-del-change             [Agente B]
  → C-ZZ nombre-del-change             [Agente C — si C-NN ✓]
```

- Asigná `[Agente A]`, `[Agente B]`, `[Agente C]` por dominio (backend core, backend aux, frontend) cuando tenga sentido.
- Si un change dentro de un gate depende además de otro, anotalo: `[Agente C — si C-NN ✓]`.
- Marcá con `← FORK` los gates donde se abren múltiples ramas (más de 2 changes paralelos).

### Reglas para Camino crítico

- La **cadena lineal más corta** desde el primer requisito pendiente hasta el último change indispensable para producción.
- No incluye refactors visuales, dashboards extra, ni features opcionales.
- Si dos changes pueden ser el "último" del camino crítico, anotá ambos con asterisco.

### Reglas para Plan con 3 agentes

Tabla con columnas: `Paso | Agente A (Backend Core) | Agente B (Backend Aux) | Agente C (Frontend)`.

- Asigná cada change a un agente respetando dependencias.
- Si un agente queda libre en un paso, marcá con `—`.
- Apuntá a que los 3 agentes terminen aproximadamente al mismo tiempo.

### Reglas para Governance

| Nivel | Cuándo |
|-------|--------|
| **BAJO** | Scaffolding, CRUDs simples, pages frontend sin lógica crítica, configuración. |
| **MEDIO** | Flujos con estado, sesiones, máquinas de estado, eventos WebSocket no críticos. |
| **ALTO** | Sistemas de notificaciones, gestión de roles, WS gateway, observabilidad. |
| **CRITICO** | Auth, pagos, datos de seguridad (alérgenos en food), audit trail, modelos core que todo lo demás referencia. |

### Reglas para "Leer antes"

Antes de asignarlos, leé `knowledge-base/README.md`: lista los archivos temáticos (`11_` en adelante). Si un temático tiene el detalle de un change, listalo junto al núcleo. Nunca listes `knowledge-base/archivo/`.

Listá **1 a 5 archivos existentes** de la KB por change, los que de verdad hagan falta,, con sección específica cuando aplique (`§2.1`, `§Auth`, `§Round lifecycle`).

Priorizar:
- Para auth: `03_actores_y_roles.md`, `05_reglas_de_negocio.md §Auth`, archivo de seguridad si existe.
- Para entidades: `04_modelo_de_datos.md §entidad`.
- Para endpoints: `07_flujos_principales.md`, archivo de API si existe.
- Para frontend: `08_arquitectura_propuesta.md §frontend`, archivo de convenciones.
- Para pagos / integraciones: `05_reglas_de_negocio.md §Pagos`, archivo de capas de abstracción.

### Reglas para Scope

Bullets **operacionales**, no descriptivos. Cada bullet debe describir algo que el agente va a generar:

- ✅ Bueno: `POST /api/auth/login — JWT access + refresh, rate limiting 5/60s por IP+email`
- ❌ Malo: `Sistema de autenticación completo con tokens`

- ✅ Bueno: `Migración 003: tablas allergen, product_allergen, allergen_cross_reaction`
- ❌ Malo: `Crear las tablas de alérgenos`

Mencioná explícitamente:
- Modelos / entidades nuevas (`Modelos: Category, Subcategory, Product`)
- Endpoints clave (`/api/admin/categories`, `/api/public/menu/{slug}`)
- Migración numerada si la KB define convención (`Migración 002: ...`)
- Eventos WS si existen (`ROUND_PENDING, ROUND_CONFIRMED, ...`)
- Tests esperados (`Tests: CRUD, aislamiento multi-tenant, cache invalidation`)

---

## Modo equipo: campos, verificador y reparto

Se activa cuando el proyecto tiene `.active-stack/team.json` (lo escribe la fundación en modo equipo). Incluí siempre la sección «Revisión de PR en equipo» de la plantilla al generar el roadmap. La fundación genera el roadmap antes de definir el equipo, así que la sección debe quedar disponible para cuando se active el modo equipo.

### Campos de la ficha

Cada ficha suma estos campos, en el mismo formato `- **Campo**: valor`, debajo de `Estado`:

| Campo | Regla |
|-------|-------|
| `Resultado` | Verificable. Sin resultado no hay ficha válida. |
| `Depende de` | IDs de ficha o `#PR`, separados por comas, o `ninguna`. `#PR@SHA` **solo** si depende de un PR abierto. Máximo **2 PR abiertos encadenados**; si hay más, extraé la base común a un PR chico. Reemplaza a `Dependencias`, que se sigue leyendo igual. |
| `Zona` | Rutas o paquetes que toca, separados por comas. Recomendada, no bloquea. |
| `Requiere` | Agente y sistema que pide la **tarea**, no la persona (ej. `claude o codex · windows y linux`). |
| `Modo` | `odd` o `sdd`. |
| `Responsable` | `id` de integrante de `team.json`. Lo escribe solo el reparto aprobado. |

Las olas no se escriben: se calculan desde `Depende de`. Las fichas existentes, sin estos campos, siguen funcionando: el verificador avisa qué falta sin bloquear.

### Verificador

Script de esta skill, sin red ni GitHub. Llamá siempre al lanzador, que elige Python 3.8+:

- Linux, macOS, Termux, Git Bash: `sh <skill-dir>/fichas.sh --root <proyecto> verify`
- PowerShell o cmd en Windows: `<skill-dir>\fichas.bat --root <proyecto> verify`

Detecta: ciclos de dependencias, dependencias a fichas que no existen, IDs repetidos, cadenas de más de 2 PR abiertos, fichas de equipo sin `Resultado` y `Responsable` que no está en `team.json` (son errores, salida 1). Una **zona compartida** entre fichas que pueden ir en paralelo es un aviso para revisar, no una prueba de conflicto. Salida: un JSON con `ok`, `errors`, `warnings` y `field_validation`. Salida 2 = uso incorrecto; 3 = falta Python.

Las reglas de **cada campo** (formato de `Depende de`, valores de `Modo`, credenciales) no se copian: el verificador usa `validate_ficha` de `team.py`, de la skill `active-delivery`, instalada en la carpeta hermana. **`active-delivery` solo se instala en Claude y Codex.** En OpenCode y Antigravity el verificador hace igual todos los chequeos entre fichas, devuelve `field_validation: false` y avisa «validación de campos no disponible en este agente». Mostrale ese aviso a la persona tal cual; no valides los campos a mano ni digas que se revisaron.

### Reparto editable

1. `fichas.sh|fichas.bat --root <proyecto> split` propone un reparto de las fichas sin terminar según la cantidad del equipo (`size` de `team.json`, o `--size N`). No escribe nada.
2. Mostrá la propuesta por ola. Si hay más personas que trabajo en paralelo, `sin_ficha` lista quiénes quedan libres: pueden cubrir revisiones de respaldo aprobadas o adelantar la ola siguiente; **no inventes fichas**. Si hay menos, una persona toma varias fichas de la misma ola.
3. Las fichas empezadas (`Estado` distinto de `[ ]`) conservan su `Responsable` (`fijo: true`) y las terminadas (`[x]`) no se reparten. Los lugares sin integrante en `team.json` quedan sin responsable: no inventes ids.
4. La persona edita y aprueba. Guardá solo lo aprobado, como `{"C-02": "m2", ...}`, y aplicalo con `apply --file <reparto.json>`. Es todo o nada: rechaza fichas empezadas, IDs o integrantes desconocidos y fichas sin `Resultado`, y no toca otras líneas.

Replanificar es repetir los pasos 1 a 4: las fichas empezadas no cambian.

### Revisión de PR en equipo

El roadmap fija como revisor al responsable de la siguiente ficha elegible
en el orden del documento. Saltá fichas con cierre u omisión confirmados.
Consultá el responsable vigente de la siguiente ficha en ClickUp si el
proyecto lo usa. Para resolver la selección, usá el comando `reviewer`
de `active-delivery` cuando esté disponible. Si falta un sucesor, su
responsable no está confirmado, es el autor o no está disponible, pedí al
equipo que apruebe un revisor independiente y registralo en el PR.

Al abrir el PR, el autor solicita revisión a ese integrante. El revisor
comprueba el SHA actual y los checks requeridos. Si aprueba, fusiona el PR
tras cumplir los checks y revisiones exigidos. Si encuentra errores,
solicita cambios con observaciones concretas y devuelve el PR abierto al
autor. El autor corrige en la misma rama y pide otra revisión del nuevo
SHA. Al replanificar, conservá el revisor de los PR abiertos salvo que el
equipo apruebe el cambio.

---

## Workflow

1. Ejecutar pre-checks (existe el núcleo de la KB).
2. Leer los 4 canónicos obligatorios + los 3 opcionales si están.
3. Identificar capacidades atómicas del sistema (cada una será un C-NN).
4. Asignar C-NN secuenciales agrupados por FASES semánticas.
5. Inferir dependencias aplicando las 8 reglas.
6. Calcular GATES de paralelismo.
7. Identificar camino crítico.
8. Diseñar plan con 3 agentes.
9. Para cada change escribir: Estado, Scope, Dependencias, Governance, Leer antes.
10. Escribir `CHANGES.md` en la raíz y conservar la sección «Revisión de PR en equipo» de la plantilla.
11. Cerrar con tabla resumen + sugerencia del primer change. **En modo equipo**, antes de cerrar: escribí los campos del modo equipo en cada ficha (salvo `Responsable`, que lo escribe el reparto aprobado), corré el verificador, corregí sus errores y ofrecé el reparto editable (sección «Modo equipo»).
12. **Si orquestado**: ejecutar el hook de estado — actualizar `state.roadmap` con `created_by: "roadmap-generator"`, `source: "CHANGES.md"`, `changes_file: "CHANGES.md"` y la lista de IDs `C-NN` generados. No escribir `step` (el orquestador avanza el step). Ver [`assets/state-contract.md`](assets/state-contract.md) para el algoritmo condicional completo.

### Output al usuario al cerrar

```markdown
## CHANGES.md generado

✅ `CHANGES.md` creado en la raíz con **{N} changes** organizados en **{M} fases**.

**Camino crítico**: {K} changes
**Gates de paralelismo**: {G}
**Primer item elegible**: `{id}` ({nombre})

Para arrancar, leé las referencias del item elegido y acordá su alcance y verificación.
```

---

## State integration (orchestrated)

Este hook es **condicional y standalone-safe**: se ejecuta solo si `.active-orchestrator-state.json` ya existe en la raíz del proyecto (run orquestado por active-orchestrator). Si el archivo no existe, la generación de Markdown termina sin crear estado.

**Cuándo corre**: inmediatamente después de escribir `CHANGES.md` (último paso del workflow, antes de retornar al usuario).

**Qué escribe**: solo `state.roadmap` — nunca toca `step`, `owner`, `kb`, `skills`, ni `agents`.

**Slice que registra**:
| Campo | Valor |
|---|---|
| `created_by` | `"roadmap-generator"` |
| `source` | `"CHANGES.md"` |
| `changes_file` | `"CHANGES.md"` |
| `changes` | lista de IDs `C-NN` generados, en orden |

El slice es un **índice thin**: el detalle de scope, governance y dependencias por change vive en `CHANGES.md` (fuente de verdad única). No se duplica nada en el estado.

**Algoritmo completo, reglas de input orquestado y fallback a disco**: ver [`assets/state-contract.md`](assets/state-contract.md).

---

## Resources

- **Templates**: ver [assets/changes-template.md](assets/changes-template.md) — plantilla completa de `CHANGES.md` con ejemplos.
- **State contract**: ver [assets/state-contract.md](assets/state-contract.md) — schema slice `state.roadmap`, algoritmo de escritura condicional, reglas de input orquestado (`state.kb.files` / `state.kb.discovery`), fallback a disco.
