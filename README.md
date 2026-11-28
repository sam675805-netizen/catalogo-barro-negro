# Catálogo de productos — Casa Barro Negro (demo)

Catálogo en línea para un taller de artesanías: cada producto tiene su botón
"Me interesa" que abre WhatsApp con el mensaje del producto elegido.
**Demo en vivo:** https://sam675805-netizen.github.io/catalogo-barro-negro/

Todos los datos (negocio, productos, precios, teléfono) son ficticios.

## Qué incluye

- Catálogo con 6 productos, fotos de marcador, precios y descripción.
- Filtro por categoría.
- Botón de WhatsApp por producto con mensaje prellenado.
- Diseño mobile-first, sin dependencias: un solo `index.html`.

## Editar

Los productos están en el arreglo `PRODUCTOS` dentro de `index.html`
(nombre, precio, categoría, descripción). El número de WhatsApp está en la
constante `WHATSAPP`.

## Tecnología

- Un solo archivo HTML + CSS + JS, sin build.
- Publicado con **GitHub Pages** mediante **GitHub Actions**
  (`.github/workflows/pages.yml`).
- Revisión diaria automática del sitio con Actions programado
  (`.github/workflows/health-check.yml`).
