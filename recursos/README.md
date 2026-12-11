# Recursos y plantillas

Todos los ejemplos son ficticios. Guardar copias de trabajo privadas.

- [Catálogo básico](catalogo.csv) y [inventario maestro](inventario.csv): SKU único por variante, datos y existencias.
- [Movimientos de inventario](movimientos.csv): registro de entradas/salidas con identificador único; evitar stock negativo y duplicados.
- [Anuncios multicanal](anuncios.csv): enlace real por anuncio, estado y precio. Borradores sin URL real.
- [Margen por pedido](rentabilidad.csv): ejemplos sin IVA; no son tarifas reales.
- [Plantilla de campaña](campana.md) y [plan de 30 días](plan-30-dias.md).
- [Matriz de herramientas](../herramientas/matriz-seleccion.md), [fabricación](../fabricacion/README.md) y [seguimiento](../seguimiento/README.md).

## Importación y exportación
CSV UTF-8 separado por punto y coma; coma decimal en ejemplos. Importar indicando delimitador y conservar SKU como texto. Mapear campos, detectar duplicados, revisar totales de stock y conservar fotografías aparte o en una copia exportable. Probar restauración antes de migrar datos reales. Las exportaciones maestras no son automáticamente compatibles con cada marketplace: adaptar al formato oficial vigente.

## Fórmulas
Margen de contribución unitario = ingreso neto sin IVA − coste del producto − embalaje − envío asumido − comisión − coste esperado de devoluciones. Añadir mano de obra variable si no está incluida. Punto de equilibrio = costes fijos / margen unitario positivo (redondear hacia arriba). Conversión = pedidos / visitas × 100 si visitas > 0. No confundir margen con beneficio neto.

Consultar condiciones de plataformas y obligaciones fiscales, de consumo, privacidad y etiquetado aplicables antes de operar una venta real.
