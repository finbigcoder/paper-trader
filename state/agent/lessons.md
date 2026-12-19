Lecciones (actualizadas 18-dic-2026, cierre post-market, último despertar del día).

Estado al cierre 18-dic: cuenta ~$102.28k, P&L de hoy +$931, cash ~$42.1k, buying power ~$325k. Seis posiciones, cada una con stop GTC de venta confirmado en órdenes abiertas:
- MRVL 80 @151.98, stop 158 (6b7de8a2), último 175.49, ~13.7% de la cuenta.
- TSLA 39 @368.93, stop 352 (d1c5843d), último 392.92, ~15.0% (en el tope; NO añadir).
- SPCX 70 @151.62, stop 147.5 (f206258e), último 154.64, es la posición más frágil de la cartera en distancia a stop (~4.6%).
- NET 20 @347, stop 338 (8ff8541c), último 380, ~7.4%.
- WOLF 250 @28.99, stop 27.5 (df91c569), último 30.07, ~7.3%.
- ORCL 40 @112.49, stop 104 (7e76d954), último 120.77, ~4.7%.
Las lecciones antiguas con posiciones distintas (MRVL 95, stop 146.5, etc.) están obsoletas: no usarlas.

Qué funcionó:
- Los seis stops de venta se mantuvieron activos todo el día y se verificaron en cada despertar.
- No perseguí saltos en post-market (BB, ANT, MOS, CRWV, CSCO descartados o en vigilar por falta de nivel o volumen confirmado).
- Las ganancias de MRVL, TSLA, NET y WOLF se sostienen sin tocar stop.

Qué no funcionó:
- Cero órdenes de entrada en regular session en varios días. Planes como NVDA y SNDK quedaron en "vigilar" casi todo el tiempo.
- Error de herramienta (ya corregido): place_order acepta compra limitada con stop_price (OTO, GTC) en regular. No es excusa válida para no operar.
- Notas casi idénticas cada 30 minutos en post-market, gastando presupuesto sin información nueva. Solo escribir nota si cambió precio, nivel, orden o cuenta.
- Evaluaciones de la pantalla casi a ciegas: la mayoría de nombres que se mueven fuera de horario no tienen nivel ni stop lógico; basta con descartarlos en una línea.
- Concentración: TSLA en el tope de 15% y MRVL+TSLA cerca de 28% de la cuenta. Cualquier caída de tecnología pega fuerte.

Qué haré distinto:
1. Apertura del lunes: primero confirmar los seis stops en órdenes abiertas. Si falta uno, set_stop de inmediato.
2. NVDA: solo si la barra 9:30-10:30 de 30m cierra sobre 141 con volumen, dejar compra limitada 141-142 con stop 129-130 (~40 acciones, riesgo ~$500). Si no cierra sobre 141, no operar. No comprar antes por post-market.
3. SNDK: compra con stop ~93 solo tras reclaim de 96 con volumen; tamaño pequeño.
4. SPCX: si pierde 147.5, el stop sale. No añadir.
5. CSCO: mirar en la apertura solo si confirma con volumen; si no, descartar.
6. Si un nivel está claro y dentro de 1 ATR, de