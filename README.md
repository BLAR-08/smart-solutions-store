# Smart Solutions Store

Tienda en línea de productos inteligentes para el hogar: catálogo, carrito y compra simulada. Es un
proyecto en equipo hecho con Vue 3. No tiene backend ni procesa pagos reales.

![Pantalla para finalizar la compra](docs/finalizar-compra.png)

## Qué se puede hacer

- Recorrer el catálogo, buscar por nombre o descripción, filtrar por categoría y ordenar por precio
  o nombre.
- Ver el detalle de un producto y agregarlo al carrito.
- Registrarse e iniciar sesión (simulado, con una verificación de suma).
- Finalizar la compra con tarjeta o contra entrega. El perfil y la compra requieren sesión.

## Tecnologías

Vue 3 con `<script setup>`, Vue Router, Pinia, Tailwind CSS 4 y Vite.

## Cómo ejecutarlo

Se necesita Node.js 20.19 o superior (en la rama 22, desde 22.12).

```bash
npm install
npm run dev     # http://localhost:5173
```

Para iniciar sesión sirve cualquier correo y contraseña.

## Estructura

```
src/
  components/   Piezas reutilizables: barra de navegación, tarjetas, buscador, pago
  layouts/      Diseño general y diseño de las pantallas de acceso
  pages/        Una vista por ruta
  router/       Rutas y protección de las que requieren sesión
  stores/       Estado del usuario, el carrito y los pedidos
  data/         Catálogo de ejemplo
```

## Equipo

| Integrante           | Parte a cargo                                                          |
| -------------------- | ---------------------------------------------------------------------- |
| Ana Paula Garzón     | Rutas, diseños, navegación, acceso y registro, estado de usuario y carrito |
| Jason Rodríguez      | Carrito, finalizar compra, pago simulado, perfil y pedidos             |
| Mayerly Aranibar     | Inicio, catálogo, detalle de producto y datos                          |

## Limitaciones conocidas

- La página "Mis pedidos" todavía no tiene ruta, así que al confirmar una compra la pantalla queda
  sin contenido.
- El carrito se pierde al recargar la página.
- La sesión es de demostración: no hay validación contra un servidor.
