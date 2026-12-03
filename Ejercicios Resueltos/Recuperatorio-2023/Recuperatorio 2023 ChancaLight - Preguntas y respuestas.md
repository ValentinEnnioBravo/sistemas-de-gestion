---
tags: [sdg, recuperatorio, ejercicio-resuelto]
aliases: [Recuperatorio 2023, ChancaLight, Mermelada de frutos rojos]
---

# Recuperatorio 2023 · ChancaLight (mermelada de frutos rojos) · Preguntas y respuestas

Enunciado: [[primer-recuperatorio-sistemas-de-gestion]] · Planilla: `recuperatorio-2023.xlsx`. [Consulta Claude 02/12]

> [!note] El caso en una línea
> Nueva mermelada; despido del director de marketing al inicio; dos alternativas de máquina (vieja hasta el año 2 + reemplazo en el año 3, o nueva en el año 0); 40% subsidio no reembolsable + 30% préstamo del banco; ventas con elasticidad en los años 4 y 5 y Formosa en el año 5.

## 1. ¿Cómo salen las cantidades de los años 1 a 3?

Equilibrio: 600.000 − 50P = 150P − 100.000 → **P = 3.500 · Q = 425.000**.

"Crecerá en **10 puntos** incrementales (acumulado)" = se **suman** puntos porcentuales al market share, no se multiplica por 1,1.

| Año | Share | Q |
|---|---:|---:|
| 1 | 6% | 25.500 |
| 2 | 16% | 68.000 |
| 3 | 26% | 110.500 |

## 2. ¿Y los años 4 y 5 (elasticidad)?

"Elasticidad de la demanda" = elasticidad precio de la demanda. E = −0,8, ΔP% = 0,05 (variación, no factor).

Q₂ = Q₁ × (1 − 0,8 × 0,05) = Q₁ × 0,96 → año 4: **106.080** a 3.675 · año 5: **≈ 101.837** a 3.858,75.

## 3. Si comparo las dos alternativas, ¿meto el despido? ¿Y las ventas?

- En un **flujo diferencial (B − A)**: no. Lo común (despido, ventas, costos, WC) se cancela.
- En **dos flujos completos**: sí, en los dos.
- Conviene **dos flujos completos**: el punto 1 pide evaluar las alternativas, el punto 3 pide la venta neta del año 5 y el punto 2 pide apalancamiento. Ninguna de las tres cosas sale del diferencial.
- Despido: indemnización **EAI año 0**; ahorro del sueldo **IAI años 1 a 5** (como en Scaloni).

→ [[01 Proyecto y flujo incremental]] · ⚠️ [[Dudas abiertas para consultar]] #39

## 4. ¿Puedo ver el apalancamiento con el flujo diferencial?

No. Se mide con VAN accionista − VAN puro de **una** alternativa (la elegida).

Regla rápida:
- TEA banco = (1 + 0,58/2)² − 1 = **66,4%**
- Kd = (1,2 × 11% + 3 × 11,5% + 1 × 25%) / 5,2 ≈ **14%** · Ke = 4% + 1,4 × 16% = **26,4%**
- WACC ≈ 0,6 × 26,4% + 0,4 × 14% × 0,65 ≈ **19,5%**
- 66,4% ≫ 19,5% → casi seguro **no apalanca**.

El 40% del gobierno no es deuda: no apalanca ni genera escudo. → [[16 VAN puro vs VAN del accionista - apalancamiento]] · ⚠️ #40

## Pendiente de consultar

- #39 ¿Diferencial o dos flujos completos para comparar alternativas?
- #40 ¿El subsidio no reembolsable va en el flujo puro?
- #41 ¿Kd "ordenado cronológicamente" y "no proyecta utilidades el año 1" cambian el WACC?

Mensaje al profe: redactado el 02/12 (preguntas 1 a 3 sobre diferencial vs dos flujos, más las dos de subsidio y Kd como opcionales).
