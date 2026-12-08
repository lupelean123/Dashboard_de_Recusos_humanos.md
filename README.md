# Dashboard_de_Recusos_humanos.md
Dashboard de una empresa ficticia perteneciente a Solaris Energía Solar. Donde se desarrolla y evalúa un dashboard en base a preguntas de negocio que se requieren responder 



# Solaris Energía Solar · Preguntas de negocio (Fase 1)

> Cómo el dashboard de Power BI responde las 6 preguntas de negocio.
> Datos del modelo Power BI con corte a octubre de 2026. Alcance: **«¿Quiénes somos y quién se va?»**

## KPIs principales

| Plantilla activa | Rotación 12M | % Mujeres | Edad / Antigüedad | Bajas ≤ 1 año |
|:---:|:---:|:---:|:---:|:---:|
| **208** | **15,7 %** | **42,3 %** | **35,6 / 5,6** | **47,3 %** |
| 597 históricos · 389 bajas | +0,9 pp vs 2025 (14,8 %) | 88 mujeres · 120 hombres | Años promedio (activos) | 184 de 389 (45 en prueba) |

## Índice

1. [¿Cuántas personas trabajan actualmente y cómo se distribuyen?](#p1-cuántas-personas-trabajan-actualmente-y-cómo-se-distribuyen-por-zona-ciudad-departamento-y-puesto)
2. [¿Cómo se caracteriza la plantilla?](#p2-cómo-se-caracteriza-la-plantilla-en-género-edad-antigüedad-contrato-jornada-y-modalidad)
3. [¿Cómo ha evolucionado la plantilla desde 2010?](#p3-cómo-ha-evolucionado-la-plantilla-año-a-año-desde-2010-altas-bajas-y-cierre)
4. [¿Cuál es la tasa de rotación y dónde es más elevada?](#p4-cuál-es-la-tasa-de-rotación-y-en-qué-áreas-zonas-y-puestos-es-más-elevada)
5. [¿Por qué se desvinculan las personas?](#p5-por-qué-se-desvinculan-las-personas-motivos-tipo-y-bajas-tempranas)
6. [¿Cómo está organizada la empresa?](#p6-cómo-está-organizada-la-empresa-quién-reporta-a-quién-y-personas-a-cargo)

---

## P1. ¿Cuántas personas trabajan actualmente y cómo se distribuyen por zona, ciudad, departamento y puesto?

*Páginas 1 y 2 del reporte*

La empresa cuenta con **208 personas activas** (sobre 597 registros históricos desde 2010). La operación se concentra en dos áreas técnicas y en la sede central:

- **Por departamento:** Instalación y Mantenimiento lidera con 78 personas (37,5 %), seguido de Ingeniería y Proyectos (42), Administración y Finanzas (35), Comercial (20), Tecnología (19), Dirección General (7) y Marketing (7).
- **Por zona y ciudad:** Corporativo agrupa 70 personas, Zona Centro 42, Zona Este 40, Zona Sur 35 y Zona Norte 21. Por ciudad destacan Madrid (110), Barcelona (36), Sevilla (34) y Bilbao (16), con presencia puntual de 1-2 personas en otras 11 ciudades.
- **Por puesto:** los puestos más numerosos son Oficial de 2.ª Instalador/a (34), Oficial de 1.ª Instalador/a (22), Auxiliar Administrativo/a (15), Ingeniero/a de Diseño FV Junior (15) y Técnico/a de Legalizaciones (13).

**Cómo se ve en el dashboard:** barras horizontales por Departamento, selector Zona/Ciudad y Top 10 Puestos en la página *Plantilla*, más tarjetas KPI en *Resumen ejecutivo*.
**Medidas PBI:** `[Personas en plantilla]`, `[Empleados activos]`

---

## P2. ¿Cómo se caracteriza la plantilla en género, edad, antigüedad, contrato, jornada y modalidad?

*Página 2 · Plantilla*

- **Género y edad:** 120 hombres (57,7 %) y 88 mujeres (42,3 %). La edad media es de 35,6 años, con una plantilla joven:

  | Tramo de edad | Personas |
  |---|---:|
  | 20-30 | 82 (39,4 %) |
  | 31-40 | 55 |
  | 41-50 | 54 |
  | 51-60 | 13 |
  | 61 o más | 4 |

- **Antigüedad:** promedio de 5,6 años.

  | Tramo de antigüedad | Personas |
  |---|---:|
  | < 1 año | 30 |
  | 1-3 años | 54 |
  | 3-5 años | 32 |
  | 5-10 años | 54 |
  | > 10 años | 38 |

- **Condiciones laborales:**
  - Contrato: Indefinido 178 (85,6 %), Temporal 21, Prácticas 9.
  - Jornada: Completa 198 (95,2 %), Parcial 10.
  - Modalidad: Presencial 129 (62,0 %), Híbrida 67, Teletrabajo 12.

**Cómo se ve en el dashboard:** gráfico de anillos (Género), columnas agrupadas (Edad y Antigüedad) y barras 100 % apiladas (Contrato, Jornada y Modalidad).
**Medidas PBI:** `[% Plantilla mujer]`, `[Edad media]`, `[Antiguedad media]`

---

## P3. ¿Cómo ha evolucionado la plantilla año a año desde 2010 (altas, bajas y cierre)?

*Páginas 1 y 3 del reporte*

El gráfico combinado muestra con claridad las 5 etapas descritas en el caso:

| Etapa | Período | Qué pasó |
|---|---|---|
| Arranque y profesionalización | 2010–2017 | De 21 personas al cierre de 2010 (23 altas, 2 bajas) a 118 al cierre de 2017. |
| Crecimiento | 2018–2019 | Pico de contrataciones tras eliminar el «impuesto al sol» (55 altas en 2018 y 59 en 2019); cierre de 2019 en 182 personas. |
| Pandemia | 2020–2021 | Contracción en 2020 (20 altas vs 38 bajas → cierre en 164) y mínima contratación en 2021 (19 altas, 23 bajas → cierre en 160). |
| Recuperación | 2022–2026 | Saldo neto positivo sostenido (167 → 174 → 181 → 198 → 208 en octubre de 2026), pese a un pico de 47 bajas en 2023 compensado por 54 altas. |

**Cómo se ve en el dashboard:** gráfico combinado de columnas agrupadas (`[Altas]`, `[Bajas]`) y línea (`[Personas en plantilla]`) con eje `Calendario[Año]` en *Resumen* y *Altas y bajas*.

---

## P4. ¿Cuál es la tasa de rotación y en qué áreas, zonas y puestos es más elevada?

*Páginas 1 y 3 del reporte*

La tasa de rotación de los últimos 12 meses cerrados (octubre 2025 – septiembre 2026) es del **15,7 %** (32 bajas sobre 204,2 de plantilla media), ligeramente por encima del año calendario 2025 (14,8 %, **+0,9 pp**).

- **Por zona:** la rotación se concentra en Zona Centro (32,8 % · 14 bajas) y Zona Sur (23,3 % · 8 bajas), muy por encima de Corporativo (8,9 %), Zona Este (7,7 %) y Zona Norte (4,8 %).
- **Por departamento:** destacan Ingeniería y Proyectos (21,8 % · 9 bajas) e Instalación y Mantenimiento (20,8 % · 16 bajas), seguidos de Tecnología (16,7 %), Administración y Finanzas (8,8 %) y Comercial (4,9 %).
- **Por puesto (12M):** entre los puestos con mayor dotación sobresalen Ingeniero/a de Diseño FV Junior (37,3 % · 6 bajas), Oficial de 1.ª Instalador/a (29,5 % · 7 bajas) y Técnico/a de Mantenimiento (28,6 % · 4 bajas).

**Cómo se ve en el dashboard:** barras horizontales con línea de referencia del promedio global y selector rápido Departamento / Zona / Top Puestos, más gráfico de línea histórica 2010–2026.
**Medidas PBI:** `[Rotación últimos 12 meses]`, `[Rotación]`, `[Variación rotación vs año anterior (pp)]`

---

## P5. ¿Por qué se desvinculan las personas (motivos, tipo y bajas tempranas)?

*Página 3 · Altas y bajas*

- **Tipo de baja** (sobre 389 bajas históricas): Voluntaria 56,3 % (219 casos), Involuntaria 42,4 % (165 casos) y Otra / Jubilación 1,3 % (5 casos).
- **Motivo específico:**

  | Motivo | Bajas |
  |---|---:|
  | Renuncia voluntaria | 219 |
  | Despido objetivo | 63 |
  | No superación del periodo de prueba | 45 |
  | Fin de contrato temporal | 40 |
  | Despido disciplinario | 17 |
  | Jubilación | 5 |

- **Bajas tempranas:** casi la mitad de las salidas ocurren durante el primer año: **184 bajas con ≤ 1 año (47,3 %)**, de las cuales 123 ocurren en los primeros 6 meses (31,6 %) y 45 corresponden a no superación del periodo de prueba. Las salidas de 1-3 años suman 100 y las de más de 3 años, 105.

**Cómo se ve en el dashboard:** barra apilada de `Tipo Baja`, barras horizontales de `Motivo Baja` y gráfico de columnas por tramo de antigüedad al salir (`Antiguedad 2`).
**Medidas PBI:** `[Bajas]`, `[Bajas voluntarias]`, `[% Bajas voluntarias]`

---

## P6. ¿Cómo está organizada la empresa (quién reporta a quién y personas a cargo)?

*Página 4 · Organización*

- **Estructura jerárquica:** la plantilla activa (208) se distribuye en 5 niveles:

  | Nivel | Personas |
  |---|---:|
  | Alta Dirección | 7 |
  | Dirección | 6 |
  | Mando Intermedio | 21 |
  | Senior | 81 |
  | Junior | 93 |

  La Alta Dirección está liderada por la CEO Eva María Ramos Lozano, que reporta al Consejo de Administración.

- **Responsables y tamaño de equipos:** hay 34 responsables con reporte activo directo (33 empleados internos + Consejo), con un promedio de **6,3 personas a cargo**. Los equipos directos más numerosos los lideran Juan Carlos Sánchez Martínez (18 activos), Adrián Díaz Delgado (14), Isabel Lozano Ramírez (12), Eva García Fernández (10) y Mercedes Delgado Alonso (10).

**Cómo se ve en el dashboard:** organigrama interactivo expandible/buscable + barras por Nivel + tabla clicable de responsables con detalle de reportes directos.
**Campos PBI:** `Empleados[Jefe]`, `[Nivel]`, `[Empleados activos]`

---

## Mapa rápido de implementación en Power BI

| Pregunta de negocio | Página del reporte | Visual recomendado | Medidas / campos clave |
|---|---|---|---|
| P1. Dotación y distribución | Resumen / Plantilla | Tarjetas KPI + barras horizontales + mapa/ubicaciones | `[Empleados activos]`, `Departamento`, `Ubicaciones`, `Posición` (Top 10) |
| P2. Perfil demográfico y laboral | Plantilla | Anillo + columnas agrupadas + barras 100 % apiladas | `[% Plantilla mujer]`, `[Edad media]`, `[Antiguedad media]`, `Ptro Categorías` |
| P3. Evolución 2010–2026 | Resumen / Altas y bajas | Columnas agrupadas y líneas | `Calendario[Año]`, `[Altas]`, `[Bajas]`, `[Personas en plantilla]` |
| P4. Rotación por área, zona y puesto | Resumen / Altas y bajas | Línea temporal + barras con línea constante de promedio | `[Rotación]`, `[Rotación últimos 12 meses]`, `[Variación rotación vs año anterior (pp)]` |
| P5. Motivos, tipo y bajas tempranas | Altas y bajas | Anillo + barras horizontales + columnas por tramo | `Tipo Baja`, `Motivo Baja`, `[% Bajas voluntarias]`, tramo de `Antiguedad 2` |
| P6. Estructura jerárquica | Organización | Matriz expandible (`PATH`) + tabla de responsables | `Jefe`, `Nombre Empleado`, `Nivel`, `[Empleados activos]` |

> **Nota sobre el alcance (Fase 1):** según la sección 3.3 del documento funcional, las tablas y medidas de **Salarios** y **Evaluaciones** que ya figuran en el modelo de Power BI quedan excluidas de esta primera fase y reservadas para etapas posteriores.
