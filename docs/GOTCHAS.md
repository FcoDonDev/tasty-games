# Gotchas — lecciones técnicas reproducibles

Problemas que **nos pasaron** en este repo y su arreglo. Solo lo vigente.
Formato: **síntoma** (versión si aplica) — causa. **Fix:** regla.

- Reglas oficiales preventivas de Reanimated/Worklets/RNGH →
  [`PRACTICAS-STACK.md`](PRACTICAS-STACK.md).
- Procesos (verificación, servidores, puertos, comandos) → `AGENTS.md`.
- Detalle de un juego → `src/games/<id>/README.md`. Deuda → `ROADMAP.md`.

## Índice de síntomas

| Si ves… | Ir a |
|---|---|
| Pantalla en blanco / invariant con `numColumns=1` | §1 |
| Lista sin scroll en web dentro de `flex: 1` | §1 |
| Modal de victoria "fantasma" / récord duplicado al re-entrar | §1 |
| Overlay de core tapado por contenido | §1 |
| `React.memo` no evita renders | §1 |
| Elemento desplazado al hacer zoom con transforms | §2 |
| Animación que se repite al mover un elemento / anima al cargar | §2 |
| Elemento queda "levantado" tras un gesto cancelado | §2 |
| Spring interrumpido limpia el estado de otra animación | §2 |
| Fade/tween que "no hace nada" sobre un SV del loop | §2 |
| Shared value `undefined` para siempre en un hijo | §2 |
| Warning "None of the callbacks in the gesture are worklets" | §2 |
| Doble tap que falla en nativo | §2 |
| Sonido/haptic con retraso tras un gesto | §2, §8 |
| Juego corre más rápido que lo nominal / no avanza con frames chicos | §3 |
| tsc: falta tipo `Router`, `fontVariant`, `hitSlop`, `♠` en JSX, `never` | §4 |
| Jest: `Cannot read properties of undefined (reading 'duration')` | §5 |
| Jest: mock de Reanimated incompleto / falla en Node | §5 |
| RNTL: `render function has not been called` | §5 |
| `toHaveLength` falla con un `Set` | §5 |
| Playwright: `page does not support tap` | §6 |
| Playwright: `SecurityError` con `localStorage` | §6 |
| Playwright: Pan/drag de RNGH no se activa | §6 |
| Playwright: strict mode violation (2 elementos) | §6 |
| Playwright: `closest` devuelve null / lectura de DOM inestable | §6 |
| WebKit: score 0 en el primer test / diferencias con Safari | §6 |
| Export con `EXPO_PUBLIC_*` que "no toma" (`initialSeed: void 0`) | §7 |
| tsc falla en rutas tipadas sin cambios propios | §7 |
| Favicon/head perdido con `+html.tsx`; icono iOS negro | §7 |
| Audio que no suena / suena tarde en Safari-iOS; WAV rechazado | §8 |

## 1. React Native / RNW

- **Invariant y pantalla en blanco con `columnWrapperStyle` + `numColumns=1`**
  (RN 0.86). **Fix:** pasar el estilo solo si `numColumns > 1`.
- **`FlatList`/`ScrollView` sin scroll en web dentro de un contenedor `flex: 1`**
  — el constraint solo en el wrapper no alcanza. **Fix:** `style={{ flex: 1 }}`
  directo en la lista.
- **RNW Switch no expone `aria-checked` como atributo.** **Fix:** en Playwright
  `expect(switch).toBeChecked()`.
- **Overlays de core tapados**: los siblings posteriores pintan encima.
  **Fix:** modales de core con `zIndex: 50`.
- **Efecto "fin de partida" corre con valores STALE al re-entrar (SPA)** — el
  store zustand es singleton de módulo y sobrevive al desmonte; el efecto lee
  la closure del render inicial antes de que el reset del mismo commit
  limpie. Síntoma: modal de victoria fantasma + récord duplicado; un
  `page.reload()` lo enmascara. **Fix:** los efectos que detectan
  fin/estado residual al montar leen `useStore.getState()` sincrónicamente.
- **Closures inline rompen `React.memo`** (`onX={() => fn(id)}`) y props objeto
  nuevos por render también. **Fix:** pasar el callback estable y que el hijo
  invoque `fn(id)`; pasar números (x/y) o memoizar el objeto.
- **Zoom sobre un punto con transforms se desplaza** — RN transforma alrededor
  del centro; compensar a mano (`translate(p)·scale(s)·translate(-p)`) aplica
  la compensación dos veces. **Fix:** además fijar `transformOrigin: '0 0'`.

## 2. Reanimated y gestos

Reglas oficiales (incluida la trampa `runOnJS` de Reanimated vs
`Gesture.*().runOnJS(true)` de RNGH, y `.get()`/`.set()`) en
[`PRACTICAS-STACK.md`](PRACTICAS-STACK.md). Acá, lo vivido:

- **`entering`/layout animations re-disparan en CADA montaje** (en web también
  al re-entrar subárboles) — cartas que cambian de pila repiten la entrada.
  **Fix:** acotar a una fase con flag local
  (`entering={dealing ? FadeIn… : undefined}`; pasar a `undefined` a mitad
  de vida no re-anima).
- **Flip/entrada state-driven anima "fantasma" al cargar** (restore, seeds,
  reparto) si el progreso arranca en 0. **Fix:** `useSharedValue(estadoActual)`
  y saltar el primer run del effect con un ref de montaje.
- **Los callbacks de animación corren también al cancelar** (`finished=false`).
  **Fix:** guard por id/token en el callback (ej. `finishFlight` de solitario).
- **Drag nuevo no interrumpe el settle en vuelo.** **Fix:** `cancelAnimation(sv)`
  en `onStart`.
- **Elemento congelado "levantado" tras gesto cancelado** (segundo dedo,
  llamada: no dispara `onEnd`). **Fix:** `.onFinalize((_e, success) => …)`
  maneja `success=false`.
- **`withSpring`**: `velocity` es número por eje (pasar `velocityX`/`velocityY`
  a cada spring) y el callback de fin es el 3er argumento, no `.set()`.
- **No mezclar CSS transition y worklet en el mismo nodo/transform.** **Fix:**
  lifts de dos estados con `sv.set(withSpring(…))` en effects.
- **Loops `withRepeat` duplicados tras re-montaje.** **Fix:** arrancar en effect
  y `cancelAnimation` en el cleanup; gated por `useReducedMotion`.
- **Tween sin efecto sobre un SV que el loop por-frame sobrescribe.** **Fix:**
  combinar en el animated style (`opacity.value * (1 - dead.value·k)`, o sumar
  el término al mismo transform), nunca animar el SV del loop.
- **SV `undefined` para siempre si el hijo lo lee del pool** (el registro ocurre
  en un effect, después del render). **Fix:** crear el SV en el componente que
  lo usa y pasarlo al registro y a los nodos.
- **Warning "None of the callbacks in the gesture are worklets"** — no es error:
  RNGH corre esos callbacks en JS. **Fix:** si tocan estado JS (zustand,
  haptics) declararlo con `.runOnJS(true)` en el gesto; NO marcar `'worklet'`.
- **Doble tap humano lento falla en nativo** (default nativo 200 ms; web 500).
  **Fix:** `Gesture.Tap().numberOfTaps(2).maxDelay(500)`.
- **Latencia de feedback tras gesto**: `scheduleOnRN` encola si el JS thread
  está ocupado. **Fix:** disparar audio/haptics LO PRIMERO del handler, con
  llamadas nativas fire-and-forget (ver §8).
- **RNGH no expone `timestamp` en el evento.** **Fix:** para latencia UI→JS usar
  el global `_getAnimationTimestamp()` (en web = `performance.now()`; en nativo
  sin validar).
- **`process.env.EXPO_OS` / `EXPO_PUBLIC_*` se inlinean al compilar**: setearlos
  en runtime (tests) no tiene efecto. **Fix:** setters exportados para tests
  (patrón `setPerfEnabledForTests` en `src/core/perf/`).

## 3. Motor en tiempo real (timestep y eventos)

Pasarán al README del kit de motor (PLAN-ENGINE-KIT Fase 3); ver ADR 0014.

- **Engine que no avanza con frames reales** — tests con `stepMs` exacto
  esconden la pérdida de fracciones (16 ms vs pasos de 140 ms). **Fix:** siempre
  un test de cadencia con dts chicos (ej. 9×16 ms).
- **Juego más rápido que lo nominal**: sobrante contado doble (estado Y
  llamador acumulan). **Fix:** `advance` devuelve `leftoverMs` y SOLO el
  llamador lo guarda.
- **Efecto en la celda equivocada** al inferir la causa del estado posterior.
  **Fix:** el evento lleva la posición en su payload (patrón `caught`).

## 4. TypeScript

- **expo-router 57 no exporta `Router`.** **Fix:** `ReturnType<typeof useRouter>`
  (`AppRouter` en `src/core/navigation.ts`).
- **`fontVariant` es array** (`['tabular-nums']`), no string.
- **`hitSlop`/`pressRetentionOffset` no aceptan número** (RN 0.86, solo `Insets`).
  **Fix:** normalizar a insets simétricos (lo hace `PressableScale`).
- **Unicode (♠) como texto JSX directo rechazado.** **Fix:** `{'♠'}`.
- **`let` asignado solo dentro de un callback queda estrechado** (`null`→`never`
  en el uso posterior). **Fix:** acumular en un objeto mutable
  (`const at = { x: 0, y: 0 }`).

## 5. Jest

- **Reanimated en Jest requiere mocks propios** (`__mocks__/react-native-reanimated.js`;
  el oficial inicializa worklets nativo y falla en Node). Extenderlo por
  necesidad: correr el test del componente y agregar lo que reclame (ej.
  `Easing.bezier`, `FadeIn.duration().easing()` cadenable, `withSequence` →
  último timing, `useReducedMotion` → false). El glob `*.ts*` no muestra los
  mocks `.js`: listar con `ls __mocks__/`.
- **`Cannot read properties of undefined (reading 'duration')`** al importar
  pantallas: `FadeIn`/`FadeOut` no existen a nivel módulo en Jest. **Fix:**
  builders perezosos y memoizados en la primera llamada (`overlayAnimation.ts`).
- **RNTL v14: `render` es async** — sin `await`, `screen.*` falla con
  `render function has not been called`.
- **`Set` no tiene `toHaveLength`.** **Fix:** `expect(set.size).toBe(n)`.

## 6. Playwright / E2E

**Selectores y lecturas**
- **Strict mode violation**: `accessibilityLabel` duplicado (también en RNTL),
  o `getByText` por substring (`'0 pts'` matchea el récord `'350 pts'`).
  **Fix:** labels únicos; score vía `getByLabel('<id>-puntos')` + `toHaveText`.
  Un wrapper con label sin tamaño (absolute/0×0) no es clickeable: dimensiones
  reales o `flex: 1`.
- **Lectura de DOM inestable** (`closest` → null): locator + lectura en dos pasos
  pierde la carrera con los commits de React. **Fix:** leer atómicamente en un
  solo `evaluate`.
- **Assert de dirección mide la celda equivocada** (buffer de input de 1 tick).
  **Fix:** poll por la variable de estado (fila), no `not.toBe(celda)`.

**Interacción**
- **`page does not support tap`**: `locator.tap()` exige `hasTouch` y la config
  no lo activa. **Fix:** `.click()`.
- **Pan de RNGH no se activa con `dragTo`** (demasiado rápido para
  `activeOffsetX/Y`). **Fix:** `mouse.down` → moves escalonados (25–30 ms/paso)
  → `up` (specs de damas). Touch real: CDP `Input.dispatchTouchEvent`
  (touchStart + touchMoves + touchEnd, coords CSS px; ej. spec de wakwak).
- **Emulación táctil**: `test.use({ viewport, isMobile: true, hasTouch: true })`
  hace `(pointer: coarse)` true. `devices['Pixel 5']` dentro de un `describe`
  falla ("defaultBrowserType forces a new worker"): a nivel describe, opciones
  una por una.
- **Clicks sobre botones `disabled` se difieren** hasta que se habilitan.
  **Fix:** esperar el estado antes de clickear.

**Navegación y estado**
- **`SecurityError` con `localStorage` antes del primer `goto`** (about:blank).
  **Fix:** navegar al Home primero.
- **`page.reload()` borra el historial del router.** **Fix:** salir con
  `exitToHome` (`src/core/navigation.ts`), que hace `replace('/')` sin historial.

**Tiempos y medición**
- **Posiciones finales tras springs**: esperar ≥900–1000 ms (spring 400 ms
  perceptual ≈ 600 ms real + render).
- **Medición de posiciones falsa** al asumir origen 0. **Fix:** partir de
  `originX/originY` reales del layout.
- **Scrollbar fantasma en screenshots durante transición.** **Fix:** medir
  `scrollHeight` tras ~500 ms.

**WebKit** (`E2E_BROWSER=webkit`, ver AGENTS.md)
- **WebKit de Playwright (Linux) = WebKitGTK, no Safari**: 2–5× más lento, sin
  GPU, codecs limitados (WAV OK). Sirve para atribuir bugs de motor; la
  validación final exige Safari real. Sin `install-deps webkit` (sudo) falla
  el launch.
- **Score 0 / rAF casi detenido en la primera corrida de un proceso fresco**
  (warmup/JIT, Playwright #41044). **Fix:** calentar antes de medir o testear
  gameplay; no es bug del juego.

## 7. Metro / Expo / Web

- **Export con `EXPO_PUBLIC_*` sirve el valor viejo** (`initialSeed: void 0`):
  la cache de Metro ignora el cambio de env (y lo mismo tras un `git mv`).
  Diagnóstico: md5 del bundle idéntico entre exports con envs distintas.
  **Fix:** `expo export --clear` (lo hace `scripts/e2e.mjs`).
- **`expo export` no regenera `.expo/types/router.d.ts`.** **Fix:** `pnpm start`
  una vez y detenerlo por PID.
- **`spawn('pnpm')` sin `shell` falla en Windows** (`pnpm.cmd`). **Fix:** resolver
  el binario y lanzarlo con `process.execPath`.
- **`expo-screen-orientation.lockAsync` en web** rechaza o pide fullscreen.
  **Fix:** guard `IS_NATIVE` (`src/core/orientation.ts`); con
  `"orientation": "default"` el lock portrait va en runtime (root layout).
- **`app/+html.tsx` no pierde ni duplica favicon/title/scripts** (los inyecta el
  CLI fuera del template). Verificar comparando el head de `dist/index.html`.
- **apple-touch-icon con alpha se ve negro en iOS.** **Fix:** aplanar sobre
  `#0F172A` y exportar RGB.

## 8. Audio

- **Sonido con desfase**: el coste audible no se ve con reloj JS (`handlerToPlay`
  solo mide la invocación). Causas reales: `seekTo().then()` (round-trip nativo)
  y el primer `createAudioPlayer`. **Fix:** `seekTo(0); play()` sin encadenar;
  precalentar players en idle tras `ready` (`setTimeout(0)`).
- **WAV rechazado** ("no supported source"): offsets del header corridos
  (`audioFormat` en 18 en vez de 20). **Fix:** validar RIFF/fmt 16/PCM/mono/
  22050/16bit al generar WAVs (el E2E nunca reproduce audio).
- **Safari/WebKit: `NotAllowedError` intermitente** — WebKit autoriza por
  elemento y rechaza `play()` fuera del call-stack de un gesto. **Fix:** unlock
  con `play()` muteado dentro de un gesto real, SIN `pause()` síncrono (genera
  `AbortError`). Diagnóstico: envolver `HTMLMediaElement.prototype.play` vía
  `addInitScript` en el spec (`safari-diag.web.spec.ts`), nunca en la app.
- **iOS: elements suenan 100 ms–1 s tarde u omiten plays.** **Fix (ADR 0015):**
  Web Audio primario en `sound.ts` con fallback a elements. Un `BufferSource`
  sobre ctx suspendido suena mudo sin error: chequear `ctx.state`, intentar
  `resume()` y caer a elements (el mock de tests debe pasar `state` a
  `'running'` en `resume()`).
- **Juegos en silencio total por unlock por pantalla.** **Fix:**
  `installAudioUnlockForWeb()` en `app/_layout.tsx` (listeners `once` en
  `document`); el sonido del primer gesto puede salir por el fallback.
