# 1) Selección del Candidato

**Funcionalidad crítica seleccionada:** Crear Orden (Checkout)

**Justificación:**
Elegimos este flujo porque concentra reglas de negocio reales: validación del request (email, dirección, items), cálculo del total (subtotal + fee de importación + envío), construcción/persistencia consistente de la orden y notificación de confirmación. Es el caso de uso más transaccional del sistema y permite demostrar desacoplamiento aplicando Builder + Factory.

**Objetivo del refactor:**
Transformar el flujo de checkout a una implementación profesional aplicando separación por capas + SOLID + patrones creacionales (Builder + Factory), sin refactorizar toda la aplicación.

---

# Implementación del Patrón Creacional

## Módulo: Procesamiento de Órdenes (Checkout)

### Solución Arquitectónica (como quedó en el repo)

- **Interface (CBV):** `PlaceOrderView` recibe el JSON y delega el caso de uso.
- **Service Layer:** `OrderService` orquesta el caso de uso (reglas de negocio + cálculo de totales).
- **Builder (domain/):** `OrderBuilder` construye la orden paso a paso (Fluent Interface) y valida antes de persistir (`full_clean()`).
- **Factory (infra/):** `NotifierFactory` decide `MOCK` vs `REAL` según `ENV_TYPE`.

---

## Diagrama de interacción (Vista → Servicio → Builder → Factory)

```mermaid
sequenceDiagram
    participant V as PlaceOrderView (CBV)
    participant S as OrderService
    participant B as OrderBuilder
    participant F as NotifierFactory
    participant N as Notifier (MOCK/REAL)

    V->>S: create_order(CreateOrderRequest)
    S->>S: calcular subtotal/import_fee/shipping/total
    S->>B: for_customer().with_items().ship_to().with_pricing()
    B-->>S: Order guardada
    S->>F: create() segun ENV_TYPE
    F-->>S: Notifier
    S->>N: send_order_confirmation(order)
    S-->>V: JSON {order_id, status}
````

---

## Diagrama de clases (simple)

```mermaid
classDiagram
    class PlaceOrderView
    class OrderService
    class OrderBuilder
    class NotifierFactory
    class Notifier
    class ConsoleNotifier
    class EmailNotifier

    PlaceOrderView --> OrderService
    OrderService --> OrderBuilder
    OrderService --> Notifier
    NotifierFactory --> Notifier
    Notifier <|-- ConsoleNotifier
    Notifier <|-- EmailNotifier
```

---

## Justificación (Decisiones de Diseño)

**SRP:** la vista solo maneja HTTP y delega al service.
**DI/DIP:** `OrderService` permite inyectar `Notifier` o resolverlo con Factory.
**Builder:** asegura que la orden sea válida antes de guardar.
**Factory:** cambia el comportamiento por entorno (`ENV_TYPE=MOCK/REAL`) sin modificar el service.

---

## Snippet clave

```python
order = (
    OrderBuilder()
    .for_customer(req.customer_email)
    .with_items(items_input)
    .ship_to(req.address)
    .with_pricing(pricing)
    .build_and_save()
)

self.notifier.send_order_confirmation(
    OrderConfirmationData(order_id=order.id, user_email=order.customer_email, total=str(order.total))
)
```

---

## Cómo probar (PowerShell)

### POST (UTF-8)

```powershell
$json = @{
  customer_email = "cliente@ropium.com"
  items = @(
    @{ product_id = 1; qty = 1 },
    @{ product_id = 2; qty = 2 }
  )
  address = @{
    city = "Medellín"
    address_line = "Calle 123 #45-67"
  }
} | ConvertTo-Json -Depth 5

$bytes = [System.Text.Encoding]::UTF8.GetBytes($json)

Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:8000/checkout/place-order/" `
  -Body $bytes `
  -ContentType "application/json; charset=utf-8"
```

### MOCK

```powershell
$env:ENV_TYPE="MOCK"
```

### REAL

```powershell
$env:ENV_TYPE="REAL"
```










