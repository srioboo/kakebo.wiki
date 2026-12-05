# Frontend · Arquitectura

Stack: **SvelteKit 2 + Svelte 5 + Vite 6 + TailwindCSS 4 + Paraglide**
(i18n).

## Mapa de rutas

| Ruta | Contenido |
|---|---|
| `/` | Home SSR, balance general |
| `/expenses` | Gestión de gastos (tabla + formulario modal) |
| `/incomes` | Gestión de ingresos |
| `/diario` | Registro rápido por categorías |
| `/resumen` | Cierre de mes — ver [[Filtros-y-Resumen]] |
| `/ayuda` | Guía rápida y FAQ dentro de la app |

Shell global y navegación: `src/routes/+layout.svelte`, con componentes
`AppShell`/`AppBar`/`AppRail*` en `src/lib/components/layout/`.

## Flujo de datos

- Límite Frontend/API: `src/lib/api.ts`, usa
  `import.meta.env.VITE_API_BASE_URL` y llama a `/incomes` y `/expenses`.
- Carga SSR: `src/routes/+page.server.ts` → `src/lib/api.ts` → render en
  `+page.svelte`.
- `+page.svelte` consume `incomes?.data` y `expenses?.data` — esta forma
  debe mantenerse al tocar fetch/load/UI.
- Al añadir un endpoint nuevo: extender `src/lib/api.ts` y luego
  conectarlo en el `+page.server.ts` correspondiente. No se hace fetch
  directo desde los componentes de página.

## Filtro global de periodo

`src/lib/stores.ts` expone un store `selectedPeriod` (`{ year, month }`)
compartido por toda la app; el selector visible es
`YearMonthSelector` (`src/lib/components/filters/`), montado en el
layout. Ver [[Filtros-y-Resumen]] para el uso desde la UI.

## i18n (Paraglide)

- Config: `project.inlang/settings.json`,
  `sourceLanguageTag: "es"`, `languageTags: ["es", "en"]`.
- Hooks: `src/hooks.server.ts` (`i18n.handle()`),
  `src/hooks.ts` (`i18n.reroute()`).
- Mensajes fuente: `messages/es.json` y `messages/en.json`.
- `src/lib/paraglide/` es **generado y está en `.gitignore`** — nunca se
  edita a mano, se regenera con el toolchain de Vite/Paraglide.

## Convenciones

- Formato: tabs, comillas simples, sin comas finales (`.prettierrc`).
- `allowJs` + `checkJs` activados: los archivos `.js` también se
  type-checkean.

## Comandos

```bash
npm run dev         # servidor de desarrollo (puerto 5173)
npm run check       # TypeScript + Svelte type check
npm run lint         # Prettier + ESLint
npm run test:unit    # Vitest
npm run test:e2e     # Playwright (build + preview antes)
npm run build        # build de producción
```

> `src/routes/page.svelte.test.ts` comprueba el encabezado "Resumen
> mensual · {mes} {año}" con el periodo dinámico — si cambias el cálculo
> de `currentMonth` en `+page.svelte`, actualiza también este test. Ver
> [[Filtros-y-Resumen]].

Ver [[Contrato-API]] para la forma exacta de `Expense`/`Income` que
consume `api.ts`.
