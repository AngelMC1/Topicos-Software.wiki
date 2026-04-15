# Migración a Microservicios (Strangler Pattern)

## Módulo estrangulado
**Checkout / Creación de pedidos**

- **Ruta original en Django:** `/api/checkout/place-order/`
- **Ruta nueva en Flask:** `/api/v2/checkout/place-order/`

## Matriz de decisión

| Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento | Decisión |
|---|---|---|---|---|
| Listado de productos | Baja | Bajo | Alto | Mantener en Django |
| Crear pedido / checkout | Alta | Medio | Medio | Estrangular a Flask |
| Detalle de pedido | Media | Bajo | Alto | Mantener en Django |

## Justificación técnica

Se decidió estrangular el módulo de **creación de pedidos (checkout)** porque concentra la mayor parte de la lógica de negocio del sistema.

Este proceso:
- valida productos activos
- verifica cantidades
- calcula subtotal
- calcula costo de importación
- calcula costo de envío
- calcula total del pedido
- responde en formato JSON

A diferencia del listado de productos y la consulta de detalle del pedido, el checkout cambia con más frecuencia porque allí suelen modificarse reglas de negocio relacionadas con cobros, validaciones y procesamiento del pedido.

También es un buen candidato porque puede aislarse como un servicio independiente que reciba y responda JSON, sin necesidad de migrar todo el sistema. De esta forma, el monolito en Django sigue funcionando para las demás rutas, mientras el nuevo microservicio en Flask asume la funcionalidad crítica seleccionada.

## Solución arquitectónica

Se implementó una migración híbrida usando el patrón **Strangler Pattern**. El sistema original en Django no se eliminó, sino que se mantuvo operativo para las funcionalidades existentes.

Se agregó un nuevo microservicio en **Flask** encargado de procesar la creación de pedidos. Para que ambos servicios coexistieran, se utilizó **Docker Compose** para levantar los contenedores y **Nginx** como proxy inverso para enrutar las peticiones.

### Ruteo implementado
- `/api/products/` → Django
- `/api/orders/<id>/` → Django
- `/api/v2/checkout/place-order/` → Flask

## Impacto esperado en el sistema

Con esta separación se espera:
- aislar una funcionalidad crítica del monolito
- facilitar cambios futuros en la lógica de checkout
- reducir el acoplamiento de esta funcionalidad
- permitir evolución progresiva hacia microservicios
- mantener compatibilidad con el sistema original sin migración total inmediata

## Diagrama de arquitectura

```mermaid
flowchart LR
    Cliente --> Nginx
    Nginx -->|/api/products/| Django
    Nginx -->|/api/orders/{id}/| Django
    Nginx -->|/api/v2/checkout/place-order/| Flask