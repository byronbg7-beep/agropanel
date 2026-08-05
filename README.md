# 🌱 AgroPanel — Sistema de gestión para finca de cacao y plátano

**Demo en vivo:** https://TU-USUARIO.github.io/agropanel/ *(reemplaza TU-USUARIO con tu usuario de GitHub)*

Dashboard de gestión agrícola para una finca real de **1.000 plantas de cacao y 2.900 de plátano** en Shumiral (Camilo Ponce Enríquez, Ecuador). Convierte decisiones que normalmente se toman "al ojo" — cuánto fertilizante comprar, cuánto cuesta producir un quintal, si conviene duplicar la finca — en cálculos con números reales del agro ecuatoriano.

![Vista general del dashboard](docs/capturas/resumen.png)

## ¿Qué hace?

| Módulo | Qué resuelve |
|---|---|
| **Resumen** | KPIs de la finca: superficie, ingreso, costo y margen anual por cultivo. Todos los parámetros (plantas, densidades, rendimientos, precios, jornal) son editables y recalculan todo en vivo. |
| **Fertilización** | Calculadora dosis/planta → kg totales → sacos de 50 kg → costo anual, por producto y cultivo, con calendario de fraccionamiento sincronizado con la época lluviosa de la costa. |
| **Costos** | Estructura de costos por categoría y **punto de equilibrio**: costo de producir un quintal de cacao seco o una caja de plátano vs. precio de venta. |
| **Mano de obra** | Jornales por labor (poda, desmonilización, deshoje, cosecha…) y su costo — típicamente el 40–60 % del costo total de una finca. |
| **Expansión ×2** | Simulador de duplicar la finca: inversión inicial, flujo de caja incremental a 5 años (el cacao entra a producción en el año 3; el plátano lo financia desde el año 1) y año de recuperación. |

## Detalles del dominio que el modelo respeta

- Conversión real de plátano: **1 racimo ≈ 45 dedos; 1 caja de 54 lb ≈ 70 dedos** (≈ 0,64 cajas por racimo), con precio por caja ($8; oficial 2026: $7,75).
- Precios de referencia 2026 del agro ecuatoriano: cacao ~$130–150/qq (volátil), jornal ≈ $20 (SBU $482/mes).
- El sistema plátano-como-sombra que financia el cacao joven, estrategia clásica de la zona.
- Ningún precio está "quemado" en el código: todo es parámetro editable.

## Stack técnico

- **HTML + CSS + JavaScript puro** — sin frameworks, sin dependencias, sin build.
- **Un solo archivo** (`index.html`): funciona offline una vez cargado; ideal para zonas rurales con mala señal.
- Gráficos **SVG generados a mano** con tooltips, modo claro/oscuro automático (`prefers-color-scheme`) y paleta validada para daltonismo.
- Estado en memoria con re-render reactivo (~sin librerías: el punto es demostrar fundamentos).

## Estructura del repositorio

```
├── index.html                  → el dashboard (GitHub Pages lo sirve como demo)
├── docs/
│   ├── analisis_herramientas.md → análisis completo: necesidades, matriz de priorización, roadmap
│   └── capturas/                → capturas de cada módulo
└── plantillas/
    └── Control_Finca_Shumiral.xlsx → libro de control diario (labores, gastos, cosecha, resumen automático)
```

## Capturas

| Fertilización | Expansión ×2 |
|---|---|
| ![Fertilización](docs/capturas/fertilizacion.png) | ![Expansión](docs/capturas/expansion.png) |

## Roadmap

1. **Fase 1 (este repo):** dashboard de cálculo + libro Excel de registro diario.
2. **Fase 2:** PWA offline-first (IndexedDB + service worker) para registrar labores, gastos y cosecha desde el celular en la finca, con sincronización al recuperar señal.
3. **Fase 3:** analítica sobre los datos históricos: rendimiento por lote, correlación fertilización→rendimiento, proyección de cosecha (Python/pandas).

El documento [docs/analisis_herramientas.md](docs/analisis_herramientas.md) contiene el análisis completo que justifica esta priorización.

---

## 🇬🇧 English summary

**AgroPanel** is a farm-management dashboard for a real cacao (1,000 trees) and plantain (2,900 plants) smallholding in coastal Ecuador. It models fertilization plans (dose/plant → 50 kg bags → dollars), cost structure and break-even per unit, labor tracking, and a 5-year cash-flow simulator for doubling the farm — with real 2026 Ecuadorian agricultural prices as editable defaults. Built in a single dependency-free HTML/CSS/JS file with hand-rolled SVG charts, automatic dark mode, and an offline-friendly architecture chosen deliberately for rural connectivity. Part of a three-phase roadmap: calculation tools → offline-first field PWA → data analytics on a season of real records.

## Autor

**Byron Bustamante** — productor agrícola y desarrollador, Shumiral, Ecuador.

## Licencia

MIT — úsalo, adáptalo a tu finca, y si te sirve, una estrella ⭐ ayuda.
