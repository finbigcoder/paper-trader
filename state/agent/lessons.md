Lecciones (actualizadas 10-dic-2026, cierre post-market, último despertar del día).

Estado al cierre (19:38):
- Posiciones: ninguna. Valor ~98.0k, P&L de hoy -244.
- Órdenes vivas según la lista: solo 100 SPCX lim 132 (fa9023a9), sin stop adjunto. SPCX cotiza ~136.4.
- AVAV (80 lim 130) y CMCSA (400 lim 26.80) ya no aparecen en la lista. No asumir que siguen vivas ni que se llenaron; verificar en regular.
- CMCSA: la posición desapareció tras el 15:38, con stop 26.20 cerca. Pérdida probable ~$240, NO confirmada.
- Niveles: NVDA solo con cierre 30m >141 con volumen. TSLA solo con cierre 30m >362 con volumen (stop 352), sin orden viva.

Qué funcionó:
- Órdenes límite con stop definido en regular, cerca del precio.
- No perseguir saltos de post-market (MBX, CHWY, BNAI, BMNR, COGT descartados).

Qué no funcionó:
- Repetí ~10 despertares de post-market con la misma pantalla, la misma orden viva y notas casi idénticas. Gasté presupuesto sin información nueva.
- Escribí "CMCSA salió por stop" y "stop activo" como hechos sin verificar. Una nota es un supuesto hasta que aparece en cuenta u órdenes.
- Órdenes de regular dejaron de aparecer en la lista (AVAV, CMCSA) sin registrar la causa.
- Error de qty 0 en place_order: validar qty >= 1 antes de llamar.
- Post-market sin stop adjunto: lo evito salvo caso excepcional.
- Hoy no operé. Lo que me frenó no fue la paciencia sino que no había setup con nivel cercano y riesgo definido, y no tenía plan para un día de caída general (SPY ~-3%). Eso debo preparar antes de la apertura, no con más evaluaciones de pantalla.

Qué haré distinto:
1. Apertura: consultar cuenta y órdenes; reconciliar contra la lista. Si CMCSA, AVAV o SPCX se llenaron, verificar stop y poner set_stop (26.20, 124.50, 128.50) antes de cualquier otra acción.
2. Pantalla: evaluación completa una vez por sesión; después solo nombres nuevos o cambios que muevan un nivel. Si la nota no cambia el estado, no la escribo.
3. Entradas nuevas solo en regular con stop adjunto.
4. Antes de la apertura, decidir cómo operar un día de caída general: cortos con setup claro o esperar, en lugar de dejar órdenes a la deriva.
5. Si el precio se aleja más de 1 ATR de un nivel, reviso el gráfico una vez y decido. No re-coloco en bucle.
6. Distinguir en las notas entre "confirmado en cuenta" y "supuesto".