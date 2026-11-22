# Semana 5 · Selección y codificación de datos

**Unidad 2.** Decodificador, codificador, MUX, DEMUX y display de 7 segmentos.

**R1:** diseñar circuitos combinacionales con bloques funcionales y decidir cuándo convienen frente a las compuertas.

## 1. Cuatro bloques, dos parejas
| Bloque | Hace | Ejemplo | Integrado |
|---|---|---|---|
| Decodificador | número → una línea | ascensor | 74LS138 |
| Codificador | línea → número | teclado | 74LS148 |
| MUX | varias entradas → una salida | televisor | 74LS153 / 74LS151 |
| DEMUX | una entrada → varias salidas | correo | 74LS138 |

## 2. Decodificador
n entradas → 2ⁿ salidas, con **una sola activa**.

| B | A | Y0 | Y1 | Y2 | Y3 |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

Cada salida es un minitérmino: **decodificador + OR = cualquier función lógica**.

**74LS138 (3 a 8):** salidas activas en bajo. Trabaja solo si `G1 = 1`, `G2A' = 0` y `G2B' = 0`; si no, todas las salidas valen 1.

## 3. Codificador con prioridad (74LS148)
- Si hay dos teclas, gana la de número **mayor**.
- Entradas y salidas activas en bajo: la tecla 6 (110) sale como 001.
- `GS' = 0` indica que hay una tecla presionada.
- Con 3 y 6 a la vez gana 6: sale `001`.

## 4. Multiplexor 4:1
| S1 | S0 | Y |
|---|---|---|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

## 5. Demultiplexor 1:4
La selección elige qué salida copia el dato D; las demás quedan en 0.

Un decodificador con habilitación es un DEMUX: el dato entra por la habilitación y la selección por las entradas. En el 74LS138 el dato va a G1 y, como las salidas son activas en bajo, la seleccionada entrega el dato **invertido**.

## 6. BCD a 7 segmentos
| Display | Común | Enciende con | Decodificador |
|---|---|---|---|
| Ánodo común | +5 V | 0 | 74LS47 |
| Cátodo común | GND | 1 | 74LS48 / CD4511 |

`R = (5 V − 2 V) / 10 mA ≈ 300 Ω → 330 Ω`, una resistencia **por segmento**.

## 7. Una función, cuatro formas: `F = Σm(1, 2, 6, 7)`
1. **Compuertas:** `F = AB + BC' + A'B'C` (hay que simplificar).
2. **MUX 8:1:** A, B, C en la selección; `I1 = I2 = I6 = I7 = 1`, el resto en 0.
3. **MUX 4:1:** A, B en la selección; `I0 = C`, `I1 = C'`, `I2 = 0`, `I3 = 1`.
4. **74LS138 + NAND:** `F = NAND(Y1', Y2', Y6', Y7')`.

| Forma | ¿Simplificar? | Integrados | Si la función cambia |
|---|---|---|---|
| Compuertas | Sí | 3 o más | se rediseña |
| MUX 8:1 | No | 1 | se cambian los datos |
| MUX 4:1 | No | 1 + inversor | se cambian los datos |
| 138 + NAND | No | 2 | se cambian las salidas elegidas |

## 8. Errores típicos
- Entradas TTL flotantes se leen como 1: usar pull-up de 10 kΩ.
- Revisar habilitaciones: 138 (`G1=1`, `G2A'=G2B'=0`); 153 y 148 en 0.
- Pin 16 a 5 V, pin 8 a GND y capacitor de 0,1 µF por integrado.

## Resumen
El decodificador activa una línea, el codificador entrega un número, el MUX elige una entrada y el DEMUX reparte un dato.
