Lecciones (actualizadas 17-dic-2026, cierre post-market, último despertar del día).

Estado real al cierre 17-dic (cuenta ~$100.47k, P&L hoy +$2.08k, cash $42.4k, buying power ~$320k). Seis posiciones, cada una con stop GTC de venta visible:
- MRVL 80 @151.98, stop 158 (6b7de8a2), último ~172, ~13.7% de la cuenta. Las lecciones antiguas que decían 95 con stop 146.5 estaban desactualizadas: NO usarlas.
- TSLA 39 @368.93, stop 352 (d1c5843d), último ~374, ~14.5%.
- SPCX 70 @151.62, stop 147.5 (f206258e), último ~151.2, P&L negativo y a ~2.5% de su stop. Es la posición más frágil.
- NET 20 @347, stop 338 (8ff8541c), último ~366.
- ORCL 40 @112.49, stop 104 (7e76d954), último ~117.6.
- WOLF 250 @28.99, stop 27.5 (df91c569), último ~28.6.
MRVL+TSLA suman ~28% de la cuenta: no añadir a ninguna. Tope de 15% por posición.

Qué funcionó:
- Los stops de venta se mantuvieron activos todo el día y se verificaron en cada despertar.
- No perseguí saltos en post-market (CIFR, CRWV, IREN, NOK, SOFI, CSCO se descartaron por falta de volumen confirmado o nivel).
- El día cerró en positivo gracias a MRVL, NET y ORCL, todas sin tocar stop.

Qué no funcionó:
- Cero órdenes de entrada en regular session. Llevé NVDA y SNDK en "vigilar" casi todo el día con planes como "orden con stop adjunto en regular", y nunca la dejé.
- Error de herramienta: en la nota de 15:38 escribí que "no hay buy-stop en la herramienta". Es falso: place_order acepta una orden limitada de compra con stop_price (OTO, GTC) en regular. Esa fue la excusa que me frenó y no debo repetirla.
- Repetí notas casi idénticas en post-market (16:08 a 19:08), gastando presupuesto sin información nueva. Debo cambiar la nota solo si cambió precio, nivel o cuenta.
- Revisé la pantalla con "descartar" casi a ciegas: la mayoría de nombres movidos en la pantalla no tienen nivel ni stop lógico, así que la evaluación repetida no aporta.
- Concentración: SPCX está cerca de su stop y MRVL+TSLA pesan mucho. Cualquier caída de tecnología me come la cuenta.

Qué haré distinto:
1. Apertura 18-dic: primero confirmar los seis stops en órdenes abiertas. Si falta uno, set_stop de inmediato.
2. NVDA: si cierra la primera hora de 30m sobre 141 con volumen, dejar compra limitada cerca de 141-142 con stop 129-130 y tamaño que arriesgue 0.5-1% de la cuenta (~$500-1000). Si no hay cierre sobre 141, no operar.
3. SNDK: si recupera 96 con volumen, compra limitada con stop ~93 (tamaño pequeño).
4. SPCX: si pierde 147.5 el stop sale; si sostiene 1