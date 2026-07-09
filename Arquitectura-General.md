# Arquitectura General

Kakebo es un **monorepo sin build único**: cada subproyecto se gestiona
por separado (`cd` a la carpeta correspondiente antes de ejecutar
comandos).

```
kakebo/
├── kakebo-backend/   Spring Boot 4 (Java 21) — API REST
├── kakebo-front/     SvelteKit 2 + Svelte 5 — UI de la app
└── kakebo-admin/     Panel de administración, proyecto aparte
```

## Subproyectos activos

- **`kakebo-backend/`** — expone `/expenses` y `/incomes` (arquitectura
  hexagonal). Ver [[Backend-Arquitectura]].
- **`kakebo-front/`** — SSR con SvelteKit, consume la API del backend vía
  `src/lib/api.ts`. Ver [[Frontend-Arquitectura]].

## Fuera de alcance

`kakebo-admin/` es un proyecto de panel de administración mantenido por
separado; los cambios que lo afecten deben coordinarse y documentarse
explícitamente si tocan más de un subproyecto.

## Límites y notas

- Los archivos generados (p. ej. `kakebo-front/src/lib/paraglide/`) son
  de solo lectura; se regeneran con el toolchain, nunca se editan a mano.
- El contrato entre backend y frontend es único y vive en el repo (no en
  la wiki): [[Contrato-API]].

## Flujo típico de desarrollo

```
Frontend (5173) ──HTTP──> Backend (9090) ──JPA──> H2 (dev) / PostgreSQL (prod)
```

Arranque conjunto con `./dev.sh start` (o `dev.bat start` en Windows) —
ver [[Primeros-Pasos]].
