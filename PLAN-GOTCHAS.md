# PLAN-GOTCHAS — Reestructurar `docs/GOTCHAS.md` para que oriente (no confunda) a los agentes

**Estado:** En planificación — sin implementación. Decisiones §3 PENDIENTES de OK.
**Fecha:** 2026-12-03
**Branch:** `feature/engine-kit` (cambio de docs; puede moverse a su propia rama)

## 1. Contexto y objetivo

`docs/GOTCHAS.md` creció a **400 líneas / 26 KB / 77 entradas / 15 secciones**
(23 commits). Un agente que lo consulta debe leerlo entero para encontrar una
lección, y la organización actual induce errores (ver §2). Objetivo: que sea
**encontrable por síntoma, sin duplicados ni contradicciones, y con solo
lecciones técnicas reproducibles** — lo demás a su destino según la tabla de
`AGENTS.md` (§Destino de los hallazgos). Sin perder ninguna lección.

## 2. Diagnóstico (evidencia con líneas del archivo actual)

### 2.1 Secciones fragmentadas por historia, no por tema

- **Playwright en 3 secciones**: "Playwright / E2E" (L135), "Playwright (E2E
  web)" (L223), "Playwright / E2E multi-worktree" (L258) + entradas de
  Playwright sueltas en "Performance" (L204) y "Serpiente" (L309-333, L394).
- **RN/Reanimated en 3**: "React Native / RNW" (L7), "Reanimated 4 /
  worklets" (L44), "React Native / Reanimated (wakwak, PLAN-WAK-POLISH)" (L269,
  que además contiene un gotcha de TypeScript, L278).
- **"Serpiente" (L298-400) es un cajón de sastre**: 25% del archivo, solo 2
  entradas son de timestep; el resto es WebKit, audio web (×3), Playwright,
  mock de Jest, labels a11y, render toroidal.

### 2.2 Duplicados

| Lección | Ocurrencias |
|---|---|
| `locator.tap()` exige `hasTouch` | L147 y L225 (casi literal) |
| Extender el mock de Reanimated en Jest | L110, L120 y L334 |
| Drag de RNGH en Playwright | L204 (mouse escalonado) y L235 (CDP touch) — complementarias, separadas |
| React #418 hydration (Deuda) | L249 y `ROADMAP.md` |
| 3 "más frecuentes" | `AGENTS.md` §Gotchas del toolchain repite contenido |

### 2.3 Riesgo de contradicción para un agente

- L46 "**`runOnJS` está deprecado** — usar `scheduleOnRN`" vs L221 "usar
  `.runOnJS(true)` en el gesto". Son APIs distintas (Reanimated vs RNGH) pero
  el texto no lo aclara: un agente puede "migrar" los `Gesture.Pan().runOnJS(true)`
  de wakwak/serpiente/robo-jump y romperlos. (Ya aclarado en
  `docs/PRACTICAS-STACK.md` §1; falta corregir GOTCHAS.)

### 2.4 Contenido fuera de lugar (según la tabla de destinos de AGENTS.md)

| Entrada | Por qué no es gotcha del toolchain | Destino |
|---|---|---|
| Stock como Pressable (L40) | detalle de solitario | `src/games/solitario/README.md` |
| Alto del tablero portrait/landscape (L159) | detalle de solitario/spec | README solitario (+ ADR 0009 ya lo cita) |
| Render toroidal (L338) | detalle de serpiente | `src/games/serpiente/README.md` |
| Perf harness `performance.web.spec.ts` (L324) | detalle del harness | README de perf / comentario del spec |
| Deuda #418 (L249) | deuda, ya en ROADMAP | eliminar de GOTCHAS |
| Timestep: dt realista + sobrante único (L300-308); eventos con payload (L320) | patrones de diseño del motor | quedan hasta el README del kit (PLAN-ENGINE-KIT Fase 3) y luego se reemplazan por un enlace |
| E2E multi-worktree / `E2E_PORT` (L258) | proceso de agentes (servidores) | `AGENTS.md` §Procesos en background |
| Uso de `E2E_BROWSER=webkit` (L353) | comando de proceso | ya está en AGENTS.md §Comandos: dejar solo la lección técnica |

### 2.5 Formato

- Entradas narrativas largas (L28-39: 12 líneas; L356-367: 12 líneas) mezclan
  historia, causa y remedio — la regla accionable queda enterrada.
- Etiquetas de procedencia (`PLAN-MEMORICE-DIFICULTAD`, `PLAN-WAK-POLISH`…)
  apuntan a PLANs ya borrados: ruido (la trazabilidad la da `git log`).
- Sin marca de versión: varias entradas dependen de versión (RN 0.86,
  expo-router 57, RNTL v14, Playwright) y no hay forma de saber cuáles
  revisar al subir de SDK.

### 2.6 Referencias externas a preservar

ADR 0006/0009/0016/0018, `ARCHITECTURE.md:136`, `README.md:11`,
`ROADMAP.md:153`, `playwright.config.ts:9`, comentarios en 3 pantallas y 1
spec citan "GOTCHAS" genéricamente (siguen valiendo si el contenido sigue
encontrable). **`PERFORMANCE-AUDIT.md:432` cita `GOTCHAS.md:142-163` por
número de línea** → se romperá: cambiar a cita por sección.

## 3. Decisiones de diseño — PENDIENTES de aprobación

| # | Decisión | Propuesta | Alternativas |
|---|---|---|---|
| **D1** | **Estructura** | **Un solo archivo**, reorganizado en ~7 secciones por área (RN/RNW · Reanimated/gestos · TypeScript · Jest · Playwright/E2E · Metro/Expo/Web · Audio web) **+ índice de síntomas al inicio** ("si ves X → §Y", una línea por entrada). Regla: si vuelve a superar ~300 líneas, pasar a D1(a) | (a) carpeta `docs/gotchas/<area>.md` + `index.md` (carga parcial, pero más enlaces que mantener y rompe los links de ADRs); (b) solo deduplicar sin reordenar |
| **D2** | **Formato de entrada** | `- **Síntoma** (vX si aplica) — causa en 1 línea. **Fix:** regla accionable. [ref opcional]` ; máx. ~4 líneas; detalle largo → README/ADR enlazado | (a) tabla síntoma/causa/fix (difícil de editar en md); (b) mantener narrativo |
| **D3** | **Procedencia** | Quitar etiquetas `PLAN-*`; dejar solo enlaces vigentes (ADR, spec, archivo) | (a) mantenerlas |
| **D4** | **Mudanzas** | Aplicar la tabla §2.4 completa | (a) solo eliminar duplicados y deuda; lo de juegos se queda |
| **D5** | **Relación con `PRACTICAS-STACK.md`** | GOTCHAS = lo que nos pasó; PRACTICAS = reglas oficiales preventivas. Las entradas de GOTCHAS que solo repiten una regla oficial (ej. `.get()/.set()` L76, `runOnJS` L46) se reducen a un enlace a PRACTICAS | (a) fusionar ambos archivos |
| **D6** | **AGENTS.md §Gotchas del toolchain** | Reemplazar los 3 bullets por un enlace al índice de síntomas (los bullets ya están en GOTCHAS/Comandos) | (a) dejarlos |

## 4. Criterios de aceptación

- Ninguna lección se pierde: cada una de las 77 entradas queda en GOTCHAS
  (fusionada/reescrita) o en su destino, con un mapeo verificable (tabla en
  §6 al implementar).
- Cero duplicados; la ambigüedad `runOnJS` resuelta.
- GOTCHAS ≤ ~250 líneas, índice de síntomas al inicio.
- Ningún enlace roto (grep de `GOTCHAS` en el repo revisado; PERFORMANCE-AUDIT
  sin número de línea).
- Cambio solo de docs: la verificación estándar (typecheck + test) debe seguir
  verde; E2E no aplica (sin código), salvo que se toquen comentarios de specs.

## 5. Checklist (orden de ejecución)

- [ ] Aprobación de D1–D6.
- [ ] Inventario: tabla entrada→destino de las 77 entradas (§6).
- [ ] Mudanzas a READMEs de juegos / AGENTS.md / ROADMAP (D4).
- [ ] Reescribir GOTCHAS con la estructura D1 y formato D2; índice de síntomas.
- [ ] Corregir ambigüedad `runOnJS` (enlace a PRACTICAS-STACK §1).
- [ ] Actualizar `AGENTS.md` §Gotchas (D6) y `PERFORMANCE-AUDIT.md:432`.
- [ ] Grep de referencias a GOTCHAS; revisar que sigan apuntando a algo.
- [ ] Verificación: `pnpm typecheck` + `pnpm test`.
- [ ] Cierre: eliminar este PLAN.

## 6. Notas / hallazgos

- (2026-12-03) Origen: al crear `docs/PRACTICAS-STACK.md` (reglas de Software
  Mansion) se detectó la ambigüedad `runOnJS` L46 vs L221.
