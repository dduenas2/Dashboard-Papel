# Dashboard Papel · Sacos Odempa

Dashboard de control de obsolescencia y consumo de papel (materia prima) para planta de sacos industriales **Smurfit Westrock · Centro O110**.

Aplicación web de un solo archivo (`dashboard.html`) que se ejecuta enteramente en el navegador. **Los datos nunca salen del equipo.**

## Características

- **7 pestañas** especializadas: Resumen, Obsolescencia, Stock, Consumo, ABC/XYZ, Comparativo entre snapshots y Plan de acción
- **Centro de alertas** automático con 6 tipos de detecciones
- **Drill-down** por material con bobinas, movimientos y mini-chart
- **Análisis de Salud del FIFO** (ratio edad-al-consumo vs edad-del-stock)
- **Configuración de umbrales** de aging configurable y persistido en `localStorage`
- **Tendencia y proyección** en consumo (media móvil + regresión lineal)
- **Filtros globales sticky** con multi-select y búsqueda
- **Exportación** a CSV y PDF A4 horizontal
- **Persistencia** de filtros, pestaña activa y configuración por usuario

## Cómo usarlo

1. Abre `dashboard.html` con un navegador moderno (Chrome / Edge / Firefox)
2. Arrastra el archivo `Reporte_papel_Obsoleto.xlsx` (exportado de SAP) a la zona de carga
3. *(Opcional)* Si lo abres con un servidor local en la misma carpeta, lo carga automáticamente:

   ```bash
   python -m http.server 8000
   # luego abre http://localhost:8000/dashboard.html
   ```

## Estructura esperada del Excel

Tres hojas:

| Hoja | Contenido |
|---|---|
| `Movimientos_Historico` | Movimientos SAP (hoy solo clase 261) |
| `Periodo actual` | Snapshot del inventario actual |
| `Periodo anterior` | Snapshot del inventario al cierre anterior |

Origen: transacciones `MB51` (movimientos) y `MB52` (stock) en SAP.

## Aging por defecto

| Estado | Rango (días) |
|---|---|
| Saludable | 0 – 180 |
| En Riesgo | 181 – 270 |
| Crítico | 271 – 360 |
| Obsoleto | ≥ 361 |

Configurable vía botón **Umbrales** en el header.

## Stack técnico

- HTML + CSS + JavaScript vanilla (single-file ~3.500 líneas)
- [ECharts 5.5.1](https://echarts.apache.org/) — gráficos
- [SheetJS 0.20.3](https://sheetjs.com/) — parser de Excel
- Sin backend · sin instalación · sin dependencias locales

## Privacidad

El archivo `Reporte_papel_Obsoleto.xlsx` con datos reales **NO se incluye en este repositorio** (excluido vía `.gitignore`). Cada usuario lo aporta localmente.
