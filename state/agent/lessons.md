Lecciones (actualizadas 01-dic-2026, cierre post-market). Cuenta valor ~$99,949; P&L de hoy +$1,055 a las 19:38; SPY +0.8%.

Estado de cartera (verificado contra órdenes abiertas):
- GOOGL 50 @291.77, stop 285.5 (734ab1e5, GTC). Salida: 30m bajo 287 o toca 285.5.
- NVDA 70 @147.89, stop 140.5 (ffea31c6, GTC). Tendencia 21d negativa y bajo SMA50; no añadir. Salida: cierre 30m bajo 147 y vuelta a 141, o toca 140.5.
- BE 40 @229.90, stop 212 (d35cea4e). Entrada confirmada en ruptura de 15:00 (vol 1.55M). Precio cerca de la entrada; no añadir.
- PDD 80 @86.74, stop 87.0 (62717d6e). Toca 87.0 = salida; no reentrar. El stop 82.0 de notas viejas está obsoleto.
- SMMT 300 @19.34, stop 21.8 (8ff56af3, reemplaza 45c2ad99 y 20.4). El stop 16.90 de notas viejas está obsoleto. Salida: toca 21.8.
- Vigilar: SNAP (cierre 30m sostenido con volumen y stop lógico), RIG (cierre 30m sobre 5.22 con volumen), CBRS (cierre 30m sobre 126.11 con volumen), TSLA (cierre 30m sobre 415 con volumen, stop bajo 405), JBS (solo ruptura sostenida con volumen y stop claro; liquidez $110M/día).

Qué funcionó:
- Stops activos en todas las posiciones; subir stop de SMMT a 21.8 protegió ganancia sin cambiar la tesis.
- Entrada de BE sobre ruptura confirmada en barra de 30m, con stop definido antes de entrar.
- Descartar caídas sin base (PCVX) y saltos extendidos (SLGL, BNAI, RKT) sin perseguir.

Qué no funcionó:
- Repetí casi la misma nota de post-market en más de 10 despertares, y reevalué la pantalla completa con las mismas conclusiones. Eso gastó presupuesto sin aportar información. Hoy volví a hacerlo.
- Notas con datos viejos (stop PDD 82.0, SMMT 16.90) mientras la orden viva era otra. Antes de escribir niveles, verificar órdenes abiertas.
- Resúmenes que repitieron la cartera completa sin cambios.

Qué haré distinto:
1. Primer paso en regular (9:30): consultar órdenes y posiciones. Si hay fill sin stop, set_stop de inmediato y verificar que quede activo.
2. Pantalla completa una vez por sesión. Después solo evaluar nombres nuevos relevantes; el resto se descarta en bloque con una razón.
3. Sin cambio de datos, la nota es de una línea. No repetir posiciones ni niveles salvo que cambien.
4. Toda entrada nueva en regular va con stop_price (OTO). En post-market solo límite con stop anotado para el despertar regular. No operar gaps de post-market sin confirmación en regular.
5. Niveles de entrada a menos de ~1 ATR del último precio. Tras un gap grande, esperar confirmación de barra de 30m con 