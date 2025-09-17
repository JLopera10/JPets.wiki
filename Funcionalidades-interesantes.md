# Top de productos vendidos

- Esta funcionalidad muestra un ranking con los productos que más se han vendido dentro de la plataforma. Sirve para que los usuarios vean qué artículos son los más populares, y para que el administrador identifique cuáles son los productos con mayor rotación.
- Implementado en items/views.py desde la linea 61
- Su html esta implementado en items/templates/top_products.html

# Filtrar por ítems en venta

- Con este filtro, los usuarios pueden ver únicamente los productos que todavía están disponibles. Así se evita mostrar artículos ya vendidos o inactivos, mejorando la experiencia de búsqueda.
- Implementado en items/views.py desde la linea 71
- Su html esta implementado en items/templates/sales.html

# Filtro por precio

- Permite a los usuarios ajustar la búsqueda según su presupuesto, mostrando solo productos dentro de un rango de precios. Esto da más control al comprador y facilita encontrar lo que necesita sin perder tiempo viendo artículos fuera de su alcance.
- Implementado en items/views.py desde la linea 82
- Su html esta implementado en items/templates/price_filtered.html

# Ítems recientemente agregados

- Esta funcionalidad ordena y muestra primero los productos más nuevos en la plataforma. Es clave porque le da visibilidad a los artículos recién subidos, atrayendo a usuarios que siempre buscan lo mas nuevo.
- Implementado en items/views.py desde la linea 98
- Su html esta implementado en items/templates/new_arrivals.html