# Caja Clara — Etapa 6: Alertas y Visualización (Tareas 29, 30 y 31)

Este directorio reúne los entregables finales de la **Etapa 6** del proyecto, conectando la base relacional en Neon PostgreSQL con el backend Python/Django y el reporte ejecutivo en Power BI (`datos/Dashboard/CajaClara.pbip`).

---

## 1. Tarea 29 — Consulta y Vista SQL de Alertas de Cobro (`vw_alertas_cobro`)

- **Scripts:**
  - PostgreSQL / Neon: [alertas_cobro_postgresql.sql](./alertas_cobro_postgresql.sql)
  - SQLite 3 (local): [alertas_cobro_sqlite.sql](./alertas_cobro_sqlite.sql)
  - Validador y función Python reutilizable: [validar_alertas_etapa6.py](./validar_alertas_etapa6.py)

### Lógica implementada
Sobre las cuentas abiertas (`estado IN ('PENDIENTE', 'VENCIDA')` y `fecha_pago IS NULL`) al corte operativo del dataset (`2022-09-01`):
- `1_CRITICA_VENCIDA`: facturas con vencimiento anterior a la fecha de corte (`6` cuentas, `$7.570`).
- `2_ALTA_PROXIMA_7D`: facturas pendientes que vencen dentro de los próximos `7` días (`1` cuenta, `$3.083`).
- `3_MEDIA_PROXIMA_15D`: facturas pendientes que vencen entre `8` y `15` días (`1` cuenta, `$72`).
- Cada registro expone `dias_para_vencer`, `dias_atraso`, `requiere_notificacion` y `mensaje_sugerido` listo para recordatorios desde Python/Django.
- Para operación en vivo en producción, la **Sección B** de `alertas_cobro_postgresql.sql` y `obtener_alertas_cobro()` en `validar_alertas_etapa6.py` parametrizan la fecha de corte (`CURRENT_DATE`) y la ventana de anticipación (`dias_aviso`).

---

## 2. Tarea 30 — Vistas SQL Analíticas y Permisos en Neon

Las 7 vistas analíticas de Etapa 5 (`vw_margen_producto_categoria`, `vw_ventas_categoria_mes`, `vw_flujo_caja_mensual`, `vw_cuentas_por_cobrar_cliente`, `vw_indicador_morosidad`, `vw_ranking_productos`, `vw_sustentabilidad_negocio`) ya están creadas en Neon e importadas en `CajaClara.pbip`.

Si deseas habilitar también `vw_alertas_cobro` en Neon:
1. Abre **Neon SQL Editor** (conectado como `neondb_owner`).
2. Ejecuta el contenido de `alertas_cobro_postgresql.sql` (incluye `GRANT SELECT ON vw_alertas_cobro TO cajaclara_lectura_bi, cajaclara_app_rw;`).
3. En Power BI Desktop, haz clic en **Inicio -> Actualizar**.

---

## 3. Tarea 31 — Tablero Ejecutivo en Power BI (`datos/Dashboard/CajaClara.pbip`)

El proyecto [CajaClara.pbip](../../Dashboard/CajaClara.pbip) incluye:
- **Modelo semántico (`CajaClara.SemanticModel`):**
  - Relaciones de fecha entre `Calendario[Date]` y `venta[fecha]` (activa), `cuenta_por_cobrar[fecha_pago]` (inactiva) y `gastos_insumo[fecha]` (inactiva).
  - Ordenamiento de `Calendario[Mes]` por `Calendario[Mes Num]`, fechas cortas (`dd-MM-yyyy`), columna de urgencia `Tramo Cobranza` y formatos monetarios en CLP (`$#,##0`, sin decimales).
  - Medidas DAX centralizadas en `_Medidas` (ventas, márgenes, flujo de caja real, morosidad reactiva y ranking `Top 10 Deudores`).
- **Reporte de 4 páginas (`CajaClara.Report`, lienzo `1920x1080`):**
  1. **1. Resumen y Sustentabilidad**: 6 tarjetas KPI ejecutivas, barras horizontales de Ventas y Margen por categoría (`producto`), gráfico anual de Margen + Total Fiado vs. Gastos Insumo y tabla anual filtrada al período completo (`2010–2020`).
  2. **2. Flujo de Caja**: selector dinámico de gráficos (`Mostrar gráfico`) más segmentadores de `Año`, `Período de datos` y `Mes`, 5 tarjetas KPI de liquidez real, flujo neto con desglose automático a 12 meses al filtrar un año, curva estacional `Ene–Dic` y comparativa Contado vs. Fiado.
  3. **3. Ranking de Productos**: segmentadores de `Categoría`, `Clasificación` y `Alerta escala`, matriz de dispersión `Ventas vs. Margen` (excluyendo las 13 alertas de escala), resumen de cuadrantes y tabla detallada con `Margen` y `Margen %`.
  4. **4. Cobranza y Alertas**: filtros escalables de `Estado de cuenta` (`VENCIDA`/`PENDIENTE`), `Urgencia / Tramo de atraso` y `Buscar cliente deudor` (buscador de texto filtrado solo a deudores activos), 6 tarjetas KPI exactas al peso, tabla de 3 escenarios de morosidad, gráfico dinámico `Top 10 Deudores` y tablas operativas de facturas y prioridad de cobro.

### Cómo abrir y actualizar el tablero en Power BI Desktop
1. Abre `datos/Dashboard/CajaClara.pbip` en Power BI Desktop.
2. Haz clic en **Inicio -> Actualizar** si necesitas refrescar los datos desde Neon PostgreSQL (con el usuario de solo lectura `cajaclara_lectura_bi`) y verifica que las 4 páginas carguen sin errores.
3. Si quieres guardar una copia en formato binario `.pbix` para compartir, usa **Archivo -> Guardar como -> Caja Clara (.pbix)** (manteniendo siempre los `.pbix` fuera de repositorios públicos).
