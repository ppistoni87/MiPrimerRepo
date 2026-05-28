# CLAUDE.md — STRATOS Project

> **Master doc del proyecto.** Source of truth.
> **Leer primero, en cada sesión.** Sin excepciones.
> **Última actualización:** v3 wedge GTM · pre-Fase 0.

---

## 0. SESSION-START PROTOCOL  *(no negociable)*

Antes de cualquier cambio de código o decisión, Claude Code (o cualquier contribuidor) DEBE:

1. Leer este `CLAUDE.md` completo
2. Leer los ADRs del área que va a tocar (`/docs/adr/`)
3. Leer la última entrada de `/docs/decision-log.md`
4. Revisar las issues abiertas etiquetadas con el área
5. Confirmar el sprint focus actual (sección 6)
6. Clasificar el cambio: Tier 1, 2 o 3 (sección 5.5)

Si alguno de los archivos referenciados no existe todavía, anotarlo en la PR description como gap conocido. **No avanzar sin completar este protocolo.**

---

## 1. Qué es STRATOS

**Visión de largo plazo:** un sistema operativo para producir, auditar y ejecutar decisiones estratégicas en la empresa.

**Producto v1 (wedge comercial):** **GTM Strategy Sprint** — de contexto comercial desordenado a plan GTM defendible en 48 horas.

**ICP:** B2B · SaaS · servicios profesionales · AI/Data companies · consultoras boutique.

**Promesa:** estrategia accionable y defendible, no genérica. Output trazable, citado, tipado, con tensiones estratégicas explícitas.

**Moat:** Method Library propia · evals estratégicos calibrados · trazabilidad y anti-alucinación · Contrarian Partner que desafía coherencia, no solo verifica claims.

**North Star Metric:** % de outputs aceptados por el cliente sin retoque material en ventana de 30 días.

---

## 2. Estado actual del proyecto

**Producido (en `/mnt/user-data/outputs` y para copiar al repo):**

- `docs/stratos-blueprint.md` — blueprint original de 27 secciones (fuente del scope)
- `docs/STRATOS-multiagent-roadmap-v3.md` — roadmap canónico actual
- `docs/STRATOS-platform-roadmap.md` — roadmap de plataforma (contexto histórico)
- `docs/01-stratos-method-library.md` — Method Library v1 (destilado UTDT)
- `prompts/stratos-system-v1.md` — system prompt v1 single-agent para Fase 0

**Pendiente — corresponde a Fase 0:**

- `contracts/gtm-sprint-memo.schema.json` — output contract JSON schema *(siguiente artefacto)*
- `evals/golden-set/` — 2 casos para Fase 0 (1 real + 1 trap)
- `evals/rubrics/` — 7 métricas estratégicas como scripts ejecutables
- Una corrida manual end-to-end con medición

**Pendiente — corresponde a Fase 1+:**

- Stack scaffolding (Next.js + FastAPI + Postgres+pgvector + Auth0 + Cloud Run)
- Todo el WBS multi-agente del v3 roadmap (épicas A → G + O + H)

**Estado de gates:**

- 🟡 Fase 0: en progreso · gate todavía no atravesado
- 🔴 Fase 1+: bloqueada hasta que Fase 0 converja

---

## 3. Arquitectura (decisiones actuales)

**Stack:**

- Front: Next.js 14 (App Router) · TypeScript 5 strict · Tailwind · shadcn/ui
- Estado: Zustand (UI) · TanStack Query v5 (server) · React Hook Form + Zod
- Backend: FastAPI (Python) · SQLAlchemy async · asyncio
- Datos: PostgreSQL 15 + `pgvector` (mismo servicio, no DB vectorial separada)
- Identidad: Auth0 (MFA, SSO, RBAC)
- Infra: GCP Cloud Run + Secret Manager + Cloud Armor
- LLM: Anthropic API (Claude de gama alta vigente)
- Testing: Vitest + Testing Library + Playwright (front) · pytest + httpx (back)

**Multi-tenancy:** Row-Level Security en Postgres (no solo filtros aplicativos).

**Flujo conceptual del producto (10 pasos):**

```
1. Context intake          → input del usuario + docs del cliente
2. Strategic ontology      → mapeo a objetos tipados (Épica O)
3. Evidence retrieval      → RAG sobre Method Library + docs (Épica B)
4. GTM specialist analysis → los 6 agentes GTM (Épica H.1–H.6)
5. Contrarian challenge    → tensions identificadas (D.6)
6. Verification            → tipado, citación, confidence (D.1–D.5)
7. GTM synthesis           → el Synthesizer integra todo (H.7)
8. Executive output        → memo según output contract (Épica E)
9. Decision log            → persistencia de la corrida (O.5 + G.2)
10. Experiment backlog     → output operativo entregable (parte del memo)
```

**Para Fase 0:** este flujo se ejecuta como single-agent (el system prompt v1 hace todos los pasos internamente). Recién en Fase 2 se descompone en múltiples agentes.

---

## 4. Convenciones del repo

- **Estructura feature-based:** `src/app/` · `src/features/<dominio>/{api,components,hooks,stores,types,index.ts}` · `src/shared/`
- **Backend domain:** `src/domain/ontology/` para schemas tipados
- **Prompts versionados:** `/prompts/<agent>/v<n>.md` — cambios vía PR con review obligatoria
- **Contracts versionados:** `/contracts/<contract>.schema.json` con versionado semántico
- **ADRs:** `/docs/adr/NNNN-titulo.md` para cualquier decisión costosa de revertir
- **Decision log:** `/docs/decision-log.md` — append-only, cada decisión con timestamp, autor, rationale, evidencia, condición de revisión
- **Runbooks:** `/runbooks/<componente>.md`
- **Convención de commit:** Conventional Commits (`feat:`, `fix:`, `refactor:`, etc.)
- **Branches:** trunk-based, branches cortos (<1 semana), squash merge a main

---

## 5. Reglas de trabajo  *(no negociables)*

### 5.1 El ciclo `pp-superpowers` para CADA tarea

Sin excepciones. Spec antes que código. Plan antes que código. Test antes que implementación.

```
Fase 1 (spec) → Pedro aprueba la spec
              → Fase 2 (plan de tareas atómicas 2–5 min)
              → Fase 3 (TDD: RED → GREEN → REFACTOR)
              → Fase 5 (code review)
              → Fase 7 (cierre + commit + PR)
```

### 5.2 Definition of Done universal

Cada tarea cierra solo si:

- [ ] Spec aprobada por Pedro antes de codear
- [ ] Plan atómico escrito
- [ ] TDD aplicado (RED → GREEN → REFACTOR)
- [ ] Cobertura ≥ 80% en código nuevo
- [ ] Lint + type-check estricto limpios
- [ ] Code review pasada (humana o adversarial agent según tier)
- [ ] Dependency + secret scan sin findings críticos
- [ ] AgentTrace + logs estructurados + métricas integrados
- [ ] Docs actualizadas (este CLAUDE.md / ADRs / runbook si aplica)
- [ ] Eval relevante pasa bajo umbral (cuando aplica)
- [ ] PR abierto con descripción usable y referencia a ADRs

### 5.3 Definition of Success product-level

| Capa | Métrica | Umbral |
|---|---|---|
| Trazabilidad | Hallucination rate | ≤ 2% |
| Trazabilidad | Compliance de tipado y citación | 100% |
| Calidad estratégica | GTM Specificity | ≥ 4/5 |
| Calidad estratégica | ICP Clarity | ≥ 5/6 |
| Calidad estratégica | Pricing Defensibility | ≥ 2/3 |
| Calidad estratégica | Actionability | ≥ 80% |
| Calidad estratégica | Strategic Tension | ≥ 3 tensions materiales |
| Performance | Latencia p95 | ≤ 120 s |
| Performance | Costo p50 | ≤ USD 0.50 |
| Seguridad | Cross-tenant leakage | 0 |

Umbrales calibrables en Fase 0. **Lo que no se calibra: que existan y se respeten.**

### 5.4 Protocolo defensivo contra los tres modos de falla

**Modo 1 — Complacencia arquitectónica** (workarounds silenciosos):

- Linter bloquea `# type: ignore`, `as any`, `// @ts-ignore` sin comentario que referencie issue o ADR
- Complexity budgets por PR: máx 500 líneas nuevas · máx 15 archivos · máx complejidad ciclomática 10
- Claude Code NO crea ni modifica ADRs por su cuenta — autoridad arquitectónica humana exclusiva
- `pp-simplify` + `pp-techdebt` corren al cierre de cada épica (no del proyecto)

**Modo 2 — Cuello de botella en QA:**

- DoD universal automatizado en CI: cobertura, lint, type-check, security scan, eval gate, schema validation
- Adversarial review automatizado por agente reviewer (system prompt distinto del dev) antes de review humana
- Risk-tiering de cambios (sección 5.5)
- Sampling paranoico semanal: 1 PR Tier 1 al azar auditado con rigor Tier 3

**Modo 3 — Amnesia de contexto:**

- El contexto vive en el repo (este `CLAUDE.md`, ADRs, decision-log), no en la memoria del agente
- Session-start protocol (§0) forzoso en cada sesión
- Comentarios "por qué" en boundaries arquitectónicos
- Pre-commit hook que fuerza referencia a ADR cuando se toca un área con ADR
- `pp-context7` activo en todo PR que toca integraciones externas (Anthropic API, FastAPI, Pydantic, SQLAlchemy, Auth0)
- Re-orientación al cierre de cada sprint: validar que este `CLAUDE.md` esté alineado al código

### 5.5 Stop-and-Ask triggers  *(halts mandatorios)*

Claude Code DEBE parar y pedir input humano (Pedro) cuando:

- Detecta una dependencia circular en el código o en el grafo de objetos de la ontología
- Falla 3 intentos consecutivos de fix de type errors
- Necesita modificar un schema de `/domain/ontology/` para satisfacer un test
- Necesita modificar un prompt en `/prompts/` (los prompts son artefactos versionados con review)
- El plan ejecutado se desvía del plan aprobado en `pp-superpowers` Fase 2
- El cambio requeriría crear o modificar un ADR
- El PR excede los complexity budgets
- Cualquier cambio toca `/docs/adr/`, `/contracts/`, `/prompts/`, o configuración de infra
- Encuentra una decisión arquitectónica que no está cubierta por un ADR existente

El reflejo "lo arreglo a mi manera" se convierte en "lo subo a Pedro". Sin excepciones.

### 5.6 Risk-tiering de cambios

| Tier | Alcance | Review |
|---|---|---|
| **1 — Trivial** | Docs aisladas · tests aislados · refactor puro sin cambio funcional | Auto-merge en CI verde |
| **2 — Mid** | Features con spec aprobada · alcance acotado · sin tocar schemas ni prompts | Adversarial reviewer + Pedro skim 10 min |
| **3 — Architectural** | Schemas de ontología · prompts de agentes · ADRs · infra · output contracts · seguridad | Pedro deep review, sin atajos |

Tier 3 NUNCA se mergea sin review explícita de Pedro. Sin excepciones.

### 5.7 Prompts y contracts como artefactos versionados

- Cada prompt vive en `/prompts/<agent>/v<n>.md`
- Cada output contract vive en `/contracts/<contract>-v<n>.schema.json`
- Cambios vía PR con review (no commit directo a main)
- Promoción a producción requiere paso de evals (Épica F.4)
- Diff visible en cada release

---

## 6. Sprint focus actual: **FASE 0**

> **Fase 0 es el gate barato que decide si las 10 semanas de plataforma valen la pena.**
> Hasta que Fase 0 converja, **ninguna épica de la plataforma (A, B, O, H, D, E, F, G) se construye.**

### 6.1 Qué es Fase 0

Probar que el cerebro fundado produce estrategia trazable con calidad estratégica medida y aceptable, ANTES de construir la plataforma multi-agente.

### 6.2 Artefactos de Fase 0

| Artefacto | Estado | Ubicación |
|---|---|---|
| Method Library v1 | ✅ Producido | `docs/01-stratos-method-library.md` |
| System Prompt v1 (single-agent) | ✅ Producido | `prompts/stratos-system-v1.md` |
| GTM Sprint Memo output contract (JSON schema) | 🟡 Siguiente | `contracts/gtm-sprint-memo.schema.json` |
| Golden set v1 (1 caso real + 1 trap) | 🔴 Pendiente | `evals/golden-set/` |
| Rúbricas de 7 métricas estratégicas como scripts | 🔴 Pendiente | `evals/rubrics/` |
| Una corrida manual end-to-end con medición | 🔴 Pendiente | — |

### 6.3 Gate de salida de Fase 0

Se sale de Fase 0 cuando, sobre el golden set:

- Hallucination rate ≤ 2%
- Compliance de tipado y citación = 100%
- Las 7 métricas estratégicas pasan sus umbrales (sección 5.3)
- Al menos 1 corrida pasa sin retoque humano

**Si 3 iteraciones del prompt no convergen** → el problema no es el prompt, es la metodología. Volver a `docs/01-stratos-method-library.md` o al ontology design. NO seguir agregando complejidad de prompt.

### 6.4 Próximos pasos concretos, en orden

1. **GTM Sprint Memo output contract** — JSON schema que formaliza la estructura del memo (incluyendo la sección 11 Strategic Challenges como estructura, no narrativa)
2. **Golden set v1** — 2 casos: 1 real B2B SaaS o servicios profesionales · 1 trap con tensiones plantadas
3. **Corrida manual** — Anthropic API · system prompt v1 · 1 caso del golden set · medir las 7 métricas a mano con las rúbricas
4. Iterar el prompt o la Method Library según hallazgos
5. Cuando converja → arrancar Fase 1 (arquitectura + scaffolding)

**Regla:** un artefacto ejecutable por turno, no más planning, hasta que Fase 0 corra y mida.

---

## 7. Mapa de artefactos del proyecto

```
/docs/
  CLAUDE.md                              ← este archivo
  stratos-blueprint.md                   ← blueprint original (27 secciones)
  STRATOS-multiagent-roadmap-v3.md       ← roadmap canónico
  STRATOS-platform-roadmap.md            ← contexto histórico
  01-stratos-method-library.md           ← Method Library
  decision-log.md                        ← append-only · pending
  adr/
    NNNN-titulo.md                       ← ADRs · pending
/prompts/
  stratos-system-v1.md                   ← system prompt v1 (Fase 0)
  gtm/                                   ← prompts por agente (Épica H, post-Fase 0)
/contracts/
  gtm-sprint-memo.schema.json            ← siguiente artefacto
/evals/
  golden-set/                            ← pending
  rubrics/                               ← pending
/runbooks/                               ← pending
```

---

## 8. Skills `pp-` y cuándo invocarlas

| Skill | Cuándo invocar |
|---|---|
| `pp-superpowers` | Workflow obligatorio para cada tarea |
| `pp-verify` | Antes de declarar cualquier tarea como done |
| `pp-contextguard` | Inicio de cada sesión de Claude Code |
| `pp-techdebt` | Cierre de cada épica (no del proyecto) |
| `pp-simplify` | Cuando el codebase crece desordenadamente |
| `pp-context7` | Cualquier PR que toca APIs externas (Anthropic, FastAPI, Pydantic v2, SQLAlchemy, Auth0) |
| `pp-commitpr` | Cierre de cada tarea |
| `pp-batch` | Cuando Épica H se ejecuta en paralelo (H.1–H.6) |
| `pp-appsec` | Cualquier cambio que toca auth, multi-tenancy, manejo de docs del cliente |
| `pp-security-scan` | Antes de cualquier deploy |
| `pp-promptengineer` | Diseño o iteración de cualquier system prompt |
| `pp-testing-qa` | Diseño del golden set, rúbricas, evals |
| `pp-agentteams` | Diseño del harness multi-agente (Fase 2+) |
| `pp-iso27001` | Mapeo de controles (Fase 4 del platform roadmap) |

---

## 9. Out of scope para v1  *(no construir)*

Decisión consciente, no olvido. Claude Code NO construye estos sin instrucción explícita de Pedro:

- Los otros `strategy_mode` del blueprint (transformation_roadmap, market_entry, operating_model_redesign, turnaround, cost_optimization)
- Los especialistas generales de v2 (Market Analyst, Operating Model Architect, Data & Decision Analyst, Transformation Lead) — son Track C
- Output contracts no-GTM (board deck, transformation roadmap, data/AI strategy)
- Scoring engine como código (en v1 el scoring vive en el prompt)
- Memory layer / governance layer / decision log avanzado
- RAG sobre method library externa o web
- Dashboards en tiempo real, alertas avanzadas
- Multi-tenant con workspaces complejos (v1 = aislamiento básico por tenant_id + RLS)
- Integraciones ERP/CRM
- Export con branding/plantillas (v1 = PDF/DOCX simple)

Si algo parece necesario para v1 pero está acá → Stop-and-Ask a Pedro.

---

## 10. Open decisions para Pedro  *(pendientes de cierre)*

1. **Capacidad / quién construye STRATOS.** Conversación con Tito pendiente. Hasta que se resuelva, el ritmo realista es restringido.
2. **Stack confirmación final.** Stack actual (Next.js + FastAPI + Postgres+pgvector + Auth0 + Cloud Run) es el supuesto. Si difiere, ADR-001 lo registra.
3. **Hosting.** Cloud Run vs Vercel para v1 — decisión pendiente, baja prioridad hasta Fase 1.
4. **Calibración inicial de umbrales.** Los números de DoS product-level (sección 5.3) son hipótesis de trabajo. Se calibran cuando Fase 0 corra.
5. **Modelo Claude exacto.** Sonnet vs Opus por agente — decisión de costo vs calidad pendiente al primer cost estimator real.
6. **Política de Zero-Data-Retention con Anthropic.** Necesario para vender a CISOs (Marina la persona). Pedro a iniciar conversación comercial cuando tenga sentido.

---

## 11. Personas que sirve el producto  *(referencia para todas las decisiones de UX y output)*

| Persona | Job | Lo que necesita |
|---|---|---|
| **Camila — Founder / Head of GTM B2B SaaS** | Plan GTM defendible en 48 hs en vez de 6 semanas | ICP claro · positioning diferenciado · pricing con lógica · sales motion coherente · roadmap ejecutable |
| **Diego — Partner consultora boutique** | Cerrar cliente con sprint GTM de alto valor y bajo costo de delivery | Output senior, trazable, defendible frente al cliente del cliente |
| **Sofía — VP Sales / CRO early-stage** | Validar GTM actual o pivotear con base | Tensiones estratégicas identificadas, no validación complaciente |
| **Marina — CISO del cliente** | Aprobar que la herramienta no es un riesgo | ISO 27001 mapping · ZDR · audit trail · prompt injection defense |
| **Equipo GKT (operación)** | Operar sin sorpresas | Observabilidad · costo predecible · alertas |

Si una decisión de scope o feature no sirve a ninguna de estas personas claramente → reconsiderar.

---

## 12. Mantenimiento de este documento

Este `CLAUDE.md` se actualiza al cierre de cada sprint. Específicamente:

- Sección 2 (estado actual) se refresca con lo producido
- Sección 6 (sprint focus) se actualiza al sprint siguiente
- Sección 10 (open decisions) se actualiza con lo resuelto
- Cualquier nueva regla operativa va a sección 5

Si en el cierre del sprint el `CLAUDE.md` está desactualizado vs el código → bloquea el cierre del sprint (regla de defensa contra amnesia de contexto).
