# AGENTS.md — tasty-games

App de juegos 2D simples (Web + Android) con Expo SDK 57 / Expo Router / React Native 0.86 / TypeScript. 


## Comandos

- Gestor de paquetes: **pnpm únicamente** (no npm/yarn). `.npmrc` fija `node-linker=hoisted` — requerido por Metro, no borrar.
- Footprint de pruebas acotado: `pnpm test` corre con **`maxWorkers: 2`** (fijo en la config jest de `package.json` — JSON no admite comentarios) y Playwright con **`workers: 1`** (`playwright.config.ts`, serial por diseño): la máquina suele tener sesiones agente/dev-server en paralelo y el load alto derrite la suite a minutos (265s/suite observados). Si una corrida se cuelga o enlentece sin causa en el diff, verificar `uptime` antes de debuggear el código. Forzar paralelismo ad-hoc: `pnpm exec jest --maxWorkers=6` / `pnpm exec playwright test --workers=4`.
- Instalar paquetes nativos/de Expo **solo** con `pnpm exec expo install <pkg>` (respeta la matriz de compatibilidad del SDK). `pnpm add` directo solo para paquetes JS puros (ej. zustand).
- Verificación: `pnpm typecheck` (tsc --noEmit) → `pnpm test` (jest, preset jest-expo). Un solo test: `pnpm test -- <patron>`.
- Verificar build web sin dev server: `CI=1 pnpm exec expo export --platform web` (genera `dist/`, ya gitignored).
- E2E web: `pnpm e2e:web` (orquestador único: export → serve :4173 → Playwright → cleanup). Tras bump de `@playwright/test` re-instalar binarios: `pnpm exec playwright install chromium`.
- Diagnóstico WebKit/Safari (no es verificación estándar): `E2E_BROWSER=webkit node scripts/e2e.mjs -- -g "<spec>"` (proyecto env-gated; la suite estándar corre solo-Chromium). WebKitGTK degrada la PRIMERA corrida de un proceso fresco (H5): calentar antes de medir.
- Android dev build requiere Java 17 + Android SDK/ADB — **no están instalados en este entorno**; `pnpm android` fallará hasta instalarlos.

## Arquitectura

- Registro de juegos: `src/core/game-registry.ts`. Agregar un juego = crear `src/games/<id>/` con un `GameDefinition` (contrato en `src/core/types.ts`) + una línea en el registro. **Regla dura: nada bajo `src/games/<a>/` importa de `src/games/<b>/`**; solo puede depender de `src/core/`.
- Cada juego tiene su propio store Zustand en `engine/state.ts`, no exportado fuera de su carpeta. Engines (`rules.ts`, `deck.ts`, `board.ts`) deben ser funciones puras sin UI — ahí vive el riesgo y los tests.
- El único lugar que escribe récords es `app/juego/[id].tsx` vía `recordsRepository`; los juegos llaman `onGameEnd(result)` y nunca importan expo-sqlite.
- **Convención de score: más es mejor**: Cada juego debe definir su propia métria de score en sus reglas (Ej: memorice usa `100 - moves`).
- **Mobile-first y responsive (D4)**: toda UI debe verse a 360×640 sin scroll innecesario; layouts derivan del tamaño REAL medido con `useContainerSize` (onLayout), no de `useWindowDimensions` con constantes adivinadas; spec E2E `responsive.web.spec.ts` lo candea.
- Drag & drop: patrón reutilizable en `src/core/ui/drag/useDraggable.ts` (Pan + shared values escritas en `onUpdate`, velocity handoff al settle/snap-back, `scheduleOnRN` — no `runOnJS` deprecado); lo consumen solitario y damas (lift, targets válidos resaltados, settle animado, snap-back).
- UI compartida en `src/core/ui/`: `PressableScale` (feedback de press, CSS transition 120ms/scale 0.97), `overlayAnimation` (builders FadeIn/FadeOut perezosos-memoizados), `useContainerSize` (medición real del contenedor), `haptics` (wrapper expo-haptics). Los juegos no importan expo-haptics/reanimated builders directamente.

## Persistencia dual 

Los repositorios en `src/core/db/repositories/` existen en pares: `*.ts` (expo-sqlite, nativo) y `*.web.ts` (localStorage). Metro resuelve `.web.ts` automáticamente en web. **Editar siempre las dos implementaciones y mantener la misma interfaz async.** 

Justificación: La web no utiliza expo-sqlite (alpha + exige headers COOP/COEP) — no se debe migrar.

## Migraciones SQLite

Nunca editar el DDL existente en `src/core/db/schema.ts`. Sumar `SCHEMA_VERSION` +1 y agregar un array de statements a `MIGRATIONS[]`; `client.ts` aplica pendientes vía `PRAGMA user_version`.

## Convenciones del repo

- Alias `@/` → `src/` está configurado en DOS lugares: `tsconfig.json` paths y `jest moduleNameMapper` en `package.json`. Al tocar uno, tocar el otro.
- Render: Views nativos + react-native-reanimated + gesture-handler. 
- Componentes interactivos llevan `accessibilityLabel` estable: son los selectores que usarán Maestro (Android) y Playwright (web) en E2E.


## Flujo de trabajo con PLAN (requerimientos extensos)

Para requerimientos extensos o complejos se trabaja con un archivo PLAN temporal
que vive en la raíz del repo y se elimina al cerrar el requerimiento.

**Cuándo exige PLAN** (cualquiera de estas): feature nueva o cambio multi-archivo
que toca core y/o más de un juego; requiere decisiones de diseño a aprobar con el
usuario; se planifica en fases/tareas con orden de ejecución.

**Cuándo NO** (cambio puntual — va directo: implementar → verificación estándar):
texto/estilo, un color, fix simple con su test, ajuste en un solo módulo.

### Ciclo

1. **Crear `PLAN-<TEMA>.md`** en la raíz (ej. `PLAN-IA-DAMAS.md`).
2. **Detallar el requerimiento**: contexto, objetivo, decisiones de diseño con
   alternativas (aprobadas con el usuario antes de implementar) y criterios de
   aceptación.
3. **Checklist de tareas** en orden de ejecución (`- [ ]`), con la verificación
   estándar (typecheck → test → e2e) como última tarea.
4. **Implementar** tarea por tarea, **actualizando el checklist** al cerrar
   cada una (`- [x]`).
5. **Documentar hallazgos** en el PLAN (sección "Notas/hallazgos") a medida que
   aparecen: desviaciones justificadas, aprendizajes técnicos, problemas.
6. **Cierre** (solo con la verificación completa verde):
   1. Migrar cada hallazgo a su destino definitivo (tabla abajo).
   2. Actualizar los docs afectados (README del juego, ADR, ROADMAP,
      ARCHITECTURE, UI-UX).
   3. **Eliminar el PLAN** en el commit final de cierre.

### Destino de los hallazgos (migración al cierre)

| Tipo de hallazgo | Destino |
|---|---|
| Lección técnica reproducible (RN, Reanimated, Jest, Playwright, Metro) | `docs/GOTCHAS.md` (formato síntoma → causa → **Fix**, + fila en su índice de síntomas) |
| Regla preventiva oficial de una librería (no vivida aún) | `docs/PRACTICAS-STACK.md` |
| Decisión de diseño transversal (qué y por qué) | ADR nuevo en `docs/adr/` |
| Detalle técnico de un juego | `src/games/<id>/README.md` |
| Trabajo pendiente / deuda | `docs/ROADMAP.md` |
| Proceso de agentes (comandos, servidores, verificación) | `AGENTS.md` |

### Reglas

- Un PLAN activo por requerimiento; el PLAN no duplica docs existentes, enlaza.
- El PLAN **se commitea junto al trabajo** (trazabilidad entre sesiones); solo
  el commit de cierre lo elimina.
- Si el trabajo queda a medio camino, el PLAN queda commiteado con estado
  actualizado (qué falta, qué decisión quedó pendiente) — es la memoria entre
  sesiones.


## Pruebas

- Tests unitarios en `__tests__/` junto al código, patrón `**/__tests__/**/*.test.@(ts|tsx)`.
- Pruebas E2E
    - Android: contra dev build (`expo run:android`)
    - WEB: Playwright (specs en `src/games/<id>/__e2e__/*.web.spec.ts`).
- Escenarios deterministas E2E vía seeds sentinelas (`initialSeed`, ej. `test-win`) — solo activos cuando el build se exporta con `EXPO_PUBLIC_E2E=1` (lo hace `scripts/e2e.mjs`); en producción no existe canal para alterar el reparto.

### Estrategia de testing

- Todo nuevo desarrollo debe tener sus propios test unitarios.
- Cada modificación a modulos existentes implica ejecutar los test para validar regresiones.
- Si la correción es sencilla entonces aplicala y notificala. Si es compleja y/o requiere definiciones que pueden afectar otros componentes, entonces valida con usuario antes de corregirla.
- Si existen errores en modulos que no se modificaron en la sesion entonces no los corrijas automaticamente, reporta al usuario los hallazgos y enfocate en los errores que si se deben a los cambios aplicados. 

## Verificación (flujo estándar)

Orden obligatorio para cualquier cambio, siempre con timeout explícito en los comandos largos:

1. `pnpm typecheck` (rápido, <5s).
2. `pnpm test` (jest, ~3s). Un solo paquete: `pnpm test -- <patron>`.
3. E2E web completo: `node scripts/e2e.mjs` (orquestador: export → serve :4173 → Playwright → cleanup). Un solo intento; si se aborta a mitad, ver sección siguiente ANTES de reintentar.
4. Verificación visual puntual (solo si hay que mirar algo que los specs no cubren): exportar (`CI=1 pnpm exec expo export --platform web`), servir dist manualmente y abrir con el navegador (viewport 360×640). Borrar los screenshots al terminar (`rm -f u*.png`); nunca commitearlos.

Condiciones para considerar "verde" un cambio: typecheck + test + e2e completo (la suite entera verde; 72 passed + 14 perf-skips a la fecha — crece con cada juego). Los screenshots mid-gesto (ej. `getComputedStyle(el).transform` con mouse down sostenido) son el método para verificar animaciones que los specs solo validan por resultado final.

## Dev server web (validación manual en dev)

Para depurar lo que el export no cubre (gestos, sonidos): dev server, no `dist/`.

```bash
PORT=8082   # si está ocupado (ver abajo), elegir otro: 8083, 8084...
EXPO_NO_TELEMETRY=1 setsid pnpm exec expo start --web --offline --port $PORT > tmp/expo.log 2>&1 &
curl -s -o /dev/null -w "%{http_code}" --max-time 5 http://127.0.0.1:$PORT/   # 200 = listo
lsof -t -i :$PORT > tmp/expo.pid
```

- La web se sirve **desde el puerto de Metro** (8081 default; no existe 19006). Rutas con query: `/juego/solitario?seed=test-win`.
- Sin `CI=1` (solo vale para export): silencia el dev server web sin avisar. Puerto ocupado en modo no interactivo → el log dice `Skipping dev server` y **no falla**: liberar el puerto por PID, verificar `000` con `curl`, relanzar.
- El 8081 puede ser el Metro de **otro worktree o del usuario** — identificar con `ps -o cmd -p $(lsof -t -i :8081)` y no matarlo: usar otro puerto.
- `.env` (`EXPO_PUBLIC_E2E=1` activa seeds en dev) se inlinea al compilar: cambiarlo exige **reiniciar Metro**. El reinicio del juego re-reparta aleatorio (sin seed): recargar la página con `?seed=` para repetir un escenario.

## Métricas de performance (ADR 0011)

Activación en dev: env **inline en la línea de comando** (no tocar `.env`, se
filtraría al build E2E) + reiniciar Metro (el env se inlinea al compilar):

```bash
EXPO_PUBLIC_PERF_METRICS=1 EXPO_NO_TELEMETRY=1 setsid pnpm exec expo start --web --offline --port $PORT > tmp/expo.log 2>&1 &
```

- Log por evento `[perf][<gameId>]` en consola; resumen (count/avg/min/p95) al
  desmontar la pantalla; snapshot en `localStorage` (`perf-metrics-<gameId>`,
  sobrescrito por sesión). Consulta posterior: `localStorage.getItem('perf-metrics-solitario')`.
- **Default OFF = cero overhead** (gate inlineado; API no-op). Togglear la env
  exige rebuild/export fresco.
- Protocolo de medición probado (baseline→fix→delta): Playwright con
  `mouse.down` → moves escalonados (25-30ms/paso) → `up` (ver GOTCHAS); el
  flujo completo y los números del cierre viven en el historial del PLAN de
  performance y en [ADR 0011](docs/adr/0011-metricas-performance.md).
- Métricas de UI→JS usan `_getAnimationTimestamp()` (reloj worklets; validado
  en web, pendiente en nativo — ver ROADMAP).

## Procesos en background (estrategia predefinida — no reinventar)

**Regla dura: NUNCA usar `pkill`** (ni `pkill -f`, ni `pkill -9`): cuelga la sesión del agente. Detener SIEMPRE por PID o grupo de procesos.

**Lanzar un servidor en background** (guardar PID en `tmp/`, gitignored; crear si no existe):

```bash
setsid npx serve dist -l 4173 --single > tmp/serve.log 2>&1 &
echo $! > tmp/serve.pid
```

- Usar `setsid` SIEMPRE que el proceso tenga hijos propios (el `serve` de e2e.mjs los tiene): permite matar el grupo entero con un solo `kill`.
- Lanzar con `& echo $! > tmp/...pid` en UNA línea puede hacer colgar la llamada de la herramienta bash (espera el stdout del job): redirigir el output a un log (`> tmp/serve.log 2>&1`) y correr el lanzamiento como su propio comando corto. Si la llamada igualmente expira por timeout, el proceso SÍ quedó vivo (setsid sobrevive) — verificar con `curl` antes de relanzar para no duplicar servidores.

**Detener por PID** (grupo si fue lanzado con setsid):

```bash
kill -- -$(cat tmp/serve.pid)   # grupo de procesos (setsid)
kill $(cat tmp/serve.pid)       # proceso simple
rm -f tmp/serve.pid tmp/serve.log
```

**Detectar un huérfano** (PID file perdido, corrida de e2e abortada, servidor de una sesión anterior):

```bash
lsof -t -i :4173 | head -5     # PID del proceso en el puerto
kill -- -$(lsof -t -i :4173)   # o kill <pid> si no es grupo
curl -s -o /dev/null -w "%{http_code}" --max-time 3 http://127.0.0.1:4173/   # 000/err = puerto libre
```

**Tabla de decisión cuando algo "se cuelga" o el E2E corre contra dist viejo:**

| Síntoma | Causa | Acción |
|---|---|---|
| `e2e.mjs` imprime "Reutilizando servidor activo" y los cambios "no aparecen" | huérfano en :4173 sirviendo `dist/` viejo | detener por PID (`lsof -t -i :4173`) y relanzar `node scripts/e2e.mjs` |
| El E2E se aborta a mitad de corrida | el usuario/cancelación mató al orquestador pero no a su `serve` | detener huérfano por PID y reintentar `node scripts/e2e.mjs` (no matar nada a mano sin PID) |
| La llamada de bash con `... & echo $!` expira por timeout | la shell espera el stdout del job | el proceso sigue vivo (setsid): verificar puerto con `curl` y guardar el PID con `lsof` si hace falta |
| "Te colgaste" repetido con e2e/serve | llamadas re-lanzando servers sobre un puerto ocupado | siempre: `curl` al puerto primero → `lsof` por PID → `kill` → relanzar |
| Síntomas imposibles (motor nuevo + UI vieja) o `ERR_CONNECTION_REFUSED` masivo a mitad de suite | otro **worktree** corre `e2e.mjs` en :4173: se reutiliza su `dist/` y su cleanup mata el server | `ps -o cmd -p $(lsof -t -i :4173)`; si es de otro worktree NO matarlo: correr con `E2E_PORT=4183 node scripts/e2e.mjs` (orquestador y `playwright.config.ts` leen la misma variable) |

Nunca relanzar `serve`/`e2e.mjs` sin haber confirmado con `curl` que el puerto está libre o que el servidor existente sirve el `dist/` recién exportado.

## Skills de agente y fuentes de documentación

**Skills instaladas** (en `.opencode/skills/`, gitignored): `expo-overview`,
`expo-animation`, `expo-router`, `expo-upgrade` ([expo/skills](https://github.com/expo/skills)).
Si faltan, instalarlas (commit fijado `a857fb5`; solo copia las ausentes):

**Precedencia: este AGENTS.md gana sobre cualquier skill.** En particular las
skills de Expo piden correr todo vía `npx --yes @expo/agent-cli@latest` (CLI
experimental, sin versión fijada) — en este repo NO:

- Comandos Expo: `pnpm exec expo <cmd>`; paquetes: `pnpm exec expo install <pkg>` (ver Comandos).
- No ejecutar `@expo/agent-cli` (ni `agents:setup`, `feedback`, `navigate`) ni `eas-cli` sin OK explícito del usuario: el `feedback` envía datos del proyecto/entorno a Expo.
- Docs versionadas por SDK: usar las URLs fijadas (`https://docs.expo.dev/versions/v57.0.0/...`), no `latest`.

**Reanimated / Worklets / Gesture Handler:** antes de escribir animaciones o
gestos, leer [`docs/PRACTICAS-STACK.md`](docs/PRACTICAS-STACK.md) (reglas
oficiales de Software Mansion contrastadas con nuestras versiones; incluye la
trampa `runOnJS` de Reanimated vs `Gesture.*().runOnJS(true)` de RNGH).

**Fuentes de documentación para LLMs** (`llms.txt` oficiales, verificadas 2026-12-03 —
preferirlas al conocimiento previo del modelo, que suele estar desactualizado en Expo SDK 57 / Reanimated 4):

- Expo: https://docs.expo.dev/llms.txt (completo: `llms-full.txt`; incluye "common misconceptions")
- Reanimated: https://docs.swmansion.com/react-native-reanimated/llms.txt
- Gesture Handler: https://docs.swmansion.com/react-native-gesture-handler/llms.txt — documenta la **v3** por defecto; el repo usa **v2** (`~2.32`): usar las páginas `docs/legacy-gestures/*`
- React Native: https://reactnative.dev/llms.txt
- Zustand: https://zustand.docs.pmnd.rs/llms.txt
- Jest y Playwright no publican `llms.txt` (404): usar sus docs versionadas.

## Gotchas del toolchain

Ante un error o comportamiento raro, buscar primero en el **índice de síntomas**
de [`docs/GOTCHAS.md`](docs/GOTCHAS.md) (lecciones reproducibles: RN/RNW,
Reanimated/gestos, TypeScript, Jest, Playwright, Metro/Expo, audio). Reglas
preventivas de Reanimated/Worklets/RNGH en [`docs/PRACTICAS-STACK.md`](docs/PRACTICAS-STACK.md).

- Reanimated 4 requiere New Architecture (default en SDK 57, no desactivar).
- `pnpm exec expo install` agrega paquetes a `dependencies` (incluidos jest/jest-expo/@types/jest): así quedó, no "reordenar".
