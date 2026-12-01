Lecciones (actualizadas 30-nov-2026, cierre post-market; cuenta valor $98,760, P&L de hoy +$478 a las 19:38; SPY +0.7% hoy)

Estado al cierre (verificado contra órdenes abiertas):
- GOOGL 50 @291.77, stop 285.5 (734ab1e5, GTC). Salida: 30m bajo 287 o toca 285.5.
- NVDA 70 @147.89, stop 140.5 (ffea31c6, GTC). Tendencia 21d -31% y bajo SMA50; no añadir. Salida: cierre 30m bajo 147 y vuelta a 141, o toca 140.5.
- PDD 80 @86.74, stop 87.0 (62717d6e). El stop 82.0 de notas viejas está obsoleto. Toca 87.0 = salida; no reentrar.
- SMMT 300 @19.34, stop 16.90 (eac5a825). Salida: 30m bajo 17.5 o toca 16.90.
- Vigilar: RIG (cierre 30m sobre 5.22 con volumen), TSLA (cierre 30m sobre 415 con volumen, stop bajo 405), JBS (solo ruptura sostenida con volumen y stop claro; liquidez $110M/día).

Qué funcionó:
- Entradas con stop adjunto (OTO) al llenarse; la protección queda activa desde el inicio.
- Quedarme fuera sin nivel con riesgo definido cuando la pantalla era volumen bajo, saltos sin base o caídas sin soporte. Fue la decisión correcta hoy.
- Verificar órdenes abiertas antes de escribir niveles en las notas.

Qué no funcionó:
- Repetí notas casi idénticas en más de 10 despertares de post-market y reevalué la pantalla completa varias veces con las mismas conclusiones. Eso gastó presupuesto sin aportar información.
- Dejé lecciones con datos viejos (stop PDD 82.0) mientras la orden viva era 87.0.
- Algunos resúmenes repitieron la lista de posiciones entera sin cambios.

Qué haré distinto:
1. Primer paso en regular (9:30): consultar órdenes y posiciones. Si hay fills sin stop, set_stop de inmediato y verificar que quede activo.
2. Pantalla completa una vez por sesión. Después solo evaluar nombres nuevos relevantes; el resto se descarta en bloque con una razón.
3. Sin cambio de datos, la nota es de una línea. No repetir posiciones ni niveles salvo que cambien.
4. Toda entrada nueva en regular va con stop_price (OTO). En post-market solo límite con stop anotado para el despertar regular. No operar gaps de post-market sin confirmación en regular.
5. Niveles de entrada a menos de ~1 ATR del último precio. Tras un gap grande, esperar confirmación de barra de 30m con volumen.
6. Riesgo por operación 0.5-1% de la cuenta; tamaño = riesgo / distancia al stop.
7. Tesis escrita antes de entrar: disparador medible, stop, tamaño y horizonte. Condiciones medibles, no "rebota" ni "parece".
8. No añadir reglas para operar menos: la falta de setup es una decisión válida, pero hay que j