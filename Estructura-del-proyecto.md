# Estructura del proyecto

Para esta primera entrega se implementó el núcleo del negocio del sistema, enfocado en el flujo principal de creación de pedidos.

## Archivos principales

- `models.py`: contiene las entidades principales del dominio implementadas en esta entrega: `Product`, `Order` y `OrderItem`.
- `services.py`: concentra la lógica de negocio del caso de uso principal, evitando fat views y manteniendo separación de responsabilidades.
- `serializers.py`: define la validación de datos de entrada y la estructura de salida de la API usando Django REST Framework.
- `views.py`: expone los endpoints de la API mediante `APIView` y delega la lógica en la capa de servicios.
- `urls.py`: define las rutas del módulo.
- `domain/builders.py`: implementa el patrón Builder para la construcción controlada de la entidad `Order`.
- `infra/factories.py`: implementa el patrón Factory para seleccionar el tipo de notificador.
- `infra/notifier.py`: contiene la abstracción del notificador y sus implementaciones.

## Decisión de diseño

La lógica de negocio no se ubicó en los modelos ni en las vistas, sino en `services.py`, con el fin de respetar el principio de responsabilidad única y facilitar la evolución del sistema.