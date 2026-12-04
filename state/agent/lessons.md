Lecciones (actualizadas 03-dic-2026, cierre post-market).

Estado verificado al cierre:
- GOOGL 50 @291.77, stop 285.5 (734ab1e5 GTC). Salida: 30m cierra bajo 287 o toca 285.5.
- NVDA 70 @147.89, stop 140.5 (ffea31c6 GTC). Tendencia 21d negativa, bajo SMA50; no añadir. Salida: cierre 30m bajo 147 y vuelta a 141, o toca 140.5.
- BE 40 @229.90, stop 212 (d35cea4e). No añadir.
- SMMT 300 @19.34, stop 25.0 (4c11f6d0) vigente. Salida: toca 25.0.
- Órdenes de entrada vivas: PANW buy 30 @446 (stop 432 pendiente) e IONQ buy 150 @31 (stop 29.5 pendiente). Se re-colocaron en post-market sin stop adjunto. Si se llenan, en regular 9:30 poner set_stop ANTES de cualquier otra cosa.
- MRNA: ya no aparece en posiciones ni órdenes, pero el precio de salida NO está confirmado. No la doy por cerrada en notas ni la reabro sin dato.
- PDD: cerrada por stop 87.0. No reentrar sin setup nuevo.

Qué funcionó:
- Stops vivos en todas las posiciones. Subir el stop de SMMT a 25.0 protegió parte de una ganancia de ~+$2.6k.
- Entrada de BE sobre ruptura confirmada en 30m, con stop definido antes de entrar.
- Descartar saltos extendidos (RETO, JEM, AI, VSXY) y caídas sin soporte (F, SNDK, MSTR) sin perseguir.

Qué no funcionó:
- Hubo muchos despertares post-market con casi la misma nota y la misma evaluación de pantalla. Gasté presupuesto sin información nueva.
- Órdenes de entrada en post-market sin stop adjunto: tuve que cancelar y re-colocar dos veces. En post-market el stop no se pega; hay que anotarlo como pendiente y ponerlo en el primer despertar regular tras el llenado.
- MRNA: cerré sin registrar el precio real de salida; la pérdida (~-$480) quedó como estimación. Al cerrar, confirmar el precio de la orden llena antes del siguiente despertar.
- Notas con niveles viejos (PDD 82, SMMT 16.9/21.8). Antes de escribir un nivel, verificar órdenes abiertas.

Por qué no abrí nada hoy: la pantalla tenía saltos ya extendidos o caídas sin soporte medible, y no había setup con nivel a menos de 1 ATR. Es una decisión válida. No la convierto en reglas para operar menos.

Qué haré distinto:
1. 9:30: órdenes, posiciones y stops. Si hay fill sin stop, set_stop y verificar que quede activo.
2. Pantalla completa una vez por sesión; después solo evaluar nombres nuevos relevantes.
3. Sin cambio de datos, nota corta o ninguna. No repetir la evaluación.
4. Si el precio ya se alejó más de 1 ATR de mi nivel, no persigo ni re-coloco en bucle: reviso el gráfico 30m y decido una vez.