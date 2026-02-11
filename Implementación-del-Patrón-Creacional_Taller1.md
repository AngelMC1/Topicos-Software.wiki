1) Selección del candidato 

Funcionalidad crítica seleccionada: Crear Reserva 

Justificación: Elegimos este flujo porque es un caso de uso con varias reglas de negocio (validación de fechas, disponibilidad y notificación), ideal para demostrar una arquitectura desacoplada aplicando Builder + Factory desde cero.

Objetivo del refactor: transformar este flujo a una implementación más profesional aplicando Arquitectura Limpia + SOLID + Patrones Creacionales (Builder + Factory), sin tener que refactorizar toda la aplicación.

Implementación del Patrón Creacional

Módulo: Procesamiento de Reservas
Problema: La creación de reservas estaba mezclada en la vista: validación de fechas, verificación en BD y notificación.
Solución Arquitectónica: Se refactorizó el flujo aplicando Arquitectura Limpia:

Service Layer: ReservaService orquesta el caso de uso. 

Factory: build_notificador() decide MOCK vs REAL según ENV_TYPE. 

Builder: ReservaBuilder construye paso a paso con Fluent Interface y valida disponibilidad antes de guardar.

Diagrama de interacción (Vista → Servicio → Builder)

```mermaid
sequenceDiagram
    participant V as View (CBV)
    participant S as ReservaService
    participant B as ReservaBuilder
    participant R as ReservaRepository
    participant N as Notificador (Factory)
    V->>S: crear_reserva(usuario, data)
    S->>B: para_usuario().en_fechas().con_recurso()
    B->>R: esta_disponible(recurso, inicio, fin)
    B->>R: save(reserva)
    S->>N: enviar_confirmacion(reserva)
    S-->>V: reserva creada
```

Diagrama de clases (simple)

```mermaid
classDiagram
    class CrearReservaView
    class ReservaService
    class ReservaBuilder
    class ReservaRepository
    class NotificadorBase
    class NotificadorMock
    class NotificadorEmailReal
    CrearReservaView --> ReservaService
    ReservaService --> ReservaBuilder
    ReservaBuilder --> ReservaRepository
    ReservaService --> NotificadorBase
    NotificadorBase <|-- NotificadorMock
    NotificadorBase <|-- NotificadorEmailReal
```

Justificación (decisiones de diseño)

SRP: La vista solo captura request y delega al service. 
DI: ReservaService recibe builder y notificador inyectados desde factories.py. 
Builder: asegura validez del objeto antes de .save() y usa Fluent Interface. 
Factory: permite cambiar comportamiento por entorno (ENV_TYPE=MOCK/REAL) sin tocar el service.

## Snippet clave

```python
# services.py
def crear_reserva(self, usuario, data):
    reserva = (
        self.builder
            .para_usuario(usuario)
            .en_fechas(data["inicio"], data["fin"])
            .build()
    )
    self.notificador.enviar_confirmacion(reserva)
    return reserva
```markdown
## Estructura por capas

- **Interface:** `CrearReservaView` (CBV). Solo recibe el request y llama al Service.
- **Application:** `ReservaService` (services.py). Contiene el caso de uso `crear_reserva`.
- **Domain:** `ReservaBuilder` (builders.py). Construye y valida la Reserva antes de persistir.
- **Infra:** `ReservaRepository`, `Notificador` y `Factory` (factories.py). Acceso a datos + dependencia externa configurable por `ENV_TYPE`.