1) Business Case (Nicho de Mercado)
Definición clara (nombre + nicho específico)
Proyecto: Ropium Casual — marketplace de ropa casual original de marcas populares importada bajo pedido para consumidores de clase media en Colombia.
El sistema está dirigido a personas de clase media que desean adquirir ropa casual original (camisetas, hoodies, jeans, gorras) de marcas reconocidas a precios más accesibles que el retail local, mediante un proceso de compra simple y confiable.
Transaccionalidad (flujo completo de compra / reserva / suscripción)
Sí hay transacción completa, por ejemplo:
Cliente navega catálogo y ve detalles del producto
Agrega al carrito (con cantidad)
El sistema valida stock (o “preorden” si viene por encargo)
Checkout: datos de envío + método de pago
Se genera la orden
Se confirma el pago
Se descuenta/reserva inventario
Se crea el envío y se actualiza el estado (en preparación → enviado → entregado)
Esto asegura lógica de negocio real (no solo CRUD), que es lo que pide el checklist.
Propuesta de valor (qué problema resuelve)
Problema real: En Colombia mucha gente compra “original” pero no confía (réplicas), o no entiende bien costos/tiempos de importación, o el proceso de compra es confuso.
Propuesta: La plataforma resuelve el problema de los altos precios de ropa original en el retail colombiano, permitiendo a consumidores de clase media acceder a productos auténticos de marcas populares a precios más competitivos mediante importación bajo pedido, con transparencia en tiempos de entrega y seguimiento de órdenes.
Seguridad: pagos y datos del cliente protegidos
Disponibilidad: que la tienda no se caiga cuando hay promos
Rendimiento: catálogo y checkout rápidos
Mantenibilidad: fácil agregar categorías, promos, métodos de envío
2) Modelo de Dominio (Diagrama de Clases)
Acá el checklist pide mínimo 5–7 entidades core, con atributos, métodos (comportamiento) y multiplicidades.
Entidades core (7 principales)
Cliente
Producto
Inventario
Carrito
Orden
Pago
Envío


(Y dos auxiliares muy normales para que el dominio funcione bien: ItemCarrito y LineaOrden; no dañan el requisito, al contrario, lo hacen más real.)
Atributos mínimos (datos de negocio)
Cliente: id, nombre, email, teléfono, dirección principal
Producto: id, nombre, marca, precio, descripción, categoría, sku
Inventario: productoId, stockDisponible, stockReservado, umbralMinimo
Carrito: id, clienteId, estado (activo/abandonado), fechaCreación
ItemCarrito: productoId, cantidad, precioUnitario
Orden: id, clienteId, total, estado (creada/pagada/enviada/cancelada), fecha
LineaOrden: productoId, cantidad, subtotal
Pago: id, ordenId, método, estado (pendiente/aprobado/rechazado), referencia
Envío: id, ordenId, transportadora, guía, estado (preparación/en camino/entregado)
La clave es que no queden clases vacías: cada clase debe tener lo mínimo para operar.
Responsabilidades (métodos) — comportamiento real
Ejemplos de métodos (los que muestran lógica de negocio):
Carrito.agregarProducto(prod, cant)
Carrito.calcularTotal()
Inventario.verificarStock(prod, cant)
Inventario.reservarStock(prod, cant)
Orden.calcularTotal() (a partir de sus líneas)
Orden.confirmarPago()
Pago.validarYProcesar() (interactúa con un “gateway” externo, pero el dominio decide estados)
Envio.generarGuia()
Envio.actualizarEstado(nuevoEstado)
Esto es importante porque el checklist lo dice tal cual: no es solo modelar datos, también es modelar comportamiento.
Relaciones y multiplicidades (para que sea “arquitectura” y no solo lista)
Cliente 1 → 1 Carrito (activo)
Cliente 1 → * Orden
Carrito 1 → * ItemCarrito
ItemCarrito * → 1 Producto
Orden 1 → * LineaOrden
LineaOrden * → 1 Producto
Producto 1 → 1 Inventario *(simplificado; si manejas bodegas, podría ser 1 → )
Orden 1 → 1 Pago
Orden 1 → 1 Envío
Esto cumple el punto de multiplicidades (1 a 1, 1 a muchos).
3) “Strangler Test” (Visión a futuro)
La idea es: desde el dominio, que ya se note cómo se podría modularizar el sistema en el futuro sin reventarlo.
Modularidad inicial (Ventas vs Logística/Inventario)
Se puede separar visualmente así:
Módulo Ventas / Checkout
Cliente, Carrito, ItemCarrito, Orden, LineaOrden, Pago
Módulo Logística / Inventario
Producto, Inventario, Envío
O sea: Ventas crea la orden y paga; Logística se encarga de stock y entrega.
Bajo acoplamiento (evitar “God Class”)
Para que no exista una clase tipo “Sistema” que hace todo:
Orden no debería “saber” cómo se conecta a una pasarela; solo cambia su estado según el resultado del pago.
Pago se encarga de su proceso y estados.
Inventario maneja stock/reserva, no “vende”.
Envío maneja guía y tracking.
Así el conocimiento queda distribuido y es más mantenible.
Independencia de framework (sin casarse con Django/lo que sea)
El dominio debe entenderse sin mencionar cosas de framework tipo HttpRequest, views.py, Models, etc.
Lo correcto es que el dominio sea “puro”: clases, reglas, estados, métodos. Ya después, en infraestructura, decidimos si usar Django, Spring, Node, etc. 
Eso cumple el checklist de independencia tecnológica.

