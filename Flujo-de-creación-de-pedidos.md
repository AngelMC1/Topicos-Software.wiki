# Flujo de creación de pedidos

El flujo principal implementado en esta entrega corresponde a la creación de un pedido.

## Pasos del flujo

1. El cliente envía una solicitud `POST` al endpoint `/api/orders/`.
2. La clase `OrderCreateAPIView` recibe la petición.
3. `CreateOrderInputSerializer` valida el correo, la dirección y los items del pedido.
4. Si los datos son válidos, la vista delega el proceso a `OrderService`.
5. `OrderService` aplica las reglas de negocio:
   - valida existencia y estado de los productos
   - valida cantidades
   - calcula subtotal
   - calcula cargo de importación
   - calcula costo de envío
   - calcula total final
6. `OrderService` usa `OrderBuilder` para construir y persistir la orden de forma consistente.
7. Después de crear la orden, el servicio usa `NotifierFactory` para obtener un notificador y enviar la confirmación.
8. La API responde con código HTTP `201 Created`.

## Resultado

Este flujo demuestra desacoplamiento entre la capa HTTP, la capa de validación, la lógica de negocio y la construcción de entidades.