---
tags: [sdg, parcial, ejercicio-resuelto]
aliases: [Parcial AdManager, AdManager Cloud, NubeCreativa]
---

# Parcial 24/10/2026 · AdManager Cloud (NubeCreativa S.A.) · Preguntas y respuestas

Revisión del barrido de datos de `Parcial.xlsx` (antes de armar el FF). [Consulta Claude 29/11]

## Datos ya revisados

| Concepto | Cálculo | Valor | Estado |
|---|---|---:|---|
| Altas (churn 20% sobre la cartera del año anterior) | Δcartera + bajas | 45 · 39 · 45 · 46 · 46 | ✅ |
| Bajas | cartera(t−1) × 20% | 0 · 9 · 15 · 21 · 26 | ✅ |
| Ventas brutas año 1 | 45 × 9.600 + 45 × 3.000 | 567.000 | ✅ |
| IIBB | 3% de la venta neta **de descuentos** | 15.309 (año 1) | ✅ |
| Estudio de mercado USD 40.000 | Ya facturado | — | ✅ costo hundido, afuera (escribirlo) |
| Equipamiento | 121.000 / 1,21 + 5% instalación | 105.000 | ✅ |
| Software | Se deprecia a 5 años | 180.000/año | ❌ faltaba |
| Depreciación equipamiento | 105.000 / 5 | 21.000/año | ✅ |
| Valor de venta equipamiento | 10% del VO **sin instalación** | 10.000 (+ 4.000 si se vende la ampliación) | ⚠️ #32 |
| Ampliación año 2 | 40% × 100.000 × 1,05 | 42.000 · dep. 8.400 (años 2 a 5) · VL año 5 = 8.400 | ✅ |
| Oficina propia | Costo de oportunidad 2.000 × 12 | 24.000 | ✅ |
| Sueldos | 4 nuevos (2 ya trabajan) × 3.000 × 13 × 1,4 | 218.400 | ❌ CS estaban sin × 4 |
| Infraestructura | 1.320 × cartera + 6.000 licencias (fijo) | Año 1: 65.400 | ❌ estaba mezclado |
| Inversión comercial / comisiones | 15% / 2% de la "venta neta" | Sobre la neta después de IIBB | ⚠️ #31 |
| Préstamo | 50% × 1.005.000 | 502.500 | ✅ |
| TEA | 1,01¹² − 1 | 12,68% | ✅ |
| Cuota francesa (gracia 1 año, n = 4) | PAGO(12,68%; 4; −502.500) | 167.824 | ✅ |
| Xd | (2/3) / (1 + 2/3) | 40% | ✅ |
| Kd | TEA del banco como supuesto | 12,68% | ✅ ⚠️ #30 |
| β | Software (negocio), no Advertising (clientes) | 1,20 | ✅ justificar |
| Ke | 4,5% + 1,2 × 7% + 4,5% | 17,4% | ❌ la planilla multiplicaba por RP |
| WACC | 0,6 × 17,4% + 0,4 × 12,68% × 0,65 | **13,74%** | |

## Resultado final (comparado con la resolución del profe) [Consulta Claude 1/12]

| | Año 0 | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 | VAN | TIR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Mi planilla** (WACC 13,74%) | −503.000 | 32.295 | 89.557 | 192.497 | 278.483 | 358.017 | **79.967** | **18,4%** |
| Resolución del profe (WACC 13,04%) | −503.000 | −7.409 | 149.756 | 203.906 | 290.532 | 374.493 | **129.648** | **20,2%** |

**Conviene** en las dos. La primera versión de mi planilla daba VAN −326.678 (no convenía) por los errores de abajo.

### Errores que tuve (y cómo los corregí)

| Error | Efecto | Corrección |
|---|---|---|
| **Filas duplicadas**: inversión comercial, comisiones y licencias aparecían dos veces y `SUM()` tomaba las dos | Costos contados dos veces todos los años | Una sola fila por concepto, con fórmula |
| **Cuota entera** del préstamo abajo de la línea | Interés restado dos veces (arriba y abajo) | Abajo, solo el **capital amortizado** |
| Al insertar una fila, el **interés del año 1** quedó afuera | Faltaban 63.730 de gasto | Revisar que cada fila arranque en el año 1 |
| **UN del año 1** tomada de la celda del quebranto (`= E28 − D30`) | UN positiva en un año con pérdida | `UN = UAI − IIGG` siempre |
| **Ajuste del quebranto** con signo cambiado (`= −E28`) | El ajuste restaba en vez de sumar | En una planilla donde los GND **se restan** y los ajustes **se suman**, GND y ajuste llevan **el mismo número y el mismo signo** |
| UAI del año 1 **escrita a mano** | No se actualizaba al corregir | Siempre fórmula |
| **WC fijo** en 500 | Faltaba el WC incremental | WC por agencia (500 / 45 = 11,11) × agencias nuevas → 333 / 333 / 278 / 222; total 1.666,67 |
| WC: puse el **total** de cada año y **con signo negativo** en una fila que se resta | Las inversiones de WC entraban como ingresos | Invertir el **incremento**, en positivo |
| **Recupero / VL del WC** sobre 500 | Recupero mal calculado | Sobre el acumulado: recupero 70% = 1.166,67; VL = 1.666,67 (el mismo valor en GND y en el ajuste) |
| Restaba otra vez el WC en el año 5 | Un egreso que no existe | En el año 5 solo se recupera |
| No calculé las **cargas sociales sobre las comisiones** | Faltaba el 40% sobre la comisión | Comisión × 0,4 como EAI |

### Diferencias de criterio con el profe (no son errores)

| Tema | Yo | Profe |
|---|---|---|
| Kd | TEA 12,68% → WACC 13,74% | 10% ("quedó afuera del enunciado") → WACC 13,04% |
| Costo de oportunidad (24.000) | Abajo de la línea (ENAI) | Arriba de la línea (EAI) |
| Base de la inversión comercial (15%) | Venta neta de descuentos (antes de IIBB) | Venta neta **después** de IIBB. Las comisiones (2%) las calcula **antes** de IIBB |
| Ampliación de equipos (42.000) | Columna año 2 | Columna año 1 (deprecia desde el año 2 igual) |
| Venta de la ampliación (año 5) | 4.000 (10% × 40%) | 11.200 (cálculo auxiliar de "complemento") |
| IIGG negativo en el año 2 | Ahorro (el quebranto es solo del año 1, según el enunciado) | Igual |

### Lo que me faltó responder
- **Punto de equilibrio**: CF 432.600 / contribución por agencia 5.636 ≈ **77 agencias**.
- **Preguntas conceptuales**: (1) el riesgo país va solo en el Ke, no se vuelve a sumar en el WACC; (2) qué es el churn y por qué importa en un SaaS; (3) conviene endeudarse porque Kd × (1 − t) < Ke (escudo fiscal).

## Pendiente
- ~~Capital de trabajo~~ ✅ · ~~Quebranto del año 1~~ ✅ · ~~Arrastrar fórmulas~~ ✅
- Escribir el punto de equilibrio y las 3 preguntas conceptuales en la planilla.

## Preguntas que surgieron
- **¿Cargas sociales × 12 o × 13?** × 13 (el SAC paga CS). → [[08 Sueldos, indemnizaciones y ahorros]]
- **¿Rf a 5 años = Rf a 10 años? ¿Se ajusta?** No se ajusta, es anual. → [[15 WACC y tasa de descuento]]
- **Tabla de beta + D/E por sector.** Beta del sector propio, sin reapalancar. → [[15 WACC y tasa de descuento]]
- **"Deuda = 2/3 del PN" → Xd.** 40%. → [[15 WACC y tasa de descuento]]
- **Año de gracia.** Interés sí, capital no; francés con n = 4. → [[14 Préstamos - francés, alemán, americano y gracia]]
- **Kd sin deudas anteriores.** TEA del banco como supuesto. → [[15 WACC y tasa de descuento]]

Ver también: [[19 Errores comunes y trampas]] · [[Dudas abiertas para consultar]] #28 a #32.
