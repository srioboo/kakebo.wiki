# Filtros y Resumen

## Filtro global de periodo

En la cabecera de la aplicación hay un selector de **año y mes**
(componente `YearMonthSelector`) que aplica a toda la app: por defecto
muestra el mes actual, y al cambiarlo, todas las vistas (Gastos, Ingresos,
Resumen, General) recalculan sus datos para ese periodo. No hace falta
volver a filtrar en cada pantalla por separado.

## Vista Resumen

`/resumen` es el cierre de mes: compara plan contra realidad y ayuda a
preparar el siguiente ciclo. La cabecera incluye el periodo activo, p. ej.
**"Resumen mensual · Abril 2026"**, calculado a partir de `year`/`month`
del periodo seleccionado (si no vienen, cae al mes actual).

Muestra, para el periodo seleccionado:

- **Ingresos** totales
- **Gastos** totales
- **Ahorro** (ingresos − gastos)
- **Tasa de ahorro** (ahorro / ingresos, en %)

Además incluye dos bloques de reflexión pensados para el cierre kakebo:

- **Preguntas de cierre**: ¿en qué categoría se fue más dinero de lo
  previsto?, ¿qué gasto dio más valor real y cuál menos?, ¿qué pequeño
  ajuste hará más fácil ahorrar el mes que viene?
- **Plan de ajuste**: sugerencias como reducir gastos opcionales o
  automatizar el ahorro al inicio del mes en vez de al final.

## Cómo usarlo bien

1. Al final del mes, deja el filtro de periodo en el mes que quieres
   cerrar.
2. Abre **Resumen** y compara ahorro/tasa de ahorro con tu objetivo.
3. Responde a las preguntas de cierre y anota el ajuste para el mes
   siguiente.
4. Cambia el filtro al nuevo mes y empieza de nuevo con [[Uso-Diario]].
