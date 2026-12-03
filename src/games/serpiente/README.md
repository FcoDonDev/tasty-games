# Serpiente (quinto juego)

Clásico snake arcade en tiempo real: come, crece y no te muerdas. Tablero
propio 20×20, velocidad progresiva, especial cada 5 comidas.

- Reglas QA: `RULES.md`. Patrón de tiempo real: [ADR 0014](../../../docs/adr/0014-realtime-timestep-interpolacion.md).
- Dirección: Arcade jugoso, tema **V2 Escamas arcade** (D17), convergido
  con la preview V2 (`preview/`, ruta dev `/serpiente-preview`).
- Render (`components/Board.tsx`): Views nativos + Reanimated (ADR 0001).
  - **Cuerpo continuo (D19)**: segmento punto-medio por par contiguo +
    taper por rol (cabeza 1.12 / cuerpo 1.0 / cola 0.72); glow focalizado
    en comida y punto del especial.
  - **Movimiento interpolado (D20)**: el engine avanza a saltos discretos
    (D8); el renderer desliza cabeza+cola (y cada nodo hacia su upstream)
    en UI-thread con el progreso del acumulador (`getStepProgress`, D21).
    Congelado en pausa/hit-stop/muerte; reduced motion = saltos discretos.
  - **Costura del wrap (D22)**: render toroidal — nodos que cruzan la
    costura con gemela entrante (±tablero) y clip `overflow:hidden` solo en
    el contenido del tablero; midpoints torus (alias 0 o W, nunca el
    promedio de celdas opuestas). Cruce continuo, sin salto. Anillos,
    vignettes y popups quedan FUERA del clip (asoman del borde). Las gemelas
    de la costura van SIN `accessibilityLabel` (solo la base candea a11y; si
    no, strict violation en Playwright/RNTL).
  - **Ring del especial (D18)**: arco de depletion (dos mitades + rotación,
    `arcAngles` puro) en vez de texto; el a11y anuncia los segundos.
  - Ondulación `slither` 1800 ms, pulso de comida 800 ms, popup deriva 750 ms.
- Ticks fijos (D8/D21): `advance` consume `dtMs` en pasos y devuelve
  `leftoverMs`; el acumulador vive SOLO en el store (`tickAccumMs`) y es la
  única fuente de verdad del tiempo fraccionario.
- **Dificultad Fácil/Medio/Difícil (PLAN-ACCESIBILIDAD T2**, diseño en
  [ADR 0017](../../../docs/adr/0017-modos-por-juego-gate-home.md)**)**:
  tabla de velocidad por modo en `engine/rules.ts`
  (`DIFFICULTY_SPEEDS`: paso base, descenso por comida y piso; medio
  conserva los números originales). Fijada al crear el estado
  (`state.difficulty`); el cambio en Ajustes reinicia la partida activa con
  la nueva tabla (D5). Récord por clave del modo (`serpiente-facil`/
  `serpiente-dificil`, D1). Selector en Ajustes (desktop y móvil) con labels
  `serpiente-dificultad-<modo>`; `?difficulty=` por URL en E2E.
- Deuda diferida: validación nativa y baselines throttle ×4 — ver
  `docs/ROADMAP.md` (sección Serpiente).
