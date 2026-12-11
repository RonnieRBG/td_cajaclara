# Guía de Visualizaciones del Dashboard — Caja Clara (`Power BI`)

Esta guía describe todas las páginas, filtros, tarjetas KPI, gráficos y tablas del reporte [CajaClara.pbip](CajaClara.pbip), pensado para que cualquier integrante del equipo o usuario de negocio pueda interpretarlo rápidamente.

> **Cómo usar este dashboard:**  
> - **Abrir:** abre [CajaClara.pbip](CajaClara.pbip) en Power BI Desktop *(al compartir esta carpeta por Google Drive, asegúrate de mantener juntas las subcarpetas `CajaClara.Report/` y `CajaClara.SemanticModel/`)*.  
> - **Actualizar datos:** haz clic en **Inicio → Actualizar** (requiere acceso de solo lectura `cajaclara_lectura_bi` a la base Neon PostgreSQL).  
> - **Moneda y período:** todos los montos están expresados en **pesos chilenos (`$`)**. El histórico completo de ventas y gastos cubre **`2010–2020`**; los años **`2021–2022`** contienen únicamente una muestra parcial de ventas frente a gastos completos (por eso existe el filtro **`Período de datos`**).
> - **Exportar imágenes en máxima calidad (sin pixelarse al hacer zoom):**
>   1. En Power BI Desktop, haz clic fuera de cualquier gráfico para que no aparezcan bordes ni íconos flotantes.
>   2. Ve a **`Archivo` → `Exportar` → `Exportar a PDF`**. Esto genera páginas **100% vectoriales** (nitidez infinita al hacer zoom y sin íconos de interfaz).
>   3. Si necesitas un solo gráfico para Word o PowerPoint, pasa el cursor sobre el visual → **`Copiar` → `Copiar objeto visual como imagen`**.

---

## Resumen de Páginas

| Página | Propósito principal | Fuente principal | Visuales |
| :--- | :--- | :--- | :---: |
| **1. Resumen y Sustentabilidad** | Rentabilidad global, margen por categoría y cobertura de gastos | Modelo tabular (`_Medidas`, `Calendario`, `producto`, `venta`) + `vw_sustentabilidad_negocio` | 12 |
| **2. Flujo de Caja** | Vista unificada anual, mensual y estacional del flujo de caja real vs. facturación | Modelo tabular (`Calendario`, `_Medidas`, `Selector Grafico`) | 14 |
| **3. Ranking de Productos** | Identificar productos *Estrella*, *Nicho rentable*, *Baja venta* y candidatos a reajuste | Vista SQL `vw_ranking_productos` | 7 |
| **4. Cobranza y Alertas** | Controlar morosidad, priorizar por urgencia, Top 10 deudores y gestión de cobranza escalable | `_Medidas`, `cuenta_por_cobrar` (`Tramo Cobranza`), `cliente`, `vw_indicador_morosidad`, `vw_cuentas_por_cobrar_cliente` | 14 |

---

## Página 1 — `1. Resumen y Sustentabilidad`

Responde: **¿Es rentable el negocio, qué categorías aportan más margen y cuánto capital queda inmovilizado en fiados?**

### Encabezado y Segmentadores
1. **Título (`Caja Clara — Resumen Ejecutivo y Sustentabilidad`)**: contextualiza las métricas (`ventas facturadas, margen bruto, gastos de insumo y exposición al fiado`).
2. **Segmentador `Período de datos`** (`Calendario[Cobertura]`):
   - **Preseleccionado por defecto en `2010–2020 (Datos completos)`** para evitar que la muestra parcial de `2021–2022` distorsione el margen o la utilidad neta.
   - Permite cambiar a `2021–2022 (Muestra parcial)` o seleccionar ambos para inspeccionar el total histórico.
3. **Segmentador `Tipo de compra`** (`venta[tipo_compra]`): filtra entre ventas en tienda (`Física`) y canal digital (`En Línea`).

### Tarjetas KPI (Fila superior)
4. **`Ventas Facturadas`**: suma total vendida (`cantidad × precio_venta`) bajo los filtros seleccionados.
5. **`Margen Bruto`**: ganancia directa sobre ventas (`Ventas Facturadas − Costo Ventas`).
6. **`Margen %`**: porcentaje de rentabilidad bruta sobre las ventas (`Margen Bruto / Ventas Facturadas`).
7. **`Gastos Insumo`**: egresos operativos de reposición e insumos (`SUM(gastos_insumo[monto])` filtrados por fecha mediante relación activa temporal `USERELATIONSHIP`).
8. **`Utilidad Neta Operativa`**: resultado operativo real después de gastos (`Margen Bruto − Gastos Insumo`).
9. **`Ratio Cobertura Gastos`**: cuántas veces el margen bruto cubre los gastos de insumos (`Margen Bruto / Gastos Insumo`). Valores mayores a `1,00` indican operación superavitaria.

### Gráficos y Tablas
10. **Barras horizontales — `Ventas Facturadas y Margen Bruto por Categoría`**:
    - Eje Y: `producto[categoria]` | Barras: `Ventas Facturadas` y `Margen Bruto`, ordenadas de mayor a menor venta.
    - *Cómo leerlo:* permite detectar categorías de alto volumen vs. categorías de mayor utilidad real (por ejemplo, comparar `Abarrotes` en facturación frente a `Belleza y maquillaje` en margen). Al hacer clic en una barra, filtra las tarjetas KPI.
11. **Gráfico de columnas agrupadas — `Sustentabilidad Anual (2010–2020): Margen y Fiado vs. Gastos Insumo`**:
    - Eje X: `Calendario[Año]` | Columnas: `Margen Bruto`, `Total Fiado Emitido` y `Gastos Insumo`.
    - **Filtro propio del visual:** siempre muestra `2010–2020 (Datos completos)` para mantener la comparabilidad anual limpia.
    - *Cómo leerlo:* muestra si el margen supera cómodamente los gastos fijos cada año y qué proporción de ese margen quedó otorgada como venta fiada.
12. **Tabla — `Indicadores Anuales de Sustentabilidad (2010–2020)`**:
    - Columnas: `Año`, `Ventas`, `Margen Bruto`, `Gastos Insumo`, `Utilidad Neta`, `Cobertura Gastos (x)` y `Fiado / Margen %`, ordenada del año más reciente al más antiguo (`2020` → `2010`).
    - **Filtro propio del visual:** `cobertura = 'completa'` (`2010–2020`), garantizando coherencia directa con las tarjetas KPI superiores sin el ruido visual de la muestra parcial `2021–2022`.

---

## Página 2 — `2. Flujo de Caja`

Responde: **¿Cuánto dinero entró realmente a caja por año y por mes (contado + cobros de fiados según su `fecha_pago`) vs. lo que salió en insumos, y cuál es el patrón estacional?**

### Encabezado y Segmentadores (Listas Desplegables)
1. **Título (`Caja Clara — Flujo de Caja`)**: resume la vista anual, mensual y estacional (`Ene–Dic`) de los ingresos efectivamente cobrados frente a los gastos de insumos.
2. **Segmentador `Mostrar gráfico`** (`'Selector Grafico'[Vista]`): lista desplegable con selección múltiple directa (sin necesidad de `Ctrl`) y opción nativa `Seleccionar todo` que redimensiona automáticamente los paneles en pantalla (`1 gráfico = 100% pantalla completa`, `2 gráficos = 50% mitad izquierda y 50% mitad derecha`, `3 gráficos o sin selección = 2 arriba y 1 abajo a ancho completo`).
3. **Segmentador `Año`** (`Calendario[Año]`): filtra uno o varios años específicos. Al seleccionar un único año, los gráficos anuales hacen *auto-drilldown* automático a los 12 meses (`Ene–Dic`) de ese año para nunca quedarse con una sola barra ni duplicar el promedio histórico.
4. **Segmentador `Período de datos`** (`Calendario[Cobertura]`): preseleccionado en `2010–2020 (Datos completos)` para evitar que la muestra parcial `2021–2022` distorsione los promedios.
5. **Segmentador `Mes`** (`Calendario[Mes]`): ordenado cronológicamente de enero a diciembre (`Mes Num`).

### Tarjetas KPI (Fila superior)
6. **`Ingresos Efectivamente Cobrados`**: suma real de caja percibida (`Ingresos Contado + Cobros Fiado Recibidos`).
7. **`Ingresos Contado`**: ventas emitidas sin crédito (`venta[por_cobrar] = FALSE`).
8. **`Cobros Fiado Recibidos`**: cuotas/facturas pagadas (`cuenta_por_cobrar[estado] = "PAGADA"`) asignadas al mes en que se pagaron (`USERELATIONSHIP` sobre `fecha_pago`).
9. **`Gastos Insumo`**: egresos del período seleccionado.
10. **`Flujo de Caja Neto`**: saldo líquido real del período (`Ingresos Efectivamente Cobrados − Gastos Insumo`).

### Gráficos Inteligentes (Adaptativos al Filtro y Redimensionables)
11. **`Flujo de Caja Neto (Anual / Mensual)`**:
    - Con múltiples años seleccionados muestra la evolución anual (`2010–2020`); al filtrar un año específico (ej. `2018`), desglosa automáticamente los 12 meses (`ene–dic`) de ese año (`Flujo de Caja Neto Mensual — Año 2018`).
12. **`Flujo Promedio Histórico (Ene–Dic)`**:
    - Muestra siempre la curva estacional histórica de los años completos (`2010–2020`, de `ene` a `dic`), sirviendo como *benchmark* estructural frente al año o mes filtrado sin duplicar jamás al Gráfico 1.
13. **`Ventas: Contado vs. Fiado (Anual / Mensual)`**:
    - Con múltiples años seleccionados compara `Ventas Contado` vs. `Total Fiado Emitido` por año; al filtrar un año específico, desglosa automáticamente las barras apiladas en los 12 meses (`ene–dic`) de ese año.

---

## Página 3 — `3. Ranking de Productos`

Responde: **¿Qué productos impulsan la ganancia (*Estrella*), cuáles conviene revisar en precio o catálogo (*Baja venta* / *Alto volumen / Bajo margen*)?**  
*(Basada en `vw_ranking_productos` para el período completo `2010–2020`.)*

### Encabezado y Segmentadores
1. **Título (`Caja Clara — Ranking y Matriz de Productos`)**: resume la segmentación por cuadrantes sobre la mediana de ventas y mediana de margen (`Datos completos 2010–2020`).
2. **Segmentador `Categoría`** (`vw_ranking_productos[categoria]`): filtra un rubro específico (ej. `Abarrotes`, `Belleza y maquillaje`).
3. **Segmentador `Clasificación`** (`vw_ranking_productos[clasificacion_desempeno]`): selecciona uno de los 4 cuadrantes (*Estrella*, *Alto volumen / Bajo margen*, *Nicho rentable*, *Baja venta*).
4. **Segmentador `Alerta escala`** (`vw_ranking_productos[alerta_escala_etapa2]`): permite aislar los `13` SKU con artefacto de escala histórico de Etapa 2 (`TRUE`) frente al catálogo limpio (`FALSE`).

### Gráficos y Tablas
5. **Gráfico de dispersión — `Matriz Ventas vs. Margen por Producto (excluye alertas de escala)`**:
    - Eje X: `ventas` | Eje Y: `margen` | Color (`Series`): `clasificacion_desempeno` | Tamaño de burbuja: `unidades_vendidas`.
    - **Filtro propio del visual:** excluye `alerta_escala_etapa2 = TRUE` para que saltos puntuales de escala no distorsionen el gráfico.
    - *Cómo leerlo:* arriba a la derecha se concentran los productos **Estrella** (alta venta y alto margen); arriba a la izquierda los **Nicho rentable**; abajo a la derecha los **Alto volumen / Bajo margen** (candidatos a ajuste de precio/costo).
6. **Tabla resumen — `Resumen de Cuadrantes de Desempeño`**:
    - Columnas: `clasificacion_desempeno`, `unidades_vendidas`, `ventas` y `margen`, ordenada de mayor a menor margen total.
    - *Cómo leerlo:* cuantifica cuánto volumen y ganancia concentra cada cuadrante; al seleccionar una fila filtra la dispersión y la tabla de detalle.
7. **Tabla detalle — `Ranking Detallado de Productos (Estrellas y Reajuste)`**:
    - Columnas: `#` (`rank_ventas`), `Producto`, `Categoría`, `Cuadrante`, `Unidades`, `Ventas`, `Margen` y `Margen %`, ordenada por ranking de ventas ascendente (`1, 2, 3...`).
    - *Cómo leerlo:* muestra todas las métricas de rentabilidad sin desplazamiento horizontal y permite combinarla con los segmentadores de `Clasificación` y `Alerta escala` para revisar el Top Estrella o productos a depurar.

---

## Página 4 — `4. Cobranza y Alertas`

Responde: **¿Cuánta plata está en la calle, qué porcentaje está vencido y a qué clientes hay que cobrar primero?**  
*(Evaluada al corte operativo del dataset: `2022-09-01`.)*

### Encabezado, Filtros Escalables y Tarjetas KPI
1. **Título (`Caja Clara — Cobranza, Morosidad y Alertas Operativas`)**.
2. **Segmentador `Estado de cuenta`** (`cuenta_por_cobrar[estado]`): filtrado exclusivamente a **`VENCIDA`** y **`PENDIENTE`** (excluye `PAGADA` para no ensuciar la gestión de cartera activa).
3. **Segmentador `Urgencia / Tramo de atraso`** (`cuenta_por_cobrar[Tramo Cobranza]`): agrupa automáticamente la cartera activa en 5 niveles de prioridad (`1. Crítica (> 90 días)`, `2. Alta (31–90 días)`, `3. Reciente (1–30 días)`, `4. Por vencer (≤ 7 días)` y `5. Vigente (> 7 días)`), permitiendo reducir listas de cientos de deudores a los casos urgentes en un solo clic.
4. **Segmentador `Buscar cliente deudor`** (`cliente[nombre]`):
   - **Solo deudores activos:** filtrado por `_Medidas[Cuentas Abiertas] > 0`, ocultando automáticamente a los clientes al día y actualizándose en cascada según el `Estado` y `Tramo` seleccionados.
   - **Buscador de texto integrado:** al desplegar la lista aparece una barra de búsqueda para escribir parte del nombre o apellido y encontrar coincidencias al instante.
5. **`Morosidad Activa %`**: porcentaje de la deuda abierta que ya superó su fecha de vencimiento (`Cartera Vencida Actual / Cartera Abierta Actual`, reactivo a los filtros superiores).
6. **`Cartera Abierta Actual`**: monto total exacto en pesos pendiente de pago (`estado IN {"PENDIENTE", "VENCIDA"}`, sin redondeo en miles).
7. **`Cartera Vencida Actual`**: monto total exacto ya vencido (`estado = "VENCIDA"`).
8. **`Cartera Por Vencer`**: monto exacto aún dentro de plazo (`estado = "PENDIENTE"`).
9. **`Cuentas Abiertas`**: número total de facturas por cobrar (`PENDIENTE` + `VENCIDA`).
10. **`Cuentas Vencidas`**: número de facturas vencidas que requieren gestión urgente.

### Gráficos y Tablas Operativas
11. **Tabla — `Escenarios de Morosidad`**:
    - Muestra los 3 escenarios históricos de evaluación (`Corte Final Dataset (2022-09-01)`, `Cierre Cobertura Completa (2020-12-31)` e `Histórico Pagos con Atraso (2010–2022)`).
    - *Cómo leerlo:* permite contextualizar la foto actual del corte frente al comportamiento histórico normal del negocio.
12. **Barras horizontales — `Top 10 Deudores — Deuda Total vs. Vencida`**:
    - Eje Y: `cliente[nombre]` | Barras: `Deuda Total (Top 10)` vs. `Deuda Vencida (Top 10)`, ordenadas de mayor a menor deuda abierta.
    - **Diseño escalable (Top 10 dinámico en DAX):** incluso si el negocio crece a cientos o miles de deudores, el gráfico jamás se satura ni se encoge; muestra siempre los **10 mayores montos** del segmento filtrado (o al cliente específico buscado en `Buscar cliente deudor`). Al hacer clic en una barra, filtra las tarjetas y tablas inferiores.
13. **Tabla — `Facturas en Alerta de Cobro (Vencidas y Pendientes)`**:
    - Columnas: `Factura`, `Cliente`, `Contacto`, `Vencimiento` (formato corto `dd-MM-yyyy`), `Estado` y `Monto`, ordenada ascendente por fecha de vencimiento (las más antiguas primero).
    - **Filtro propio del visual:** `estado IN {'VENCIDA', 'PENDIENTE'}`.
    - *Cómo leerlo:* es la lista directa de cobranza factura por factura con el teléfono del cliente listo para llamar o escribir.
14. **Tabla — `Prioridad de Cobranza por Cliente`**:
    - Columnas: `Cliente`, `Contacto`, `Abiertas`, `Vencidas`, `Deuda Total`, `Deuda Vencida`, `Próx. Cobro` (`dd-MM-yyyy`) y `Días Atraso`, ordenada de mayor a menor atraso.
    - **Sincronizada en cascada:** filtrada por `cuentas_abiertas > 0` y `_Medidas[Cuentas Abiertas] > 0` para reflejar en tiempo real los filtros de `Estado`, `Urgencia / Tramo` y `Buscar cliente deudor` (con desplazamiento vertical nativo para escalar a cientos de registros sin perder legibilidad).

---

## Resumen de Medidas DAX (`_Medidas`)

Además de los KPIs visibles en las tarjetas, la tabla [_Medidas.tmdl](CajaClara.SemanticModel/definition/tables/_Medidas.tmdl) reúne las medidas DAX reutilizables del proyecto (formateadas en pesos chilenos sin decimales `$#,##0`, conteos `#,##0`, porcentajes `0.0%` o ratios `0.00`), entre ellas `Costo Ventas`, `Unidades Vendidas`, `Facturas Emitidas`, `Cuentas Por Vencer`, `Clientes Con Deuda`, `Ratio Fiado sobre Margen %` y las medidas dinámicas de `Top 10 Deudores`.
