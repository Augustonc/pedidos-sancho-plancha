# 🌭 Sancho Plancha | Menú Digital y Pedidos por WhatsApp

Aplicación web estática super simple diseñada como menú digital interactivo para **Sancho Plancha** (servicio de *Take Away* y envío a domicilio). Permite a los clientes explorar el catálogo de comidas, personalizar cada ítem con aderezos u opciones específicas, gestionar un carrito de compras en tiempo real y enviar el pedido estructurado directamente por WhatsApp.

---

## ✨ Características principales

* **Catálogo dinámico por categorías:** Renderizado automático del menú dividido en *Panchos*, *Hamburguesas* y *Especialidades* a partir de una estructura de datos centralizada.
* **Personalización por producto:** Modal interactivo para seleccionar aderezos base (*Mayonesa, Ketchup, Salsa Golf, Mostaza, Ají Picante*) y lógica condicional que habilita extras específicos según la categoría (por ejemplo, *"Lluvia de Papas"* disponible exclusivamente para panchos).
* **Carrito flotante y gestión individual:** Barra inferior fija (*sticky*) con contador de ítems y subtotal acumulado. Cada producto se almacena con un identificador único (`internalId`), permitiendo agregar múltiples unidades del mismo producto con distintas combinaciones de aderezos y eliminar ítems de forma individual.
* **Checkout e integración con WhatsApp:** Formulario de confirmación donde el cliente ingresa su nombre, dirección de entrega (o retiro en local) y método de pago (*Efectivo* o *Transferencia*). Al confirmar, genera un mensaje formateado y abre directamente la API de `wa.me` con el resumen completo del pedido y el total a pagar.
* **Diseño Mobile-First:** Interfaz responsiva optimizada para dispositivos móviles, con controles táctiles amplios y paleta de colores institucional (`#FFC107` y `#1a1a1a`).

---

## 🛠️ Tecnologías utilizadas

* **HTML5:** Estructura semántica y modales interactivos (`options-modal` y `checkout-modal`).
* **CSS3:** Variables CSS (`:root`), diseño responsivo con Flexbox y CSS Grid, pseudoclase `:has()` para estados visuales de selección y tipografía *Poppins* (Google Fonts).
* **JavaScript (Vanilla ES6+):** Manipulación del DOM, gestión de estado del carrito en memoria, renderizado dinámico de tarjetas y codificación de mensajes para la API web de WhatsApp.

---

## 📁 Estructura del proyecto

```text
pedidos-sancho-plancha/
├── index.html      # Estructura principal, carrito flotante y modales de opciones/checkout
├── style.css       # Estilos visuales, variables de tema y diseño responsivo
├── script.js       # Datos del menú, lógica del carrito, personalización y envío a WhatsApp
└── README.md       # Documentación del proyecto
