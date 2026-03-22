# Dashboard de Ventas & Operaciones — Ysabel Mora Textil

Proyecto de Business Intelligence desarrollado en Power BI sobre datos simulados de una empresa textil y de lencería, con foco en el análisis integrado de ventas, producción e inventario desde una perspectiva de logística y operaciones.

El repositorio utiliza el formato de proyecto **`.pbip`**, lo que permite ver los cambios en medidas DAX y estructura del modelo directamente en el historial de commits.

> Desarrollado durante mi período en Ysabel Mora, utilizando para ello datos ficticios.

---

## Vista previa

![Dashboard Principal](screenshot.png)

![Modelo de datos](relaciones.png)

---

## Objetivo

Construir una herramienta operativa que permita al responsable de planificación supervisar el ciclo completo del producto y responder a tres preguntas clave:

1. **Ventas** — ¿Cómo evolucionan los ingresos por familia de producto y canal de distribución?
2. **Producción** — ¿Cuál es la eficiencia real de las líneas de fabricación frente a lo planificado?
3. **Inventario** — ¿Qué referencias están por debajo del stock mínimo y requieren reposición?

---

## Modelo de datos

Se ha implementado una arquitectura en estrella con las tablas de dimensiones en el centro, siguiendo las buenas prácticas de modelado en Power BI.

| Tabla | Tipo | Descripción |
|---|---|---|
| Ventas | Hechos | 200 registros con canal, cliente, familia y fecha |
| Produccion | Hechos | 120 órdenes de producción con eficiencia y estado |
| Inventario | Hechos | 20 referencias con stock actual, mínimo y máximo |
| dim_Familia | Dimensión | Valores únicos de familia de producto |
| dim_Fecha | Dimensión | Calendario 2024 con mes, trimestre y año |

Las tablas `dim_Familia` y `dim_Fecha` se crearon directamente en Power Query mediante consultas M, sin dependencias externas.

Relaciones activas (todas 1 a *):

- `dim_Familia` → `Ventas`, `Produccion`, `Inventario`
- `dim_Fecha` → `Ventas`, `Produccion`

---

## Medidas DAX

```dax
Ventas_Total = SUM(Ventas[Importe_Total])

Eficiencia_Media = AVERAGE(Produccion[Eficiencia_%])

Productos_Alerta =
COUNTROWS(
    FILTER(
        Inventario,
        Inventario[Alerta_Stock] = "ALERTA"
    )
)
```

---

## Visuales incluidos

- **4 tarjetas KPI** — Importe total, unidades vendidas, eficiencia media y referencias con stock bajo
- **Gráfico de barras apiladas** — Ventas mensuales por familia de producto
- **Gráfico de dona** — Distribución de ventas por canal (Amazon, Web, Tiendas propias, Zalando etc.)
- **Tabla con formato condicional** — Estado del stock por referencia con alerta visual de rotura

---

## Herramientas

- Power BI Desktop — modelado, visualización y publicación
- Power Query (M) — transformación de datos y creación de dimensiones
- DAX — medidas calculadas
- Git / GitHub — control de versiones con formato .pbip
- Excel — fuente de datos simulados

---

## Sobre este proyecto

Forma parte de mi transición hacia un perfil de data analyst especializado en logística y operaciones. El sector textil presenta retos analíticos específicos — estacionalidad marcada, gestión de referencias por familia y necesidad de cruzar datos de producción con ventas — que este dashboard aborda de forma práctica.
