
Este repositorio analiza el desempeño de cuatro tiendas de Alura en Latinoamérica a partir de datos abiertos en CSV. El objetivo es obtener indicadores rápidos de facturación, ventas por categoría, satisfacción de clientes y logística.



## Estructura del notebook

| Sección                           | Contenido                                                                    |
| --------------------------------- | ---------------------------------------------------------------------------- |
| 1. Importación de datos           | Lectura de cuatro archivos CSV con transacciones individuales.               |
| 2. Análisis de facturación        | Suma de ingresos por tienda y cálculo de un nuevo campo `Total_Facturación`. |
| 3. Ventas por categoría           | Agrupación (`groupby`) para ver ingresos por categoría de producto.          |
| 4. Calificación promedio          | Media simple de la columna `Calificación`.                                   |
| 5. Productos más / menos vendidos | Ranking de artículos según facturación acumulada.                            |
| 6. Envío promedio                 | Promedio de `Costo de envío` por tienda.                                     |
```

## Uso

1. Ejecuta `jupyter notebook` o `jupyter lab`.
2. Abre **`AluraStoreLatam.ipynb`**.
3. Ejecuta las celdas de arriba hacia abajo. Cada bloque imprime los indicadores calculados.

## Conjunto de datos

Los CSV provienen de URLs públicas de GitHub Raw (incluidas en la primera celda). Cada archivo contiene, entre otros, los siguientes campos:

* `Precio`
* `Cantidad de cuotas`
* `Categoría del Producto`
* `Calificación`
* `Costo de envío`

## Resultados destacados

* **Facturación total:** muestra el rendimiento global de cada tienda.
* **Top 5 categorías:** identifica las unidades de negocio más rentables.
* **Calificación promedio:** proxy de satisfacción del cliente.
* **Productos estrella y de baja rotación:** guía para decisiones de inventario.
* **Envío promedio:** indica posibles oportunidades de optimización logística.
