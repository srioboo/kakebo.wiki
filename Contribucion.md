# Contribución

## Flujo de ramas y Pull Requests

1. Crea una rama desde `main`: `git checkout -b feature/tu-feature`
   (patrones aceptados: `feature/*`, `bugfix/*`, `docs/*`).
2. Implementa el cambio.
3. Ejecuta los tests del subproyecto que tocaste:
   - Backend: `./mvnw test` (o `make test`)
   - Frontend: `npm run test` (unit + e2e)
4. Haz commit con un mensaje claro (ver convención abajo).
5. Push y abre un Pull Request contra `main`.

## Commits: Conventional Commits

El formato está forzado por **commitlint + Husky** (pre-commit hook), así
que un commit que no siga el formato falla localmente antes de llegar al
repo. Estructura:

```
tipo(alcance opcional): descripción en imperativo

feat: add global period filter
fix: error with expenses
docs: update wiki links
```

Tipos habituales: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.

## Antes de abrir el PR

- Backend: `make test` y `make lint` en verde — ver [[Backend-Testing]] y
  [[Backend-Calidad-SonarQube]].
- Frontend: `npm run check`, `npm run lint`, `npm run test:unit` — ver
  [[Frontend-Arquitectura]].
- Si el cambio afecta la forma de `Expense`/`Income` o las rutas de la
  API, actualiza `docs/api-contract.md` en el mismo PR (ver
  [[Contrato-API]]) y coordina el cambio en `kakebo-front/src/lib/api.ts`.
- Si el cambio afecta cómo se usa la app, actualiza esta wiki
  ([[Uso-Diario]], [[Filtros-y-Resumen]] o la página técnica
  correspondiente) en un commit `docs:` aparte.

## Convenciones de código

- **Java**: inyección por constructor, Lombok `@Data` en entidades.
- **TypeScript/JS**: tabs, comillas simples, sin comas finales; `allowJs`
  + `checkJs` activados, así que los `.js` también se type-checkean.

Ver [[Arquitectura-General]] para la estructura completa del repo.
