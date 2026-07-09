# Kakebo — Wiki del proyecto

**Kakebo** (家計簿) es una aplicación web de finanzas personales basada en el
método japonés del mismo nombre: anotar cada ingreso y gasto para tomar
conciencia del dinero y ahorrar de forma constante.

Esta wiki es la fuente única de documentación narrativa del proyecto. El
repositorio (`README.md`, `CLAUDE.md`, `AGENTS.md`) mantiene solo lo
imprescindible para arrancar y enlaza aquí para todo lo demás.

## 📘 Guía de Usuario

Para quien usa la aplicación día a día.

- [[Primeros-Pasos]] — instalar y arrancar el proyecto
- [[Uso-Diario]] — registrar gastos e ingresos, filosofía Kakebo
- [[Filtros-y-Resumen]] — filtro global de periodo y cierre de mes
- [[Preguntas-Frecuentes]]

## 🛠️ Documentación Técnica

Para quien desarrolla o mantiene el código.

- [[Arquitectura-General]] — visión del monorepo y sus 3 subproyectos
- [[Backend-Arquitectura]] — hexagonal, entidades, patrones Spring
- [[Backend-Entornos-Configuracion]] — perfiles `dev`/`prod`, H2, PostgreSQL, Flyway
- [[Backend-Testing]] — patrones de test y errores comunes
- [[Backend-Calidad-SonarQube]] — análisis estático y cobertura
- [[Backend-Diagramas]] — referencia visual de arquitectura y flujos
- [[Frontend-Arquitectura]] — rutas, flujo de datos, i18n
- [[Contrato-API]] — endpoints backend/frontend
- [[Contribucion]] — commits, ramas y Pull Requests

## Enlaces rápidos

- Swagger UI (con el backend en marcha): http://localhost:9090/swagger-ui.html
- Contrato de API canónico (en el repo): [`docs/api-contract.md`](https://github.com/srioboo/kakebo/blob/main/docs/api-contract.md)
- Repositorio: https://github.com/srioboo/kakebo
