# Ej 51 · Los 8 Scaloni: preguntas y respuestas

Consultas hechas mientras se resuelve el ejercicio, con la respuesta concreta de cada una. Los criterios siguen las notas del apunte ([[08 Sueldos, indemnizaciones y ahorros]], [[09 Inversión inicial y depreciación]], [[11 Reinversión y desinversión]], [[14 Préstamos - francés, alemán, americano y gracia]], [[15 WACC y tasa de descuento]], [[17 Quebranto impositivo]]).

> [!note] Enunciado verificado
> El texto pegado coincide con la guía (V1.7 R032026). Solo cambian detalles de redacción ("cada uno **de** ellos", "relevados"). Las cifras y la columna "Se abona" de las licencias (0 · 2 · 5 · 4 · 4) están bien.

**Supuestos a dejar escritos en la hoja:**
- Horizonte de **5 años**. Hoy = 2021 (la camioneta de 2019 es de "hace 2 años").
- Las remuneraciones "en mano / de bolsillo" se usan **tal cual** (nadie explicó cómo pasarlas a bruto, ver [[Dudas abiertas para consultar]] #14).
- Empleados: sueldo × **13** × **1,40**. Consultor: honorarios × 12, sin SAC ni CS.
- La **investigación de mercado ($700.000)** ya se pagó → **costo hundido**.
- La **camioneta** de Samp And Lobby **no es del proyecto** → afuera.
- La selectora y la balanza (\$8M) y el terreno vienen **sin IVA** (el enunciado no lo menciona / dice "netos").
- **Rm no está** en el enunciado → hay que pedirlo o suponerlo ([[Dudas abiertas para consultar]] #16).

---

## Datos ya procesados (para controlar la planilla)

### Precio por kg

Costo directo por kg = semilla 1.500 + bolsa 10 + sellado 100 = **1.610**

| Año | Cálculo | Precio |
|---|---|---:|
| 1 | dato | 7.000,00 |
| 2 | dato | 12.000,00 |
| 3 | 12.000 × 1,25 + 1.610 | **16.610,00** |
| 4 | 16.610 × 1,25 + 1.610 | **22.372,50** |
| 5 | ΔQ = 34.000 / 33.000 − 1 = +3,03% → 22.372,50 × (1 − 0,0303 / 2) | **22.033,52** |

### Ventas

| Año | Kg | Venta bruta | Desc. 2% | Devol. | Venta neta | Comerc. 1% VN | CV (1.610/kg) |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 18.000 | 126.000.000 | 2.520.000 | 1.890.000 (1,5%) | 121.590.000 | 1.215.900 | 28.980.000 |
| 2 | 23.000 | 276.000.000 | 5.520.000 | 4.140.000 (1,5%) | 266.340.000 | 2.663.400 | 37.030.000 |
| 3 | 29.000 | 481.690.000 | 9.633.800 | 7.225.350 (1,5%) | 464.830.850 | 4.648.309 | 46.690.000 |
| 4 | 33.000 | 738.292.500 | 14.765.850 | 7.382.925 (1%) | 716.143.725 | 7.161.437 | 53.130.000 |
| 5 | 34.000 | 749.139.773 | 14.982.795 | 7.491.398 (1%) | 726.665.580 | 7.266.656 | 54.740.000 |

- Descuento y devoluciones, los dos **sobre la bruta** (lo dice el enunciado). No hay IIBB.

### Costos fijos anuales (EAI, años 1–5)

| Concepto | Cálculo | Importe |
|---|---|---:|
| Embolsadores | 5 × 70.000 × 13 × 1,40 | 6.370.000 |
| Luz, gas y ABL | 1.210.000 / 1,105 | 1.095.023 |
| Administración | dato | 1.000.000 |

### Personal que se va

| Concepto | Cálculo | Año | Fila |
|---|---|---|---:|
| Indemnización director | 1M × 4 años × 4 remuneraciones (sin CS) | 0 | EAI **16.000.000** |
| Indemnización consultor | es externo (Moya Nos Brother's) | — | no va |
| Ahorro director | 1M × 13 × 1,40 | 1–5 | IAI **18.200.000** |
| Ahorro consultor | 500.000 × 12 | 1–5 | IAI **6.000.000** |

### Licencias (EAI en el año en que **se abona**)

| Año | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|---:|
| Licencia | 400.000 | — | 400.000 | — | **1.100.000** | 500.000 |

### Activos

| Activo | Año 0 | Años 1–5 | Final |
|---|---|---|---|
| Selectora + balanza | ENAI 8.000.000 + 800.000 (10%) = **8.800.000** | Depreciación **1.760.000**/año | Año 5: venta IAI 500.000 · VL = 0 |
| Desinstalación | EAI **100.000** (año 0) | — | — |
| Terreno | ENAI **300.000.000** | no deprecia | Año 5: venta IAI 50.000.000 · VL GND 300.000.000 (+ ajuste) |
| Maquinarias viejas | — | Año 1: venta IAI **4.000.000** (4,84M / 1,21) · VL GND **3.333.333** (4M / 1,20) | — |
| Mobiliario (VL 150.000, 3 cuotas) | — | ver tabla de abajo | — |

**Mobiliario** ([[11 Reinversión y desinversión]] §4):

| | Año 1 | Año 2 | Año 3 |
|---|---:|---:|---:|
| Depreciación mitad que sigue | 25.000 | 25.000 | 25.000 |
| Depreciación mitad desinvertida | 25.000 | | |
| VL mitad desinvertida (sin venta) | 50.000 | | |
| **Total GND (y ajuste)** | **100.000** | **25.000** | **25.000** |

### Préstamo de \$8M (francés, 5 cuotas anuales)

- TEA = (1 + 0,35 / 2)² − 1 = **38,0625%**
- Cuota = `=PAGO(0,380625;5;-8000000)` = **3.803.171**

| Año | Francés: interés | Francés: amortización | Alemán: interés | Alemán: amortización |
|---|---:|---:|---:|---:|
| 1 | 3.045.000 | 758.171 | 3.045.000 | 1.600.000 |
| 2 | 2.756.421 | 1.046.750 | 2.436.000 | 1.600.000 |
| 3 | 2.358.002 | 1.445.169 | 1.827.000 | 1.600.000 |
| 4 | 1.807.934 | 1.995.237 | 1.218.000 | 1.600.000 |
| 5 | 1.048.498 | 2.754.673 | 609.000 | 1.600.000 |
| **Total** | **11.015.855** | | **9.135.000** | |

### Tasa de descuento

- **Kd** = (30.000 + 48.000 + 150.000 + 0 + 102.221) / 5.665.250 = **5,83%** (la de 0% **entra**: es deuda y pesa)
- Xe = 0,9 · Xd = 0,1 · T = 35%
- Ke = 2% + 1,9 × (Rm − 2%) → **falta Rm**
- WACC = 0,9 × Ke + 0,1 × 5,83% × 0,65 = **0,9 × Ke + 0,379%**

---

## Trampas y dudas a definir antes de armar el flujo

> [!warning] ⚠️ El capital de trabajo da 0
> Con el método del déficit acumulado, el saldo **nunca es negativo**:
>
> | Mes | Cobros | Pagos | Acumulado |
> |---|---:|---:|---:|
> | 1 | 2.026.500 | 0 | +2.026.500 |
> | 2 | 5.066.250 | 806.744 (fijos) | +6.286.006 |
> | 3 | 10.132.500 | 3.221.744 (fijos + CV) | +13.196.763 |
>
> Cobrás el 20% de contado y el primer pago recién sale en el mes 2. → **WC = 0**: no hay fila de WC ni recupero. Escribilo explícito en la hoja para que se vea que lo calculaste.
> - Fijos por mes = (6.370.000 + 1.095.023 + 1.000.000 + 1.215.900) / 12 = 806.744.
> - La licencia del año 1 se paga en el año 0 → no entra ([[13 Capital de trabajo (Working Capital)]] §2).

> [!warning] ⚠️ Quebranto en el año 1
> "La empresa proyecta para el año 1 quebranto" → **IIGG = 0 en el año 1**, y la **UAI del proyecto del año 1** pasa al año 2 como GND con el mismo signo (y el ajuste con signo contrario). Ver [[17 Quebranto impositivo]] §2.
> - El año 0 **sí** tiene IIGG: indemnización + licencia + desinstalación = 16.500.000 de EAI → **ahorro de 5.775.000** (la empresa gana plata en el año 0).

> [!warning] ⚠️ Años de antigüedad del director: ¿4 o 5?
> - "**4 años** después de que ambos puedan desempeñarse… su relación con la empresa finaliza" → **4 años** → 16.000.000 (lo que usa el apunte).
> - Pero si hoy es 2021 y entró en 2016, son **5 años** → 20.000.000.
> - Usar 4 (el enunciado lo dice) y dejar el supuesto.

> [!note] Francés o alemán
> "Abonar la menor cantidad de IIGG al principio" → **francés**: paga más interés en los primeros años, o sea más deducción ([[14 Préstamos - francés, alemán, americano y gracia]] §3).
> - El interés del año 1 es igual en los dos (3.045.000). La diferencia arranca en el año 2.
> - Con el quebranto, el interés del año 1 no ahorra IIGG en el año 1: viaja dentro de la UAI al año 2. Sigue ganando el francés.
> - **Monto: \$8M** (la compra). El enunciado no da plazo → **5 años, cuotas anuales** (supuesto). Si se financian también el traslado y la instalación (8,8M), la cuota francesa es 4.183.488. **La planilla usa 8,9M** (también la desinstalación): cuota 4.231.028.
> - El préstamo va **solo al flujo del accionista**. El Kd **no** lo incluye ([[15 WACC y tasa de descuento]] §1).

> [!note] Precio de los años 3 y 4
> "Incrementando 25% el precio del año anterior **y sumándole** los costos directos" → **P × 1,25 + CD** (16.610). La otra lectura, (P + CD) × 1,25 = 17.012,50, no sigue el orden de la frase.
> - Costos directos = **1.610** (semilla, bolsa y sellado). Los embolsadores son un sueldo fijo mensual: no los meto por kg (supuesto).

> [!note] Desinstalación pagada por adelantado (\$100.000)
> **EAI en el año 0**, porque es cuando sale la plata. La otra opción, *"las dos"* según Jorge, es sumarla al valor amortizable (8,9M → 1.780.000/año). Ver [[09 Inversión inicial y depreciación]] §1 y [[Dudas abiertas para consultar]] #6.

> [!note] Otras a revisar
> - **Maquinarias viejas**: el enunciado no da su depreciación pendiente → solo venta + VL en el año 1. El markup del 20% sirve **solo para sacar el VL** (4M / 1,2), así que la ganancia gravada es 666.667.
> - **Terreno**: pierde 250M al venderlo → GND que ahorra **87.500.000** de IIGG en el año 5.
> - **Selectora**: se vende en 500.000 con VL 0 → paga IIGG por los 500.000.
> - **Ahorros e indemnización**: **no** van al WC ([[08 Sueldos, indemnizaciones y ahorros]] §4–5).
> - **Devoluciones**: el CV se calcula sobre los kg vendidos (no se recupera mercadería, supuesto).
> - **Elasticidad 2** → E = −2: la cantidad sube 3,03%, así que el precio **baja** 1,515%.

---

## 1. ¿La indemnización se calcula sobre el sueldo en mano?

**En el ejercicio, sí: 1M × 4 años × 4 = 16.000.000.** Es el único sueldo que da el enunciado, y no hay datos para pasarlo a bruto.

| Factor | De dónde sale | Valor |
|---|---|---:|
| Sueldo | "$1M para el director (en mano)" | 1.000.000 |
| Sueldos por año | "4 remuneraciones mensuales **por año trabajado**" | × 4 |
| Años trabajados | "**4 años** después… su relación con la empresa finaliza" | × 4 |
| **Indemnización** | 16 sueldos | **16.000.000** |

Los dos 4 son casualidad. Si fueran 5 años (2016 → 2021), serían 1M × 4 × 5 = 20.000.000.

- El "4 años después de que **ambos**…" vale para los dos, pero **solo importa para el director**. El consultor no se indemniza: trabaja en otra empresa (Moya Nos Brother's) y factura honorarios. Para él solo va el ahorro de 6.000.000/año.

- **En la vida real, no.** La indemnización se calcula sobre la **mejor remuneración bruta** mensual (sin SAC). Al empleado **no le descuentan nada** de la indemnización, porque no es remunerativa. Cobra el total.
- Para pasar de neto a bruto haría falta la tasa de **aportes del empleado** (≈ 17%). El **40%** del enunciado son las **cargas sociales que paga la empresa**, otra cosa. Dividir por 0,6 o por 1,4 estaría mal.
- "(Sin CS incluida)" → no se multiplica por 1,4. La indemnización no lleva contribuciones patronales.
- El criterio de clase ([[08 Sueldos, indemnizaciones y ahorros]] §4): **se calcula como dice el enunciado**, sobre el mayor sueldo. El 1M "promedio" se usa igual.
- Escribir el supuesto: *"Se toma la remuneración en mano como base, por no contar con la tasa de aportes para llevarla a bruto"* ([[Dudas abiertas para consultar]] #14).

## 2. ¿El ahorro por echar al director entra?

**Sí: IAI de 18.200.000 por año, del año 1 al 5.** Los despidos son "como inicio del proyecto", así que son parte de la decisión. Lo que la empresa deja de pagar es **incremental** ([[08 Sueldos, indemnizaciones y ahorros]] §5).

| Concepto | Cálculo | Años | Fila |
|---|---|---|---:|
| Ahorro director | 1M × 13 × 1,40 | 1–5 | IAI 18.200.000 |
| Ahorro consultor | 500.000 × 12 | 1–5 | IAI 6.000.000 |

- El ahorro va con el **costo completo** (con SAC y cargas sociales), aunque la indemnización vaya sin CS. Lo que dejás de pagar es todo lo que te costaba.
- **Año completo desde el año 1**: se lo echa en el año 0.
- **Paga IIGG**: es un ingreso afecto. Dejás de deducir ese sueldo, así que pagás más impuesto.
- **No entra al WC.**
- No se contrata reemplazo. Si el enunciado dijera que entra otro director, el ahorro sería solo la diferencia de sueldos.

## 3. Las maquinarias tienen 9 años: si deprecian a 10, ¿el VL no es 0?

**No supongas la vida útil: el enunciado te da el VL de forma indirecta.** "Markup del 20% sobre el VL" significa que el precio es el VL × 1,20. Si el VL fuera 0, el precio daría 0, y te dicen que es 4,84M.

| Paso | Cálculo | Resultado |
|---|---|---:|
| Precio sin IVA | 4.840.000 / 1,21 | 4.000.000 → **IAI** |
| Valor libro | 4.000.000 / 1,20 | 3.333.333 → **GND** (+ ajuste) |
| Ganancia gravada | 4.000.000 − 3.333.333 | 666.667 → paga 233.333 de IIGG |

- Control: 3.333.333 × 1,20 × 1,21 = **4.840.000** exacto. Los números están armados así a propósito.
- **Los 3.333.333 son el VL al momento de la venta, no la inversión inicial.** El VO de las maquinarias no está en el enunciado. Los 3.333.333 salen del precio: son lo que queda en libros cuando se venden (VO − 9 años de depreciación, o los que sean). Es el mismo VL que se da de baja como GND, así que la ganancia gravada (666.667) es justo el 20%.
- **El markup va sin IVA.** El VL es contable y nunca lleva IVA, porque el IVA de la compra fue crédito fiscal. El "(IVA incluido)" se refiere a los 4,84M. Orden: VL × 1,20 = precio neto → × 1,21 = precio con IVA. Si aplicaras el markup al precio con IVA, el VL daría 4.840.000 / 1,20 = 4.033.333, más que el precio neto de 4M: venderías con pérdida, y eso contradice el markup.
- El "hace 9 años" es **de relleno**. Lo que importa es el VL que sale del markup. Si querés justificarlo, con ese VL la vida útil sería más larga que 10 años, o el VO mucho mayor. No hace falta.
- Aunque fuera a 10 años, al **inicio** del año 1 le quedaría una cuota (VO / 10). El VL recién llega a 0 al **final** del año 1.
- **Sin depreciación en el año 1** (supuesto: se venden al **inicio** del año 1). No se puede calcular, porque no hay VO ni vida útil. Además, el VL del markup ya es el del momento de la venta: si hubo depreciación en el año 1 antes de vender, ya está descontada en esos 3.333.333.
- Tampoco va la depreciación futura que se pierde al venderlas (el escudo que tendrían en el "sin proyecto"), por la misma falta de datos.

## 4. Precios: ¿por qué la elasticidad es −2 y el 25% va en los dos años?

**Elasticidad −2.** La elasticidad precio de la demanda es **negativa por definición**: si sube el precio, baja la cantidad, y al revés. Los enunciados la dan en **valor absoluto** ("elástica de 2" = |E| = 2 > 1). Ver [[07 Precio - markup, margen, equilibrio y elasticidad]] §5: *"si te dan 'elasticidad 0,9', usá −0,9"*.
- Control con sentido común: en el año 5 la cantidad **sube** (33.000 → 34.000). Para vender más hay que **bajar** el precio. Con +2 venderías más cobrando más, y eso no es una demanda normal.

**25% en los años 3 y 4.** *"Asentándose esta estrategia **en el año 3 y 4**, incrementando el precio del KG un 25% **el precio del año anterior** y sumándole los costos directos."*
- La regla se aplica a **cada uno** de los dos años, y "del año anterior" se lee año por año: el 3 sobre el 2 y el 4 sobre el 3.
- Año 3 = 12.000 × 1,25 + 1.610 = 16.610 · Año 4 = 16.610 × 1,25 + 1.610 = **22.372,50**.
- Sí, el CD se suma otra vez sobre un precio que ya lo tenía. Es lo que dice la letra. Escribir el supuesto.
- `=M37+N38` (18.220) no sale de ninguna lectura: suma el CD pero saltea el aumento.

## 5. WC: si cambian precios y costos cada año, ¿cómo proyecto los años 2 a 5?

**Criterio de clase: el año 1 mes a mes, y los demás proporcionales a las unidades** ([[13 Capital de trabajo (Working Capital)]] §4: *"vamos con la tablita lineal siempre"*). Si cambian precios o costos, en el parcial no se recalcula. Lo correcto sería hacer un déficit por año (*"hacés uno por año"*).

**Acá da 0 con cualquiera de los dos métodos.** Hice el déficit mes a mes de cada año, como si arrancara de cero:

| Año | Acum. mes 1 | Acum. mes 2 | Acum. mes 3 | Peor mes | WC |
|---|---:|---:|---:|---:|---:|
| 1 | 2.026.500 | 6.286.006 | 13.196.763 | +2.026.500 | **0** |
| 2 | 4.439.000 | 14.609.131 | 32.790.930 | +4.439.000 | **0** |
| 3 | 7.747.181 | 26.022.355 | 59.774.649 | +7.747.181 | **0** |
| 4 | 11.935.729 | 40.472.846 | 94.421.784 | +11.935.729 | **0** |
| 5 | 12.111.091 | 41.077.847 | 95.760.665 | +12.111.091 | **0** |

- El mes 1 siempre da positivo: cobrás el 20% de contado y no pagás nada.
- Los precios suben mucho más rápido que los costos, así que cada año el margen es mayor.
- Con la regla de tres: WC₁ = 0 → 0 × Qₜ / Q₁ = 0.
- En la hoja: hacé el año 1 mes a mes y anotá *"el saldo acumulado nunca es negativo → WC = 0 todos los años"*.

---

## Respuestas finales del ejercicio

| Punto | Respuesta |
|---|---|
| Préstamo | **Francés** (más interés al principio → menos IIGG). En la planilla: \$8,9M (equipos + instalación + desinstalación) a TEA 38,0625%, cuota 4.231.028 |
| Flujo del accionista | −310.625.000 · 106.898.050 · 118.863.165 · 276.309.757 · 432.905.659 · 576.549.267 |
| Payback | Se recupera en el **año 3** |
| TIR (accionista) | **58,46%** |
| VAN accionista | **564.293.836** con Rm = 10% supuesto (Ke 17,20% · WACC 15,86%). Con Rm 8% → 664,5M · con Rm 12% → 478,0M |
| ¿Conviene? | **Sí**, con cualquier Rm razonable. Para que el VAN dé 0, el WACC tendría que llegar a la TIR (58%) |
| VAN puro | No se hizo (decisión del usuario) |

**Supuestos usados en la planilla:** remuneraciones en mano tal cual · 4 años de antigüedad · consultor sin indemnización ni CS · camioneta afuera · maquinarias viejas vendidas al inicio del año 1, VL = 4M / 1,2, sin depreciación · P₃ y P₄ = P × 1,25 + 1.610 · E = −2 · desinstalación EAI en el año 0 · préstamo de 8,9M a 5 años · WC = 0 · quebranto del año 1 al año 2 · Rm = 10% (falta en el enunciado).

---

## Aprendizajes del ejercicio

### Conceptos

1. **Leé de quién es cada dato.** El "4 años después de que **ambos**…" vale para los dos, pero solo el director se indemniza. El consultor es externo: solo da ahorro, con honorarios × 12, sin SAC ni CS.
2. **El ahorro va con el costo completo; la indemnización, como diga el enunciado.** Ahorro del director = 1M × 13 × 1,40. Indemnización = 1M × 4 × 4, "sin CS".
3. **Si te dan un markup sobre el VL, el VL sale del precio.** No lo calcules con la antigüedad ni con una vida útil supuesta. El markup va **sin IVA** (el VL nunca lleva IVA): VL × 1,2 × 1,21 = 4,84M. El "hace 9 años" es relleno.
4. **La elasticidad de la demanda es negativa** aunque te la den como "2". Control: si la cantidad sube, el precio baja.
5. **"En el año 3 y 4… del año anterior"** = la regla se aplica cada año sobre el precio del anterior.
6. **Venta neta = bruta − descuentos − devoluciones**, cada uno sobre la base que diga el enunciado (acá, la bruta).
7. **Lo que se paga por adelantado y es servicio es EAI en el año del pago** (desinstalación). Que se financie con el préstamo no cambia cómo se trata.
8. **Financiarlo no lo hace parte del préstamo:** el préstamo solo agrega tres filas (ingreso en el año 0, interés como EAI, amortización como ENAI).
9. **Francés vs alemán:** "menos IIGG al principio" = **más** interés deducible → **francés**. No confundir con "pagar menos intereses al principio", que es alemán.
10. **TNA capitalizable → TEA antes de usarla.** "Semestralmente" = 2 períodos por año, no 48.
11. **WC con plazos de cobro y pago:** solo el año 1 mes a mes; los demás, regla de tres sobre unidades. Si el saldo acumulado nunca es negativo, **WC = 0**. El mes 1 cobra el contado y todavía no paga nada.
12. **Quebranto** ([[17 Quebranto impositivo]] §3 bis):
    - Hay quebranto cuando **la empresa** proyecta pérdidas (acá, el año 1). Depende de todos los negocios y proyectos de la empresa, no solo de este.
    - La empresa pierde plata → ese año **no paga IIGG**, tampoco el de **este** proyecto.
    - Si **este proyecto** ganó, al año siguiente se suma a la base y se paga el IIGG. Si perdió, se resta.
    - Va como **GND** en el año siguiente. En un bloque de GND que se resta: utilidad **positiva** → cargarla **negativa** ("gasto negativo", − − = +, suma). Utilidad **negativa** → cargarla **positiva** (gasto común, − + = −, resta).
    - El **ajuste** siempre hace lo contrario: si sumó a la base, resta de la caja, y al revés. Con mi forma de armar el flujo, la celda del GND y la del ajuste terminan con el **mismo signo** (−102.548.182 las dos).
13. **Todo GND tiene su ajuste, y los dos tienen que estar dentro de las sumas.** VL de maquinarias, mobiliario y terreno, depreciaciones y quebranto.
14. **El terreno no deprecia, pero su VL sí se da de baja al venderlo.** La pérdida (300M − 50M) ahorra 87,5M de IIGG.
15. **Si falta un dato (Rm), pedilo o suponelo y escribilo.** Antes de preocuparte, compará con la TIR: si la TIR (58%) está muy lejos de cualquier WACC razonable, la conclusión no cambia.

### Errores que cometí en la planilla

| Error | Corrección |
|---|---|
| Precio año 4 = P₃ + CD (sin el 25%) | `=M37*1.25+N38` |
| Elasticidad con +2 | `/-2`: el precio baja 1,515% |
| Ahorro del consultor × 13 y con CS | 500.000 × 12, sin CS |
| Camioneta en el flujo | Afuera: no es del proyecto |
| VL de maquinarias como ENAI | GND + ajuste |
| Capitalización "semanal" (48) y TNA directo | Semestral: TEA = 1,175² − 1 |
| Elegí alemán por "menos interés" | Francés: se busca **más** deducción |
| Interés del préstamo como GND con ajuste | EAI sin ajuste (sale de caja) |
| WC: pagos desde el mes 1, cobro a 60 días en el mes 2, faltaba una fila en la suma, sin acumulado | CV desde el mes 3, fijos desde el mes 2, cobro a 60 días desde el mes 3, saldo acumulado, `=-MIN(0;MIN(...))` |
| Quebranto restando en vez de sumar, y ajuste con el signo invertido | Traslado = −UAI₁ en un bloque que resta; ajuste = mismo valor |
| Filas fuera de los rangos de `SUM` (interés, VL mobiliario, ajustes de VL) | Revisar que cada suma cubra todo el bloque después de agregar filas |
| Faltaba el GND del VL del terreno | Fila nueva en el año 5 |
