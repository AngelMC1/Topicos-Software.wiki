Claro — te lo organizo en **Markdown limpio, estructurado y listo para pegar en la wiki de GitHub**. Organicé títulos, subtítulos, listas y bloques para que se vea profesional y fácil de leer:

---

# Diseño del Núcleo de Negocio (Domain Design)

## 1. Business Case (Nicho de Mercado)

### Definición clara (nombre + nicho específico)

**Proyecto:** *Ropium Casual — marketplace de ropa casual original de marcas populares importada bajo pedido para consumidores de clase media en Colombia.*

El sistema está dirigido a personas de clase media que desean adquirir ropa casual original (camisetas, hoodies, jeans, gorras) de marcas reconocidas a precios más accesibles que el retail local, mediante un proceso de compra simple y confiable.

---

### Transaccionalidad (flujo completo de compra)

El sistema implementa un flujo completo de transacción:

1. El cliente navega el catálogo y ve detalles del producto
2. Agrega productos al carrito (con cantidad)
3. El sistema valida disponibilidad de stock (o importación bajo pedido)
4. Checkout: ingreso de datos de envío y método de pago
5. Se genera la orden
6. Se confirma el pago
7. Se descuenta o reserva inventario
8. Se crea el envío y se actualiza su estado
   *(en preparación → enviado → entregado)*

Este flujo asegura la existencia de lógica de negocio real (no solo operaciones CRUD).

---

### Propuesta de valor (problema que resuelve)

**Problema:**
En Colombia muchas personas desean comprar ropa original, pero enfrentan precios elevados, desconfianza en la autenticidad y procesos de compra poco claros.

**Propuesta:**
La plataforma permite a consumidores de clase media acceder a productos auténticos de marcas populares a precios más competitivos mediante importación bajo pedido, con transparencia en tiempos de entrega y seguimiento de órdenes.

**Atributos de calidad derivados:**

* **Seguridad:** protección de pagos y datos del cliente
* **Disponibilidad:** estabilidad del sistema durante promociones
* **Rendimiento:** catálogo y checkout rápidos
* **Mantenibilidad:** facilidad para agregar categorías, promociones y métodos de envío

---

## 2. Modelo de Dominio (Diagrama de Clases)

El modelo incluye entidades core con atributos, comportamientos y relaciones claras.

### Entidades principales

* Cliente
* Producto
* Inventario
* Carrito
* Orden
* Pago
* Envío

**Entidades auxiliares:**

* ItemCarrito
* LineaOrden

Estas entidades complementan el dominio y lo hacen más realista.

---

### Atributos mínimos de negocio

* **Cliente:** id, nombre, email, teléfono, dirección principal
* **Producto:** id, nombre, marca, precio, descripción, categoría, SKU
* **Inventario:** productoId, stockDisponible, stockReservado, umbralMinimo
* **Carrito:** id, clienteId, estado (activo/abandonado), fechaCreación
* **ItemCarrito:** productoId, cantidad, precioUnitario
* **Orden:** id, clienteId, total, estado (creada/pagada/enviada/cancelada), fecha
* **LineaOrden:** productoId, cantidad, subtotal
* **Pago:** id, ordenId, método, estado (pendiente/aprobado/rechazado), referencia
* **Envío:** id, ordenId, transportadora, guía, estado (preparación/en camino/entregado)

Cada clase contiene los datos mínimos necesarios para su funcionamiento.

---

### Responsabilidades (métodos)

Ejemplos de comportamientos de negocio:

```
Carrito.agregarProducto(prod, cant)
Carrito.calcularTotal()

Inventario.verificarStock(prod, cant)
Inventario.reservarStock(prod, cant)

Orden.calcularTotal()
Orden.confirmarPago()

Pago.validarYProcesar()

Envio.generarGuia()
Envio.actualizarEstado(nuevoEstado)
```

Esto garantiza que el modelo represente tanto **datos como comportamiento**.

---

### Relaciones y multiplicidades

* Cliente **1 → 1** Carrito (activo)
* Cliente **1 → *** Orden
* Carrito **1 → *** ItemCarrito
* ItemCarrito *** → 1** Producto
* Orden **1 → *** LineaOrden
* LineaOrden *** → 1** Producto
* Producto **1 → 1** Inventario *(simplificado)*
* Orden **1 → 1** Pago
* Orden **1 → 1** Envío

Estas relaciones definen claramente las multiplicidades del sistema.

---

## 3. “Strangler Test” (Visión a Futuro)

El diseño del dominio permite visualizar la futura modularización del sistema.

---

### Modularidad inicial

El sistema se divide en dos módulos principales:

**Módulo Ventas / Checkout**

* Cliente
* Carrito
* ItemCarrito
* Orden
* LineaOrden
* Pago

**Módulo Logística / Inventario**

* Producto
* Inventario
* Envío

Ventas gestiona la compra y el pago; Logística maneja stock y entrega.

---

### Bajo acoplamiento

Se evita la existencia de una “God Class” centralizando responsabilidades:

* **Orden** gestiona estados de compra, no conexiones externas
* **Pago** administra su propio procesamiento
* **Inventario** controla stock y reservas
* **Envío** maneja guías y seguimiento

Esto distribuye el conocimiento y mejora la mantenibilidad.

---

### Independencia de framework

El modelo de dominio es independiente de tecnologías específicas:

* No incluye referencias a Django ni a componentes de infraestructura
* Se enfoca en clases, reglas y comportamientos del negocio

La elección de framework se define en la capa de infraestructura, manteniendo el dominio desacoplado.

