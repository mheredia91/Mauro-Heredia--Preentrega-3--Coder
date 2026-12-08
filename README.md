# RetailPro | Proyecto Final de Data Analytics

#Descripción del proyecto

**RetailPro** es una empresa ficticia dedicada a la comercialización de productos tecnológicos. Este proyecto forma parte del trabajo final del curso de **Data Analytics de Coderhouse** y tiene como objetivo aplicar herramientas y técnicas de análisis de datos para transformar información comercial en insights que permitan tomar mejores decisiones de negocio.

El análisis busca identificar qué regiones presentan un menor nivel de ventas y comprender cuáles son los factores que pueden explicar esas diferencias, considerando principalmente:

- El canal de venta.
- Las categorías de productos.
- El ticket promedio.
- El margen bruto.

A partir de estos datos, se busca generar información relevante para orientar la asignación del presupuesto comercial y detectar oportunidades de mejora en el desempeño de las distintas regiones.

### KPIs principales

| KPI | Descripción |
|---|---|
| Ventas totales | Importe total facturado. |
| Cantidad de ventas | Número total de operaciones realizadas. |
| Ticket promedio | Importe promedio por venta. |
| Margen bruto | Diferencia entre los ingresos por ventas y el costo de los productos vendidos. |

---

## Herramientas utilizadas

| Herramienta | Aplicación en el proyecto |
|---|---|
| Excel | Organización y revisión de datos. |
| dbdiagram.io | Diseño del modelo relacional y diagrama entidad-relación (ER). |
| SQL Server | Creación y gestión de la base de datos. |
| SQL Server Management Studio (SSMS) | Ejecución de scripts y consultas SQL. |
| Power BI Desktop | Modelado, análisis y visualización de datos. |
| Power Query | Limpieza y transformación de datos (ETL). |
| DAX | Creación de medidas y cálculos analíticos. |
| GitHub | Versionado y documentación del proyecto. |
| IA generativa | Asistencia durante el desarrollo, revisión y documentación. |

---

## Estructura del repositorio

El repositorio contiene los scripts SQL desarrollados durante los módulos del proyecto.

```text
RetailPro/
│
├── Modulo-3/
│   ├── 00_crear_base.sql
│   └── ventas_tech_db.sql
│
├── Modulo-4/
│   └── m4_consultas_negocio.sql
│
├── Modulo-5/
│   └── m5_consultas_joins.sql
│
└── README.md
```

**Nota:** Los archivos de Power BI (`.pbix`) se encuentran en Google Drive y no forman parte de este repositorio. Los links están en la sección [Power BI](#power-bi).

---

## 🚀 Desarrollo del proyecto

El proyecto se desarrolló en distintas etapas, siguiendo un proceso de análisis de datos de principio a fin.

### M1 – Brief y definición del problema

- Identificación del problema de negocio.
- Definición de las preguntas que guían el análisis.
- Selección de los KPIs principales.
- Determinación de los objetivos del proyecto.

### M2 – Modelo relacional

- Diseño del modelo entidad-relación (ER) mediante dbdiagram.io.
- Identificación de entidades, atributos y relaciones.
- Normalización de la base de datos hasta la tercera forma normal (3NF).

### M3 – Creación de la base de datos

- Creación de la base de datos `Ventas_Tech_DB` en SQL Server.
- Creación de cuatro tablas: `categorias`, `clientes`, `productos` y `ventas`.
- Carga de datos de prueba.
- Validación de la cantidad de registros por tabla.

### M4 – Consultas de negocio

Desarrollo de cuatro consultas SQL orientadas a responder preguntas comerciales mediante:

- Agregaciones y agrupaciones (`GROUP BY`).
- Filtrado de resultados agrupados (`HAVING`).
- Expresiones de tabla comunes (`WITH`).

Las consultas incluyen hallazgos orientados a interpretar el comportamiento de las ventas.

### M5 – Consultas con JOINs

Desarrollo de cuatro consultas para integrar información de las distintas tablas y ampliar el análisis mediante:

- `INNER JOIN`.
- `LEFT JOIN`.
- `UNION ALL`.

Estas consultas permiten relacionar ventas, clientes, productos y categorías para obtener una visión más completa del negocio.

### M6 – Proceso ETL en Power BI

- Conexión de Power BI al archivo de Excel `Pipeline_ETL_Dataset.xlsx`, provisto por el curso.
- Extracción y transformación de los datos mediante Power Query.
- Limpieza de registros duplicados.
- Tratamiento de valores nulos.
- Preparación de los datos para el análisis.

### M8 – Modelado y medidas DAX

- Construcción del modelo dimensional en estrella.
- Definición de relaciones entre tablas.
- Creación de medidas utilizando DAX.
- Incorporación de funciones de inteligencia de tiempo, como `TOTALYTD` y `SAMEPERIODLASTYEAR`.
- Uso de variables (`VAR`) y `DIVIDE` para desarrollar cálculos analíticos.

---

## Cómo ejecutar el proyecto

Para reproducir la parte de SQL, es necesario contar con **SQL Server** y **SQL Server Management Studio (SSMS)** instalados.

### Requisitos previos

- SQL Server.
- SQL Server Management Studio (SSMS).
- Acceso al repositorio de GitHub.

### Orden de ejecución de los scripts

Los archivos deben ejecutarse en el siguiente orden:

**1. Crear la base de datos**

Archivo: `Modulo-3/00_crear_base.sql`

- Abrir SQL Server Management Studio.
- Conectarse a la instancia de SQL Server.
- Abrir el archivo y ejecutar el script.
- Se creará la base de datos `Ventas_Tech_DB`.

**2. Crear y cargar las tablas**

Archivo: `Modulo-3/ventas_tech_db.sql`

- Abrir el segundo archivo en SSMS.
- Ejecutar el script sobre la instancia correspondiente.
- El script elimina, crea y carga las cuatro tablas de la base de datos.
- Al finalizar, realiza una validación del conteo de registros.

Conteo esperado:

| Tabla | Registros |
|---|---:|
| categorias | 4 |
| clientes | 5 |
| productos | 6 |
| ventas | 10 |

**3. Ejecutar las consultas de negocio**

Archivo: `Modulo-4/m4_consultas_negocio.sql`

- Ejecutar las cuatro consultas desarrolladas para analizar el comportamiento comercial.
- Revisar los resultados y los hallazgos incluidos en el archivo.

**4. Ejecutar las consultas con JOINs**

Archivo: `Modulo-5/m5_consultas_joins.sql`

- Ejecutar las cuatro consultas de integración de datos.
- Analizar los resultados obtenidos mediante `INNER JOIN`, `LEFT JOIN` y `UNION ALL`.

> **Resultado esperado:** las consultas 2 (clientes sin ventas) y 3 (productos sin ventas) devuelven **0 filas**. No es un error: en esta base todos los clientes realizaron compras y todos los productos registran ventas.

### Power BI

Los archivos `.pbix` se encuentran alojados en Google Drive (acceso de lectura):

- **Pipeline ETL (M6)** — limpieza y transformación con Power Query: [Pipeline_ETL_Heredia_Mauro.pbix](https://drive.google.com/drive/folders/1sm72DdYHwRQJFZJ6Qab2kHiVFMw3Re-s?usp=drive_link)
- **Modelo y medidas DAX (M8)** — esquema en estrella, tabla calendario y medidas: [Heredia_Mauro_Checkpoint2.pbix](https://drive.google.com/drive/folders/1nlB_3F3CVqG4YylVnMcdyaCASFGE3G6D?usp=drive_link)

Para abrirlos se necesita **Power BI Desktop** (gratuito, para Windows).

---

## Objetivo final

El propósito de RetailPro es demostrar cómo, a través de un proceso estructurado de análisis de datos, es posible convertir datos transaccionales en información útil para el negocio.

El análisis de las ventas por región, canal y categoría, junto con indicadores como el ticket promedio y el margen bruto, permite identificar diferencias de desempeño y aportar fundamentos para la toma de decisiones comerciales y la asignación eficiente del presupuesto.

---

## Autor

**Mauro Heredia**

Proyecto Final – Data Analytics  
Coderhouse
