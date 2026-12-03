---
tags: [sdg, parcial, ejercicio-resuelto]
aliases: [Parcial 1er cuatri 2026, Del barrio al continente, Sensores IoT estacionamiento]
---

# Parcial 2026 · 1er cuatrimestre · "Del barrio al continente S.A." (sensores IoT) · Preguntas y respuestas

Resolución de referencia y revisión de `parcial-1er-cuatri.xlsx`. Todo lo de esta nota es [Consulta Claude 02/12], no criterio de la cátedra.

## Resultado de referencia

| | Año 0 | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 | VAN | TIR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Puro** | −2.103.416 | 988.220 | 978.026 | 1.139.255 | 1.219.990 | 1.447.005 | **1.953.093** | **42,7%** |
| **Accionista** | −903.416 | 586.965 | 621.545 | 754.904 | 830.995 | 1.052.437 | **1.770.056** | **68,7%** |

**Conviene.** El préstamo baja el VAN (cuesta 20% × 0,9 = 18% > WACC 12,12%), pero sube la TIR del accionista.

### Datos clave

| Concepto | Cálculo | Valor |
|---|---|---:|
| Estudio de perfil INTI (500K) | Costo hundido | Afuera |
| Prototipo | 968.000 / 1,21 × 1,05 | 840.000 |
| Software | Sin IVA (supuesto) | 1.200.000 |
| Depreciación | 20% lineal | 168.000 + 240.000 |
| MP por sensor | 78 + PCB 10 / 0,8 | 90,5 |
| CVU | 90,5 + MOD 0,2 × 60 + instalación 50 | 152,5 |
| Precio del sensor | 200 + 20% × 200 (mantenimiento) | 240 |
| Venta neta | (lic. × 200 + sens. × 240) × 0,9 (sin IIBB: el enunciado no lo da) | Año 1: 2.844.000 |
| Inv. comercial + comisiones | 10% + 1% × 1,4 sobre la venta neta | 11,4% |
| Sueldos estructura | 8.000 × 13 × 1,4 | 145.600 |
| Fijos (conectividad + SaaS) | 1.320 + 1.620 | 2.940 |
| Depto. Villa Urquiza | Costo de oportunidad, EAI (criterio del profe, ver [[Dudas abiertas para consultar]] #33) | 6.000 |
| Vendedores actuales | Ya trabajan | Afuera |
| β | tan 35° | 0,7002 |
| Ke | 4,5% + 0,7002 × 7,5% + 4,92% | 14,67% |
| Kd | (90 × 11% + 100 × 12% + 50 × 15%) / 240 | 12,25% |
| Xd | 2,3333 / 3,3333 | 70% |
| WACC | 0,3 × 14,67% + 0,7 × 12,25% × 0,9 | **12,12%** |
| Préstamo | 1.200.000 francés, 20% (cap. anual, supuesto), 5 años | Cuota 401.256 |
| WC año 1 | Déficit acumulado, máximo en el mes 2 | 63.416 |
| Quebranto | Año 1 IIGG = 0, UAI +584.744 pasa al año 2 | IIGG año 2 = 128.810 |

### Plan de producción (capacidad 10.000, hasta 14.000 con horas extra)

| | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|---|---:|---:|---:|---:|---:|
| Demanda | 9.000 | 10.000 | 11.000 | 12.000 | 14.000 |
| Producción | 10.000 | 10.000 | 10.000 | 12.000 | 14.000 |
| Stock final | 1.000 | 1.000 | 0 | 0 | 0 |
| Sensores con horas extra | 0 | 0 | 0 | 2.000 | 4.000 |

- La capacidad total (50.000) no alcanza la demanda (56.000): 6.000 sensores van con horas extra sí o sí.
- El único año con capacidad ociosa es el 1 → 1.000 de stock para el año 3.
- Las horas extra van **lo más tarde posible** ([[12 Capacidad - cuándo comprar la máquina o stockear]]).
- Costo extra: 0,2 h × (120 − 60) = 12 por sensor, solo sobre los de horas extra.

## Revisión de `parcial-1er-cuatri.xlsx` (02/12, la planilla estaba a medio armar)

### ❌ Errores

| # | Dónde | Qué pasa | Corrección | Impacto |
|---|---|---|---|---|
| 1 | **Kd** (K75) | `90000+0.11` en vez de `90000*0.11` → Kd 45,6%, **WACC 33,1%** | `=(90000*0.11+100000*0.12+50000*0.15)/240000` → 12,25%, WACC 12,12% | Enorme: cambia el VAN |
| 2 | **Descuento de sensores** (K59) | 10% sobre el **mantenimiento** solamente (36.000) | 10% sobre (200 + 40) × sensores | Venta año 1 inflada 180.000 |
| 3 | **Mantenimiento** (fila 16) | Se llama "costo" pero es **ingreso**, va sin descuento y fuera de la base de comisiones | Sumarlo al precio del sensor (240) en la venta neta | Base de comisiones y de inv. comercial |
| 4 | **Inversión comercial** (filas 64–65) | Calculada pero **no está en el FF** | EAI: 10% de la venta neta | Faltan ~284.400 el año 1 |
| 5 | **CVU años 4 y 5** (N56, O56) | 164,5 (MOD a 24) para **todos** los sensores vendidos | CVU 152,5 × vendidos + 12 × sensores con horas extra | Año 4: 144.000 en vez de 24.000 |
| 6 | **Producción** (N50, O50) | 14.000 en el año 4 y 12.000 en el año 5: adelanta horas extra | 12.000 y 14.000 (patear lo más tarde) | Chico, pero es el criterio |
| 7 | **Ajuste de depreciación del software** (fila 29) | `=+D22` → −240.000 (resta otra vez) | `=-D22` → +240.000 | 480.000 por año mal |
| 8 | **"Flujo puro"** | Tiene intereses, amortización y préstamo | Dos flujos: puro (sin préstamo) y accionista | No hay VAN puro |
| 9 | **WC: materia prima** (N93) | Suma de costos **unitarios** / 12 (11,71), con la instalación adentro | 90,5 × 10.000 / 12 = 75.417 por mes, desde el **mes 3** | |
| 10 | **WC: plazos** | MOD, instalación y SaaS en el mes 1; cobros 10% y 90% desde el mes 1 | Mes vencido → mes 2 · 10% a 30 → mes 2 · 90% a 60 → mes 3 (m = 1 es el primer mes) | WC 110 → **63.416** |
| 11 | **WC: faltan conceptos** | Sin inversión comercial ni comisiones; instalación sobre producidos | Agregarlas; instalación sobre **vendidos** | |
| 12 | **WC: variaciones** | +44 cargado como recupero (ingreso) en el año 3; en el año 5 −132 y +132 se cancelan | Incremento → ENAI en t − 1; recupero del acumulado en el año 5 | Concepto |

### ✅ Corregida (02/12)
Se corrigieron los 12 errores y se completaron UAI, IIGG con quebranto, UN, FFA, el flujo puro (fila 118), VAN y TIR. Backup de la versión anterior en el scratchpad de la sesión.

| | VAN | TIR |
|---|---:|---:|
| Puro | 1.952.934 | 42,8% |
| Accionista | 1.769.897 | 68,9% |

Difiere en ~160 de la resolución de arriba porque las variaciones de WC van por **regla de tres** sobre unidades producidas (WC 63.416 · +12.683 en los años 3 y 4 · recupero 88.783) y no recalculando el déficit de cada año.

### ✅ Bien
Estudio hundido afuera · IVA del prototipo ÷ 1,21 · 5% de instalación en la base amortizable · desperdicio 10 / 0,8 · vendedores afuera · sueldos y CS × 13 · CS sobre comisiones · β = `TAN(RADIANS(35))` · Ke 14,67% · Xd 70% · cuota francesa · supuesto de capitalización anual escrito.

## Preguntas que surgieron

- **¿La comisión es sobre la venta bruta o neta?** Neta (de descuentos), igual que la inversión comercial: es la misma oración ("además de pagar el 1%"). Sobre la bruta el VAN baja ~18.000. Supuesto escrito. → #44
- **¿β = 35/90?** No: **β = tan 35° = 0,7002** (pendiente de la recta acción vs mercado; 45° → β = 1). → [[15 WACC y tasa de descuento]]
- **¿A qué período se capitaliza la TNA si no lo dice?** Supuesto: anual, m = 1, TEA = 20%. Mensual daría 21,94% (VAN acc. 1,71 M). → [[03 Tasas de interés]], #43
- **¿Sin capitalización no es m = 12?** No: m = 12 es suponer capitalización mensual. Sin dato, m = período del flujo (1).
- **Plazos → mes en el WC:** la operación arranca en m = 1; mes 0 solo para lo adelantado. MP a 60 días comprada en el mes 1 → **mes 3**. → [[13 Capital de trabajo (Working Capital)]]

## Variantes (supuestos)

| Supuesto | VAN puro | VAN accionista |
|---|---:|---:|
| Base (arriba) | 1.953.093 | 1.770.056 |
| Producción = venta (sin stock) | 1.945.367 | 1.762.329 |
| Mantenimiento sobre el parque acumulado | 3.770.772 | 3.587.734 |
| TNA capitalizable mensual | 1.953.093 | 1.714.340 |

Ver también: [[19 Errores comunes y trampas]] · [[Dudas abiertas para consultar]] #42 a #45.
