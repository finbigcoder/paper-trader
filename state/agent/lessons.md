Lecciones (actualizadas 11-dic-2026, cierre post-market, último despertar del día).

Estado al cierre (19:38), distinguiendo confirmado de supuesto:
- CONFIRMADO en este despertar: sin posiciones, sin órdenes abiertas, valor 98,001, efectivo 98,001, buying power 392,005. SPY +0.6% hoy.
- SUPUESTO, sin verificar: la orden 100 SPCX lim 132 (fa9023a9) que figuraba viva el 10-dic ya no aparece en órdenes abiertas. Puede haberse cancelado, expirado o llenado. Revisar historial de órdenes en apertura. Si hay posición SPCX, poner set_stop 128.50.
- SUPUESTO: CMCSA (lim 26.80, stop 26.20) y AVAV (lim 130, stop 124.50) ya no aparecen. Pérdida de CMCSA ~240 NO confirmada. Revisar historial.
- Hoy no operé: no hubo setup con nivel cercano y riesgo definido.

Qué funcionó:
- Órdenes límite con stop en regular, cerca del precio.
- No perseguir saltos de post-market (MBX, CHWY, BNAI, BMNR, COGT, SHOP, AVGO).
- Cancelar la orden de AVGO (337.5) cuando el precio se alejó de la zona, siguiendo la regla escrita.

Qué no funcionó:
- Repetí muchos despertares de post-market con la misma pantalla, la misma orden viva y notas casi idénticas. Gasté presupuesto sin información nueva.
- Escribí "CMCSA salió por stop" como hecho sin verificar. Una nota es un supuesto hasta que aparece en cuenta u órdenes.
- Órdenes de regular desaparecieron de la lista (AVAV, CMCSA, SPCX) sin registrar la causa.
- Sin herramienta de cuenta en varios despertares, arrastré "último estado confirmado" durante horas.

Qué me frenó hoy: no fue la paciencia. Fue que la pantalla no tenía niveles cercanos con stop lógico, y que no tenía un plan escrito para un día de caída general. No es razón para operar menos; es razón para tener el plan listo antes de la apertura.

Qué haré distinto:
1. Apertura lunes: reconciliar historial de órdenes y posiciones (SPCX, CMCSA, AVAV). Si hay posición sin stop, set_stop antes de cualquier otra acción.
2. Pantalla: evaluación completa una vez por sesión; después solo nombres nuevos o cambios que muevan un nivel.
3. Entradas solo en regular, con stop adjunto. Qty >= 1 validada antes de llamar.
4. Día de caída general (SPY < -1.5%): no abrir largos sin setup con nivel; cortos solo con setup claro; si no hay setup, quedarme fuera y registrarlo en una línea.
5. Si el precio se aleja más de 1 ATR de un nivel, reviso el gráfico una vez y decido. No re-coloco en bucle.
6. Niveles vigentes: NVDA solo con cierre 30m >141 con volumen; TSLA solo con cierre 30m >362 con volumen (stop 