# Prácticas del stack — reglas preventivas de fuentes oficiales

Reglas de uso de las librerías de animación/gestos, tomadas de sus mantenedores
y contrastadas con las versiones del repo. Es distinto de
[`GOTCHAS.md`](GOTCHAS.md): allá van problemas que **nos pasaron** (reactivo);
acá, lo que el fabricante indica para **no** tenerlos (preventivo). Ante
conflicto con una fuente externa (docs, skills, LLM), manda este archivo y
`AGENTS.md`.

**Fuente principal:** skill `react-native-best-practices` de Software Mansion
([software-mansion-labs/skills](https://github.com/software-mansion-labs/skills),
commit `c8b363d`, 2026-11-24), autores: equipos de Reanimated / Worklets /
Gesture Handler. **No se instala** (evaluada 2026-12-03: se activa en toda
tarea RN, >50% irrelevante, choca con `runOnJS(true)`); se extrae lo esencial.

## 0. Versiones: las fija el SDK, no la última publicada

| Paquete | Versión repo | Regla |
|---|---|---|
| react-native-reanimated | 4.5.1 | NO usar features ≥4.6 (ej. callbacks CSS `onCSSTransition*`/`onCSSAnimation*`). Pseudo-selectores CSS (`:active`) sí existen (≥4.5.0) |
| react-native-worklets | 0.10.1 | Ignorar consejos de "actualizar a la última" (`npm view …`): se sube solo con el SDK vía `pnpm exec expo install` |
| react-native-gesture-handler | ~2.32 (**v2**) | API **builder** (`Gesture.Pan()`…). La doc actual por defecto es **v3** (hooks `usePanGesture`, `useCompetingGestures`, `onActivate`): para v2 usar las páginas `docs/legacy-gestures/*` |

Antes de usar una API "nueva", leer la versión instalada en `pnpm-lock.yaml`
(no el rango de `package.json`).

## 1. `runOnJS`: dos APIs distintas con el mismo nombre

- **`runOnJS(fn)(…)` de Reanimated** (llamar JS desde un worklet): deprecado
  en Reanimated 4 → usar `scheduleOnRN(fn, ...args)` de `react-native-worklets`
  (argumentos directos, sin currificar).
- **`Gesture.Pan().runOnJS(true)` de Gesture Handler** (modificador del
  gesto): **legítimo e intencional**. Los juegos en tiempo real (wakwak,
  serpiente, robo-jump) lo usan porque sus callbacks tocan zustand/haptics.
  **No "migrarlo" a `scheduleOnRN`**: sin él los callbacks corren como
  worklets en el UI thread y llamar una función JS ahí crashea
  ("Tried to synchronously call a non-worklet function on the UI thread").

## 2. Gestos (RNGH v2)

- **Envolver cada gesto en `useMemo`**: sin memo el gesto se recrea en cada
  render, los recognizers se re-adjuntan y pierden estado (patrón ya usado en
  `src/core/ui/drag/useDraggable.ts`).
- Con Reanimated instalado, el plugin de Babel **workletiza los callbacks
  inline** y corren en el UI thread: desde ellos solo tocar shared values /
  otros worklets; lo demás vía `scheduleOnRN` o declarando el gesto con
  `.runOnJS(true)` (ver §1). Callbacks no workletizados corren en JS con un
  warning (ver GOTCHAS §Gestos): no depender de ese fallback implícito.
- **No agregar `'worklet'`** a callbacks inline de gestos/hooks de Reanimated:
  el plugin de Babel los workletiza. Solo funciones standalone definidas aparte.
- `GestureHandlerRootView` una vez, lo más cerca de la raíz (los anidados se
  ignoran; los modales nativos necesitan el suyo).
- No mezclar touch handlers de RN (`PanResponder`, `onTouch*`) con RNGH en el
  mismo árbol.
- Cambiar `enabled` no cancela un gesto en curso: aplica al próximo toque.
- **Web:** si un gesto custom vive dentro de algo scrolleable, pasar
  `touchAction="pan-y"` (o `pan-x`) al `GestureDetector` para que el browser
  pueda scrollear.

## 3. Shared values y estilos animados

- Animar **`transform` y `opacity`** (camino rápido); evitar
  `top/left/width/height/margin/padding` (fuerzan layout por frame). Para
  cambiar tamaño, preferir `scale`.
- **No leer `sv.value`/`.get()` en el JS thread** (render, effects, handlers JS):
  sincroniza con el UI thread y puede devolver un valor viejo. Si un valor
  solo se usa en JS, es `useState`/store, no shared value.
- Acceder con **`.get()`/`.set()`** (no `.value`): compatible con React
  Compiler / plugin de worklets; y nunca leer/escribir durante el render.
- Objetos en un shared value: reasignar entero (`sv.set({ ...prev, x })`);
  mutar una propiedad pierde reactividad. Arrays grandes: `sv.modify(...)`.
- **Nunca escribir shared values dentro de `useAnimatedStyle`** (loop
  infinito). Quitar un animated style no limpia sus valores: setearlos a
  `undefined`.
- `withSpring`: config física (stiffness/damping) **o** por duración
  (duration/dampingRatio), no mezclar — si vienen ambas gana la de duración.
- `withRepeat(…, reverse=true)` solo funciona con funciones de animación
  (`withTiming`/`withSpring`), no con `withSequence`.

## 4. Worklets: closures y costo de cruce de hilos

- La closure de un worklet **se copia la primera vez** que cruza de runtime y
  se cachea por identidad de función: mutaciones posteriores del original no
  se ven. Lo que cambia va **como argumento**.
- Capturar solo lo necesario: tocar `theme.colors.primary` dentro del worklet
  serializa todo `theme`; extraer `const primary = theme.colors.primary` antes.
- Funciones con `'worklet'` no tienen hoisting: definirlas antes de usarlas.
- `useFrameCallback`: memoizar con `useCallback`; pausar con
  `setActive(false)`. (El game loop del kit corre en JS por diseño —
  PLAN-ENGINE-KIT D4—; esto aplica solo a efectos de presentación.)

## 5. Escala y rendimiento

- Límite práctico de componentes animados simultáneos con Views:
  **~100 en Android de gama baja**, ~500 en iOS. Por encima, la recomendación
  oficial es Reanimated + Skia (un canvas) — es el disparador natural del
  "adaptador B" de ADR 0010.
- Perfilar animaciones en **build release** en nativo (debug agrega overhead
  que distorsiona). En web, el export (`dist/`) cumple ese rol.

## 6. Accesibilidad (reduced motion)

- `useReducedMotion()` lee la preferencia **solo al arrancar la app** (no
  reacciona a cambios en caliente).
- Con reduced motion activo: `withSpring`/`withTiming` saltan al valor final,
  `withRepeat` infinito no arranca, entering/layout saltan al final y
  exiting se omite. Diseñar los juegos para que el estado final sea correcto
  sin depender de que la animación corra.
