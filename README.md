# tasty-games
Aplicación con múltiples juegos 2d simples (Web + Android) — Expo SDK 57 / Expo Router / TypeScript.

## Documentación

| Documento | Contenido |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Arquitectura: contrato de juego, registro, estado, persistencia dual, drag & drop, UI compartida, deploy |
| [`docs/adr/`](docs/adr/README.md) | Decisiones de diseño transversales (ADRs) |
| [`docs/UI-UX.md`](docs/UI-UX.md) | Reglas de animación, layout, haptics y verificación visual |
| [`docs/GOTCHAS.md`](docs/GOTCHAS.md) | Lecciones técnicas reproducibles, con índice de síntomas (RN, Reanimated, Jest, Playwright, Metro, audio) |
| [`docs/PRACTICAS-STACK.md`](docs/PRACTICAS-STACK.md) | Reglas preventivas oficiales de Reanimated / Worklets / Gesture Handler, contrastadas con nuestras versiones |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Trabajo pendiente (Fase E Android, deudas) |
| [`docs/PERFORMANCE-AUDIT.md`](docs/PERFORMANCE-AUDIT.md) | Auditoría de performance (análisis estático) |
| [`docs/PERFORMANCE-BASELINE.md`](docs/PERFORMANCE-BASELINE.md) | Baseline de performance web: comando, prerequisitos, métricas e interpretación |
| [`AGENTS.md`](AGENTS.md) | Convenciones del repo para agentes (procesos, comandos, verificación) |
| `src/games/<id>/README.md` | Documentación técnica de cada juego |
| `src/games/<id>/RULES.md` | Reglas implementadas de cada juego (QA) |

## Comandos

```bash
pnpm install          # setup (requiere pnpm; .npmrc fija node-linker=hoisted)
pnpm start            # dev server
pnpm web              # dev server web
pnpm test             # tests unitarios (jest)
pnpm typecheck        # tsc --noEmit
```

## Pruebas E2E (Playwright — web)

```bash
pnpm e2e:web        # headless (export + serve + tests, un solo comando)
pnpm e2e:headed     # con ventana de navegador visible
pnpm e2e:ui         # UI mode interactivo (timeline, steps, watch)
pnpm exec playwright test --debug   # inspector paso a paso
pnpm e2e:report     # abre el reporte HTML del último run
```

- Todos los comandos usan `scripts/e2e.mjs`: exporta el build web (output visible),
  sirve `dist/` en :4173, corre Playwright y limpia el servidor al salir.
  Si ya hay un servidor activo en :4173, lo reutiliza sin re-exportar.
- Filtros: `pnpm e2e:web -- -g "salir"` corre solo los tests que coinciden.
- **Registros de resultados**: el reporte HTML queda en `playwright-report/` y los
  artefactos de fallo (traza `retain-on-failure`, snapshots) en `test-results/`.
  Ambos están gitignored.
- **Baseline de performance** (protocolo separado, gated con `PERF_BASELINE=1`):
  ver [`docs/PERFORMANCE-BASELINE.md`](docs/PERFORMANCE-BASELINE.md).
