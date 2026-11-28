# Catálogo de productos — Casa Barro Negro (demo)

Catálogo completo para un taller/tienda: búsqueda, categorías, carrito con
cantidades, datos del cliente y pedido armado por WhatsApp.
**Demo en vivo:** https://sam675805-netizen.github.io/catalogo-barro-negro/

Todos los datos (negocio, productos, precios, teléfono) son ficticios.

## Qué incluye

- Catálogo con búsqueda y categorías (Vasijas, Cocina, Decoración, Figuras).
- Carrito completo: agregar/quitar, cantidades, subtotal por línea y total.
- Persistencia del carrito en el navegador (localStorage).
- Datos del cliente: nombre, entrega (envío/recoger), ciudad y notas.
- Resumen del pedido y envío por WhatsApp con el mensaje ya armado.
- Estados vacíos (búsqueda sin resultados, carrito vacío).
- Ilustraciones SVG propias por producto (sin fotos de stock).
- Diseño mobile-first, sin dependencias: un solo `index.html`.

## Editar

Los productos están en el arreglo `products` dentro de `index.html`.
El número de WhatsApp está en la constante `WA`.

## Tecnología

- Un solo archivo HTML + CSS + JS, sin build.
- Publicado con **GitHub Pages** mediante **GitHub Actions**
  (`.github/workflows/pages.yml`).
- Revisión diaria automática del sitio con Actions programado
  (`.github/workflows/health-check.yml`).
