# Dashboard_de_Recusos_humanos.md
Dashboard de una empresa ficticia perteneciente a Solaris Energía Solar. Donde se desarrolla y evalúa un dashboard en base a preguntas de negocio (asociado a Recursos humanos de la empresa) que se requieren responder.

En este proyecto se trabajará como analista de datos para Solaris Energía Solar, una empresa española
dedicada al diseño, instalación y mantenimiento de instalaciones fotovoltaicas de autoconsumo para
hogares, comercios e industria.
El objetivo de esta primera etapa es construir en Power BI un reporte de Recursos Humanos que
permita conocer quiénes integran la organización, cómo se distribuye la plantilla, cómo ha
evolucionado desde 2010 y cuáles son las características de las bajas de personal.

La responsable de Personas, Valeria Montes Rivas, debe presentar al comité de dirección un diagnóstico
de la plantilla antes de cerrar el plan de 2027. Para ello necesita información consistente, actualizada y
accesible sobre la composición y evolución del personal.
Hasta el momento, las consultas de los directivos se resuelven mediante archivos Excel preparados de
forma individual: se exportan datos del sistema de Recursos Humanos, se aplican filtros y se copian
resultados en presentaciones. Este procedimiento demanda tiempo, puede generar diferencias entre
informes y no ofrece una visión integrada de la organización.
El problema de negocio consiste, por tanto, en la ausencia de una visión única y confiable de la plantilla
y de sus movimientos. La dirección necesita identificar cómo está conformada la organización, cómo ha
cambiado a lo largo del tiempo y qué patrones se observan en las desvinculaciones.

#### Objetivo general:

Desarrollar un reporte ejecutivo en Power BI que proporcione una visión integrada de la plantilla de
Solaris Energía Solar, su composición, su evolución histórica y las bajas de personal, facilitando el
diagnóstico y la toma de decisiones de la dirección.

#### Objetivos específicos:

• Describir la plantilla actual según sus principales características personales, laborales y organizativas.
• Analizar la evolución anual de la dotación desde 2010, considerando las altas, las bajas y la plantilla al
cierre de cada año.
• Identificar las áreas, zonas y puestos en los que la rotación presenta mayor incidencia.
• Caracterizar las bajas según su motivo, tipo y momento de ocurrencia.

```

Nota:  Para verificar las respuestas a las preguntas de negocio, se recomienda usar los archivos subidos a la carpeta
de "Recursos". Ahí se encontrará todo el material usado para realizar este informe y el Dashboard incluido.
Si por "x" motivo no se puede visualizar el Dashboard, también están adjunto algunas capturas de la misma
para poder chequear los números y ver el análisis.

```


## Preguntas de negocio

| N.º | Pregunta que debe responder el reporte | Dimensión del análisis |
|:---:|---|---|
| 1 | ¿Cuántas personas trabajan actualmente en la empresa y cómo se distribuyen por zona, ciudad, departamento y puesto? | Dotación y distribución organizativa. |
| 2 | ¿Cómo se caracteriza la plantilla en términos de género, edad, antigüedad, tipo de contrato, jornada y modalidad de trabajo? | Perfil demográfico y laboral. |
| 3 | ¿Cómo ha evolucionado la plantilla año a año desde 2010? ¿Cuáles fueron las altas, las bajas y la dotación al cierre de cada año? | Evolución temporal y movimientos. |
| 4 | ¿Cuál es la tasa de rotación y en qué áreas, zonas y puestos es más elevada? | Rotación y segmentación. |
| 5 | ¿Por qué se desvinculan las personas? ¿Qué motivos de baja se registran, qué proporción corresponde a bajas voluntarias e involuntarias y cuántas ocurren durante el período de prueba o el primer año? | Motivos y características de las bajas. |



# Solaris Energía Solar · Preguntas de negocio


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

---

## P1. ¿Cuántas personas trabajan actualmente y cómo se distribuyen por zona, ciudad, departamento y puesto?

*Páginas 1 y 2 del reporte*

La empresa cuenta con **208 personas activas** (sobre 597 registros históricos desde 2010). La operación se concentra en dos áreas técnicas y en la sede central:

- **Por departamento:** Instalación y Mantenimiento lidera con 78 personas (37,5 %), seguido de Ingeniería y Proyectos (42), Administración y Finanzas (35), Comercial (20), Tecnología (19), Dirección General (7) y Marketing (7).
- **Por zona y ciudad:** Corporativo agrupa 70 personas, Zona Centro 42, Zona Este 40, Zona Sur 35 y Zona Norte 21. Por ciudad destacan Madrid (110), Barcelona (36), Sevilla (34) y Bilbao (16), con presencia puntual de 1-2 personas en otras 11 ciudades.
- **Por puesto:** los puestos más numerosos son Oficial de 2.ª Instalador/a (34), Oficial de 1.ª Instalador/a (22), Auxiliar Administrativo/a (15), Ingeniero/a de Diseño FV Junior (15) y Técnico/a de Legalizaciones (13).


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


---

## P4. ¿Cuál es la tasa de rotación y en qué áreas, zonas y puestos es más elevada?

*Páginas 1 y 3 del reporte*

La tasa de rotación de los últimos 12 meses cerrados (octubre 2025 – septiembre 2026) es del **15,7 %** (32 bajas sobre 204,2 de plantilla media), ligeramente por encima del año calendario 2025 (14,8 %, **+0,9 pp**).

- **Por zona:** la rotación se concentra en Zona Centro (32,8 % · 14 bajas) y Zona Sur (23,3 % · 8 bajas), muy por encima de Corporativo (8,9 %), Zona Este (7,7 %) y Zona Norte (4,8 %).
- **Por departamento:** destacan Ingeniería y Proyectos (21,8 % · 9 bajas) e Instalación y Mantenimiento (20,8 % · 16 bajas), seguidos de Tecnología (16,7 %), Administración y Finanzas (8,8 %) y Comercial (4,9 %).
- **Por puesto (últimos 12M):** entre los puestos con mayor rotación sobresalen el responsable de contabilidad (52,2%), Desarrollador/a de Software junio (39,3%) y Ingeniero/a de Diseño FV Junior (37,3 %)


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



---

