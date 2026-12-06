# Semana 7 · Latches y señal de reloj: el circuito que recuerda

**Unidad 2.** Análisis de la lógica secuencial.

**R2:** diseña e implementa circuitos lógicos secuenciales utilizando técnicas de diseño clásico.

## 1. Combinacional y secuencial
- **Combinacional:** la salida depende solo de la entrada presente.
- **Secuencial:** depende de la entrada y del estado guardado.
- El estado se guarda con **realimentación**: la salida vuelve a entrar.

## 2. El lazo de inversores
- Un número **par** de inversores en lazo es estable: **memoria**. Con dos estados estables (biestable) guarda 1 bit.
- Un número **impar** nunca se estabiliza: **oscilador**.

## 3. NOR y NAND como inversores con interruptor
| Compuerta | En reposo | Al activar |
|---|---|---|
| NOR | 0: invierte | 1: fuerza salida 0 |
| NAND | 1: invierte | 0: fuerza salida 1 |

## 4. Latch SR con NOR
| S | R | Q⁺ | Q'⁺ | Acción |
|---|---|---|---|---|
| 0 | 0 | Q | Q' | Memoria |
| 1 | 0 | 1 | 0 | Set |
| 0 | 1 | 0 | 1 | Reset |
| 1 | 1 | 0 | 0 | Prohibido |

`Q⁺ = S + R'·Q` (con `S·R = 0`)

Con `S = R = 1`, Q y Q' dejan de ser complementarias. Si se sueltan a la vez hay una carrera y el resultado es indefinido.

## 5. Latch S'R' con NAND
Entradas activas en bajo; el reposo es `S' = R' = 1`.

| S' | R' | Q⁺ | Q'⁺ | Acción |
|---|---|---|---|---|
| 1 | 1 | Q | Q' | Memoria |
| 0 | 1 | 1 | 0 | Set |
| 1 | 0 | 0 | 1 | Reset |
| 0 | 0 | 1 | 1 | Prohibido |

## 6. Latch D
| EN | D | Q⁺ | Acción |
|---|---|---|---|
| 0 | x | Q | Retiene |
| 1 | 0 | 0 | Copia D |
| 1 | 1 | 1 | Copia D |

Con `EN = 1` es transparente y con `EN = 0` retiene. No tiene estado prohibido y se arma con 4 NAND (un 74LS00).

## 7. Señal de reloj
- Frecuencia: `f = 1 / T`
- Ciclo de trabajo: `D = tH / T × 100 %`
- Tiene flanco de subida y flanco de bajada.

## 8. Tiempos que limitan a un latch
- **tpd:** retardo de entrada a salida.
- **tsu:** D debe estar estable antes de que EN baje.
- **th:** D debe seguir estable después de que EN baje.
- Si no se respetan, puede haber **metaestabilidad**.

## 9. NE555 astable
- `tH = 0,693 (R1 + R2) C`
- `tL = 0,693 · R2 · C`
- `f = 1,44 / [(R1 + 2R2) C]`

Con R1 = 10 kΩ, R2 = 68 kΩ y C = 10 µF: f ≈ 0,99 Hz y D ≈ 53 %.

## Resumen
Un lazo par guarda un bit y uno impar oscila. El latch SR con NOR se activa con 1 y el de NAND con 0. El latch D evita el estado prohibido. El NE555 genera el reloj.
