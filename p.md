Perfecto. Te lo adapto exactamente al proyecto de ustedes (**Ropium Casual – Procesamiento de Órdenes**) manteniendo el mismo estilo académico, formal y estructurado para la Wiki.

Puedes copiar y pegar esto directamente.

---

# 1) Selección del Candidato

**Funcionalidad crítica seleccionada:** Procesar Orden (Checkout)

**Justificación:**
Elegimos este flujo porque concentra múltiples reglas de negocio: validación de carrito, verificación de stock, cálculo de total, procesamiento de pago y actualización de estado. Es el caso de uso más complejo del sistema y permite demostrar una arquitectura desacoplada aplicando Builder + Factory.

**Objetivo del refactor:**
Transformar el flujo de checkout a una implementación profesional aplicando Arquitectura Limpia + SOLID + Patrones Creacionales (Builder + Factory), sin refactorizar toda la aplicación.

---

# Implementación del Patrón Creacional

## Módulo: Procesamiento de Órdenes

### Problema

El procesamiento de órdenes estaba mezclado en la vista: validaciones de carrito, cálculos de totales, persistencia en base de datos y procesamiento de pagos se encontraban en un solo lugar, generando alto acoplamiento y dificultad de mantenimiento.

---

## Solución Arquitectónica

Se refactorizó el flujo aplicando separación por capas:

* **Service Layer:** `OrderService` orquesta el caso de uso.
* **Factory:** `PaymentGatewayFactory` decide entre implementación MOCK o REAL según `ENV_TYPE`.
* **Builder:** `OrderBuilder` construye la orden paso a paso usando Fluent Interface y garantiza que el objeto sea válido antes de persistirlo.

---

## Diagrama de interacción (Vista → Servicio → Builder)

```mermaid
sequenceDiagram
    participant V as View (CBV)
    participant S as OrderService
    participant B as OrderBuilder
    participant C as Cart
    participant P as PaymentGateway (Factory)

    V->>S: create_order(user)
    S->>C: obtener carrito
    S->>B: for_user().from_cart().calculate_total()
    B-->>S: order (sin guardar)
    S->>P: process(total)
    S->>S: confirmar_pago()
    S-->>V: orden creada
```

---

## Diagrama de clases (simple)

```mermaid
classDiagram
    class CreateOrderView
    class OrderService
    class OrderBuilder
    class PaymentGatewayBase
    class MockPaymentGateway
    class RealPaymentGateway
    class PaymentGatewayFactory

    CreateOrderView --> OrderService
    OrderService --> OrderBuilder
    OrderService --> PaymentGatewayBase
    PaymentGatewayFactory --> MockPaymentGateway
    PaymentGatewayFactory --> RealPaymentGateway
    PaymentGatewayBase <|-- MockPaymentGateway
    PaymentGatewayBase <|-- RealPaymentGateway
```

---

## Justificación (Decisiones de Diseño)

**SRP (Single Responsibility Principle):**
La vista solo captura el request y delega al servicio. No contiene lógica de negocio.

**Inyección de Dependencias (DI):**
`OrderService` recibe el `payment_gateway` por constructor, desacoplando el servicio de implementaciones concretas.

**Builder:**
`OrderBuilder` garantiza que la orden tenga usuario, carrito válido y total calculado antes de ser persistida. Implementa Fluent Interface para construcción paso a paso.

**Factory:**
`PaymentGatewayFactory` permite cambiar el comportamiento según el entorno (`ENV_TYPE=DEV/PROD`) sin modificar el servicio, facilitando pruebas y despliegue.

---

## Snippet Clave

```python
# services.py
def create_order(self, user):
    order = (
        self.builder
            .for_user(user)
            .from_cart(user.cart)
            .calculate_total()
            .build()
    )

    self.payment_gateway.process(order.total)
    order.confirm_payment()
    order.save()

    return order
```

---

## Estructura por Capas

* **Interface:** `CreateOrderView` (CBV). Recibe el request y llama al Service.
* **Application:** `OrderService` (services.py). Contiene el caso de uso `create_order`.
* **Domain:** `OrderBuilder` (domain/builders.py). Construye y valida la Orden antes de persistir.
* **Infrastructure:** `PaymentGateway` y `PaymentGatewayFactory` (infra/factories.py). Dependencia externa configurable por `ENV_TYPE`.
