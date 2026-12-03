---
tags: [sdg, examen, trampas]
aliases: [Trampas, Errores comunes]
---

# 19 · Errores comunes y trampas

← [[18 Método paso a paso para el parcial]] · siguiente → [[20 Ejercicio integrador - Flamingo resuelto]]

## Trampas de enunciado (las que Jorge pone a propósito)

| Trampa | Cómo detectarla | Qué hacer | Nota |
|---|---|---|---|
| **IVA incluido** | "con IVA", "IVA incluido", "+ IVA" | ÷ 1,21 (o 1,105) y nunca lo pongas en el flujo | [[05 Ventas, IIBB e IVA]] |
| **"Tasa anual del X% capitalizable…"** | "capitalizable", "puntos nominales" | Es TNA → pasar a TEA | [[03 Tasas de interés]] |
| **"Se capitaliza" un costo** (no una tasa) | "se capitalizan junto con el software" | Es **activarlo**: ENAI + depreciación, no EAI. Nada que ver con la TNA. [Consulta Claude 1/12] | [[09 Inversión inicial y depreciación]] |
| **"A comienzo del año N"** | "a principios", "al comienzo" | Columna **N − 1** | [[01 Proyecto y flujo incremental]] |
| **Costo hundido** | "ya se pagó", "fue abonado al inicio del estudio", "estudio de perfil" | Afuera | [[01 Proyecto y flujo incremental]] |
| **Empleados que ya trabajan** | "se asignan al proyecto 2 empleados que trabajan actualmente" | No van al flujo (sí al markup) | [[08 Sueldos, indemnizaciones y ahorros]] |
| **Deuda nueva en el Kd** | El préstamo del proyecto aparece en la lista de deudas (ej 50, con *) | Afuera del Kd | [[15 WACC y tasa de descuento]] |
| **Proveedores en el balance** | Balance con "Proveedores" | Afuera del Kd y de Xd | [[15 WACC y tasa de descuento]] |
| **Valor de venta de otro año** | "VR en el año 10", "para su 5to año de vida" | Interpolar / regla de tres | [[10 Venta de activos y valor residual]] |
| **Valor de venta sobre el VO** | "30% del valor de compra" | Sin instalación | [[10 Venta de activos y valor residual]] |
| **Calendario de pagos** | Tabla "monto / se abona (año)" | Usar la columna del pago | [[09 Inversión inicial y depreciación]] |
| **Activo que no es del proyecto** | "como beneficio por los años trabajados" (camioneta del ej 51) | Afuera | [[01 Proyecto y flujo incremental]] |
| **CS incluidas** | "(incluido en los montos)" | No multiplicar por (1 + CS) | [[08 Sueldos, indemnizaciones y ahorros]] |
| **"No remunerativo"** | Comisión o premio "no remunerativo" | Sin CS | [[08 Sueldos, indemnizaciones y ahorros]] |
| **Monotributista** | "consultor", "monotributista", "honorarios" | × 12, sin SAC, sin CS, sin indemnización | [[08 Sueldos, indemnizaciones y ahorros]] |
| **"Valor residual" que en realidad es VL** | Activo viejo con "su valor residual es…" | Tomalo como VL al inicio | [[09 Inversión inicial y depreciación]] |
| **Inflación** | "Se espera una inflación del 40%" | Ignorarla (*"ni bola"*; *"es bait"*) | [Clase 23/10], [Planilla amigo, 47] |
| **Datos de relleno** | Vencimiento del producto, costos de almacenamiento "despreciables" | Ver si limitan algo; si no, ignorar | [[06 Costos, producción y stock]] |
| **"Inversión" en marketing / RRHH** | "inversión en marketing del X% de la venta" | EAI, no se deprecia | [[09 Inversión inicial y depreciación]] |
| **Licencia periódica** | "licencia anual" | EAI, no se deprecia | [[09 Inversión inicial y depreciación]] |
| **Gracia** | "años de gracia", "comenzando en el año 4" | Interés sí, capital no; n = restantes | [[14 Préstamos - francés, alemán, americano y gracia]] |
| **Quebranto** | "la empresa proyecta pérdidas / quebranto" | IIGG = 0 y trasladar | [[17 Quebranto impositivo]] |
| **Tabla de betas por sector** | Anexo con varios sectores (uno es el de los clientes) | Beta del sector **de tu negocio**, sin reapalancar; justificar | [[15 WACC y tasa de descuento]] |
| **"Deuda = 2/3 del PN"** | Relación deuda / patrimonio | Xd = (2/3) / (1 + 2/3) = 40%, no 66,7% | [[15 WACC y tasa de descuento]] |
| **Hay deuda pero no su tasa** | Xd > 0 y ninguna lista de deudas | Kd = TEA del banco como supuesto (no Kd = 0) | [[15 WACC y tasa de descuento]] |
| **"Venta neta" vs "venta neta de descuentos"** | El enunciado usa las dos expresiones | IIBB sobre la neta de descuentos; lo que diga "venta neta" a secas, sobre la neta **después de IIBB** (criterio de Jorge). Supuesto escrito | [[05 Ventas, IIBB e IVA]] |
| **Kd "neto del efecto impositivo"** | "costo de la deuda, neto del efecto impositivo" | Va directo en el WACC, **sin** (1 − T). [Consulta Claude 2/12] | [[15 WACC y tasa de descuento]] |
| **Dos bonos (EE.UU. y argentino)** | "bono del Tesoro… un bono soberano argentino rinde X%" | Rf = bono EE.UU.; **RP = spread** (argentino − EE.UU.) [Consulta Claude 2/12] | [[15 WACC y tasa de descuento]] |
| **Vida útil impositiva vs. técnica** | "se deprecia en 4 años según normas impositivas; vida útil técnica 8" | Depreciar con la **impositiva**; la técnica explica el valor de venta [Consulta Claude 1/12] | [[09 Inversión inicial y depreciación]] |
| **Erosión de ventas / canibalización** | "el X% de los pedidos son clientes que ya compran en el mostrador" | Venta y CMV solo sobre lo nuevo; costos propios del canal nuevo sobre el 100% [Consulta Claude 1/12] | [[01 Proyecto y flujo incremental]] |
| **IVA con recupero diferido** | "el crédito fiscal se recupera en cinco partes" | Va al flujo: ENAI año 0, INAI en cada recupero; base = solo inversiones [Consulta Claude 1/12] | [[05 Ventas, IIBB e IVA]] |
| **Proyecto que reemplaza un sistema** | "situación actual (sin proyecto)" con costos, personal y activos | Un flujo incremental: lo que solo está sin proyecto va invertido (ahorros, escudo perdido) [Consulta Claude 1/12] | [[01 Proyecto y flujo incremental]] |
| **Espacio que queda libre con oferta de alquiler** | "queda vacío… un vecino ofreció alquilarlo" | IAI, una sola vez (no además costo de oportunidad) [Consulta Claude 1/12] | [[01 Proyecto y flujo incremental]] |
| **Préstamo sobre "activo fijo"** | "50% de las inversiones en activo fijo" | Sin capacitación, sin IVA, sin WC [Consulta Claude 2/12] | [[14 Préstamos - francés, alemán, americano y gracia]] |
| **Indemnización "un sueldo bruto por año"** | "sueldo bruto" | Sin CS [Consulta Claude 2/12] | [[08 Sueldos, indemnizaciones y ahorros]] |
| **"Crece 10 puntos" de market share** | "crecerá en 10 puntos incrementales… (acumulado)" | **Sumar** puntos porcentuales: 6% → 16% → 26%. No × 1,1 [Consulta Claude 02/12] | [[07 Precio - markup, margen, equilibrio y elasticidad]] |
| **Elasticidad con suba de precio** | "se incrementa 5%… elasticidad 0,8" | E = −0,8 y ΔP% = **0,05** (no 1,05) → Q × 0,96 [Consulta Claude 02/12] | [[07 Precio - markup, margen, equilibrio y elasticidad]] |
| **Dos alternativas con cosas en común** | "evalúe las 2 alternativas", despido y ventas iguales en ambas | Dos flujos completos (el diferencial no da VAN del proyecto ni apalancamiento) [Consulta Claude 02/12] | [[01 Proyecto y flujo incremental]] |
| **Costos por cliente + costo fijo en la misma tabla** | "por cliente por mes" y "además … USD X mensuales" | Por cliente × cartera; el fijo aparte, sin multiplicar | [[06 Costos, producción y stock]] |
| **β dada por un ángulo** | "aproximación lineal con un ángulo de 35 grados" | β = **tan 35° = 0,7002**, no 35/90 [Consulta Claude 02/12] | [[15 WACC y tasa de descuento]] |
| **TNA sin capitalización** | "tasa nominal anual del 20%" y nada más | Supuesto m = 1 (flujo anual) → TEA = 20%; alternativa mensual 21,94% [Consulta Claude 02/12] | [[03 Tasas de interés]] |
| **Riesgo país en puntos básicos** | "492 puntos básicos" | 4,92% (÷ 10.000) | [[15 WACC y tasa de descuento]] |
| **Horas extra para pasar la capacidad** | "para aumentar a 14.000… horas extras a USD 120 la hora" | Stock con la capacidad ociosa; horas extra lo más tarde posible y **solo** sobre esas unidades [Consulta Claude 02/12] | [[12 Capacidad - cuándo comprar la máquina o stockear]] |
| **"Costo" de mantenimiento que paga el cliente** | "precio de USD 200 más un costo de mantenimiento del 20%" | Es **ingreso** (parte del precio, con descuento) [Consulta Claude 02/12] | [[05 Ventas, IIBB e IVA]] |

> Trampas de un ejercicio completo: [[Estrella (ej 47) - trampas del ejercicio]].

## Errores de mecánica

| Error | Correcto |
|---|---|
| Poner la cuota entera como egreso | Interés (EAI) + capital (ENAI) |
| Restar el préstamo de la inversión | Inversión total (ENAI) + préstamo (INAI) |
| Costos variables sobre lo producido en el FF | Sobre lo **vendido** (lo producido va al WC) |
| Desperdicio × (1 + d) | ÷ (1 − d) |
| Restar el valor residual antes de depreciar | Depreciar el 100%, vender aparte |
| Sumar instalación al % de venta del activo | El % va sobre el VO del activo solo |
| Vender lo desinvertido sin que lo digan | Solo VL como GND |
| Depreciar el terreno | No deprecia; VL = costo |
| WC del año *t* en el año *t* | En el año **t − 1** |
| Recuperar solo el WC inicial | Recuperar el **acumulado** |
| Meter préstamo, ventas de activos o ahorros en el WC | Afuera |
| WC con el primer mes positivo | Mirar los 12 meses, tomar el máximo déficit |
| Calcular IIGG en el año de quebranto | IIGG = 0 y trasladar la UAI |
| Trasladar la UN en el quebranto | Trasladar la **UAI** |
| Olvidar el ajuste de algún GND | Revertir **todos** |
| Descontar el año 0 | El año 0 va sin descontar |
| Valor de venta del año 5 menor que el del año 10 | Interpolar sin descontar |
| Kd promedio simple | Kd **ponderado** por monto |
| Margen = costo × (1 + %) | Margen: C / (1 − m). Markup: C × (1 + m) |
| Regalía restada para llegar a la venta neta | Es EAI aparte |
| Ke = Rf + β (Rm − Rf) **×** RP | El riesgo país se **suma** |
| Depreciar solo el equipamiento y olvidar el software | "Todas las inversiones se deprecian" incluye el software (900.000 / 5 = 180.000) |
| CS de **un** empleado (sueldo × CS × 13) | × cantidad de empleados también |
| Sumar el costo fijo mensual a los costos por cliente y multiplicar todo por clientes | Fijo aparte |
| Escribir a mano los años 4 y 5 | Arrastrar fórmulas: si corregís arriba, se actualizan |
| Ajustar la Rf por el plazo del bono (5 vs 10 años) | Es anual: va directo |
| Dejar filas duplicadas (o viejas) dentro del rango de un `SUM()` | Una fila por concepto; revisar el rango después de insertar o borrar filas |
| Insertar una fila y que una serie quede corrida un año (ej.: interés desde el año 2) | Chequear que cada fila arranque en la columna correcta |
| UN del año de quebranto tomada de la celda del quebranto | UN = UAI − IIGG, siempre |
| GND del quebranto y su ajuste con signos opuestos en una planilla que **resta** GND y **suma** ajustes | Mismo número y mismo signo en las dos celdas ([[17 Quebranto impositivo]]) |
| IIGG = 0 en un año negativo **sin** que el enunciado diga quebranto | IIGG negativo = ahorro de la empresa ([[17 Quebranto impositivo]]) |
| Invertir cada año el WC **total** en vez del **incremento** | Inversión = WC(t) − WC(t − 1); recuperar el acumulado |
| Cargar con signo negativo un egreso en una fila que se resta | Mirar cómo suma la planilla: gasto positivo si la fila se resta |
| Olvidar las CS sobre comisiones | Comisión remunerativa × CS |
| **Amortización del préstamo dentro del rango de la UAI** (otra vez, Recuperatorio) | Capital **abajo** (ENAI): arriba da un escudo fiscal falso |
| Ajuste de un GND con `=+D35` (mismo signo) en una planilla que suma los ajustes | El ajuste **revierte**: `=-D35` |
| Depreciación pendiente de un activo viejo los 5 años | Solo las cuotas que le quedan (VL / cuota) |
| Gasto del ejercicio (capacitación) en ENAI | EAI: *"es un gasto del ejercicio"* |
| `SUM()` de IVA o de préstamo sobre un rango que incluye filas ajenas (capacitación, UAI, WC) | Sumar solo las celdas de las inversiones |
| Kd neto × (1 − T), o × T | Kd neto va directo |
| WC: stock inicial con signo cambiado, o stock **y** compra en el mes 0 | Una sola salida en el mes 0: el stock, a costo |
| WC: acumulado `=+Q12` sin sumar el mes | `=Q12+R11` |
| Equilibrio = costos / 12 / ticket | CF / contribución por unidad |
| Kd con `90000+0.11` en vez de `90000*0.11` (WACC 33%) | Revisar que el WACC dé razonable; si da > Ke, hay un error |
| Descuento comercial aplicado a una sola parte del precio (solo al mantenimiento) | Descuento sobre todo el precio del producto |
| Calcular una fila (inversión comercial) y no llevarla al FF | Chequear que cada cálculo auxiliar llegue al flujo |
| CVU con horas extra para **todas** las unidades | Recargo solo sobre las unidades producidas con horas extra |
| WC: costos **unitarios** / 12 sin × unidades | Costo unitario × unidades / 12 |
| WC: cobros y pagos a 30/60 días en el mes 1 | Mes 1 = primer mes de operación: 30 días → mes 2, 60 días → mes 3 |
| Flujo "puro" con intereses y préstamo | Dos flujos: puro sin financiación, accionista con |

## Fuentes
Todas las notas · [Clase 16/10] · [Clase 20/10] · [Clase 23/10] · [Resumen amigo: errores comunes] · [Consulta Claude 29/11: Parcial AdManager] · [Consulta Claude 1/12: comparación con la resolución del Parcial] · [Consulta Claude 1-2/12: Recuperatorio Farmaplus] · [Consulta Claude 02/12: Parcial 2026 1er cuatri]
