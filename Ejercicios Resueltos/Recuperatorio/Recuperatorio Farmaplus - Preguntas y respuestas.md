---
tags: [sdg, parcial, recuperatorio, ejercicio-resuelto]
aliases: [Recuperatorio Farmaplus, Farmaplus Cloud, Farmaplus]
---

# Recuperatorio 13/11/2026 · Farmaplus Cloud (Farmaplus S.A.) · Preguntas y respuestas

Planilla: `Recuperatorio.xlsx` (hoja "Parcial"; las celdas en amarillo son las que se corrigieron en la revisión del 2/12). [Consulta Claude 1-2/12]

> [!note] El caso en una línea
> Una cadena de 40 farmacias reemplaza su sistema de gestión con servidores propios por una plataforma en la nube y suma un canal de venta online. El 40% de los pedidos online es **canibalización** del mostrador. Horizonte de 5 años, préstamo del 50% del activo fijo, WACC con dos bonos y tabla de betas.

## Resultado

| | Año 0 | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|---|---:|---:|---:|---:|---:|---:|
| UAI | −42.000 | 12.878 | 64.963 | 92.668 | 170.642 | 252.149 |
| IIGG (35%) | −14.700 | 4.507 | 22.737 | 32.434 | 59.725 | 88.252 |
| **FF del accionista** | **−391.800** | **17.133** | **30.367** | **58.427** | **210.627** | **433.591** |

**WACC 13,46% · VAN = 44.595 · TIR = 16,4% → conviene**, con poco margen. La versión antes de la revisión daba VAN 78.351 y, a mitad de la corrección, −8.295.

## Datos procesados

| Concepto | Cálculo | Valor | Fila |
|---|---|---:|---|
| Consultora | Ya facturada | — | Costo hundido |
| Ahorro licencia + soporte | (10.000 + 2.500) × 12 | 150.000/año | IAI |
| Ahorro 3 empleados | 3 × 2.500 × 13 × 1,4 | 136.500/año | IAI |
| Indemnización | 3 × 2.500 × 6 (sueldo **bruto**, sin CS) | 45.000 | EAI año 0 |
| DevOps | 4.500 × 13 × 1,4 | 81.900/año | EAI |
| Capacitación | *"gasto del ejercicio"* | 15.000 | EAI año 0 |
| Alquiler datacenter | 1.500 × 12 | 18.000/año | IAI |
| Servidores viejos | Venta 90.000 · VL 180.000 − 3 × 36.000 = 72.000 | Ganancia 18.000 | IAI + GND año 0 |
| Depreciación que se pierde | Le quedaban 2 cuotas de 36.000 | +36.000 años 1 y 2 | GND invertido (⚠️ #35) |
| Software + migración | 470.000 / 5 | 94.000/año | ENAI año 0 · GND |
| Picking | 40.000 / 4 (impositiva) · venta 30% = 12.000, VL 0 | 10.000 años 1 a 4 | ENAI · GND · IAI año 5 |
| IVA de inversiones | 21% × 510.000 · recupero / 5 | 107.100 · 21.420/año | ENAI año 0 · INAI años 1 a 5 (⚠️ #37) |
| Nube · base de datos | 8.000 × 12 · 48.000 | 96.000 · 48.000 | EAI |
| Venta incremental | Pedidos × 12 × 25 × **60%** | 1.260.000 (año 1) | IAI |
| CMV | 68% de la venta incremental | 856.800 (año 1) | EAI |
| Logística | 2 × pedidos × 12 (**100%**) | 168.000 (año 1) | EAI |
| Comisión plataforma | 3% de la venta **total** | 63.000 (año 1) | EAI |
| Atención al cliente | 2 × 1.800 × 13 × 1,4 | 65.520/año | EAI |
| Marketing | 3.000 × 12 | 36.000/año | EAI |
| Préstamo | 50% × 510.000 (sin IVA) · TEA 1,02¹² − 1 = 26,82% · francés n = 3 | 255.000 · cuota 134.180 | INAI · EAI interés · ENAI capital |
| WC | Ver la nota 13 | 74.400 → recupero 154.274 | ENAI / INAI (⚠️ #36) |
| Ke | 4,5% + 0,95 × 6% + (9,5% − 4,5%) | 15,2% | |
| WACC | 0,8 × 15,2% + 0,2 × 6,5% (Kd ya neto) | **13,46%** | |

## Preguntas que surgieron (y dónde quedó cada respuesta)

- **¿El sueldo bruto se pasa a neto?** No. → [[08 Sueldos, indemnizaciones y ahorros]]
- **¿La migración es parte de la base amortizable?** Sí: *"se capitaliza"* = se activa. → [[09 Inversión inicial y depreciación]]
- **¿El picking se deprecia en 4 u 8 años?** En 4 (impositiva). → [[09 Inversión inicial y depreciación]]
- **¿El IVA de las inversiones es trampa?** No: con recupero diferido va al flujo. → [[05 Ventas, IIBB e IVA]]
- **¿El alquiler del datacenter entra si no dicen que se acepta?** Sí, como IAI y una sola vez, con supuesto. → [[01 Proyecto y flujo incremental]]
- **¿TEM?** Tasa efectiva mensual → TEA = (1 + TEM)¹² − 1. → [[03 Tasas de interés]]
- **¿Faltan las ventas del mostrador?** No: se cancelan; solo importa lo que se mueve (erosión de ventas). → [[01 Proyecto y flujo incremental]]
- **¿Con/sin proyecto o un solo flujo?** Uno incremental; lo que está solo sin proyecto va invertido, aunque haya "decisiones". → [[01 Proyecto y flujo incremental]]
- **¿Un EAI que desaparece es IAI o INAI?** IAI. → [[01 Proyecto y flujo incremental]]
- **¿La depreciación del servidor viejo es un ahorro?** No: es escudo fiscal que se pierde. → [[01 Proyecto y flujo incremental]]
- **¿Nube y DevOps van al WC?** No, porque la consigna pide el WC del canal. → [[13 Capital de trabajo (Working Capital)]]
- **¿Qué hago con los dos bonos?** Rf = EE.UU.; RP = spread. → [[15 WACC y tasa de descuento]]

## Errores de la planilla (y corrección)

| Error | Efecto | Corrección |
|---|---|---|
| Amortización del préstamo dentro de la UAI | Escudo fiscal falso | ENAI |
| Préstamo sobre capacitación + IVA + WC, después sobre el 100% | Préstamo de 321.855 y después de 510.000 | 50% × 510.000 |
| IVA sobre un rango que incluía capacitación, UAI, IIGG y UN | 127.890 | `SUM(C50:C52)*0.21` = 107.100 |
| Capacitación en ENAI | Sin escudo fiscal | EAI año 0 |
| Indemnización con CS | 63.000 | 45.000 |
| Depreciación del servidor viejo los 5 años | Escudo que no existe en los años 3 a 5 | Solo años 1 y 2 |
| Ajuste del picking con el mismo signo | −20.000/año de caja | `=-D35` |
| WACC: Xd = 25%, Kd × 0,65 (y después × 0,35), β 1,05 | WACC 12,9% / 11,97% | Xd 20%, Kd directo, β 0,95 → 13,46% |
| WC: costos de la plataforma y del sistema viejo | Déficit infinito | Solo el canal |
| WC: stock con signo cambiado, stock + compra en el mes 0, acumulado sin sumar, ΔWC sobre la variación | WC de 8.460, después 151.260 | 74.400 |
| Equilibrio = costos / 12 / ticket | 3.438 | CF / contribución = 4.127 |

Ver también: [[19 Errores comunes y trampas]] · [[Dudas abiertas para consultar]] #35 a #38 · [[Parcial - Preguntas y respuestas]].
