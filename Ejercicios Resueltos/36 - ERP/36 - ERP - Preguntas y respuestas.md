# Ej 36 · ERP: preguntas y respuestas

Consultas hechas mientras se resolvía el ejercicio, con la respuesta concreta de cada una. Los números son los de la planilla [36 - erp.xlsx](36%20-%20erp.xlsx), ya corregida. Los criterios siguen las notas del apunte ([[08 Sueldos, indemnizaciones y ahorros]], [[09 Inversión inicial y depreciación]], [[13 Capital de trabajo (Working Capital)]], [[14 Préstamos - francés, alemán, americano y gracia]], [[15 WACC y tasa de descuento]], [[16 VAN puro vs VAN del accionista - apalancamiento]]).

> [!note] Enunciado
> - La guía **no trae consignas** para el ej 36: solo el caso. Se resolvió lo habitual (VAN puro, VAN del accionista y si conviene el préstamo).
> - En el ER, "Utilidad Neta a I e I" (28.275) no cierra con 39.600 − 7.912 − 3.412 = 28.276. Es una diferencia de \$1 que ya está en el original y no afecta nada.

**Supuestos a dejar escritos en la hoja:**
- Horizonte de **5 años** (el de la depreciación).
- Mantenimiento = 20% del valor de las licencias **sin la implementación**: 20% × 50 × 1.000 = **10.000/año**. La planilla lo deja fijo en los 5 años (ver §1).
- Las 10 licencias del año 3 son **adicionales**, no reemplazo.
- **Ke = ROE** = 4.444 / 157.044 = **2,83%**, porque el enunciado no da datos para CAPM ([[Dudas abiertas para consultar]] #17).
- La liberación de WC va **solo en el año 1** y no se revierte al final ([[Dudas abiertas para consultar]] #26).

---

## Datos ya procesados (para controlar la planilla)

| Concepto | Cálculo | Importe | Fila |
|---|---|---:|---|
| Licencias iniciales | 50 × 1.000 | 50.000 | ENAI año 0 |
| Implementación | dato | 500.000 | ENAI año 0 |
| Depreciación inicial | 550.000 / 5 | 110.000/año | GND años 1–5 |
| Reinversión 10 licencias | 10 × 1.000 | 10.000 | ENAI columna 3 en la planilla (⚠️ ver §12) |
| Depreciación reinversión | 10.000 / 5 | 2.000/año | GND años 3–5 |
| Consultoría | 500 × 3 meses | 1.500 | EAI año 1 |
| Mantenimiento | 20% × 50.000 | 10.000/año | EAI años 1–5 |
| Ahorro de personal | dato | 500.000/año | IAI años **2–5** |
| Indemnización | 1 año de ese personal | 500.000 | EAI año **1** |
| Liberación WC: CxC | 150.000 / 64 × 2 | 4.687,50 | INAI año 1 |
| Liberación WC: inventario | 100.000 / 50 × 5 | 10.000 | INAI año 1 |

### Tasa de descuento

- **Kd** = 30% × 8% + 70% × 12% = **10,8%**. Proveedores **no** entran.
- D = 300.000 · E = 152.600 + 4.444 = 157.044 · V = 457.044
- Xd = **65,64%** · Xe = **34,36%** · T = 35%
- **Ke = ROE = 2,83%**
- **WACC** = 0,3436 × 2,83% + 0,6564 × 10,8% × 0,65 = **5,58%**

### Préstamo (alemán, 15% TEA, 30% de la inversión)

Monto = 30% × 550.000 = **165.000**, amortización 33.000/año.

| Año | Saldo inicial | Interés | Amortización | Cuota |
|---|---:|---:|---:|---:|
| 1 | 165.000 | 24.750 | 33.000 | 57.750 |
| 2 | 132.000 | 19.800 | 33.000 | 52.800 |
| 3 | 99.000 | 14.850 | 33.000 | 47.850 |
| 4 | 66.000 | 9.900 | 33.000 | 42.900 |
| 5 | 33.000 | 4.950 | 33.000 | 37.950 |

---

## 1. "Paga anualmente un 20% del valor de la licencia": ¿del unitario, del total, con implementación?

Del **valor total de las licencias en uso, sin implementación**.
- El unitario solo (\$200/año) no tiene sentido: el mantenimiento se paga por cada licencia.
- La implementación es un servicio que se paga una vez y no da acceso a actualizaciones ni a soporte.

Si las 10 licencias del año 3 se suman, desde el año 3 serían 20% × 60.000 = **12.000**. La planilla deja 10.000 todos los años. Cualquiera de las dos está bien, pero hay que escribir el supuesto.

## 2. ¿Cómo se refleja el ahorro por reducción de personal?

Como un **ingreso afecto a IIGG (IAI)**. El flujo es incremental: si dejás de pagar \$500.000 de sueldos, el flujo mejora en \$500.000, y al bajar el gasto sube la utilidad y pagás más impuesto. Va **desde el año 2** ("a partir del segundo año"). Ver [[08 Sueldos, indemnizaciones y ahorros]].

## 3. "Indemnización equivalente al valor de 1 año": ¿de qué?

Del **costo anual de ese personal: \$500.000**. El enunciado lo vincula a propósito ("esto viene asociado con…"). Es **EAI en el año 1** (se paga en el último mes del año 1) y genera ahorro fiscal: 500.000 × 35% = 175.000.

## 4. ¿Para qué está "la empresa proyecta utilidades"?

En el año 1 el proyecto da **pérdida** (indemnización + consultoría + mantenimiento + depreciación, y todavía sin ahorro): UAI = **−621.500**. Como la empresa tiene utilidades, esa pérdida se descuenta de las del resto de la empresa y el IIGG del año 1 queda **positivo** (ahorro fiscal de 217.525). **No hay quebranto** ([[17 Quebranto impositivo]]).

## 5. ¿Cómo se usan la reducción de días de CxC e inventario?

Es una **liberación de capital de trabajo** (método D, "por variación de días", [[13 Capital de trabajo (Working Capital)]] §3). Plata que estaba inmovilizada pasa a la caja.

| Rubro | Cálculo | Liberado |
|---|---|---:|
| Cuentas por cobrar | 150.000 / 64 días × 2 | 4.687,50 |
| Inventario | 100.000 / 50 días × 5 | 10.000 |
| **Total** | | **14.687,50** |

- **INAI** (no paga impuesto: es un movimiento de balance, no una ganancia), **una sola vez** en el año 1.
- **No** se suma un interés aparte. Que la plata esté antes ya se refleja al descontar con el WACC.

## 6. ¿Qué entra en el WC de este ejercicio?

**Solo la baja de CxC y de inventario.** Proveedores no cambia (el enunciado no lo menciona) y no hay ventas ni plazos mensuales, así que **no** se arma el cuadro de déficit acumulado. Licencias, consultoría, mantenimiento, ahorro e indemnización van en otras filas del flujo.

## 7. ¿La liberación de WC es "el ahorro"?

No. Son dos cosas distintas:

| | Liberación de WC | Ahorro de personal |
|---|---|---|
| Monto | 14.687,50 | 500.000 |
| Frecuencia | Una sola vez (año 1) | Todos los años (2–5) |
| ¿Paga IIGG? | No (INAI) | Sí (IAI) |
| Qué es | Plata que ya era tuya pasa a la caja | Un gasto que dejás de pagar |

## 8. ¿Por qué el costo diario sale del balance y no del ER?

Con el ER (CMV / 365, Ventas / 365) los datos **no cierran**: 100.000 de inventario con un CMV de 59.400 son **614 días**, no 50, y 150.000 de CxC con ventas de 99.000 son **553 días**, no 64. Dividiendo el saldo del balance por los días del enunciado, los dos datos coinciden. Con el ER la liberación daría ~\$1.356 en lugar de 14.687,50, una diferencia chica frente al ahorro de \$500.000.

## 9. ¿El Ke es 1?

No. Un Ke de 1 sería pedir 100% de rendimiento. Sin CAPM se usa el **ROE** = 4.444 / 157.044 = **2,83%** (empresa que no cotiza, [[15 WACC y tasa de descuento]] §5). La variante 4.444 / 152.600 (solo capital social) da 2,91%.

> [!warning] Ke < Kd
> En teoría el Ke debería ser mayor que el Kd, porque el accionista corre más riesgo que el banco. Acá da 2,83% contra 10,8% porque el año tuvo poca utilidad: es una limitación de usar el ROE contable. Vale la pena mencionarlo.

## 10. ¿El préstamo nuevo entra en el WACC?

**No.** El WACC es el de la empresa **antes** del proyecto ([[15 WACC y tasa de descuento]] §1). El préstamo va solo al flujo del accionista.

## 11. Revisión de la planilla: errores encontrados

1. **Referencia circular en la UAI:** `D13 = SUM(D4:D18)` se incluía a sí misma, junto con el IIGG, la UN y los ajustes. Pasó a ser `SUM(D4:D12)`, y en el flujo del accionista `SUM(D35:D44)`.
2. **Signo del IIGG:** `D14 = -D13*0,35` y `D15 = D13 - D14` restaban el impuesto dos veces, y la UN del año 2 daba 513.000, más que la UAI (380.000). Ahora `D14 = D13*0,35` y `D15 = D13 - D14`.
3. **Ahorro de personal en el año 1:** había `D4 = 500000` y `D9 = -D4`, así que el ahorro y la indemnización se cancelaban. Ahora el ahorro arranca en el año 2 y la indemnización es `-K22`, en las dos secciones.
4. **Amortización del préstamo como EAI:** la devolución de capital no es gasto. Pasó a ENAI (fila 56).
5. **Intereses restados dos veces:** ya estaban como EAI (fila 44) y la fila 51 los volvía a restar en "ajustes". Primero se le cambió el signo, con lo que los intereses quedaban sumados de vuelta y desaparecía su pago. La fila se **eliminó**.

> [!note] Queda como está (criterio)
> La depreciación de las 10 licencias es 10.000 / 5 = 2.000 durante 3 años, así que quedan **4.000 sin depreciar** al final. Alternativas: depreciar en 3 años (3.333/año) o sumar un **valor residual** de 4.000 en el año 5.

## 12. ¿"Principios del año 3" va en la columna 2 o en la 3?

Según el criterio del apunte, **en la columna 2**: "a comienzo del año 3 → columna 2", porque el principio del año 3 es el fin del año 2 ([[Dudas abiertas para consultar]], preguntas respondidas). La planilla la tiene en la **columna 3** (F22). La depreciación sigue empezando en el año 3.

| Reinversión en | VAN puro | VAN accionista |
|---|--:|--:|
| Columna 3 (planilla) | 361.681 | 343.456 |
| Columna 2 (criterio del apunte) | 361.207 | 342.982 |

La diferencia es de unos \$470 y no cambia ninguna conclusión. Para el parcial conviene usar la columna 2.

---

## Respuestas finales del ejercicio

| | Año 0 | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 | VAN (5,58%) | TIR |
|---|--:|--:|--:|--:|--:|--:|--:|--:|
| Puro | −550.000 | −279.287,5 | 357.000 | 347.700 | 357.700 | 357.700 | **361.681** | 19,1% |
| Accionista | −385.000 | −328.375 | 311.130 | 305.047,5 | 318.265 | 321.482,5 | **343.456** | 21,05% |

| Punto | Respuesta |
|---|---|
| ¿Conviene el ERP? | **Sí**: VAN puro > 0 y TIR 19,1% > WACC 5,58% |
| ¿Conviene el préstamo? | **No apalanca**: VAN accionista < VAN puro. El préstamo cuesta 15%, muy por encima del WACC (5,58%), y el escudo fiscal de los intereses no alcanza a compensar la diferencia ([[16 VAN puro vs VAN del accionista - apalancamiento]]) |
| TIR del accionista más alta | Solo porque se pone menos capital propio en el año 0. Para decidir manda el VAN |
