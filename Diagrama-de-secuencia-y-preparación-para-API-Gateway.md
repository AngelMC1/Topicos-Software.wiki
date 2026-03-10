# Diagrama de secuencia y preparación para API Gateway

## Diagrama de secuencia textual

Cliente -> OrderCreateAPIView  
OrderCreateAPIView -> CreateOrderInputSerializer  
OrderCreateAPIView -> OrderService  
OrderService -> OrderBuilder  
OrderBuilder -> Order / OrderItem  
OrderService -> NotifierFactory  
NotifierFactory -> ConsoleNotifier / EmailNotifier  
OrderCreateAPIView -> Cliente (201 Created)

## Preparación para API Gateway

La solución desarrollada queda preparada para una futura estrategia de API Gateway por las siguientes razones:

- La aplicación expone endpoints claros y separados por responsabilidad.
- La lógica de negocio está encapsulada en `services.py`, sin depender de detalles HTTP.
- La construcción de la entidad más compleja se delega al patrón Builder.
- La dependencia de notificación se desacopla mediante Factory.
- El frontend o cualquier cliente externo puede consumir la API sin conocer detalles internos del dominio.

Esto facilita que en una evolución futura el sistema pueda exponer sus servicios detrás de un API Gateway o integrarse con otros módulos.