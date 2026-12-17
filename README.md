<p align="center">
  <img src="./assets/banner.png" width="100%" alt="Data Analyst · Business Intelligence · Control de Gestión">
</p>

<h1 align="center">Jesús Alonso</h1>

<h3 align="center">Data Analyst · Business Intelligence · Control de Gestión</h3>

<p align="center">
  De más de 9 años en control de gestión y finanzas a convertir datos en decisiones,<br>
  con herramientas de análisis, modelado y automatización.
</p>

<p align="center">
  <a href="https://jesusalonsomorales.github.io/">
    <img src="https://img.shields.io/badge/Ver_portfolio_interactivo-B89B5E?style=for-the-badge" alt="Ver portfolio interactivo">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-141414?style=flat-square&logo=powerbi&logoColor=B89B5E" alt="Power BI">
  <img src="https://img.shields.io/badge/SQL-141414?style=flat-square&logo=postgresql&logoColor=B89B5E" alt="SQL">
  <img src="https://img.shields.io/badge/Python-141414?style=flat-square&logo=python&logoColor=B89B5E" alt="Python">
  <img src="https://img.shields.io/badge/Power%20Query-141414?style=flat-square&logo=microsoftexcel&logoColor=B89B5E" alt="Power Query">
  <img src="https://img.shields.io/badge/Power%20Automate-141414?style=flat-square&logo=microsoftpowerautomate&logoColor=B89B5E" alt="Power Automate">
</p>

<p align="center">
  chus_alonsomorales@hotmail.com ·
  <a href="https://www.linkedin.com/in/jes%C3%BAs-manuel-alonso-morales-064b7a15a">LinkedIn</a> ·
  <a href="https://jesusalonsomorales.github.io/">Portfolio</a>
</p>

---

## Sobre mí

Vengo del control de gestión y las finanzas: más de nueve años transformando
información financiera y operativa en presupuestos, KPIs, reporting a dirección
y cuadros de mando. He hecho seguimiento de planes operativos de hasta **100 M€**
en **Repsol** y en proyectos para **Red Eléctrica de España**.

Ahora llevo esa visión de negocio al dato: modelado, automatización y
programación para que la información llegue lista a quien decide. Acabo de
terminar el **Máster en Data Analytics** (Escuela PontIA, 2026) con un proyecto
final de benchmarking de precios de Mercadona.

## Qué aporto

- Lectura de negocio: sé qué pregunta hay detrás de cada informe.
- Análisis de desviaciones, tendencias y KPIs sobre datos financieros y operativos.
- Modelado de datos y automatización de procesos de reporting.
- Traducción de un requisito ambiguo a un modelo que se sostiene en el tiempo.

## Stack

**Uso habitual:** Power BI · SQL · Python · Excel avanzado · Power Query · Power Pivot · DAX · Power Automate

**También he trabajado con:** n8n · PostgreSQL · Docker · Tableau · SAP · Oracle Primavera P6 · Salesforce · TypeScript (visuales de Power BI) · web scraping · fundamentos de estadística y machine learning

## Proyectos

### [Proyecto Júpiter — Mercadona frente a Carrefour, Dia y Consum](https://github.com/JesusAlonsoMorales/proyecto-jupiter-mercadona) · *proyecto final de máster · 10/10*

Benchmarking de **precio, surtido y marca propia** de Mercadona frente a
Carrefour, Dia y Consum (histórico 2021-22 y datos propios de 2026), en equipo
de 4: 59.896 productos y 70.285 precios para responder a 9 preguntas de negocio.

**Mi parte:** lideré el web scraping de Carrefour, la limpieza (7.248 precios y
unidades corregidos) y la categorización común entre cadenas —una cascada de
reglas con un clasificador **Naive Bayes** y umbrales validados, con un 96–100 %
de acierto en una muestra revisada a mano—, las medidas DAX (comprobadas contra
Python) y la app «Haz tu compra», un **visual propio de Power BI en TypeScript**.

Conclusión: el precio no explica la fuga de clientes. Mercadona es la más barata
en 18 de 20 comparaciones de categoría (índice 2026: Dia 124, Consum 145,
Carrefour 169, con Mercadona = 100); el riesgo está en la marca blanca de Dia y
Consum y en un surtido más corto.

**Valoración:** calificación final de **10/10**. El tribunal de PontIA lo definió
como un «proyecto de sobresaliente, riguroso, bien integrado y con gran valor
técnico».

Las medidas DAX se pueden consultar en el modelo de Power BI, dentro de la
carpeta `PowerBI/` del repositorio.

[Informe ejecutivo](https://github.com/JesusAlonsoMorales/proyecto-jupiter-mercadona/blob/main/docs/Informe_ejecutivo_Mercadona.pdf) ·
[Memoria técnica](https://github.com/JesusAlonsoMorales/proyecto-jupiter-mercadona/blob/main/docs/Memoria_Proyecto_Jupiter.pdf)

`Python (pandas)` · `Web scraping` · `Naive Bayes` · `Power BI` · `DAX` · `TypeScript`

### [Agente de IA y automatizaciones en n8n](https://github.com/JesusAlonsoMorales/agente-ia-powerbi-precios) · *ampliación propia del Proyecto Júpiter*

Un agente con el que se **conversa con el modelo de precios** y que avisa cuando
algo cambia:

- **Informe automático:** cuando entran datos nuevos, recalcula las medidas en SQL,
  las valida y envía un PDF ejecutivo por correo.
- **Agente en Telegram:** responde preguntas en lenguaje natural con consultas SQL
  de solo lectura.
- **Alertas:** avisan cuando el índice de precios de una cadena o categoría varía un
  10 % o más.

`n8n` · `Claude` · `PostgreSQL` · `Docker` · `Telegram`

### [Modelo de partes de trabajo — coste de nómina e ingresos](https://github.com/JesusAlonsoMorales/Automatizacion-partes-de-trabajo)

Automatiza el cálculo de coste de nómina e importe a facturar a partir de los
partes de horas de una plantilla de campo: formulario → SharePoint → Power
Automate → Excel (Power Query + Power Pivot + DAX).

Lo interesante no es solo el pipeline: el modelo usa una **doble clave**
(`Key_nomina` / `Key_variable`) para que reclasificar cómo se factura un parte
a un cliente **no altere el histórico de coste de personal** ya cerrado.

**[Panel de resultados en vivo](https://jesusalonsomorales.github.io/Automatizacion-partes-de-trabajo/)** (GitHub Pages, sin Excel)

`Power Query (M)` · `Power Pivot` · `DAX` · `SharePoint` · `Power Automate`

### [Portfolio de Analítica SQL + Power BI](https://github.com/JesusAlonsoMorales/sql-ecommerce-analytics)

Base de datos de una tienda online (MySQL) con esquema normalizado, generación
procedural de datos y consultas que responden preguntas de negocio reales:
segmentación RFM de clientes, retención por cohortes, crecimiento mes a mes y
tasa de devolución por categoría.

Lo interesante no es solo el SQL: cada consulta viene con su lectura de
negocio sobre resultados reales de ejecución — por ejemplo, identificar que
el 15% de clientes "en riesgo de fuga" concentra casi tanto valor histórico
como los clientes más fieles, lo que prioriza a quién dirigir una campaña de
reactivación.

`MySQL` · `Funciones de ventana (RANK, NTILE, LAG)` · `CTEs` · `Procedimientos almacenados` · `Power BI` · `DAX`

## Experiencia

| Empresa | Puesto | Periodo |
|---|---|---|
| **SUMO, Servicios y Suministros** | Control de Gestión | Oct. 2024 – Dic. 2026 |
| **Agrícola El Bosque** | Responsable de Compras y Análisis de Costes | Sep. 2023 – Oct. 2024 |
| **Global Energy Services** | Control de Costes | Abr. 2022 – Sep. 2023 |
| **ALTEN Spain** (cliente: Red Eléctrica de España) | Control, Análisis de Costes y Presupuestos | Jul. 2021 – Abr. 2022 |
| **Repsol, S.A.** | Técnico de Control de Costes y Valoración Económica | Dic. 2016 – Ene. 2021 |

En SUMO:

- **Control de gestión** de la compañía: seguimiento de facturación, coste de
  personal y desviaciones, con reporting para la toma de decisiones.
- Reporting de **facturación y nómina** con dashboard interactivo (KPIs,
  segmentadores y línea de tiempo).
- Digitalicé los **partes de trabajo**, del papel a un modelo que calcula coste de
  personal e importe a facturar ([ver proyecto](https://github.com/JesusAlonsoMorales/Automatizacion-partes-de-trabajo)):
  ~10 h a la semana ahorradas a 2 personas.
- **Agente de IA en Power Automate** que capta los CV recibidos por correo, los
  analiza y los carga en SharePoint, listos para revisar.

Antes: implantación del ERP y presupuesto de costes de la compañía en Agrícola
El Bosque; cartera de 20 M€ en proyectos para Red Eléctrica (ALTEN Spain); Plan
Operativo anual de 100 M€ y portafolio de proyectos de Tecnología de la
Información y Digitalización (TID) en Repsol.

## Formación

- **Máster en Data Analytics** — Escuela PontIA · dic. 2026 · proyecto final: Proyecto Júpiter (calificación: 10/10)
- **Estudios de Administración y Dirección de Empresas (ADE)** — Universidad de Huelva (Facultad de CC. EE.)
- Power BI — Certificado (Udemy)

---

*Turning data into business insights.*
