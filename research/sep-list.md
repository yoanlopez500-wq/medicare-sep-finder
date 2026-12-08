# Períodos de inscripción de Medicare Advantage y Part D — Lista oficial verificada

**Propósito:** base de datos para la herramienta de ayuda al agente (SEP finder). El agente responde preguntas del cliente y la herramienta marca qué períodos puede usar, con sus códigos exactos.
**Fecha de investigación:** 8 de diciembre de 2026. **Años de plan cubiertos:** 2026 y 2027 (guías CY2026 y CY2027 de CMS).
**Idioma de la herramienta:** español (UI); los códigos oficiales se mantienen en inglés.

**Regla de vigencia (corrección del usuario, 8 dic 2026):** la herramienta sirve para inscripciones del año **2026 y** del año **2027**. Cada período/SEP lleva el campo **Aplica** indicando si aplica en 2026, en 2027 o en ambos, y marca las diferencias entre años con la fecha del cambio.

## Cómo leer los códigos (IMPORTANTE — no confundir los dos sistemas)

Hay **dos códigos distintos** en cada inscripción:

1. **Election Type Code (tipo de elección, 1 letra):** es el código principal que se envía a MARx. Ejemplos: `A` = AEP, `E` = IEP de Part D, `I` = ICEP, `M` = MA OEP anual, `T` = OEPI, `R` = SEP 5 estrellas, `L` = SEP mensual dual/LIS, `U` = SEP por cambio de estatus dual/LIS, `V` = mudanza, `W` = EGHP (empleador), `X` = acción administrativa (CMS/Estado), `Y` = caso de CMS (casework), `S` = "otro SEP".
2. **SEP Reason Code (código de razón, 2 caracteres):** obligatorio **solo** cuando el tipo de elección es `S` (desde el 24 de julio de 2021; si falta o es inválido, MARx rechaza con TRC 397). Ejemplos: `S + 33` = SEP65, `S + 01` = desastre, `S + 38` = SPAP. Los SEP con su propio tipo de letra (`R`, `L`, `U`, `V`, `W`, `X`, `T`, `M`) **no** llevan código de razón.

**Regla de "SEP usado":** un SEP se considera usado (y deja de estar disponible) en la fecha efectiva de la inscripción en el plan nuevo, o cuando termina su ventana, lo que ocurra primero.

**Regla general de fecha efectiva:** 1.º del mes siguiente al mes en que se hace la elección, salvo que se indique otra cosa. Las fechas efectivas siempre son el 1.º de un mes; nunca hay fechas retroactivas salvo en los SEP que lo indican expresamente (ej. 30.6.36, 30.6.28).

## Fuentes principales (verificadas en vivo el 8 dic 2026)

1. **CMS, "Medicare Advantage and Part D Enrollment and Disenrollment Guidance", actualizada 8 ago 2024 y 1 ago 2025, efectiva para el año de contrato 2026** — el documento que sustituye al Capítulo 2 del Medicare Managed Care Manual. Secciones §30.1–§30.9 (períodos normales) y §30.6.1–§30.6.36 (todos los SEP). URL: https://www.cms.gov/files/document/cy-2026-cd-enrollment-and-disenrollment-guidance.pdf
2. **CMS, misma guía para el año de contrato 2027, actualizada 25 ago 2026, efectiva 1 ene 2027; corrección 21 sep 2026** — la corrección del §30.6.10.B (la versión del 25 ago decía por error que el SEP por terminación de contrato termina 2 meses después del mes de terminación; lo correcto es **1 mes**, igual que la guía CY2026, así que no hay cambio de fondo 2026→2027 en ese punto). Secciones §30.1–§30.9 y §30.6.1–§30.6.36. URL: https://www.cms.gov/files/document/cy-2027-c-d-enrollment-disenrollment-guidance.pdf
3. **CMS, memo HPMS 27 abr 2021, "Announcement of the July 24, 2021 Software Release – Special Election Period (SEP) Reason Code"** — lista oficial de códigos de razón SEP (Attachment F) y regla del TRC 397. URL: https://www.cms.gov/files/document/marxspecialelectionperiodsepreasoncode.pdf
4. **CMS, memo 22 jul 2021, "Technical Guidance for the July 24, 2021 MARx Software Release"** — actualización de la lista de códigos SEP (Attachment D). URL: https://www.cms.gov/files/document/technicalguidanceforjuly242021marxsoftwarerelease.pdf
5. **Oracle Health Insurance, "Medicare Advantage Data Model" v4.23.2, Tablas 23, 28 y 34** — valores sembrados de códigos de elección, códigos de razón SEP y códigos OEC (los que el agente ve en Sunfire/Medicare.gov al atestiguar). Es un modelo de datos de tercero, pero sus valores están sembrados desde los datos de CMS/PCUG; se usó para confirmar los códigos que la extracción del memo 2021 no mostraba. URL: https://docs.oracle.com/en/industries/insurance/health-insurance-components/policies-4.23.2/operations/policies/medicare-data-model.html
6. **Essence Healthcare, "2026 Election Period Job Aid"** — guía de trabajo 2026 de un plan MA, usada para contrastar ventanas y confirmar el SEP temporal 2026 del directorio de proveedores de Medicare Plan Finder. URL: https://www.essencehealthcare.com/wp-content/uploads/2026/06/2026-BRO_ElectionPeriodJobAid_FA2.pdf
7. **Humana, "Medicare Plan Enrollment/Election Periods Job Aid" (3 mar 2026)** y **NASW, "Navigating Medicare Annual Enrollment for 2026" (dic 2025)** — confirman el SEP temporal 2026 por directorio de proveedores incorrecto en Medicare Plan Finder (memo CMS 12 sep 2025).
8. **CMS, "SPAP Contact List"** — lista oficial de SPAP, **desactualizada** (incluye programas extintos como IL Circuit Breaker, NC Senior Care, TX Kidney Health Care, WY). La lista de estados con SPAP activo en 2026 se tomó de fuentes de terceros (Brevy, CoveredUSA, verificadas ago 2026) y se marca como tal. URL: https://www.cms.gov/Medicare/Prescription-Drug-Coverage/PrescriptionDrugCovContra/downloads/spapcontactlist.pdf

**Advertencia de vigencia:** los códigos de razón SEP provienen del memo CMS 2021 + tabla Oracle 2025 (sembrada desde PCUG). La guía CY2026 **no publica los códigos**; remite a la Tabla 3-8 del PCUG (Plan Communications User Guide), que requiere acceso a CMS. Antes de enviar una inscripción con un código marcado aquí como "verificado en memo 2021 / Oracle 2025", el agente debe confirmar el código en Sunfire o en el PCUG vigente. Los códigos marcados "código no encontrado" **no deben inventarse**.

---

# PARTE A — PERÍODOS NORMALES (no son SEP)

## A1. Part D IEP (Initial Enrollment Period de Part D)

- **Código:** tipo de elección `E` (IEP). IEP adicional de Part D: tipo `F` (IEP2).
- **Nombre en inglés:** Part D Initial Enrollment Period (Part D IEP)
- **Nombre en español:** Período de Inscripción Inicial de Part D
- **Categoría:** normal
- **Elegibilidad:** persona que se vuelve elegible para Medicare por primera vez (al cumplir 65, mes 25 de discapacidad, o ESRD activo). También: quien no era elegible para Part D cuando obtuvo Medicare (vivía fuera de EE. UU., estaba encarcelado, sin presencia legal, o no se inscribió en A o B durante su IEP) — su IEP de Part D empieza 3 meses antes del mes en que cumple los requisitos de Part D y termina 3 meses después. Quien ya tenía Medicare por discapacidad tiene **otro** IEP de Part D al cumplir 65. Si la SSA determina el derecho a Medicare con fecha retroactiva, el IEP de Part D empieza el mes en que recibe la notificación y dura 3 meses más.
- **Regla de ventana:** 7 meses: 3 meses antes del mes de primera elegibilidad para Part A, el mes de elegibilidad, y 3 meses después. Ejemplo: cumple 65 el 20 de abril → IEP del 1 de enero al 31 de julio.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción de la solicitud, si la solicitud se hace durante o después del mes de entrada en vigor de A y/o B. Si se solicita antes del mes de elegibilidad, efectiva el 1.º del mes de elegibilidad. Si no es elegible el 1.º del mes siguiente, efectiva el 1.º del mes en que se vuelve elegible.
- **Qué verificar:** MARx — fechas de derecho a Parte A y B; Sunfire/cliente — fecha de nacimiento, fecha de elegibilidad.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.1.

## A2. ICEP (Initial Coverage Election Period)

- **Código:** tipo de elección `I` (ICEP)
- **Nombre en inglés:** Initial Coverage Election Period (ICEP)
- **Nombre en español:** Período de Elección de Cobertura Inicial
- **Categoría:** normal
- **Elegibilidad:** persona que tiene por primera vez Parte A **y** Parte B (recién elegible para MA).
- **Regla de ventana:** empieza 3 meses antes de la fecha en que tiene A y B por primera vez; termina el último día del segundo mes después del mes en que obtuvo A y B por primera vez, o el último día de su IEP de Parte B, lo que sea más tarde. Cuando A y B empiezan el mismo día, ICEP e IEP de Part D coinciden en un solo período de 7 meses. Si retrasa la Parte B (ej. sigue trabajando), el ICEP se mueve: son los 3 meses inmediatamente anteriores a la fecha en que obtiene A y B. Ejemplo: cumple 65 en junio, A y B desde el 1 de junio → ICEP del 1 de marzo al 30 de septiembre. Ejemplo con Parte B retrasada: se jubila en abril 2025, Parte B desde el 1 de mayo 2025 → ICEP del 1 de febrero al 30 de junio de 2025.
- **Regla de fecha efectiva:** generalmente 1.º del mes siguiente a la recepción de la solicitud. Si se solicita antes del primer mes de derecho a A y B, efectiva el 1.º de ese mes de derecho.
- **Qué verificar:** MARx — fechas de derecho a A y B (¿mismo día o distinto?); cliente — si retrasó la Parte B por trabajo.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.2.

## A3. AEP (Annual Election Period)

- **Código:** tipo de elección `A` (AEP)
- **Nombre en inglés:** Annual Election Period (AEP)
- **Nombre en español:** Período de Elección Anual
- **Categoría:** normal
- **Elegibilidad:** todos los beneficiarios de Medicare.
- **Regla de ventana:** **15 de octubre – 7 de diciembre** todos los años.
- **Regla de fecha efectiva:** 1 de enero del año siguiente.
- **Qué verificar:** cliente — fecha de hoy (¿estamos en 15 oct–7 dic?); MARx — inscripción actual.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios: AEP 2026 → efectiva 1 ene 2027; AEP 2027 → efectiva 1 ene 2028).
- **Fuente:** Guía CMS CY2026 §30.3.

## A4. MA OEP (Medicare Advantage Open Enrollment Period)

- **Código:** tipo de elección `M` (MA OEP anual); tipo `N` (OEP NEW, para nuevos inscritos en MA). En Sunfire/OEC la atestación es `OEP`.
- **Nombre en inglés:** Medicare Advantage Open Enrollment Period (MA OEP)
- **Nombre en español:** Período de Inscripción Abierta de Medicare Advantage
- **Categoría:** normal
- **Elegibilidad:** personas ya inscritas en un plan MA (MA-only o MA-PD). **No** pueden usarlo: quien está en Original Medicare (no puede pasar a MA), quien está en Original Medicare para cambiar de PDP, ni quien está en MSA, cost plan o PACE.
- **Regla de ventana:** **1 de enero – 31 de marzo** todos los años, **un solo cambio**. Además, un período de 3 meses tras obtener por primera vez A y B (coincide con el ICEP): empieza el mes de derecho a A y B y dura hasta el último día del tercer mes. Ejemplo: A y B desde el 1 de junio, MA desde el 1 de julio → MA OEP del 1 de junio al 31 de agosto. Si usó el IEP en enero–marzo para un MA con efectiva 1 de abril, le queda MA OEP de abril a junio; si usó el IEP en mayo (efectiva 1 de junio), solo junio; si lo usó en junio (efectiva 1 de julio), no le queda MA OEP.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción de la solicitud.
- **Cambios permitidos:** cambiar a otro plan MA (MA-only o MA-PD) o salir del MA a Original Medicare (con o sin PDP). Hay un SEP coordinado de Part D para inscribirse en un PDP standalone al salir de MA-PD a Original Medicare.
- **Qué verificar:** MARx — inscripción actual en MA y fecha efectiva del MA; cliente — ¿ya usó su único cambio de MA OEP este año?
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.4; Essence 2026 Job Aid (tabla MA OEP).

## A5. OEPI (Open Enrollment Period for Institutionalized Individuals)

- **Código:** tipo de elección `T` (OEPI)
- **Nombre en inglés:** Open Enrollment Period for Institutionalized Individuals (OEPI)
- **Nombre en español:** Período de Inscripción Abierta para Personas Institucionalizadas
- **Categoría:** normal
- **Elegibilidad:** persona elegible para MA que está institucionalizada (según la definición de 42 CFR §422.2: p. ej., reside en un centro de enfermería especializada, hospital de rehabilitación, etc.). No permite entrar ni salir de un plan MSA.
- **Regla de ventana:** continua mientras está institucionalizado; termina **2 meses después del mes en que sale de la institución**. Nota: la definición de "institucionalizado" para OEPI es distinta de la usada para el nivel de copago $0 de LIS.
- **Regla de fecha efectiva:** generalmente 1.º del mes siguiente a la recepción de la solicitud.
- **Cambios permitidos:** inscribirse en MA (MA-only o MA-PD), salir de MA, o pasar a Original Medicare. Si usa OEPI para salir de un MA-PD, tiene un SEP coordinado de Part D (código `S + 26`) para inscribirse en un PDP.
- **Qué verificar:** cliente — ¿vive ahora en la institución? ¿cuándo salió (si salió)?; MARx — inscripción actual.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.5.

## A6. GEP de Parte B (General Enrollment Period) — y su SEP coordinado de Part D/MA-PD

- **Código:** el GEP de Parte B en sí no es un código de plan; es el período de la SSA para inscribirse en Parte B. El SEP coordinado para inscribirse en Part D o MA-PD después del GEP es `S + 34` (atestación OEC `PRE`).
- **Nombre en inglés:** Part B General Enrollment Period (GEP)
- **Nombre en español:** Período de Inscripción General de la Parte B
- **Categoría:** normal (GEP) + SEP coordinado (ver SEP 30.6.3 en Parte B)
- **Elegibilidad (GEP):** quien no se inscribió en Parte B durante su IEP y no califica para un SEP de Parte B. **Fechas:** 1 de enero – 31 de marzo todos los años. Desde el 1 de enero de 2023, la cobertura de Parte B empieza el mes siguiente a la inscripción (ej.: se inscribe en enero → Parte B desde el 1 de febrero).
- **Regla de ventana (SEP coordinado 30.6.3):** empieza cuando presenta la solicitud de Parte B y termina después de los primeros 2 meses de inscripción en Parte B. Solo para quienes **no** tienen derecho a Parte A sin prima. Quien obtiene Parte A sin prima + Parte B por primera vez usa el ICEP (A2), no este SEP.
- **Regla de fecha efectiva (SEP coordinado):** 1.º del mes siguiente a la recepción de la solicitud por el plan.
- **Qué verificar:** cliente — ¿se inscribió en Parte B en el GEP (ene–mar)? ¿cuándo empieza su Parte B? ¿tiene Parte A sin prima?; MARx — fechas de derecho a A y B.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.3 y §30.2 (ejemplo Sr. Jones); Essence 2026 Job Aid (pág. Part B).

---

# PARTE B — TODOS LOS SEP DE CMS (§30.6 de la guía de inscripción)

**Aplica:** salvo que se indique lo contrario, cada SEP aplica **en 2026 y en 2027 sin cambios** en elegibilidad, ventana o fecha efectiva. Las diferencias 2026→2027 están marcadas en el campo **Aplica** de cada entrada.

## B1. SEP65 — cumplir 65 años (30.6.1)

- **Código:** tipo `S` + razón `33` (BENES AGE 65). Atestación OEC: `12J`.
- **Nombre en inglés:** SEP for individuals age 65 (SEP65)
- **Nombre en español:** SEP por cumplir 65 años
- **Categoría:** SEP
- **Elegibilidad:** persona elegible para MA que eligió un plan MA (que no sea MSA) durante el IEP de Parte B alrededor de su cumpleaños 65. Permite salir de ese plan MA y volver a Original Medicare en cualquier momento durante los 12 meses que empiezan en la fecha efectiva de la cobertura en el plan MA. **No** aplica a quien ya tenía Medicare antes de los 65 (p. ej., por discapacidad).
- **Regla de ventana:** 12 meses desde la fecha efectiva de la cobertura en el plan MA.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción de la solicitud. SEP coordinado de Part D: si sale de un MA-PD, puede (no está obligado) usar este mismo SEP para inscribirse en un PDP standalone, **al mismo tiempo** que usa el SEP65.
- **Qué verificar:** MARx — fecha efectiva del plan MA y que fue su primer MA en el IEP de los 65; cliente — ¿tenía Medicare antes de los 65?
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.1; guía CY2027 §30.6.1 (igual).

## B2. Derecho retroactivo a Medicare (30.6.2)

- **Código:** tipo `S` + razón `32` (RETRO ENTITLEMENT DETERM). Atestación OEC: `RET`.
- **Nombre en inglés:** SEP for individuals whose Medicare entitlement determination was made retroactively
- **Nombre en español:** SEP por determinación retroactiva del derecho a Medicare
- **Categoría:** SEP
- **Elegibilidad:** persona a la que se le reconoce el derecho a Medicare con fecha retroactiva (p. ej., determinación demorada por la SSA o no recibida a tiempo) y que no tuvo oportunidad de elegir un plan MA durante su ICEP.
- **Regla de ventana:** empieza el mes en que recibe el aviso de la determinación retroactiva; termina 2 meses calendario después del mes en que recibe el aviso.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la elección, pero nunca antes del 1.º del mes en que recibió el aviso.
- **Qué verificar:** cliente — fecha del aviso de la SSA; MARx — fechas de derecho a A y B.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.2; guía CY2027 §30.6.2 (igual).

## B3. Inscribirse en Parte B durante el GEP (30.6.3)

- **Código:** tipo `S` + razón `34` (PART B GEP ENROLLMENT). Atestación OEC: `PRE`.
- **Nombre en inglés:** SEP for individuals who enroll in Part B during the Part B GEP
- **Nombre en español:** SEP por inscribirse en Parte B durante el GEP
- **Categoría:** SEP
- **Elegibilidad:** persona que **no** tiene derecho a Parte A sin prima y se inscribe en Parte B durante el GEP (1 ene–31 mar). Permite inscribirse en un PDP o en un MA-PD. (Quien obtiene Parte A sin prima + Parte B por primera vez usa el ICEP, no este SEP.)
- **Regla de ventana:** empieza cuando presenta la solicitud de Parte B; termina después de los primeros 2 meses de inscripción en Parte B.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción de la solicitud por el plan.
- **Qué verificar:** cliente — ¿se inscribió en Parte B en el GEP? ¿tiene Parte A sin prima?; MARx — fechas de derecho.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.3; guía CY2027 §30.6.3 (igual). Ver también A6.

## B4. Derecho de prueba Medigap — salir del primer MA (30.6.4)

- **Código:** tipo `S` + razón `29` (DROP MEDIGAP IN TRIAL PERIOD). Atestación OEC: `12G`.
- **Nombre en inglés:** SEP for individuals who terminated a Medigap policy upon enrolling for the first time in an MA plan and are still in a trial period
- **Nombre en español:** SEP por período de prueba de Medigap (derecho de prueba)
- **Categoría:** SEP
- **Elegibilidad:** persona que canceló su póliza Medigap al inscribirse por primera vez en un plan MA y sigue en el "período de prueba" de 12 meses, con derecho a emisión garantizada de Medigap (Sección 1882(s)(3)(B)(v) de la Ley). Una sola elección para salir de su primer plan MA y volver a Original Medicare, en cualquier momento del año.
- **Regla de ventana:** el SEP de MA empieza en la fecha efectiva de la inscripción en el plan MA y termina después de 12 meses de inscripción. SEP coordinado de Part D: empieza el mes en que sale del MA-PD y dura 2 meses adicionales (elección única a un PDP).
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción de la solicitud.
- **Qué verificar:** cliente — ¿canceló Medigap al entrar al primer MA? ¿sigue dentro de los 12 meses? ¿tiene derecho a emisión garantizada?; MARx — fecha efectiva del MA y si es su primer MA.
- **Específico de estado:** parcialmente — los derechos de emisión garantizada de Medigap y las protecciones adicionales varían por estado (varios estados tienen reglas propias de cumpleaños/aniversario); verificar la norma del estado del cliente.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.4; guía CY2027 §30.6.4 (igual).

## B5. Personas institucionalizadas — LTC (30.6.5)

- **Código:** tipo `S` + razón `31` (INSTITUTIONAL INDIVIDUAL). Atestaciones OEC: `IND` (PDP), `LT2`/`LTC` (MA). **Ojo:** el memo CMS 2021 listaba el 31 como "ELIGIBLE FOR AN ADD PART D IEP"; el uso actual del 31 es LTC (verificado en la tabla Oracle 2025 y en la atestación OEC `IND`→31). El IEP adicional de Part D ahora usa el tipo `F` (IEP2) y su SEP coordinado de MA usa `S + 41`.
- **Nombre en inglés:** SEP for individuals who are institutionalized
- **Nombre en español:** SEP por estar institucionalizado (hogar de ancianos / LTC)
- **Categoría:** SEP
- **Elegibilidad:** persona que se muda a, reside en, o se muda fuera de una institución (definición de 42 CFR §422.2). Es un SEP de Part D: permite inscribirse en o salir de un plan Part D.
- **Regla de ventana:** empieza cuando se muda a o fuera de la institución, continúa mientras reside en ella, y termina 2 meses calendario después del mes en que se muda fuera.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción; una elección con este SEP **nunca** puede ser efectiva antes del 1.º del mes en que empieza su residencia en la institución.
- **Qué verificar:** cliente — nombre de la institución, fecha de ingreso/salida; MARx — inscripción actual. (No confundir con OEPI, que es el período abierto de MA para institucionalizados, código `T`.)
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.5; guía CY2027 §30.6.5 (igual); memo CMS 2021 Attachment F; tabla Oracle 2025.

## B6. Usar OEPI para salir de un MA-PD — SEP coordinado de Part D (30.6.6)

- **Código:** tipo `S` + razón `26` (MA OEPI DISENROLL FROM MA). Atestación OEC: `IIP`.
- **Nombre en inglés:** SEP for individuals who use the OEPI to disenroll from an MA-PD plan
- **Nombre en español:** SEP coordinado de Part D al usar OEPI para salir de un MA-PD
- **Categoría:** SEP (coordinado)
- **Elegibilidad:** persona que usa el OEPI de MA (código `T`) para salir de un plan MA que incluye Part D. Le permite inscribirse en un PDP standalone.
- **Regla de ventana:** empieza el 1.º del mes en que solicita la baja del plan MA; termina 2 meses calendario después del mes en que terminó la inscripción en el MA.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción de la solicitud, pero no antes del mes en que empieza la residencia en la institución.
- **Qué verificar:** MARx — inscripción MA-PD y fecha de baja; cliente — fecha de solicitud de baja.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.6 y §30.5; guía CY2027 (igual).

## B7. Dual / LIS — SEP mensual de Part D (30.6.7)

- **Código:** tipo de elección `L` (Dual or LIS SEP; el nombre "quarterly/trimestral" que aún aparece en algunas tablas es obsoleto — desde 2025 es mensual). Atestación OEC: `MDE`. **No** lleva código de razón numérico.
- **Nombre en inglés:** SEP for dual- or other LIS-eligible individuals
- **Nombre en español:** SEP mensual para duales y beneficiarios de Extra Help (LIS)
- **Categoría:** SEP
- **Elegibilidad:** persona con doble elegibilidad total ("full-benefit dual"), doble elegibilidad parcial ("partial-benefit dual": QMB, SLMB, QI, QDWI) u otro beneficiario elegible para LIS (Extra Help). Permite inscribirse **una vez por mes** en cualquier PDP standalone. **No** permite inscribirse en planes MA-PD ni cambiar entre planes MA-PD.
- **Regla de ventana:** una vez por mes, todo el año.
- **Regla de fecha efectiva:** 1.º del mes siguiente.
- **Qué verificar:** MARx — estatus dual/LIS vigente y bandera de "at-risk" (ver abajo); Sunfire — atestación `MDE`.
- **Restricción importante:** NO es elegible quien haya sido identificado como beneficiario "at-risk" o "potential at-risk" (programa de manejo de medicamentos de Part D). La limitación empieza con el aviso inicial del plan y dura hasta 60 días después del aviso (si el plan determina que no es at-risk), 12 meses (si se determina at-risk), 24 meses (si se extiende) o hasta que se retire la identificación o se gane una apelación.
- **Específico de estado:** parcialmente — Medicaid lo administra cada estado; el estatus dual y el nivel de LIS dependen de la determinación del estado. Verificar en MARx y en el sistema de elegibilidad de Medicaid del estado.
- **Aplica:** 2026 y 2027 (sin cambios; en vigor desde el 1 ene 2025, regla final CY2025 CMS-4205-F).
- **Fuente:** Guía CMS CY2026 §30.6.7; guía CY2027 §30.6.7 (igual); CMS fact sheet regla final CY2025 (CMS-4205-F).

## B8. Ganar, perder o cambiar estatus dual / LIS (30.6.8)

- **Código:** tipo de elección `U` (Dual or LIS SEP). Atestaciones OEC: `MCD` (cambio de Medicaid), `NLS` (cambio de Extra Help). **No** lleva código de razón numérico.
- **Nombre en inglés:** SEP for individuals who gain, lose, or have a change in their dual- or LIS-eligible status
- **Nombre en español:** SEP por cambio en el estatus dual o de LIS
- **Categoría:** SEP
- **Elegibilidad:** persona con doble elegibilidad total u otro elegible para LIS que: obtiene elegibilidad para cualquier tipo de asistencia del Título XIX (Medicaid) o LIS; pierde esa elegibilidad; o cambia su nivel de asistencia (p. ej., deja de recibir Medicaid pero sigue con LIS; cambia su costo compartido; obtiene más beneficios de Medicaid). Es un SEP de Part D.
- **Regla de ventana:** una sola elección, dentro de los **3 meses** siguientes a cualquiera de los cambios o a la notificación del cambio, lo que sea más tarde.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción. Nota: usar este SEP no cuenta para el SEP mensual del B7.
- **Qué verificar:** MARx — cambio de estatus dual/LIS y fecha; cliente — fecha del aviso del estado o de la SSA.
- **Específico de estado:** sí — la determinación de Medicaid y sus cambios los hace el estado; verificar en el sistema estatal.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.8; guía CY2027 §30.6.8 (igual).

## B9. SPAP — pertenecer a un SPAP o perder la elegibilidad (30.6.9)

- **Código:** tipo `S` + razón `38` (QUALIFIED / LOSE SPAP ELIG). Atestación OEC: `PAP`.
- **Nombre en inglés:** SEP for individuals who belong to a qualified SPAP or who lose SPAP eligibility
- **Nombre en español:** SEP por SPAP (Programa Estatal de Asistencia Farmacéutica)
- **Categoría:** SEP
- **Elegibilidad:** persona que pertenece a un SPAP calificado (o el estado actuando como su representante autorizado) puede pedir inscribirse en un PDP o MA-PD **una vez por año calendario**. También hay SEP por tiempo limitado tras perder la elegibilidad para el SPAP.
- **Regla de ventana:** empieza cuando se inscribe en el SPAP; tras perder la elegibilidad, dura 2 meses calendario adicionales después del mes de la pérdida o de la notificación de la pérdida, lo que sea más tarde.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** cliente — ¿está en un SPAP? ¿cuándo lo perdió / le avisaron?; verificar que el programa sea un SPAP calificado (Capítulo 14 del Manual de Beneficio de Medicamentos de Part D).
- **Específico de estado:** **SÍ — es el SEP estatal por excelencia.** Solo existe SPAP en los estados que lo tienen. Estados con SPAP activo en 2026 (según fuentes de terceros verificadas en ago 2026; CMS no publica lista actualizada): Pennsylvania (PACE y PACENET), New Jersey (PAAD y Senior Gold), New York (EPIC), Vermont (VPharm), Wisconsin (SeniorCare), Massachusetts (Prescription Advantage), Maryland (SPDAP), Maine (Low Cost Drugs for the Elderly or Disabled, DEL), Rhode Island (RIPAE), Missouri (MORx), Montana (Big Sky Rx), Indiana (HoosierRx), Delaware (DPAP). Connecticut también aparece en algunas listas 2026. La lista de contactos SPAP de CMS está desactualizada (incluye programas extintos). Massachusetts: Prescription Advantage cerró a nuevos solicitantes el 11 sep 2026 (según Brevy; no verificado en fuente oficial).
- **Aplica:** 2026 y 2027 (sin cambios en la regla federal; los programas estatales pueden cambiar — verificar cada año el SPAP del estado).
- **Fuente:** Guía CMS CY2026 §30.6.9; guía CY2027 §30.6.9 (igual); lista SPAP Brevy/CoveredUSA 2026.

## B10. Plan o contrato terminado o no renovado, incl. reducción de área (30.6.10)

- **Códigos:** tipo `S` + razón `12` (TERM/CNTRCT MOD MUTUAL CONSENT — no renovaciones, reducciones de área, terminación/modificación por mutuo consentimiento) o `S + 11` (CMS TERM OF CONTRACT — terminación iniciada por CMS). Atestaciones OEC: `EOC` (razón 12), `MYT` (razón 11).
- **Nombre en inglés:** SEPs for individuals whose plan or contract is terminated or non-renewed, including service area reductions
- **Nombre en español:** SEP por terminación o no renovación del plan o contrato
- **Categoría:** SEP
- **Elegibilidad:** persona cuyo plan o contrato MA o Part D fue terminado o no renovado, o cuyo plan dejará de cubrir su área (reducción de área de servicio), o que recibió aviso de terminación o reducción inminente. **No** aplica a consolidaciones de planes (no son terminaciones ni no renovaciones).
- **Regla de ventana:**
  - **A. No renovación (efectiva 1 de enero):** empieza el **8 de diciembre** del año del contrato y termina el **último día de febrero** siguiente.
  - **B. Terminación o modificación por el plan o por mutuo consentimiento:** empieza 2 meses antes de la fecha efectiva de la terminación y termina **1 mes después del mes de la terminación**. (Corrección 2027: la guía CY2027 publicada el 25 ago 2026 decía por error "2 meses después"; CMS la corrigió el 21 sep 2026 a "1 mes después" — igual que la guía CY2026.)
  - **C. Terminación del contrato por CMS:** empieza 1 mes antes de la fecha efectiva de la terminación y termina 2 meses después de la fecha efectiva de la terminación. Puede haber terminación a mitad de mes si CMS termina de inmediato.
- **Regla de fecha efectiva:**
  - A: solicitudes del 8–31 dic → efectiva 1 ene; en enero → 1 feb; en febrero → 1 mar.
  - B: el beneficiario puede pedir efectiva el mes después del aviso, o hasta 2 meses después de la fecha efectiva de la terminación; nunca antes de la fecha en que el nuevo plan recibe la solicitud. Si no elige antes de la terminación, pasa a Original Medicare (Parte C) o queda dado de baja (Parte D), pero el SEP sigue 1 mes más para elegir (efectiva prospectiva, no retroactiva). Ejemplo CMS: contrato termina 30 abr → SEP del 1 mar al 31 may; puede elegir efectiva 1 abr, 1 may o 1 jun.
  - C: puede elegir efectiva hasta 3 meses después del mes de la terminación. Ejemplo CMS: CMS termina contrato el 30 jun → SEP del 1 jun al 31 ago; puede elegir 1 jul, 1 ago o 1 sep.
- **Qué verificar:** cliente — carta/aviso de no renovación o terminación (fecha efectiva); MARx — plan actual y fecha de baja; Sunfire — atestación `EOC` o `MYT`.
- **Específico de estado:** no (la terminación es por plan/contrato, aunque el área afectada sea estatal).
- **Aplica:** 2026 y 2027 (sin cambios de fondo; ver la nota de la corrección del 21 sep 2026 en B).
- **Fuente:** Guía CMS CY2026 §30.6.10; guía CY2027 §30.6.10 (igual tras la corrección); MHK, "CMS Releases CY 2027 MA and Part D Enrollment and Disenrollment Guidance" (corrección 21 sep 2026).

## B11. Cost plan que no renueva en su área (30.6.11)

- **Código:** tipo `S` + razón `28` (COST PLANS NON-RENEWALS).
- **Nombre en inglés:** SEP for individuals who are enrolled in a cost contract that is non-renewing for the area in which the enrollee resides
- **Nombre en español:** SEP por cost plan que no renueva en su área
- **Categoría:** SEP
- **Elegibilidad:** persona inscrita en un plan de costo (cost plan) de Medicare cuyo contrato no se renueva para el área donde reside.
- **Regla de ventana:** empieza el 8 de diciembre del año del contrato y termina el último día de febrero del año siguiente.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción (mismo patrón que B10.A).
- **Qué verificar:** cliente — aviso de no renovación del cost plan; MARx — inscripción actual.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.11; guía CY2027 §30.6.11 (igual).

## B12. PACE (30.6.12)

- **Código:** tipo `S` + razón `27` (PACE). Atestación OEC: `PAC`.
- **Nombre en inglés:** SEP for individuals in the Program of All-inclusive Care for the Elderly (PACE)
- **Nombre en español:** SEP por PACE
- **Categoría:** SEP
- **Elegibilidad:** persona en PACE que quiere salir de PACE e inscribirse en un plan MA o Part D; o persona en MA y/o Part D que quiere salir e inscribirse en una organización PACE.
- **Regla de ventana:** (a) de PACE a MA/Part D: empieza en la fecha efectiva de la baja de PACE; termina 2 meses calendario después de la fecha efectiva de la baja. (b) de MA/Part D a PACE: empieza en la fecha efectiva de la baja del plan MA o Part D; termina 2 meses calendario después de esa fecha.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** cliente — fecha efectiva de baja de PACE o del plan; la organización PACE debe confirmar elegibilidad para PACE.
- **Específico de estado:** sí — PACE solo existe donde hay organizaciones PACE autorizadas por el estado; disponibilidad por estado/condado.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.12; guía CY2027 §30.6.12 (igual).

## B13. Perder el estatus de necesidades especiales — salir de un SNP (30.6.13)

- **Código:** tipo `S` + razón `35` (LOSS OF SNP). Atestación OEC: `SNP`.
- **Nombre en inglés:** SEP for individuals who lose special needs status
- **Nombre en español:** SEP por perder el estatus de necesidades especiales (salir de un SNP)
- **Categoría:** SEP
- **Elegibilidad:** persona inscrita en un Special Needs Plan (SNP) que ya no cumple el estatus de necesidades especiales para seguir en el SNP. Permite inscribirse en un plan MA. CMS también da un SEP coordinado de Part D para inscribirse en un PDP.
- **Regla de ventana:** empieza el mes en que cambia el estatus de necesidades especiales; termina 3 meses calendario después de la fecha efectiva de la baja involuntaria del SNP.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción. **No confundir con el "deeming period" (elegibilidad continua presunta):** es otro reloj — el plan puede aplicar una política de 1 a 6 meses; el período de presunción empieza el 1.º del mes siguiente a que el plan tenga la información de la pérdida **y** la comunique al miembro (guía CY2027 §60.2.4; p. ej., si el plan recibe la información y avisa en marzo 2027, el deeming empieza el 1 de abril). El deeming no cura una inscripción que fue inelegible desde el inicio.
- **Qué verificar:** MARx — baja involuntaria del SNP y fecha efectiva; cliente — aviso del plan; verificar la política de deeming del plan.
- **Específico de estado:** no (el estatus lo determina el plan/estado según el tipo de SNP; D-SNP depende de Medicaid estatal).
- **Aplica:** 2026 y 2027 (sin cambios; la aclaración del deeming está en la guía CY2027 §60.2.4).
- **Fuente:** Guía CMS CY2026 §30.6.13; guía CY2027 §30.6.13 y §60.2.4.

## B14. Elegible o no elegible para un C-SNP (30.6.14)

- **Código:** tipo `S` + razón `30` (CHRONIC CARE C-SNP). Atestación OEC: `CSN`.
- **Nombre en inglés:** SEP for individuals who are eligible or are found ineligible to enroll in a C-SNP
- **Nombre en español:** SEP por C-SNP (condición crónica)
- **Categoría:** SEP
- **Elegibilidad:** persona con condiciones crónicas graves o incapacitantes que: (a) quiere inscribirse en un C-SNP diseñado para esas condiciones; (b) quiere inscribirse en otro C-SNP enfocado en una condición que su C-SNP actual no cubre; (c) tras inscribirse en un C-SNP, se determina que no tiene la condición necesaria (la verificación posterior con el proveedor no confirmó la evaluación previa) y quiere inscribirse en otro MA-PD o MA-only.
- **Regla de ventana:** (a)(b) disponible mientras tenga la(s) condición(es) calificante(s); termina al inscribirse en el C-SNP. (c) empieza el mes en que el plan le notifica la falta de elegibilidad; termina 2 meses calendario después del mes de la notificación.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción. Hay SEP coordinado de Part D para inscribirse en un PDP.
- **Qué verificar:** cliente — diagnóstico/condición crónica y verificación del proveedor; plan — confirmación de elegibilidad para el C-SNP.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.14; guía CY2027 §30.6.14 (igual).

## B15. Salir de un cost plan con Part D opcional suplementaria (30.6.15)

- **Código:** tipo `S` + razón `36` (COST DISENRL OR OPT SUP PART D). Atestación OEC: `OSD`.
- **Nombre en inglés:** SEP for individuals disenrolling from a cost plan with optional supplemental Part D benefits
- **Nombre en español:** SEP por salir de un cost plan con beneficio opcional de Part D
- **Categoría:** SEP (solo Part D)
- **Elegibilidad:** persona inscrita en un cost plan de Medicare con beneficio opcional suplementario de Part D bajo ese contrato, que sale del cost plan y quiere elegir un plan Part D.
- **Regla de ventana:** **Discrepancia de fuentes (anotada):** la guía CMS (CY2026 §30.6.15 y CY2027 §30.6.15) dice que empieza el mes en que pide la baja del cost plan y termina 2 meses calendario después del mes en que pidió la baja. El reglamento 42 CFR 423.38(c)(19)(ii) mide el plazo desde el mes en que terminó la inscripción en el cost plan y termina el SEP antes si hace una elección de inscripción. Ambas fechas pueden diferir. Registrar la fecha de solicitud y la fecha real de fin de inscripción, y pedir aclaración al plan o a CMS antes de confiar en el plazo más largo. No tratar el manual como enmienda del reglamento.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** cliente — fecha de solicitud de baja y fecha efectiva de fin del cost plan; MARx — inscripción actual.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios; la discrepancia existe en ambos años).
- **Fuente:** Guía CMS CY2026 §30.6.15; guía CY2027 §30.6.15; 42 CFR 423.38(c)(19)(ii); Informed+Choice, guía SEP 2027 (nota de discrepancia verificada 4 nov 2026).

## B16. Cobertura patrocinada por empleador o sindicato — EGHP (30.6.16)

- **Código:** tipo de elección `W` (EGHP SEP). Atestación OEC: `LEC`. **No** lleva código de razón numérico.
- **Nombre en inglés:** SEP for individuals who elect into or out of employer sponsored coverage
- **Nombre en español:** SEP por cobertura de empleador o sindicato (EGHP)
- **Categoría:** SEP
- **Elegibilidad:** persona que: se inscribe en un plan MA o Part D patrocinado por empleador/sindicato; sale de un plan MA o Part D patrocinado por empleador (EGHP) y se inscribe en otro plan MA o Part D; sale de cualquier cobertura patrocinada por empleador (incluido COBRA) para inscribirse en un MA o Part D; o sale de un MA o Part D para tomar cobertura patrocinada por empleador de cualquier tipo.
- **Regla de ventana:** normalmente empieza cuando el EGHP permite hacer cambios (p. ej., "open season" del empleador/sindicato). Termina 2 meses después del mes en que termina la cobertura del empleador o sindicato de cualquier tipo, o cuando se usa para salir de un MA o Part D.
- **Regla de fecha efectiva:** el beneficiario puede pedir efectiva hasta 3 meses después del mes en que hace la elección; pero nunca antes del 1.º del mes siguiente al mes de la elección ni antes del 1.º de su derecho a Partes A y B.
- **Qué verificar:** cliente — fecha en que termina la cobertura del empleador (carta del empleador), tipo de cobertura (activo, jubilado, COBRA); MARx — inscripción actual.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.16; guía CY2027 §30.6.16 (igual).

## B17. Pérdida involuntaria de cobertura acreditable de medicamentos (30.6.17)

- **Código:** tipo `S` + razón `22` (INVOL LOSS OF CRED CVG). Atestación OEC: `LCC`.
- **Nombre en inglés:** SEP for individuals who involuntarily lose creditable prescription drug coverage
- **Nombre en español:** SEP por pérdida involuntaria de cobertura acreditable de medicamentos
- **Categoría:** SEP
- **Elegibilidad:** persona que pierde involuntariamente su cobertura acreditable de medicamentos recetados, incluida una reducción del nivel de cobertura tal que ya no es acreditable (según 42 CFR §423.56(a)). Permite inscribirse en un PDP. **No** es pérdida involuntaria si fue por no pagar la prima.
- **Regla de ventana:** empieza cuando le notifican la pérdida (o reducción) de la cobertura acreditable; termina 2 meses calendario después de que ocurra la pérdida/reducción o de que reciba el aviso, lo que sea más tarde.
- **Regla de fecha efectiva:** PDP: 1.º del mes siguiente a la solicitud o, si lo pide, más tarde, pero no más de 2 meses desde el fin del SEP. SEP coordinado de MA: permite inscribirse en un MA-PD con la misma ventana; la fecha efectiva puede ser hasta 3 meses prospectiva.
- **Qué verificar:** cliente — carta/aviso de pérdida de cobertura (¿era acreditable? ¿la pérdida fue involuntaria? ¿cuándo la recibió?); verificar que no fue por falta de pago de prima.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.17; guía CY2027 §30.6.17 (igual).

## B18. No le informaron adecuadamente de la pérdida de cobertura acreditable (30.6.18)

- **Código:** tipo `S` + razón `90` (MISINFORM CREDITABLE STATUS). Atestación OEC: `CRE`. **Requiere aprobación de CMS (caso por caso).**
- **Nombre en inglés:** SEP for individuals who were not adequately informed of a loss of creditable prescription drug coverage
- **Nombre en español:** SEP por no haber sido informado adecuadamente de la pérdida de cobertura acreditable
- **Categoría:** SEP (aprobación CMS)
- **Elegibilidad:** persona elegible para Medicare a la que una entidad obligada a dar el aviso no le informó adecuadamente del estatus acreditable de su cobertura, o de la pérdida de cobertura acreditable (o de que nunca tuvo cobertura acreditable). CMS determina la elegibilidad caso por caso.
- **Regla de ventana:** empieza el mes en que CMS determina que es elegible; termina 2 meses calendario después del mes de la determinación de CMS.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción (regla general de SEP).
- **Qué verificar:** remitir a 1-800-MEDICARE; el agente **no** determina este SEP. Guardar la determinación de CMS y el número de caso.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027. **CAMBIO 2027:** desde el 1 ene 2027 (regla final CY2027), para usar este SEP el beneficiario debe obtener la aprobación de CMS **a través de un mecanismo de elección operado por CMS** (p. ej., 1-800-MEDICARE); el plan debe indicar que la elección puede requerir aprobación de CMS por ese mecanismo o mediante el aviso con instrucciones. En 2026 ya se requería aprobación de CMS, pero sin esta limitación expresa del mecanismo operado por CMS.
- **Fuente:** Guía CMS CY2026 §30.6.18; guía CY2027 §30.6.18; regla final CY2027 (resumen Sheppard Mullin / Legal500, 2026); tabla Oracle 2025 (código 90).

## B19. Salir de Part D para tomar/mantener otra cobertura acreditable (30.6.19)

- **Código:** tipo `S` + razón `24` (PART D DISENR FOR OTH CRED CVG).
- **Nombre en inglés:** SEP for individuals who disenroll from Part D to enroll in or maintain other creditable coverage
- **Nombre en español:** SEP por salir de Part D para tomar otra cobertura acreditable
- **Categoría:** SEP (baja)
- **Elegibilidad:** persona inscrita en un plan Part D que sale de ese plan para inscribirse en o mantener otra cobertura acreditable de medicamentos (p. ej., TRICARE o VA). Quien sale de un MA-PD con este SEP también puede elegir Original Medicare o inscribirse en un MA-only.
- **Regla de ventana:** empieza con la baja del plan Part D; termina el 1.º del mes siguiente al mes en que el plan recibe la solicitud de baja.
- **Regla de fecha efectiva:** la baja es efectiva el 1.º del mes siguiente a la recepción de la solicitud.
- **Qué verificar:** cliente — ¿qué otra cobertura acreditable tiene (VA, TRICARE, empleador)?; MARx — inscripción Part D actual.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.19; guía CY2027 §30.6.19 (igual).

## B20. Cambio permanente de residencia — mudanza (30.6.20)

- **Código:** tipo de elección `V` (Permanent change in residence SEP). Atestaciones OEC: `MOV` (mudanza), `RUS` (regreso a EE. UU. tras vivir fuera), `INC` (salida de prisión). **No** lleva código de razón numérico.
- **Nombre en inglés:** SEP for individuals who change permanent residence
- **Nombre en español:** SEP por cambio permanente de residencia (mudanza)
- **Categoría:** SEP
- **Elegibilidad:** persona que cambia su residencia permanente. Escenarios comunes: se muda fuera del área de servicio del plan (para MA, incluye salir de un área de continuación del MA); vivía fuera de EE. UU. y regresa; estaba encarcelada y es liberada; tiene nuevos planes MA o Part D disponibles por la mudanza permanente. Si ya estaba inscrita y se muda fuera del área, no necesita SEP para la baja involuntaria del plan anterior (ya no es elegible), pero sí para inscribirse en el nuevo.
- **Regla de ventana:** empieza (a) la fecha del cambio de residencia; (b) el mes anterior al cambio, si avisó al plan con anticipación; o (c) cuando es dado de baja por estar fuera del área más de 6 meses (Parte C) o 12 meses (Parte D) sin que el plan pueda confirmar su residencia. Termina 2 meses después del mes en que empieza, o 2 meses después del mes de la mudanza, lo que sea más tarde. Ejemplo CMS: avisa en mayo que se muda el 18 de junio a Arizona → SEP del 1 de mayo al 31 de agosto. Ejemplo 2: vive en Florida en Original Medicare sin PDP, se muda a Maryland el 3 de agosto → SEP del 1 de julio al 31 de octubre. Casos especiales de baja por ausencia prolongada: Parte C — el SEP empieza el 1.º del sexto mes de ausencia y termina el último día del octavo mes; Parte D — empieza el 1.º del mes 12 y termina el último día del mes 14.
- **Regla de fecha efectiva:** el beneficiario puede elegir efectiva hasta 3 meses después del mes en que el plan recibe la solicitud; pero nunca antes de la fecha de la mudanza al área nueva ni antes de que el plan reciba la solicitud.
- **Qué verificar:** cliente — **dirección permanente nueva exacta** (el plan debe verificar residencia en el área), fecha de la mudanza, ¿avisó con anticipación?; MARx — plan actual y área de servicio. **Política de Wellcare verificada:** la mudanza debe ser fuera del área de servicio actual; mudarse dentro del mismo condado o ZIP **no** califica. La fecha de liberación de prisión debe verificarse en los sistemas de CMS.
- **Específico de estado:** sí en la práctica — los planes disponibles dependen del estado/condado nuevo; el SEP en sí es federal.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.20; guía CY2027 §30.6.20 (igual); Wellcare Insider, "MOV-SEP Use Guidelines".

## B21. Error de un empleado federal (30.6.21)

- **Código:** tipo de elección `Y` (CMS or casework SEP) + razón de caso `Y2` (INVALID ENROLLMENT CASEWORK SEP — error de empleado federal). Atestación OEC: `OTH`. **Requiere determinación de CMS, caso por caso.**
- **Nombre en inglés:** SEP for individuals who are enrolled or not enrolled in Part D due to an error by a federal employee
- **Nombre en español:** SEP por error de un empleado federal
- **Categoría:** SEP (aprobación CMS)
- **Elegibilidad:** persona cuya inscripción o no inscripción en un plan Part D (incluido MA-PD) fue errónea debido a una acción, inacción o error de un empleado federal. CMS lo determina caso por caso.
- **Regla de ventana:** empieza el mes en que CMS aprueba el SEP; termina 2 meses calendario después del mes de la aprobación.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción (regla general de SEP).
- **Qué verificar:** remitir a 1-800-MEDICARE; el agente **no** determina este SEP. Guardar la aprobación de CMS.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.21; guía CY2027 §30.6.21 (igual); tabla Oracle 2025 (código Y2).

## B22. Plan de 5 estrellas (30.6.22)

- **Código:** tipo de elección `R` (5 star SEP). Atestación OEC: `5ST`. **No** lleva código de razón numérico.
- **Nombre en inglés:** SEP for individuals who want to enroll in a 5-star plan
- **Nombre en español:** SEP por plan de 5 estrellas
- **Categoría:** SEP
- **Elegibilidad:** persona que quiere inscribirse en un plan MA o Part D con calificación general de 5 estrellas, si cumple los demás requisitos (p. ej., vivir en el área de servicio). Se puede usar para salir de un MA inscribiéndose en un plan 5 estrellas. Quien está en un MA-only o MA-PD coordinado y cambia a un PDP 5 estrellas pierde la cobertura MA y vuelve a Original Medicare. Quien se inscribe en un MA Private Fee-for-Service 5 estrellas sin medicamentos o en un cost plan 5 estrellas tiene SEP coordinado de Part D (ver B23). Si alguien en MA-PD o PDP se inscribe en un MA-only coordinado 5 estrellas, pierde Part D y debe esperar al siguiente período válido; pueden aplicar penalidades por inscripción tardía en Part D.
- **Regla de ventana:** el SEP empieza el **8 de diciembre** anterior al año del contrato y termina el **30 de noviembre** del año del contrato. Las fechas efectivas posibles son del 1 de enero al 1 de diciembre del año en que el plan tiene 5 estrellas. **Solo una inscripción por año de contrato con este SEP.**
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** verificar en Medicare Plan Finder que el plan destino tenga 5 estrellas **para ese año de contrato** y esté disponible en el condado del cliente; cliente — ¿ya usó el SEP 5 estrellas este año? **Dato 2027:** para 2027, 15 contratos MA-PD tienen 5 estrellas (de 508 calificados) y **ningún** PDP standalone tiene 5 estrellas (CMS, Star Ratings fact sheet 8 oct 2026).
- **Específico de estado:** sí en la práctica — la disponibilidad de planes 5 estrellas varía por condado/estado.
- **Aplica:** 2026 y 2027 (reglas sin cambios; las ventanas son: para planes 5 estrellas 2026: 8 dic 2025–30 nov 2026; para planes 5 estrellas 2027: 8 dic 2026–30 nov 2027).
- **Fuente:** Guía CMS CY2026 §30.6.22; guía CY2027 §30.6.22 (igual); CMS 2027 Star Ratings fact sheet (8 oct 2026, vía Abilla Advisors).

## B23. Usar el SEP 5 estrellas para entrar a un plan sin Part D — SEP coordinado (30.6.23)

- **Código:** **código no encontrado** en las fuentes consultadas. El memo CMS 2015 listaba `06` (5-STAR NO PART D), pero el 06 **no** aparece en el memo CMS 2021 ni en la tabla Oracle 2025. **Verificar en PCUG Tabla 3-8 o en Sunfire antes de usar; no inventar el código.**
- **Nombre en inglés:** SEP for individuals who use the 5-star SEP to enroll in a plan without Part D
- **Nombre en español:** SEP coordinado de Part D tras usar el SEP 5 estrellas para un plan sin Part D
- **Categoría:** SEP (coordinado)
- **Elegibilidad:** persona que usa el SEP 5 estrellas (B22) para inscribirse en un plan MA Private Fee-for-Service 5 estrellas sin beneficios de Part D, o en un cost plan de la Sección 1876, y quiere inscribirse en un PDP o en el beneficio opcional suplementario de Part D del cost plan, si lo ofrece. El PDP elegido con este SEP **no** tiene que tener 5 estrellas. **No** aplica si se inscribe en un MA-only coordinado 5 estrellas (42 CFR 423.30(b) lo impide; debe esperar al siguiente período válido).
- **Regla de ventana:** empieza el mes en que usa el SEP 5 estrellas; termina 2 meses calendario después del mes en que usó el SEP 5 estrellas.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** cliente — ¿usó el SEP 5 estrellas este mes? ¿el plan destino es PFFS sin Part D o cost plan (no MA coordinado)?
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.23; guía CY2027 §30.6.23 (igual); memo CMS 2015 (código 06, obsoleto/no confirmado).

## B24. Materiales en formato accesible (30.6.24)

- **Código:** tipo `S` + razón `21` (ACCESSIBLE FRMT RECEIPT DELAY). Atestación OEC: `ACC`.
- **Nombre en inglés:** SEP for individuals who requested materials in an accessible format
- **Nombre en español:** SEP por materiales en formato accesible
- **Categoría:** SEP
- **Elegibilidad:** persona que pidió avisos o información en formato accesible (Braille, audio, datos, etc., según la Sección 504 de la Rehabilitation Act) y no los recibió en el mismo plazo en que se dieron a quienes no pidieron formato accesible. Le permite tener el mismo tiempo para decidir y hacer la(s) misma(s) elección(es) que podía hacer antes de recibir la información accesible.
- **Regla de ventana:** empieza al final del período de elección durante el cual quería hacer la elección; continúa al menos por el tiempo que tome entregarle la información en formato accesible.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** el plan puede determinar la elegibilidad si se cumple el criterio, con documentación (registros del tiempo que tomó entregar la versión accesible). El beneficiario también puede llamar a 1-800-MEDICARE.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.24; guía CY2027 §30.6.24 (igual).

## B25. Desastre o emergencia declarado por entidad gubernamental (30.6.25)

- **Código:** tipo `S` + razón `01` (GOVT EMERGENCY OR DISASTER). Atestación OEC: `DST`. **El código `02` (COVID-19) está DESACTIVADO — no usar.**
- **Nombre en inglés:** SEP for individuals affected by a government-entity declared disaster or other emergency
- **Nombre en español:** SEP por desastre o emergencia declarado
- **Categoría:** SEP
- **Elegibilidad:** persona afectada por una emergencia o desastre mayor declarado por un gobierno federal, estatal o local. Debe cumplir **las tres**: (a) reside, o residía al inicio del período de elegibilidad, en un área con declaración de emergencia/desastre, **o** no reside en el área afectada pero depende de ayuda para decisiones de salud de alguien que sí reside allí; (b) era elegible para **otro** período de elección en el momento del período de elegibilidad del SEP; y (c) **no** hizo una elección durante ese otro período válido debido al desastre o emergencia. (Es decir: el desastre le impidió usar otro período que sí tenía; no es un derecho general a cambiar de plan.)
- **Regla de ventana:** empieza en la fecha de la declaración, la fecha de inicio del incidente, o la fecha de inicio indicada en la declaración, lo que sea **antes**. Termina 2 meses calendario completos después de: la fecha de fin indicada en la declaración; o la fecha en que se anuncia el fin del incidente; o, si no hay fecha, la fecha en que el incidente termina automáticamente según la ley estatal/local; o 1 año después de la fecha de inicio del SEP (o de su renovación/extensión). **Duración máxima:** 14 meses calendario completos después del inicio del SEP (si no se identifica fecha de fin), o la fecha de renovación/extensión de la declaración.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción. (Memo CMS 2017: las inscripciones por OEC con este SEP usan el código `OTH` con texto de "uso de CMS" indicando el evento climático; el plan usa el tipo `S`.)
- **Qué verificar:** verificar la declaración en fema.gov/disasters (áreas elegibles para asistencia individual y/o pública) y las fechas del incidente; cliente — ¿residía en el condado afectado? ¿qué otro período tenía y perdió por el desastre? **Política de UHC verificada:** el agente debe pedir prueba de residencia en el área afectada (licencia de conducir o factura de servicios con su dirección); en papel, seleccionar el código de tipo de elección SEP y escribir "FEMA" en el campo designado, sin importar qué entidad declaró; en JarvisEnroll, seleccionar el código de razón "Declared Disaster/Emergency". **Advertencia verificada (Highmark):** COVID-19 no crea un SEP automático; se exigen los dos requisitos (otro período vigente + no haber podido elegir por la emergencia).
- **Específico de estado:** **SÍ — por condado y estado.** Cada declaración FEMA cubre condados específicos; las listas de SEP por desastre de cada aseguradora (Aetna en Producer World, Anthem en Producer Toolbox, Cigna en su "Ongoing SEP Tracker", Wellcare en Centene Workbench, UHC en Jarvis) se actualizan por mes y estado. Verificar siempre la lista vigente.
- **Aplica:** 2026 y 2027 (sin cambios en la regla; las declaraciones concretas cambian con cada desastre).
- **Fuente:** Guía CMS CY2026 §30.6.25; guía CY2027 §30.6.25 (igual); memo CMS 28 sep 2017 (desastres); UHC Jarvis, "Special Election Period May be Available to Members Affected by Severe Weather" (28 oct 2026); tabla Oracle 2025 (01 activo, 02 desactivado).

## B26. Plan en administración judicial — receivership (30.6.26)

- **Código:** tipo `S` + razón `39` (PLAN IN RECEIVERSHIP). Atestación OEC: `REC`.
- **Nombre en inglés:** SEP for individuals enrolled in a plan placed in receivership
- **Nombre en español:** SEP por plan en administración judicial (receivership)
- **Categoría:** SEP
- **Elegibilidad:** persona inscrita en un plan de una MAO o patrocinador Part D que ha sido puesto en administración judicial por una autoridad reguladora estatal o territorial.
- **Regla de ventana:** empieza el mes en que la administración judicial es efectiva; continúa hasta que deje de estar en vigor o hasta que el afiliado haga una elección, lo que ocurra primero.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** el plan debe notificar a sus afiliados (cuando CMS lo indique) de su elegibilidad para este SEP y cómo usarlo. Verificar el aviso.
- **Específico de estado:** sí — la administración judicial la declara la autoridad reguladora del estado/territorio.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.26; guía CY2027 §30.6.26 (igual).

## B27. Plan de bajo rendimiento consistente — LPI (30.6.27)

- **Código:** tipo `S` + razón `40` (CMS ID CONSISTENT POOR PERF). Atestación OEC: `LPI`.
- **Nombre en inglés:** SEP for individuals enrolled in a plan identified as a consistent poor performer
- **Nombre en español:** SEP por plan de bajo rendimiento consistente
- **Categoría:** SEP
- **Elegibilidad:** persona inscrita en un plan identificado por CMS como de bajo rendimiento consistente, con el ícono de bajo rendimiento (plan con menos de 3 estrellas durante los últimos 3 años, según 42 CFR §§422.166(h)(1)(ii) y 423.186(h)(1)(ii)). Permite **una sola** elección para salir de ese plan a otro plan.
- **Regla de ventana:** existe mientras la persona está inscrita en el plan de bajo rendimiento; termina cuando hace una elección a un plan nuevo.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** verificar en Medicare Plan Finder / CMS que el plan tenga la designación de bajo rendimiento consistente para ese año. (Humana añadió los contratos PY2026 designados LPI a su job aid, pág. 18.)
- **Específico de estado:** no (la designación es por contrato/plan).
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.27; guía CY2027 §30.6.27 (igual); Humana Election Period Job Aid 3 mar 2026.

## B28. Violación del contrato por el plan (30.6.28)

- **Código:** tipo `S` + razón `92` (CONTRACT VIOLATION). Atestación OEC: `VIO`. **Requiere determinación de CMS.**
- **Nombre en inglés:** SEP for contract violations
- **Nombre en español:** SEP por violación del contrato
- **Categoría:** SEP (aprobación CMS)
- **Elegibilidad:** persona que demuestra ante CMS que su MAO o patrocinador Part D violó sustancialmente una disposición material del contrato en relación con ella, o tergiversó materialmente el plan al comunicarse con ella. Incluye, entre otros: tergiversar materialmente el plan al comercializarlo; no prestar a tiempo servicios médicamente necesarios cubiertos; no prestar servicios según estándares de calidad.
- **Regla de ventana:** empieza cuando CMS determina que ocurrió una violación. Si la persona no elige un plan nuevo de inmediato tras la determinación, tiene **90 días calendario** para hacer una elección. Puede pedir baja inmediata a Original Medicare o elegir un plan nuevo de inmediato.
- **Regla de fecha efectiva:** 1.º del mes siguiente al mes en que el nuevo patrocinador recibe la solicitud completa; también puede elegir efectiva en cualquiera de los 3 meses siguientes al mes de recepción; nunca antes de la fecha en que el patrocinador recibe la solicitud. CMS puede procesar una baja retroactiva caso por caso.
- **Qué verificar:** remitir a 1-800-MEDICARE; el agente **no** determina este SEP. Guardar la determinación de CMS.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027. **CAMBIO 2027:** desde el 1 ene 2027 (regla final CY2027), la aprobación de CMS debe obtenerse **a través de un mecanismo de elección operado por CMS**; el plan debe indicar que la elección puede requerir aprobación de CMS por ese mecanismo o mediante el aviso con instrucciones.
- **Fuente:** Guía CMS CY2026 §30.6.28; guía CY2027 §30.6.28; regla final CY2027 (resumen Sheppard Mullin / Legal500); tabla Oracle 2025 (código 92).

## B29. Baja por sanción de CMS (30.6.29)

- **Código:** tipo `S` + razón `23` (DISENROLL DUE TO CMS SANCTION). Atestación OEC: `SAN`. **Requiere aprobación de CMS / seguir el aviso.**
- **Nombre en inglés:** SEP for individuals who disenroll in connection with CMS sanction
- **Nombre en español:** SEP por sanción de CMS al plan
- **Categoría:** SEP (aprobación CMS)
- **Elegibilidad:** persona inscrita en un plan MA o Part D de una organización sancionada por CMS, que se da de baja en relación con el/los asunto(s) que dieron lugar a la sanción.
- **Regla de ventana:** empieza con la imposición de la sanción; termina cuando termina la sanción o cuando la persona hace una elección, lo que ocurra primero.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción. Los afiliados de un MA sancionado pueden elegir otro MA o salir a Original Medicare e inscribirse en un PDP; los de un PDP sancionado pueden elegir otro PDP.
- **Qué verificar:** CMS puede exigir al plan que notifique a los afiliados que, si creen estar afectados por el asunto de la sanción, pueden ser elegibles. Seguir las instrucciones del aviso autorizado por CMS. Remitir a 1-800-MEDICARE.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027. **CAMBIO 2027:** desde el 1 ene 2027 (regla final CY2027), la elección requiere aprobación de CMS a través de un mecanismo operado por CMS o según el aviso con instrucciones de elegibilidad.
- **Fuente:** Guía CMS CY2026 §30.6.29; guía CY2027 §30.6.29; regla final CY2027 (resumen Sheppard Mullin / Legal500).

## B30. Acción de inscripción iniciada por CMS o el Estado (30.6.30)

- **Código:** tipo de elección `X` (Administrative action SEP). Atestación OEC: `DIF`. **No** lleva código de razón numérico.
- **Nombre en inglés:** SEP for individuals who receive a notification of a CMS or State-initiated enrollment action
- **Nombre en español:** SEP por inscripción iniciada por CMS o el Estado (inscripción pasiva, automática, facilitada o reasignación)
- **Categoría:** SEP
- **Elegibilidad:** persona inscrita en un plan por CMS o un Estado (inscripción pasiva, auto-inscripción, inscripción facilitada, reasignación). Tiene SEP para salir del plan asignado e inscribirse en otro plan. Permite una sola elección.
- **Regla de ventana:** dentro de los **3 meses** siguientes a la fecha efectiva de la asignación o a la notificación de la asignación, lo que sea más tarde. Permite elegir antes de que la inscripción sea efectiva en el plan receptor o después de que empiece la cobertura. Si el aviso se envía después de que empiece la cobertura, el SEP termina 3 meses después de la fecha del aviso.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** cliente — aviso de asignación (fecha efectiva y fecha del aviso); MARx — inscripción asignada. Quien fue inscrito pasivamente por no renovación/terminación del plan también puede calificar para el SEP B10.
- **Específico de estado:** sí — las inscripciones pasivas/facilitadas las hacen los estados (p. ej., Medicaid managed care / MMP) según sus programas.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.30; guía CY2027 §30.6.30 (igual).

## B31. Baja involuntaria de MA-PD por perder la Parte B (30.6.31)

- **Código:** tipo `S` + razón `25` (INVOL DISENROLL LOSS OF PART B). Atestación OEC: `INV`.
- **Nombre en inglés:** SEP for individuals involuntarily disenrolled from an MA-PD plan due to loss of Part B
- **Nombre en español:** SEP por baja involuntaria de MA-PD por perder la Parte B
- **Categoría:** SEP (solo Part D)
- **Elegibilidad:** persona dada de baja involuntariamente de un MA-PD por perder la Parte B, pero que sigue teniendo derecho a la Parte A. (MA exige A y B; con solo Parte A sí se puede inscribir en un PDP.)
- **Regla de ventana:** empieza cuando le avisan de la pérdida de la Parte B; termina 2 meses calendario después del mes en que le avisaron de la pérdida.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** cliente — aviso de pérdida de Parte B y fecha; MARx — derecho a Parte A vigente.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.31; guía CY2027 §30.6.31 (igual).

## B32. No ciudadanos que obtienen presencia legal — ¡REEMPLAZADO en 2027! (30.6.32)

- **Código 2026:** tipo `S` + razón `37` (LAWFULLY PRESENT). Atestación OEC: `LAW`.
- **Código 2027:** **código no encontrado** para el SEP de reemplazo — verificar en PCUG Tabla 3-8 / Sunfire; no usar el 37 para elecciones 2027 sin confirmar.
- **Nombre en inglés (2026):** SEP for non-U.S. citizens who become lawfully present
- **Nombre en español (2026):** SEP por obtener presencia legal en EE. UU.
- **Categoría:** SEP
- **Elegibilidad 2026:** no ciudadano que obtiene presencia legal en EE. UU.; puede pedir inscripción en cualquier plan MA o Part D para el que sea elegible, incluido MA-PD.
- **Regla de ventana 2026:** empieza el mes en que obtiene la presencia legal; termina 2 meses calendario después del mes en que empieza la presencia legal.
- **Regla de fecha efectiva 2026:** 1.º del mes siguiente a la recepción.
- **Qué verificar (2026):** cliente — fecha en que obtuvo presencia legal; MARx — derecho a A/B.
- **Específico de estado:** no.
- **Aplica 2026:** sí, con la regla arriba.
- **CAMBIO 2027 — SEP REEMPLAZADO:** la regla final del Physician Fee Schedule CY2027 (9 nov 2026), que implementa la Sección 1899C (la restricción legal de elegibilidad data del 4 jul 2025, "One Big Beautiful Bill Act"), **reemplaza** el SEP de presencia legal por un **SEP de verificación de estatus de no ciudadano elegible / ciudadanía**, efectivo el **1 ene 2027**. La presencia legal por sí sola ya **no** basta: hay que aportar a la SSA evidencia suficiente del estatus calificante **y** recibir el aviso requerido de derecho/inscripción a Medicare. Categorías calificantes (según la guía citada): residentes permanentes legales, entrantes cubanos/haitianos y residentes del Compact of Free Association (COFA). **Ventanas 2027 (basadas en aviso, no en la fecha de presencia legal):** MA — aviso de derecho a Parte A **y** inscripción en Parte B, más 2 meses calendario después del mes del aviso. Part D — aviso de derecho a Parte A **o** inscripción en Parte B, más 2 meses calendario después del mes del aviso más temprano. Ambas requieren la evidencia de estatus de la SSA. **No usar la fecha de presencia legal del manual de agosto 2026 como disparador en 2027.**
- **Aplica 2027:** sí, pero **solo** en la versión de verificación de estatus descrita arriba; el SEP 2026 de presencia legal ya no aplica.
- **Fuente:** Guía CMS CY2026 §30.6.32; guía CY2027 §30.6.32 (texto de agosto 2026, anterior a la regla final PFS); regla final CY2027 Physician Fee Schedule (9 nov 2026, Federal Register) — resumida en Informed+Choice, "Medicare Special Election Periods 2027: Agent Guide" (verificado 18 nov 2026) y NASW, "Navigating Medicare Annual Enrollment for 2027" (nov 2026). **El texto completo de la regla final PFS no fue leído directamente; verificar el Federal Register antes de usar las ventanas 2027.**

## B33. Cambio significativo en la red de proveedores (30.6.33)

- **Código:** tipo `S` + razón `91` (PROVIDER NETWORK); variante de caso CMS: `Y3` (PROVIDER NETWORK CASEWORK SEP). Atestación OEC: `PRO`. **Requiere determinación de CMS.**
- **Nombre en inglés:** SEP for significant change in provider network
- **Nombre en español:** SEP por cambio significativo en la red de proveedores
- **Categoría:** SEP (determinación CMS)
- **Elegibilidad:** cuando CMS determina que un cambio en la red de proveedores de un plan es significativo, los afiliados afectados pueden inscribirse en otro plan MA o salir del plan MA a Original Medicare. Es elegible el afiliado asignado a, recibiendo atención de, o que haya recibido atención en los últimos 3 meses de un proveedor o centro que está siendo eliminado de la red del plan MA (o MA-PD).
- **Regla de ventana:** se puede usar **solo una vez** por cada cambio significativo en la red. Empieza el mes en que se notifica a los afiliados su elegibilidad para el SEP; termina 2 meses calendario después del mes en que se les notificó. SEP coordinado de Part D: empieza el mes de la notificación y dura 2 meses adicionales; permite una inscripción en un PDP (incluso después de haber pedido la baja del MA, o simplemente pidiendo la inscripción en el PDP, lo que da de baja automáticamente del MA).
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción.
- **Qué verificar:** el plan debe notificar a los afiliados (cuando CMS lo indique) de su elegibilidad y cómo usar el SEP. Verificar el aviso dirigido por CMS. Remitir a 1-800-MEDICARE si no hay aviso. **Importante 2027:** CMS **no** finalizó el SEP general propuesto para cuando un proveedor sale de la red a mitad de año (regla final CY2027, Sección I.D). Que un médico salga de la red **no** crea automáticamente un SEP; solo aplica este SEP determinado por CMS con sus criterios y aviso.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027 (sin cambios en este SEP; el SEP general de salida de proveedor propuesto no se creó en ninguno de los dos años).
- **Fuente:** Guía CMS CY2026 §30.6.33; guía CY2027 §30.6.33 (igual); regla final CY2027 (CA Health Advocates; Informed+Choice 2027); tabla Oracle 2025 (códigos 91, Y3).

## B34. Inscribirse en Parte A o B con prima usando un SEP por condiciones excepcionales (30.6.34)

- **Código:** **código no encontrado** en las fuentes consultadas (no aparece en el memo CMS 2021 ni en la tabla Oracle 2025). Atestaciones OEC: `CSP` (para MA), `DSP` (para PDP). **Verificar en PCUG Tabla 3-8 / Sunfire antes de usar.**
- **Nombre en inglés:** SEP for individuals who enroll in Medicare premium-Part A or Part B using an exceptional condition SEP, as described in 42 CFR Parts 406.27 and 407.23
- **Nombre en español:** SEP por inscribirse en Parte A o B con prima usando un SEP por condiciones excepcionales
- **Categoría:** SEP
- **Elegibilidad:** persona que se inscribe en Parte A con prima o Parte B con prima usando un SEP por condiciones excepcionales (42 CFR §§406.27 y 407.23). Los SEP por condiciones excepcionales de Parte A/B incluyen, entre otros: perder Medicaid el 1 ene 2023 o después (formulario CMS-10797); verse afectado por un desastre natural o emergencia; y otros casos de la norma. (La Parte B con prima usa el formulario CMS-40B junto con la solicitud.)
- **Regla de ventana:** empieza cuando presenta la solicitud de Parte A con prima o Parte B con prima; termina después de los primeros 2 meses de inscripción en la Parte A con prima o Parte B.
- **Regla de fecha efectiva:** 1.º del mes siguiente a la recepción de la solicitud por el plan.
- **Qué verificar:** cliente — ¿qué SEP por condiciones excepcionales usó para A/B? ¿cuándo presentó la solicitud? ¿cuándo empieza su A/B?; MARx — fechas de derecho.
- **Específico de estado:** parcialmente — la pérdida de Medicaid (una de las condiciones excepcionales) depende del estado.
- **Aplica:** 2026 y 2027 (sin cambios).
- **Fuente:** Guía CMS CY2026 §30.6.34; guía CY2027 §30.6.34 (igual); Essence 2026 Job Aid (pág. Part B, formularios CMS-40B / CMS-10797).

## B35. SEP de atención integrada — D-SNP (30.6.35)

- **Código:** **código no encontrado** en las fuentes consultadas (no aparece en el memo CMS 2021 ni en la tabla Oracle 2025 — es un SEP creado en 2025). **Verificar en PCUG Tabla 3-8 / Sunfire antes de usar.**
- **Nombre en inglés:** SEP for integrated care
- **Nombre en español:** SEP de atención integrada (D-SNP integrado)
- **Categoría:** SEP
- **Elegibilidad:** persona con doble elegibilidad total ("full-benefit dual") inscrita en, o en proceso de inscribirse en, la MCO de Medicaid afiliada al D-SNP. Permite inscribirse **una vez por mes** en un FIDE SNP, HIDE SNP o AIP D-SNP, **solo** para facilitar la inscripción alineada (según §422.2) en ese D-SNP y la MCO de Medicaid afiliada. **Solo** duales totales (QMB+, SLMB+, FBDE); **no** duales parciales ni solo-LIS. Solo en D-SNP que CMS marca como elegibles para este SEP (lista de D-SNP integrados de CMS, por año; 30 estados/territorios en el archivo 2026). No permite inscribirse en MA no D-SNP ni cambiar entre MA no integrados.
- **Regla de ventana:** una vez por mes, todo el año.
- **Regla de fecha efectiva:** 1.º del mes siguiente.
- **Qué verificar:** MARx — estatus dual total; verificar que el D-SNP destino esté en la lista de D-SNP integrados de CMS para ese año y que esté alineado con la MCO de Medicaid del cliente (el cliente debe estar inscrito o inscribiéndose en esa MCO). **CAMBIO 2027:** desde 2027, ciertos D-SNP con MCO de Medicaid afiliadas en áreas de servicio superpuestas deben restringir la **nueva** inscripción a personas inscritas o en proceso de inscribirse en esa MCO de Medicaid (42 CFR 422.514(h)). La restricción general sobre la cobertura continua de miembros no alineados existentes empieza en **2030**, no en 2027. Verificar el contrato estatal y las instrucciones del plan receptor.
- **Específico de estado:** **SÍ** — depende de que el estado tenga D-SNP integrados y MCO de Medicaid afiliadas; verificar la lista de CMS por estado.
- **Aplica:** 2026 y 2027 (en vigor desde el 1 ene 2025, regla final CY2025 CMS-4205-F; con la restricción de alineación de nueva inscripción desde 2027).
- **Fuente:** Guía CMS CY2026 §30.6.35; guía CY2027 §30.6.35 (igual); CMS fact sheet regla final CY2025 (CMS-4205-F); Idaho DOI / Wisconsin DHS (job aids 2024-2025); Informed+Choice 2027 (42 CFR 422.514(h)).

## B36. Otras circunstancias excepcionales (30.6.36)

- **Código:** tipo `S` + razón `93` (OTHER EXCEPTIONAL CIRCUMSTANCE); variante de tergiversación de marketing: `S + 96` (OTH EXC CIRC MARKET MISREP); variantes de caso CMS: `Y1` (EXCEPTIONAL CIRCUMSTANCE CASEWORK SEP), `Y5` (EXCEP CIRC MARKET MISREP CASEWORK SEP). Atestaciones OEC: `OTH` (general), `EXC` (tergiversación de marketing). **Requiere aprobación de CMS, caso por caso.**
- **Nombre en inglés:** SEP for other exceptional circumstances
- **Nombre en español:** SEP por otras circunstancias excepcionales
- **Categoría:** SEP (aprobación CMS)
- **Elegibilidad:** CMS establece un SEP, caso por caso, para circunstancias excepcionales de inscripción o baja de un MA o Part D no recogidas en el reglamento. CMS considera concederlo en situaciones como: (a) circunstancias fuera del control de la persona que le impidieron presentar a tiempo una solicitud durante un período válido — incluye, entre otros, una emergencia médica grave de la persona o su representante autorizado durante todo un período de elección, un cambio en el estatus de hospicio, o solicitudes enviadas por correo devueltas como no entregables en o después del último día de un período de inscripción; (b) alegación verbal o escrita de que la inscripción se basó en información engañosa o incorrecta de un representante del plan o consejero SHIP, incluida la inscripción sin conocimiento o consentimiento, pidiendo cancelar la inscripción o salir del plan; (c) SEP necesario para garantizar acceso a servicios y evitar consecuencias adversas para la salud sin la excepción (p. ej., mantener continuidad de atención por una condición crónica, evitar interrupción del tratamiento).
- **Regla de ventana:** empieza cuando CMS toma su determinación y se notifica al afiliado.
- **Regla de fecha efectiva:** según las circunstancias de la persona; efectiva el 1.º del mes, puede ser prospectiva **o retroactiva**. La fecha efectiva prospectiva más temprana es el 1.º del mes siguiente al mes en que se hace la elección.
- **Qué verificar:** remitir a 1-800-MEDICARE; CMS revisa los detalles y documentación. El agente **no** determina este SEP. Guardar la determinación y el número de caso.
- **Específico de estado:** no.
- **Aplica:** 2026 y 2027. **CAMBIO 2027:** desde el 1 ene 2027 (regla final CY2027), la aprobación de CMS debe obtenerse **a través de un mecanismo de elección operado por CMS**; el plan debe indicar que la elección puede requerir aprobación de CMS por ese mecanismo o mediante el aviso con instrucciones.
- **Fuente:** Guía CMS CY2026 §30.6.36; guía CY2027 §30.6.36; regla final CY2027 (resumen Sheppard Mullin / Legal500); tabla Oracle 2025 (códigos 93, 96, Y1, Y5); Essence 2026 Job Aid (págs. 17-18).

---

# PARTE C — SEP Y CÓDIGOS ADICIONALES EN MARx (no están en la §30.6 de la guía)

## C1. SEP temporal por directorio de proveedores incorrecto en Medicare Plan Finder (solo 2026)

- **Código:** según Cigna (Broker Insights, nov 2025): **`DIR SEP`**. Es un código de atestación tipo OEC; el **código MARx de razón no está verificado** en las fuentes consultadas. **SOLO PARA USO DE CMS — el agente no lo tramita.**
- **Nombre en inglés:** Temporary Special Election Period for Incorrect Medicare Plan Finder (MPF) MA Provider Directory Information
- **Nombre en español:** SEP temporal por información incorrecta del directorio de proveedores en Medicare Plan Finder
- **Categoría:** SEP temporal (solo CMS)
- **Elegibilidad:** persona que se inscribió en un plan MA/MA-PD **a través de Medicare Plan Finder o 1-800-MEDICARE** basándose en información incorrecta del directorio de proveedores, y descubre dentro de los 3 meses siguientes a la fecha efectiva que su proveedor preferido no está realmente en la red del plan. Permite cambiar a otro plan MA (MA-only o MA-PD), salir a Original Medicare, o elegir un plan Part D / volver a Original Medicare con Part D.
- **Regla de ventana:** dentro de los **3 meses** siguientes a la fecha efectiva del plan. Solo para inscripciones en MA con fechas efectivas del **1 ene 2026 al 1 dic 2026** (Cigna indica validez para inscripciones 1/1/26–12/31/26; Humana y las guías de consumo indican efectivas 1/1/26–12/1/26 — usar el rango de Humana/CMS memo 12 sep 2025 como referencia principal).
- **Regla de fecha efectiva:** prospectiva, el 1.º del mes siguiente a la fecha de solicitud (según Cigna).
- **Qué verificar:** el beneficiario debe **llamar a 1-800-MEDICARE**; un representante confirma que la inscripción se hizo por MPF y procesa el cambio. El agente **no** debe menospreciar el directorio de MPF ni promover el uso de este SEP (Humana). Los planes no pueden tramitarlo.
- **Específico de estado:** no.
- **Aplica:** **SOLO 2026.** Para 2027 CMS no ha establecido este derecho: el remedio temporal de Plan Finder se limitó a 2026 (Informed+Choice 2027; mymedicareplans.org). Para un problema de directorio en 2027, usar el SEP B33 (cambio significativo en la red, con determinación de CMS) u otra vía aprobada por CMS; no reutilizar automáticamente la disposición temporal de 2026. Para 2027, los datos del directorio en MPF ya provienen de cada plan (validados por CMS, lanzados el 9 oct 2026), no de un tercero.
- **Fuente:** memo CMS 12 sep 2025 (vía Humana Election Period Job Aid 3 mar 2026 y Cigna Broker Insights nov 2025); NASW, "Navigating Medicare Annual Enrollment for 2026" (dic 2025); Informed+Choice 2027; CMS memo 2 sep 2026 (vista previa del directorio 2027).

## C2. SEP por insulina (código MARx 94)

- **Código:** tipo `S` + razón `94` (INSULIN SEP).
- **Nombre en inglés:** Insulin SEP
- **Nombre en español:** SEP por insulina
- **Categoría:** SEP (código MARx existente; vigencia no confirmada en la guía actual)
- **Elegibilidad (según la tabla Oracle):** todo beneficiario de Medicare que usa un producto de insulina cubierto por Parte B o Parte D y afirma que desea agregar, eliminar o cambiar a un PDP o plan MA-PD debido al cambio del límite de precio de la insulina (tope de $35/mes de la Inflation Reduction Act).
- **Regla de ventana:** **NO VERIFICADA** — este SEP no aparece en la lista §30.6 de la guía CY2026 ni de la CY2027. El tope de $35/mes para insulina cubierta por Part D está vigente desde el 1 ene 2023 (IRA) y sigue en 2026; desde 2026 el monto es el menor entre $35, el 25% del precio justo máximo negociado, o el 25% del precio negociado del plan. No se pudo verificar si el SEP 94 sigue activo para 2026/2027 ni su ventana. **No usar sin verificar en PCUG / Sunfire / CMS.**
- **Regla de fecha efectiva:** no verificada.
- **Qué verificar:** PCUG Tabla 3-8; Sunfire.
- **Específico de estado:** no.
- **Aplica:** vigencia 2026/2027 **no verificada** — el código existe en MARx (tabla Oracle 2025), pero la guía CY2026/CY2027 no lo lista.
- **Fuente:** tabla Oracle 2025 (código 94); IRA (P.L. 117-169) para el tope de insulina.

## C3. SEP por corrección de lista de planes LIS (código MARx 95)

- **Código:** tipo `S` + razón `95` (PLAN LIST CORRECTION SEP).
- **Nombre en inglés:** Plan List Correction SEP
- **Nombre en español:** SEP por corrección de la lista de planes LIS
- **Categoría:** SEP (código MARx existente; detalles no verificados)
- **Elegibilidad (según la tabla Oracle):** beneficiarios LIS que reciben de CMS el aviso corregido de prima del plan LIS.
- **Regla de ventana:** **NO VERIFICADA** — no aparece en la §30.6 de la guía CY2026 ni CY2027. **No usar sin verificar.**
- **Específico de estado:** no.
- **Aplica:** vigencia 2026/2027 **no verificada**.
- **Fuente:** tabla Oracle 2025 (código 95).

## C4. COVID-19 — código DESACTIVADO

- **Código:** `02` (GOVT EMERG/DISASTER-COVID19) — **DESACTIVADO** (tabla Oracle 2025: "CODE DEACTIVATED"). Usar `01` para desastres/emergencias actuales (ver B25).
- **Aplica:** ni 2026 ni 2027. La emergencia nacional por COVID-19 terminó en 2023. **Advertencia verificada (Highmark):** el COVID-19 no crea un SEP automático; el SEP por desastre exige haber sido elegible para otro período y no haber podido elegir por la emergencia.
- **Fuente:** tabla Oracle 2025; Highmark Senior Markets (aviso a agentes).

## C5. SEP retroactivo por ESRD — ELIMINADO

- **Código:** antiguo 42 CFR 422.62(b)(9). **Eliminado: aplicó solo hasta el 31 dic 2020.** Los problemas actuales de derecho retroactivo se manejan con el SEP B2 (determinación retroactiva). Desde 2021, las personas con ESRD pueden inscribirse en MA con los períodos normales (21st Century Cures Act); no necesitan SEP especial.
- **Aplica:** ni 2026 ni 2027.
- **Fuente:** Informed+Choice 2027 (Trap 9); 42 CFR 422.62(b)(9).

## C6. Códigos de caso CMS (casework) — familia Y

Estos códigos se usan con el tipo de elección `Y` (CMS or casework SEP) cuando CMS procesa el caso. El agente no los elige por su cuenta; se usan tras la determinación de CMS:

| Código | Nombre | Corresponde a |
|---|---|---|
| Y1 | EXCEPTIONAL CIRCUMSTANCE CASEWORK SEP | B36 (circunstancias excepcionales) |
| Y2 | INVALID ENROLLMENT CASEWORK SEP | B21 (error de empleado federal); también cubre inscripción basada en información engañosa de representante del plan/SHIP/CMS o sin conocimiento/consentimiento |
| Y3 | PROVIDER NETWORK CASEWORK SEP | B33 (cambio significativo en la red) |
| Y4 | CONTRACT VIOLATION CASEWORK SEP | B28 (violación del contrato) |
| Y5 | EXCEP CIRC MARKET MISREP CASEWORK SEP | B36 variante marketing (tergiversación) |
| YA | GOVT EMERGENCY OR DISASTER CASEWORK SEP | B25 (desastre, vía caso CMS) |
| YB | GOVT EMERGENCY OR DISASTER COVID19 CASEWORK SEP | COVID-19 (desactivado en la práctica; ver C4) |

- **Fuente:** tabla Oracle 2025; memo CMS 2021.

---

# PARTE D — SEP QUE DEPENDEN DEL ESTADO

## D1. SPAP (ver B9)

El SEP de SPAP solo existe en los estados con un SPAP calificado. Lista 2026 (fuentes de terceros, ver B9): PA, NJ, NY, VT, WI, MA, MD, ME, RI, MO, MT, IN, DE (y CT según algunas listas). La lista oficial de contactos SPAP de CMS está desactualizada. **Verificar cada año** si el estado del cliente tiene SPAP activo y si el cliente está inscrito o perdió la elegibilidad.

## D2. Desastres FEMA — por condado y estado (ver B25)

Cada declaración de desastre (FEMA, estatal o local) cubre **condados específicos** y tiene su propia ventana. Fuentes para verificar en el momento: fema.gov/disasters; las listas de SEP por desastre de cada aseguradora en su portal de agentes (Aetna → Producer World; Anthem → Producer Toolbox → Broker Connect → Communications → Updated SEP Disaster Declaration List; Cigna → Cigna for Brokers → Ongoing SEP Tracker; Wellcare → Centene Workbench → Active SEPs; UHC → Jarvis, State SEP Tracker). El agente debe verificar el condado del cliente y las fechas del incidente antes de prometer el SEP.

## D3. Medicaid / estatus dual — administrado por el estado (ver B7, B8, B35)

Medicaid lo administra cada estado: elegibilidad, niveles de asistencia, avisos de cambio y redeterminaciones varían por estado. El SEP mensual dual/LIS (B7), el SEP por cambio de estatus (B8) y el SEP de atención integrada (B35) dependen de la determinación estatal. Verificar el estatus dual/LIS en MARx y en el sistema de elegibilidad de Medicaid del estado. **Cambio relevante:** las redeterminaciones de Medicaid tras el fin de la emergencia (unwinding) generaron muchos cambios de estatus en 2023-2025; el SEP por condiciones excepcionales de Parte B por perder Medicaid (1 ene 2023 en adelante, formulario CMS-10797) alimenta el SEP B34.

## D4. Inscripción iniciada por el Estado (ver B30)

Las inscripciones pasivas, facilitadas y reasignaciones las hacen CMS o los estados (p. ej., a través de Medicaid managed care / MMP). Los programas y plazos varían por estado. Verificar el aviso de asignación del cliente.

## D5. PACE por estado (ver B12)

PACE solo existe donde hay organizaciones PACE autorizadas; disponibilidad por estado y condado. Verificar en el directorio de PACE de CMS / Medicare.gov.

## D6. Alineación D-SNP por estado (ver B35)

La disponibilidad de FIDE SNP / HIDE SNP / AIP y sus MCO de Medicaid afiliadas varía por estado (30 estados/territorios en el archivo CMS 2026). Desde 2027, la restricción de nueva inscripción alineada (42 CFR 422.514(h)) aplica a ciertos D-SNP con MCO afiliadas en áreas superpuestas. Verificar la lista de D-SNP integrados de CMS del año en curso.

## D7. Medigap — derechos que varían por estado (ver B4)

Los derechos de emisión garantizada y las protecciones adicionales de Medigap (p. ej., reglas de cumpleaños o aniversario) varían por estado y afectan al SEP de prueba B4. Verificar la norma del departamento de seguros del estado.

---

# PARTE E — TABLAS RESUMEN DE CÓDIGOS

## E1. Election Type Codes (tipo de elección MARx — 1 letra)

| Código | Significado | Uso |
|---|---|---|
| A | AEP | Período anual 15 oct–7 dic |
| E | IEP (Part D) | IEP de Part D |
| F | IEP2 | IEP adicional de Part D (p. ej., al cumplir 65 tras discapacidad) |
| I | ICEP | Elección inicial de cobertura MA |
| M | MA OEP | MA OEP anual (1 ene–31 mar) |
| N | OEP NEW | MA OEP para nuevos inscritos (3 meses tras A y B) |
| O | OEP | Código OEP heredado (verificar uso actual en PCUG) |
| R | 5 star SEP | SEP plan 5 estrellas (B22) |
| S | Other SEP | Cualquier otro SEP — **requiere código de razón (E2)** |
| T | OEPI | Período abierto para institucionalizados (A5) |
| U | Dual or LIS SEP | SEP por cambio de estatus dual/LIS (B8) |
| L | Dual or LIS (mensual) | SEP mensual dual/LIS, solo PDP (B7) — el nombre "quarterly" en tablas viejas es obsoleto |
| V | Permanent change in residence SEP | Mudanza (B20) |
| W | EGHP SEP | Empleador/sindicato (B16) |
| X | Administrative action SEP | Acción de CMS/Estado (B30) |
| Y | CMS or casework SEP | Casos determinados por CMS (B21, B36, etc.; razones Y1–YB) |
| Z | Auto-enrollment | Auto-inscripción |
| C | Plan-submitted rollover | Traspaso enviado por el plan |
| D | MADP | Período de baja de MA — eliminado en 2019 (heredado) |
| J | DEM | Demostración (demonstration) |

- **Fuente:** tabla Oracle 2025 (Tabla 23); memo CMS 2021.

## E2. SEP Reason Codes (código de razón — se usa con tipo `S`)

| Código | Descripción corta | SEP (Parte B) |
|---|---|---|
| 01 | GOVT EMERGENCY OR DISASTER | B25 desastre/emergencia |
| 02 | CODE DEACTIVATED | COVID-19 — no usar (C4) |
| 11 | CMS TERM OF CONTRACT | B10.C terminación por CMS |
| 12 | TERM/CNTRCT MOD MUTUAL CONSENT | B10.A/B no renovación, reducción de área, terminación por plan/mutuo consentimiento |
| 21 | ACCESSIBLE FRMT RECEIPT DELAY | B24 formato accesible |
| 22 | INVOL LOSS OF CRED CVG | B17 pérdida involuntaria de cobertura acreditable |
| 23 | DISENROLL DUE TO CMS SANCTION | B29 sanción de CMS |
| 24 | PART D DISENR FOR OTH CRED CVG | B19 salir de Part D a otra cobertura acreditable |
| 25 | INVOL DISENROLL LOSS OF PART B | B31 perder Parte B |
| 26 | MA OEPI DISENROLL FROM MA | B6 coordinado OEPI→PDP |
| 27 | PACE | B12 PACE |
| 28 | COST PLANS NON-RENEWALS | B11 cost plan no renueva |
| 29 | DROP MEDIGAP IN TRIAL PERIOD | B4 derecho de prueba Medigap |
| 30 | CHRONIC CARE C-SNP | B14 C-SNP |
| 31 | INSTITUTIONAL INDIVIDUAL | B5 institucionalizado (LTC) |
| 32 | RETRO ENTITLEMENT DETERM | B2 derecho retroactivo |
| 33 | BENES AGE 65 (SEP65) | B1 SEP65 |
| 34 | PART B GEP ENROLLMENT | B3 / A6 GEP Parte B |
| 35 | LOSS OF SNP | B13 perder estatus SNP |
| 36 | COST DISENRL OR OPT SUP PART D | B15 salir de cost plan con Part D opcional |
| 37 | LAWFULLY PRESENT | B32 (solo 2026; reemplazado en 2027) |
| 38 | QUALIFIED / LOSE SPAP ELIG | B9 SPAP |
| 39 | PLAN IN RECEIVERSHIP | B26 receivership |
| 40 | CMS ID CONSISTENT POOR PERF | B27 bajo rendimiento (LPI) |
| 41 | MA ADD PART D IEP | SEP coordinado de MA con IEP adicional de Part D (tipo F) |
| 90 | MISINFORM CREDITABLE STATUS | B18 no informado de pérdida de cobertura acreditable |
| 91 | PROVIDER NETWORK | B33 cambio significativo en la red |
| 92 | CONTRACT VIOLATION | B28 violación del contrato |
| 93 | OTHER EXCEPTIONAL CIRCUMSTANCE | B36 circunstancias excepcionales |
| 94 | INSULIN SEP | C2 (vigencia no verificada) |
| 95 | PLAN LIST CORRECTION SEP | C3 (detalles no verificados) |
| 96 | OTH EXC CIRC MARKET MISREP | B36 variante tergiversación de marketing |
| Y1–Y5, YA, YB | Códigos de caso CMS | Ver C6 |

Notas: los códigos 03–10 y 13–20 **no existen** en la lista vigente (la numeración salta del 02 al 11 y del 12 al 21). El código `06` (5-STAR NO PART D) existía en el memo 2015 pero no aparece en el memo 2021 ni en la tabla Oracle 2025 (ver B23). Los códigos de los SEP B23, B32 (2027), B34 y B35 **no se encontraron** — verificar en PCUG Tabla 3-8.

- **Fuente:** memo CMS 27 abr 2021 (Attachment F); memo técnico CMS 22 jul 2021 (Attachment D); tabla Oracle 2025 (Tabla 28).

## E3. Códigos OEC (atestación — lo que el agente/cliente selecciona en Sunfire / Medicare.gov)

| Código OEC | Pregunta / situación (resumen) | Corresponde a |
|---|---|---|
| NEW | Soy nuevo en Medicare | IEP |
| ICE | Ya tengo Parte A y recién me inscribí en Parte B; quiero un MA | ICEP |
| RET | Soy nuevo en Medicare y me avisaron tarde del derecho | B2 retroactivo |
| MRD / IEP | Tenía Medicare antes y ahora cumplo 65 | IEP adicional (F) |
| OEP | Estoy en MA (o tengo Medicare hace menos de 3 meses) y quiero cambiar | MA OEP (M/N) |
| AEP | (atestación de AEP) | AEP (A) |
| MOV | Me mudé fuera del área / tengo nuevas opciones | B20 |
| RUS | Volví a EE. UU. tras vivir fuera | B20 |
| INC | Salí de prisión | B20 |
| LAW | Obtuve presencia legal recientemente | B32 (2026) |
| LT2 / LTC | Vivo en / salí recientemente de un centro de cuidado a largo plazo | B5 (MA) |
| IND | Vivo en o salí (últimos 2 meses) de un centro de cuidado a largo plazo; quiero un PDP | B5 (PDP) |
| IIP | Vivo en LTC; dejé mi MA-PD y quiero un PDP | B6 |
| LEC | Dejé (o me uno a) cobertura de empleador/sindicato (incl. COBRA) | B16 |
| LCC | Perdí otra cobertura de medicamentos acreditable | B17 |
| EOC | Perdí cobertura porque mi plan ya no cubre mi área o terminó su contrato | B10.A/B |
| MYT | Perdí cobertura porque Medicare terminó su contrato con mi plan | B10.C |
| PAC | Dejé mi cobertura PACE | B12 |
| SNP | Perdí mi SNP porque ya no tengo la condición requerida | B13 |
| CSN | Quiero un SNP para mi condición crónica | B14 |
| MDE | Tengo Medicare y Medicaid / ayuda estatal / Extra Help | B7 mensual |
| MCD | Cambio reciente en Medicaid | B8 |
| NLS | Cambio reciente en Extra Help | B8 |
| DIF | Medicare (o mi estado) me inscribió en un plan y quiero otro | B30 |
| PAP | Estoy en un SPAP o estoy perdiendo la ayuda del SPAP | B9 |
| 12G | Dejé Medigap al entrar por primera vez a MA; hace menos de 12 meses | B4 |
| DST | Me afectó una emergencia o desastre declarado | B25 |
| 12J | Me uní a un MA-PD al cumplir 65; hace menos de 12 meses | B1 SEP65 |
| 5ST | Me inscribo en un plan de 5 estrellas | B22 |
| LPI | Mi plan tiene menos de 3 estrellas los últimos 3 años | B27 |
| REC | Mi plan fue tomado por el estado por problemas financieros | B26 |
| ACC | Pedí información en formato accesible y la recibí tarde | B24 |
| INV | Perdí mi MA-PD porque perdí la Parte B; quiero un PDP | B31 |
| OSD | Dejé mi Cost Plan con medicamentos y pasé a Original Medicare | B15 |
| CRE | No me notificaron bien que mi cobertura no era acreditable | B18 |
| PRO | Mi plan me avisó de un cambio significativo en su red de proveedores | B33 |
| VIO | Mi plan violó su contrato conmigo | B28 |
| EXC | Me inscribieron con información engañosa o sin mi conocimiento | B36 marketing |
| SAN | Me afectó algo relacionado con la sanción a mi plan | B29 |
| OTH | Otro | B21 / B36 general |
| PRE | Pago prima por Parte A y me inscribí en Parte B durante el GEP | B3 |
| CSP / DSP | Me inscribí en Parte A/B con prima con un SEP por condiciones excepcionales; quiero MA / PDP | B34 |
| DIR SEP | (Cigna) Directorio de proveedores de MPF incorrecto | C1 (solo 2026, solo CMS) |

- **Fuente:** tabla Oracle 2025 (Tabla 34); Cigna Broker Insights nov 2025 (DIR SEP).

---

# PARTE F — REGISTRO DE CAMBIOS RECIENTES (2025–2027)

Cada cambio con su fecha y fuente oficial. Solo lo verificable; lo no verificado va a la Parte H.

## F1. Cambios 2025 (afectan 2025 y 2026)

| Fecha | Cambio | Afecta a | Fuente |
|---|---|---|---|
| 1 ene 2025 | **SEP mensual para duales y LIS (solo PDP)** — regla final CY2025 (CMS-4205-F, abr 2024, 89 FR 30448): se elimina el SEP trimestral y se crea el SEP mensual para duales (completos y parciales) y LIS, **solo para PDP, una vez por mes**, con fecha efectiva el 1.º del mes siguiente. El SEP trimestral anterior sí permitía cambiar de MA; el mensual no. | B7 (30.6.7) | CMS fact sheet regla final CY2025; guías CMS CY2026/CY2027 §30.6.7 |
| 1 ene 2025 | **Creación del SEP de atención integrada** (42 CFR 423.38(c)(35)): duales totales pueden inscribirse una vez por mes en un FIDE/HIDE/AIP D-SNP alineado. | B35 (30.6.35) | CMS fact sheet regla final CY2025 (CMS-4205-F); guías CMS §30.6.35 |
| 1 ene 2025 | **Cambios del programa de estabilización de primas PDP** (demostración temporal del IRA) — las primas de PDP se estabilizan para 2025 (tope de aumento $35). La demostración terminó el 31 dic 2026. (Contexto, no es un SEP.) | Contexto | CMS fact sheet CMS-4205-F; Informed+Choice 2027 |
| 1 ene 2025 | **Tope de gasto de bolsillo Part D $2,000** (IRA) — vigente desde 2025; $2,100 en 2026; $2,400 en 2027. (Contexto, no es un SEP.) | Contexto | Inflation Reduction Act; Informed+Choice 2027 |

## F2. Cambios 2026 (afectan el año de plan 2026)

| Fecha | Cambio | Afecta a | Fuente |
|---|---|---|---|
| 3 jun 2025 (efectiva) / 1 ene 2026 (aplicable) | **Regla final CY2026 (CMS-4208-F, 4 abr 2025):** codifica disposiciones del IRA (vacunas ACIP $0 en Part D, tope de insulina $35), renovación automática del Medicare Prescription Payment Plan (M3P), y protección de admisiones hospitalarias ya aprobadas para 2026. | Contexto | CMS fact sheet CMS-4208-F (abr 2025) |
| 17 nov 2025 (efectiva) / 1 ene 2026 (aplicable) | **Regla final de directorios (CMS-4208-F2, 19 sep 2025):** directorios de proveedores MA en Medicare Plan Finder (MPF), actualización en 30 días, atestación anual (42 CFR 422.111(m)). | Contexto; antecedente de C1 | CMS fact sheet CMS-4208-F2 (sep 2025) |
| 12 sep 2025 (memo CMS) | **SEP temporal por directorio de MPF** — solo inscripciones MA con efectivas 1 ene–1 dic 2026, hechas por MPF o 1-800-MEDICARE, 3 meses tras la efectiva, solo llamando a 1-800-MEDICARE. **No hay derecho en 2027.** | C1 | Memo CMS 12 sep 2025; Humana Job Aid 3 mar 2026; Cigna Broker Insights nov 2025 |
| 1 ene 2026 | **NPN obligatorio** en solicitudes de MA de UHC y Cigna (agentes). | Proceso del agente | UHC Agent Guide (13 feb 2026); Cigna Broker Insights nov 2025 |
| 8 dic 2025–30 nov 2026 | **Ventana del SEP 5 estrellas para planes 5 estrellas 2026.** | B22 | Guía CMS CY2026 §30.6.22 |
| 2026 | **Fin del plan PDP de estabilización de primas** (demostración temporal terminó el 31 dic 2026). (Contexto.) | Contexto | Informed+Choice 2027 |

## F3. Cambios 2027 (afectan el año de plan 2027)

| Fecha | Cambio | Afecta a | Fuente |
|---|---|---|---|
| 1 jun 2026 (efectiva) / 1 ene 2027 (aplicable general) | **Regla final CY2027 (publicada 6 abr 2026):** coordinación de mecanismos de elección — para 4 SEPs (sanción CMS B29, no informado de pérdida de cobertura acreditable B18, violación de contrato B28, otras circunstancias excepcionales B36), la aprobación de CMS debe obtenerse **a través de un mecanismo operado por CMS** (p. ej., 1-800-MEDICARE); el plan debe indicar que la elección puede requerir esa aprobación o el aviso con instrucciones. El error de empleado federal y el cambio significativo de red también requieren determinación de CMS. Disposiciones de marketing desde el 1 oct 2026. **No** se finalizó el SEP general por terminación de proveedor a mitad de año. Aumento de pagos MA 2.48%; cambios a Star Ratings; retrocesos de marketing (retención de grabaciones reducida de 10 años; disclaimer TPMO antes de hablar de beneficios, no en el primer minuto; fin del período de espera de 48 h del Scope of Appointment; eventos de marketing tras eventos educativos sin espera de 12 h). | B18, B28, B29, B36; B33 (SEP general no creado) | Regla final CY2027 (resumen Sheppard Mullin / Legal500; CA Health Advocates; Informed+Choice 2027) |
| 25 ago 2026 / corrección 21 sep 2026 | **Guía CY2027 publicada; corrección del §30.6.10.B** — el SEP por terminación de contrato termina **1 mes** después del mes de terminación (la versión del 25 ago decía por error 2 meses); igual que la guía CY2026, así que **no** hay cambio de fondo 2026→2027 en ese punto. | B10 | Guía CMS CY2027 (corrección 21 sep 2026) |
| 9 oct 2026 | **Lanzamiento del directorio de proveedores en Medicare Plan Finder para 2027** (datos enviados por cada plan, validados por CMS). | C1 (fin del SEP temporal) | CMS memo 2 sep 2026 (vista previa); NASW 2027 |
| 8 oct 2026 | **Star Ratings 2027:** 15 contratos MA-PD con 5 estrellas de 508 calificados; **ningún PDP standalone con 5 estrellas** para 2027. | B22 | CMS 2027 Star Ratings fact sheet (8 oct 2026) |
| 1 ene 2027 | **SEP de presencia legal REEMPLAZADO** por el SEP de verificación de estatus de no ciudadano elegible / ciudadanía (regla final PFS CY2027, 9 nov 2026; implementa la Sección 1899C; la restricción legal data del 4 jul 2025, "One Big Beautiful Bill Act"). La presencia legal sola ya no basta; se requiere evidencia SSA del estatus calificante y el aviso de Medicare. Ventanas 2027 basadas en el aviso (ver B32). | B32 | Regla final PFS CY2027 (9 nov 2026); Informed+Choice 2027; NASW 2027 |
| 1 ene 2027 | **Restricción de nueva inscripción alineada en ciertos D-SNP** (42 CFR 422.514(h)): D-SNP con MCO de Medicaid afiliada en áreas superpuestas deben restringir la nueva inscripción a personas inscritas o en proceso de inscribirse en esa MCO de Medicaid. La restricción general de cobertura continua de miembros no alineados empieza en **2030**, no en 2027. | B35 | Informed+Choice 2027; 42 CFR 422.514(h) |
| 8 dic 2026–30 nov 2027 | **Ventana del SEP 5 estrellas para planes 5 estrellas 2027.** | B22 | Guía CMS CY2027 §30.6.22 |
| 1 ene 2027 | **Tope de gasto de bolsillo Part D $2,400** (contexto; era $2,100 en 2026, $2,000 en 2025). | Contexto | Informed+Choice 2027 |
| 1 ene 2027 | **Fin del SEP temporal de MPF** — no hay derecho en 2027 (ver C1). | C1 | Informed+Choice 2027; NASW 2027 |

## F4. Cambios y eliminaciones anteriores (contexto)

| Fecha | Cambio | Afecta a | Fuente |
|---|---|---|---|
| 24 jul 2021 | Las transacciones con tipo de elección `S` requieren un código de razón SEP válido; si falta o es inválido, TRC 397 (rechazo). | Sistema de códigos | Memo CMS 22 jul 2021 (Attachment D) |
| 2019 | El período de baja de MA (MADP, 1 ene–14 feb) fue reemplazado por el MA OEP. | A4 | Informed+Choice 2027; guía CMS |
| 31 dic 2020 | El SEP retroactivo de ESRD (42 CFR 422.62(b)(9)) terminó. | C5 | Informed+Choice 2027 |
| 2023 | Fin de la emergencia nacional por COVID-19; el código `02` quedó desactivado. | C4 | Tabla Oracle 2025; Highmark |

---

# PARTE G — POLÍTICAS POR ASEGURADORA

Solo las verificables con fuente. **No se inventó ninguna política.** Las aseguradoras revisadas sin política verificada están al final de esta parte.

## G1. Humana — VERIFICADO

- **Fuente principal:** Humana, "Medicare Plan Enrollment / Election Periods Job Aid" (3 mar 2026, DMS-024; PDF público vía Scribd) y formulario de inscripción Humana 2027 (PDF público, atestaciones SEP pág. 4).
- **Políticas verificadas:**
  - "CMS does not make election code changes every year" — los códigos de elección no cambian cada año; el job aid del año anterior sigue siendo en gran parte válido.
  - En solicitud en papel, **no todos los SEPs están listados** — el agente debe escribir el código de tres caracteres del job aid en el campo designado.
  - **1 SEP solo por papel porque requiere pre-autorización de CMS** (el job aid no nombra cuál; verificar en el job aid vigente).
  - **6 SEPs solo para uso de CMS** (informativos para el agente; el agente no puede tramitarlos). Incluye el SEP temporal MPF (C1): los agentes **no deben menospreciar el directorio de MPF ni promover el uso de ese SEP**.
  - **Contratos designados LPI 2026** añadidos (pág. 18 del job aid) — la lista de planes de bajo rendimiento para 2026.
  - Los **códigos de elección son de un solo uso** (excepto AEP): cada código solo puede usarse una vez por período.
  - Si el beneficiario **cambia de opinión antes de la fecha efectiva**, la mejor práctica es **cancelar la primera inscripción antes de enviar la de reemplazo** (la cancelación no es obligatoria, pero es la mejor práctica recomendada).
  - **CMS prohíbe promocionar el OEP** — el beneficiario debe expresar insatisfacción con su plan actual; el agente no puede ofrecer proactivamente el cambio por OEP.
  - Para OEP y OEP-New, el beneficiario **debe estar activo en un plan MA** en el momento de la solicitud.
- **Aplica:** guía 2026 (3 mar 2026); formulario 2027 confirma las atestaciones SEP para 2027.

## G2. UnitedHealthcare (UHC) — VERIFICADO

- **Fuente principal:** página "2026 SEP Resources" en Jarvis (portal de agentes, **login**); boletín de agentes 28 oct 2026 (desastre); UHC Agent Guide (actualizada mensualmente; versión 13 feb 2026); FAQs públicas D-SNP 2026 (uhcprovider.com).
- **Políticas verificadas:**
  - **SEP por desastre:** el agente debe pedir **prueba de residencia en el área afectada** (licencia de conducir o factura de servicios). En papel, seleccionar el código de tipo de elección SEP y escribir **"FEMA"** en el campo designado, sin importar qué entidad declaró el desastre. En JarvisEnroll, seleccionar el código de razón **"Declared Disaster/Emergency"**.
  - **Guías estatales D-SNP Eligibility At-a-Glance** en Jarvis con las reglas del SEP integrado por estado (login).
  - FAQs públicas D-SNP 2026 confirman el SEP mensual dual/LIS y el SEP integrado.
  - **NPN obligatorio** en solicitudes de MA desde el 1 ene 2026.
  - La guía del agente se actualiza **mensualmente**; verificar la versión vigente.
- **Aplica:** 2026 (y las guías Jarvis se actualizan para 2027; verificar la versión vigente).

## G3. Wellcare / Centene — VERIFICADO

- **Fuente principal:** Wellcare, "Election Period Guide, Plan Year 2026" (PDF público, nov 2025, EPG25); Wellcare Insider, directrices MOV-SEP; plataforma Sunfire Wellcare; Centene Workbench (login).
- **Políticas verificadas:**
  - Guía completa del agente para períodos de elección MA/MAPD/PDP del año de plan 2026.
  - **MOV-SEP (mudanza):** la mudanza debe ser **fuera del área de servicio actual**; mudarse dentro del mismo condado o ZIP **no** califica.
  - La **fecha de liberación de encarcelamiento** debe verificarse en los sistemas de CMS.
  - La fecha efectiva puede ser **hasta 3 meses después del mes en que Wellcare recibe la solicitud**, nunca antes de la fecha del evento ni de la recepción.
  - Mudanzas a/desde un centro de cuidado a largo plazo (LTC) → revisar el OEPI Fact Sheet de Wellcare.
  - Los **Disaster SEPs activos** se consultan en Centene Workbench (login) → Active SEPs.
- **Aplica:** 2026 (guía del año de plan 2026).

## G4. Aetna — VERIFICADO (parcial)

- **Fuente principal:** páginas públicas de Aetna (SEP por no renovación); formulario de inscripción Aetna 2026 (PDF público); Aetna Producer World (login); D-SNP Hot Sheets por estado 2025.
- **Políticas verificadas:**
  - **SEP por no renovación para planes que terminan el 31 dic 2026:** ventana del **8 dic 2026 al 28 feb 2027**; fechas efectivas: solicitudes de diciembre → 1 ene; enero → 1 feb; febrero → 1 mar (coincide con la guía CMS §30.6.10.A).
  - Formulario 2026 con atestaciones SEP y campos de fecha, incluida la de presencia legal (formulario 2026) y la de D-SNP integrado.
  - Listas de SEP por desastre en Producer World (login).
  - D-SNP Hot Sheets por estado 2025 (reglas por estado).
- **Aplica:** 2026 (no renovación 2026→2027); el formulario 2026 incluye la atestación de presencia legal que **ya no aplica en 2027** (ver B32) — verificar que el formulario 2027 esté actualizado.

## G5. Cigna — VERIFICADO

- **Fuente principal:** Cigna Broker Insights (nov 2025); portal "Cigna for Brokers" → Medicare Producers University → Resource Center → Agent Communications → "Ongoing SEP Tracker" (Excel, **login**).
- **Políticas verificadas:**
  - **SEP MPF (C1): código "DIR SEP"**, válido solo para inscripciones del 1 ene–31 dic 2026, 3 meses tras la fecha efectiva, solo llamando a 1-800-MEDICARE; elecciones prospectivas efectivas el 1.º del mes siguiente.
  - **NPN obligatorio** en solicitudes de MA desde el 1 ene 2026.
  - El "Ongoing SEP Tracker" (Excel, login) lista los SEPs por desastre activos y otros SEPs vigentes.
- **Aplica:** 2026 (SEP MPF); el tracker se actualiza continuamente.

## G6. Highmark — VERIFICADO (no pedida, relevante)

- **Fuente principal:** Highmark Senior Markets, aviso a agentes.
- **Política verificada:** el COVID-19 **no crea un SEP automático** — el SEP de desastre exige haber sido elegible para otro período y no haber podido elegir por la emergencia.
- **Aplica:** 2026 y 2027.

## G7. Aseguradoras revisadas SIN política verificada

Estas aseguradoras fueron buscadas y **no se encontró** una guía pública de SEPs para agentes ni una política propia verificable. Esto no significa que no tengan políticas — significa que no están publicadas o no se encontraron en las fuentes consultadas. **No inventar políticas para ellas.**

| Aseguradora | Qué se buscó | Qué se encontró / no se encontró |
|---|---|---|
| **Anthem / Elevance** (Anthem) | Guía pública de SEPs para agentes; lista de desastres | No se encontró guía pública de SEPs. Solo se verificó (vía guía de Spark Advisors, FMO) que la lista de declaraciones de desastre está en Producer Toolbox → Broker Connect → Communications → "Updated SEP Disaster Declaration List" (Excel, **login**). |
| **Kaiser Permanente** | Guía de SEPs para agentes | No se encontró guía de SEPs para agentes. Solo se encontró una guía al consumidor 2026 (IEP, GEP, SEP de Parte B de 8 meses por trabajar después de los 65). Kaiser vende mayormente directo / a través de agentes cautivos. |
| **Otras (Devoted, Alignment, SCAN, Molina, etc.)** | Guías públicas de SEPs | No se buscaron en detalle en esta investigación. No se incluye ninguna política sin verificar. |

---

# PARTE H — DUDAS Y DATOS NO VERIFICADOS

Lo que no se pudo confirmar en fuente oficial. **No usar en la herramienta sin verificarlo antes** (PCUG Tabla 3-8, Sunfire, o llamada a CMS / 1-800-MEDICARE).

1. **Códigos MARx de razón no encontrados** (verificar en PCUG Tabla 3-8 o Sunfire; no inventar):
   - SEP coordinado 5 estrellas sin Part D (B23) — el memo 2015 listaba `06`, ausente en el memo 2021 y en la tabla Oracle 2025.
   - SEP por condición excepcional de Parte A/B prima (B34) — atestaciones OEC `CSP`/`DSP` verificadas, código MARx no encontrado.
   - SEP de atención integrada (B35) — creado en 2025, no aparece en el memo 2021 ni en la tabla Oracle 2025.
   - Nuevo SEP de verificación de estatus de no ciudadano 2027 (B32) — código MARx no encontrado; no usar el `37` de 2026 sin confirmar.
2. **Vigencia actual de los códigos MARx 94 (insulina, C2) y 95 (corrección de lista LIS, C3):** existen en MARx según la tabla Oracle 2025, pero **no aparecen** en la guía CMS CY2026 §30.6 ni CY2027 §30.6. No se pudo verificar si siguen activos para 2026/2027 ni sus ventanas. No usar sin verificar.
3. **Ventanas 2027 del SEP de verificación de estatus (B32):** tomadas de la guía de Informed+Choice que cita la regla final PFS CY2027. **El texto completo de la regla final PFS no fue leído directamente**; verificar en el Federal Register antes de usar las ventanas 2027 (basadas en el aviso de Medicare).
4. **§30.6.15 (cost plan con Part D opcional): discrepancia de fuentes en ambos años** — la guía CMS mide 2 meses desde el mes de solicitud de baja; el reglamento 42 CFR 423.38(c)(19)(ii) mide desde el mes en que terminó la inscripción en el cost plan y termina antes si hay elección. Registrar ambas fechas y pedir aclaración a CMS.
5. **Lista SPAP 2026 (B9 / D1):** tomada de fuentes de terceros (agosto 2026). La lista oficial de contactos SPAP de CMS está desactualizada e incluye programas extintos. El cierre de Prescription Advantage (MA) a nuevos solicitantes (11 sep 2026, según Brevy) **no está verificado en fuente oficial**. Verificar estado por estado.
6. **Cambios al SEP de 5 estrellas para 2027 más allá de fechas y conteo de planes** (B22): no se encontró ningún otro cambio verificado; si existe alguno, no está en las fuentes consultadas.
7. **Código OEP heredado `O` (Tabla E1):** aparece en la tabla Oracle 2025 como "OEP", pero el uso actual frente a `M`/`N` no se pudo confirmar en la guía CMS. Verificar en PCUG antes de usar.
8. **El SEP "1 solo por papel por pre-autorización de CMS" de Humana (G1):** el job aid no nombra cuál es; verificar en el job aid vigente de Humana.
9. **La guía CMS CY2027 del 25 ago 2026 (texto de §30.6.32)** es anterior a la regla final PFS del 9 nov 2026 — el texto de la guía **no refleja** el reemplazo del SEP de presencia legal. Usar la regla final PFS, no la guía, para 2027 en ese SEP.
10. **Fechas efectivas de la regla final CY2027:** la regla se publicó el 6 abr 2026 y es efectiva el 1 jun 2026, con disposiciones de marketing desde el 1 oct 2026 y aplicabilidad general el 1 ene 2027. El resumen consultado (Sheppard Mullin / Legal500) es de terceros; verificar el Federal Register para la fecha exacta de cada disposición.
11. **Lista de D-SNP integrados de CMS por año (B35 / D6):** la lista cambia cada año; verificar la lista del año en curso en el sitio de CMS antes de prometer el SEP.
12. **Las listas de desastre por aseguradora (D2):** cambian cada mes; las rutas de portal citadas (Producer World, Producer Toolbox, Cigna Tracker, Centene Workbench, Jarvis) son de guías de terceros (Spark Advisors) y de boletines; verificar la ruta vigente en el portal de cada aseguradora.
