# Backend · Calidad de Código y SonarQube

El proyecto usa **SonarQube + JaCoCo** como plataforma unificada de
análisis de calidad (bugs, vulnerabilidades, code smells, cobertura),
sustituyendo la combinación previa de Checkstyle + PMD.

## Opción rápida: análisis local sin servidor

Ideal para revisar calidad antes de cada commit/push, no requiere Docker:

```bash
make lint
open target/site/jacoco/index.html   # macOS; xdg-open en Linux, start en Windows
```

## Opción completa: dashboard con SonarQube en Docker

```bash
./scripts/sonar-helper.sh install    # una sola vez
./scripts/sonar-helper.sh token      # genera token (admin/admin en localhost:9000)

export SONAR_LOGIN=<tu-token>
make sonar

open http://localhost:9000
```

El dashboard en `http://localhost:9000` muestra bugs, vulnerabilidades,
code smells, cobertura por archivo e historial de tendencias.

## Comandos disponibles

```bash
make lint         # análisis + cobertura, sin servidor (rápido)
make coverage      # solo reporte JaCoCo
make sonar         # análisis completo con servidor Docker
make sonar-local   # análisis SonarQube sin servidor
```

## Objetivos de calidad recomendados

| Métrica | Objetivo |
|---|---|
| Cobertura de código | ≥ 80% |
| Bugs críticos | 0 |
| Vulnerabilidades | 0 |
| Code smells | < 10 |
| Complejidad ciclomática | < 10 por método |

## Configuración relevante

- `sonar-project.properties` — `sonar.sources=src/main`,
  `sonar.tests=src/test`, reporte JaCoCo en
  `target/site/jacoco/jacoco.xml`.
- `pom.xml` — plugins `sonar-maven-plugin` y `jacoco-maven-plugin`.

## Problemas comunes

| Error | Solución |
|---|---|
| SonarQube no responde | `./scripts/sonar-helper.sh status`, si hace falta `./scripts/sonar-helper.sh install` |
| Token inválido | Regenerar con `./scripts/sonar-helper.sh token` |
| Puerto 9000 en uso | `lsof -i :9000` → `kill -9 <PID>` |
| Docker no disponible | Usa `make lint` (funciona sin servidor) |

Ver [[Backend-Testing]] para el resto del checklist previo a un PR.
