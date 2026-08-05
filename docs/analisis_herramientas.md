# Análisis de herramientas tecnológicas para una finca de cacao y plátano

**Finca:** zona de Shumiral (Camilo Ponce Enríquez, Azuay — estribación hacia la costa, Ecuador)
**Cultivos:** 1.000 plantas de cacao · 2.900 plantas de plátano
**Objetivo:** diseñar y construir herramientas digitales de gestión agrícola que además funcionen como proyectos de portafolio de desarrollador.
**Fecha:** agosto 2026

---

## 1. Contexto y supuestos de la finca

Para que cualquier herramienta sea útil, primero hay que modelar la finca con números. Estos son los supuestos de partida (todos ajustables en las herramientas):

| Parámetro | Valor asumido | Base |
|---|---|---|
| Densidad cacao (3×3 m) | ~1.111 plantas/ha → **1.000 plantas ≈ 0,9 ha** | práctica común CCN-51 |
| Densidad plátano (3×3 m) | ~1.111–1.600 plantas/ha → **2.900 plantas ≈ 1,8–2,6 ha** | barraganete costa |
| Superficie total estimada | **~2,7 a 3,5 ha** | suma |
| Jornal agrícola | **$18–20/día** (SBU 2026 = $482/mes) | mercado local |
| Precio cacao seco al productor | **$130–150/quintal** (volátil: tonelada entre ~$3.000 y $4.500 en 2026) | mercado |
| Precio plátano | **$7,75/caja** (precio mínimo oficial 2026); racimo local $3–6 | acuerdo ministerial |
| Rendimiento cacao en producción | 10–25 qq secos/ha/año según manejo | rango típico CCN-51 |
| Rendimiento plátano | ~1 racimo/planta/ciclo (ciclo 9–12 meses) | típico |

La lección de diseño más importante: **los precios y rendimientos cambian constantemente**, así que ninguna herramienta debe tener estos valores "quemados" en el código — deben ser parámetros editables. Eso es lo que diferencia una herramienta real de una demo.

## 2. Análisis de necesidades (modo agrícola)

### 2.1 Fertilización
Es el rubro técnico donde más se pierde plata por hacerlo "al ojo". Un plan de fertilización serio necesita: dosis por planta según edad y análisis de suelo, fraccionamiento (2–3 aplicaciones/año en cacao, 3–4 en plátano, sincronizadas con lluvia), y conversión de dosis agronómica (kg de N, P₂O₅, K₂O por ha) a **sacos de fertilizante comercial y costo en dólares**. Referencias útiles: manuales de cacao del [INIAP](https://repositorio.iniap.gob.ec/bitstream/41000/5833/1/MANUAL%20DEL%20CULTIVO%20DE%20CACAO%20SOSTENIBLE%20PARA%20LA%20AMAZONIA%20ECUATORIA%20N%C2%B0125.pdf), estudios de fraccionamiento en plátano de [Agrosavia](https://www.agrosavia.co/productos-y-servicios/oferta-tecnol%C3%B3gica/l%C3%ADnea-agr%C3%ADcola/frutales/recomendaciones-protocolos-y-metodolog%C3%ADas/404-recomendaciones-de-fraccionamiento-de-la-fertilizaci%C3%B3n-en-pl%C3%A1tano) y trabajos sobre [NPK en plátano establecido](https://www.researchgate.net/publication/323533775_Fertilizacion_del_platano_con_nitrogeno_fosforo_y_potasio_en_cultivo_establecido).

Dosis de referencia (a validar con análisis de suelo — cuesta ~$30–50 y es la mejor inversión tecnológica inicial):

- **Cacao en producción:** ~100–150 g/planta de mezcla completa (ej. 15-15-15 + muriato) por aplicación, 2–3 veces/año → 200–450 g/planta/año. Para 1.000 plantas: **~9–20 sacos de 50 kg/año**.
- **Plátano:** ~100 g urea + 50 g DAP + 100–150 g muriato de potasio por planta por aplicación, 3–4 veces/año. Para 2.900 plantas: **~35–60 sacos/año**. El potasio es el nutriente crítico en musáceas.

### 2.2 Costos y rentabilidad
El pequeño productor típico no sabe cuánto le cuesta producir un quintal de cacao o una caja de plátano. Sin ese número no puede negociar ni decidir si expandirse. Se necesita un registro simple de gastos por categoría (fertilizante, mano de obra, fitosanitarios, transporte, herramientas) **separado por cultivo y por lote**, y un cálculo automático de costo unitario vs. precio de venta. Con la caída del precio del cacao en 2026 (de picos de $10.000+ a ~$3.000–4.500/t según [El Universo](https://www.eluniverso.com/noticias/economia/cacao-precios-estabilizacion-sector-cacaotero-anecacao-ecuador-2026-nota/) y [Extra](https://www.extra.ec/noticia/economia/precio-cacao-cae-2026-tonelada-baja-4-500-preocupa-sector-exportador-ecuador-145525.html)), conocer el punto de equilibrio dejó de ser opcional.

### 2.3 Mano de obra
Las labores dominantes son: deschante/deshoje y deshije en plátano, poda y desmonilización en cacao, control de maleza, fertilización, cosecha y postcosecha (fermentación y secado del cacao). La mano de obra suele ser el 40–60% del costo total. Se necesita: registro de jornales por labor y por lote, tarifas por jornal o por contrato (ej. poda por planta), y un calendario de labores que evite que se acumulen tareas (una desmonilización atrasada = pérdida directa de mazorcas).

### 2.4 Sanidad
En la zona: **monilia y escoba de bruja** en cacao, **sigatoka negra y picudo** en plátano. Registrar incidencia por lote (aunque sea un conteo simple mensual) permite ver si el control está funcionando y justifica el gasto en fitosanitarios.

### 2.5 Expansión ×2
Duplicar a 2.000 cacao + 5.800 plátano requiere responder: ¿cuánta tierra? (~3 ha adicionales), ¿cuánto capital? (plantas, hoyado, siembra, fertilización de establecimiento, 2–3 años de mantenimiento del cacao antes de producir), ¿cómo se comporta el flujo de caja mientras el cacao nuevo no produce? El plátano nuevo produce en ~10–12 meses y puede financiar parcialmente el cacao — de hecho el sistema plátano-como-sombra-inicial-del-cacao es la estrategia clásica de la zona y la herramienta debe modelarla.

## 3. Herramientas propuestas (priorizadas)

Matriz de decisión — impacto en la finca vs. esfuerzo de desarrollo vs. valor de portafolio:

| # | Herramienta | Impacto finca | Esfuerzo | Valor portafolio | Prioridad |
|---|---|---|---|---|---|
| 1 | **Dashboard de gestión de finca** (web app) | Alto | Medio | Alto | ⭐ Construida en esta sesión |
| 2 | **Libro de control en Excel** (labores, costos, fertilización) | Alto | Bajo | Medio | ⭐ Construida en esta sesión |
| 3 | Calculadora de fertilización (dosis → sacos → $) | Alto | Bajo | Alto | Incluida en el dashboard |
| 4 | Simulador de expansión ×2 (flujo de caja 5 años) | Alto | Medio | Alto | Incluido en el dashboard |
| 5 | PWA offline de registro en campo (celular, sin señal) | Muy alto | Alto | Muy alto | Fase 2 |
| 6 | Alertas y calendario (recordatorios de labores por WhatsApp/notificación) | Medio | Medio | Medio | Fase 2 |
| 7 | Mapa de lotes (croquis GPS + rendimiento por lote) | Medio | Medio | Alto | Fase 3 |
| 8 | Predicción de cosecha / análisis de datos históricos | Medio | Alto | Muy alto | Fase 3 (necesita 1–2 años de datos) |
| 9 | IoT (humedad de suelo, pluviómetro conectado) | Bajo–medio | Muy alto | Alto | Opcional, solo como demo técnica |

**Justificación del orden.** La regla en agrotech para finca pequeña es: primero capturar datos, después analizarlos, al final automatizar. Sin registros de al menos una temporada, las herramientas "inteligentes" (predicción, IoT) no tienen materia prima y quedan como juguetes. Por eso las herramientas 1–4 (registro + cálculo) van primero: generan valor desde la primera semana y producen el histórico que alimenta las fases 2 y 3. Para el portafolio esto también cuenta una mejor historia: un sistema que evoluciona con datos reales vale más que nueve demos vacías.

### Herramienta 1 — Dashboard de gestión (prototipo construido)
Web app autocontenida (HTML/JS, sin backend) con cinco módulos: **resumen general** (indicadores de la finca), **plan de fertilización** (calculadora por cultivo: dosis/planta → kg totales → sacos → costo, con calendario de fraccionamiento), **costos** (registro por categoría y cultivo, costo por quintal/caja, punto de equilibrio), **mano de obra** (jornales por labor, costo mensual) y **simulador de expansión ×2** (inversión requerida, flujo de caja proyectado a 5 años con el cacao entrando a producción en el año 3). Todos los precios son editables. Arquitectura deliberadamente simple: un solo archivo, funciona sin internet una vez cargado, ideal para demostrar en el portafolio dominio de JS puro, diseño de UI y modelado de dominio.

### Herramienta 2 — Libro de control en Excel (construido)
Para el día a día real de la finca el Excel gana: cualquiera lo abre, funciona sin conexión y se imprime. Hojas: parámetros de la finca, registro de labores/jornales, registro de gastos, registro de cosecha, plan de fertilización y resumen automático con fórmulas. Es además la "base de datos" inicial: cuando exista la PWA (fase 2), estos mismos registros se migran.

### Fase 2 — PWA offline de campo
El salto técnico con más sentido: en la finca no hay buena señal, así que una Progressive Web App con almacenamiento local (IndexedDB) y sincronización cuando hay conexión es la arquitectura correcta — y es un proyecto de portafolio serio (service workers, sync, conflictos). Registra desde el celular: labor realizada, gasto, cosecha por lote, incidencia de plagas, con fotos.

### Fase 3 — Analítica
Con un año de datos: rendimiento por lote, costo real por quintal por temporada, correlación fertilización→rendimiento, y proyección de cosecha. Aquí entran Python/pandas o dashboards con series de tiempo — el material de portafolio de ciencia de datos.

## 4. Stack recomendado (perfil portafolio)

Fase 1: HTML + CSS + JavaScript puro (sin frameworks — demuestra fundamentos) y Excel con fórmulas avanzadas. Fase 2: PWA con IndexedDB + service worker; si se quiere backend, Supabase o Firebase (gratis a esta escala). Fase 3: Python (pandas, scikit-learn) sobre los CSV exportados. Todo el código en GitHub con README en español e inglés, capturas y datos de ejemplo — el repositorio es el portafolio.

## 5. Hoja de ruta sugerida

**Mes 1–2:** usar Excel a diario; validar el dashboard con precios reales de la zona; hacer análisis de suelo. **Mes 3–6:** desarrollar la PWA de campo con lo aprendido del Excel (qué campos sí se llenan y cuáles no). **Mes 7–12:** primera temporada completa de datos → módulo de analítica → decisión de expansión con números reales.

## 6. Fuentes

- [INIAP — Manual del cultivo de cacao sostenible](https://repositorio.iniap.gob.ec/bitstream/41000/5833/1/MANUAL%20DEL%20CULTIVO%20DE%20CACAO%20SOSTENIBLE%20PARA%20LA%20AMAZONIA%20ECUATORIA%20N%C2%B0125.pdf)
- [Agrosavia — Fraccionamiento de la fertilización en plátano](https://www.agrosavia.co/productos-y-servicios/oferta-tecnol%C3%B3gica/l%C3%ADnea-agr%C3%ADcola/frutales/recomendaciones-protocolos-y-metodolog%C3%ADas/404-recomendaciones-de-fraccionamiento-de-la-fertilizaci%C3%B3n-en-pl%C3%A1tano)
- [Fertilización del plátano con N, P y K en cultivo establecido](https://www.researchgate.net/publication/323533775_Fertilizacion_del_platano_con_nitrogeno_fosforo_y_potasio_en_cultivo_establecido)
- [El Universo — Precios del cacao 2026](https://www.eluniverso.com/noticias/economia/cacao-precios-estabilizacion-sector-cacaotero-anecacao-ecuador-2026-nota/)
- [Expreso — Precio del cacao por quintal](https://www.expreso.ec/economia-y-negocios/cacao-vuelve-superar-4-000-ecuador-pagara-151-quintal-miercoles-283434.html)
- [Primicias — Precio oficial del plátano 2026 ($7,75/caja)](https://www.primicias.ec/economia/precio-platano-ecuador-2026-acuerdo-ministerio-agricultura-111358/)
- [El Diario — Salario básico Ecuador 2026 ($482)](https://www.eldiario.ec/ecuador/salario-basico-ecuador-2026-31122025/)

> **Nota:** las dosis de fertilización son referenciales; deben ajustarse con un análisis de suelo y la asesoría de un técnico local (INIAP, MAG o casa comercial). Los precios de mercado son volátiles — por eso todas las herramientas los manejan como parámetros editables.
