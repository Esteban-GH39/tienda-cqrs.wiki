# Casos de uso

Quién usa el sistema y para qué. Cada caso de uso se enlaza con los requisitos de [Requerimientos](Requerimientos).

## Actores

| Actor | Descripción | Aplicación |
| --- | --- | --- |
| Cliente | Persona que compra | Tienda (puerto 4200) |
| Administrador | Persona que cobra, despacha y supervisa | Panel (puerto 4201) |
| Sistema | Procesos internos: inventario, facturación y logística | Servidor (puerto 8080) |

## Diagrama de casos de uso

```mermaid
flowchart LR
    C(["Cliente"])
    A(["Administrador"])
    S(["Sistema<br/>inventario · facturación · logística"])

    subgraph TIENDA["Tienda"]
        direction TB
        CU01(["CU-01 Identificarse con su nombre"])
        CU02(["CU-02 Ver el catálogo"])
        CU03(["CU-03 Armar el carrito"])
        CU04(["CU-04 Crear un pedido"])
        CU05(["CU-05 Ver mis pedidos"])
        CU06(["CU-06 Pagar un pedido"])
        CU07(["CU-07 Cancelar un pedido"])
        CU08(["CU-08 Ver actividad en vivo"])
    end

    subgraph PANEL["Panel de administración"]
        direction TB
        CU09(["CU-09 Ver todos los pedidos"])
        CU10(["CU-10 Ver resumen por estado"])
        CU11(["CU-11 Filtrar por estado"])
        CU12(["CU-12 Marcar un pedido como pagado"])
        CU13(["CU-13 Enviar un pedido"])
        CU14(["CU-14 Cancelar un pedido"])
    end

    subgraph SERVIDOR["Servidor"]
        direction TB
        CU15(["CU-15 Registrar el evento"])
        CU16(["CU-16 Difundir el cambio a todos los clientes"])
        CU17(["CU-17 Avisar a inventario, facturación o logística"])
        CU18(["CU-18 Validar y rechazar operaciones inválidas"])
    end

    C --- CU01
    C --- CU02
    C --- CU03
    C --- CU04
    C --- CU05
    C --- CU06
    C --- CU07
    C --- CU08

    A --- CU09
    A --- CU10
    A --- CU11
    A --- CU12
    A --- CU13
    A --- CU14

    S --- CU15
    S --- CU16
    S --- CU17

    CU04 -. "«incluye»" .-> CU18
    CU06 -. "«incluye»" .-> CU18
    CU07 -. "«incluye»" .-> CU18
    CU12 -. "«incluye»" .-> CU18
    CU13 -. "«incluye»" .-> CU18
    CU14 -. "«incluye»" .-> CU18
    CU04 -. "«incluye»" .-> CU15
    CU06 -. "«incluye»" .-> CU15
    CU13 -. "«incluye»" .-> CU15
    CU15 -. "«extiende»" .-> CU16
    CU15 -. "«extiende»" .-> CU17

    classDef actor fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef cliente fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef admin fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef sistema fill:#dcfce7,stroke:#15803d,color:#14532d
    class C,A,S actor
    class CU01,CU02,CU03,CU04,CU05,CU06,CU07,CU08 cliente
    class CU09,CU10,CU11,CU12,CU13,CU14 admin
    class CU15,CU16,CU17,CU18 sistema
```

## Lista de casos de uso

| Id | Caso de uso | Actor | Requisitos |
| --- | --- | --- | --- |
| CU-01 | Identificarse con su nombre; la Tienda lo recuerda en el navegador | Cliente | RF-01, RN-06 |
| CU-02 | Ver el catálogo con precios | Cliente | RF-02 |
| CU-03 | Agregar y quitar productos del carrito y ver el total | Cliente | RF-03, RN-05 |
| CU-04 | Crear un pedido con el carrito | Cliente | RF-04, RF-17 |
| CU-05 | Ver únicamente sus pedidos con fecha, total y estado | Cliente | RF-05 |
| CU-06 | Pagar un pedido `CREADO` | Cliente | RF-06, RN-01, RN-07 |
| CU-07 | Cancelar un pedido `CREADO` o `PAGADO` | Cliente | RF-07, RN-03 |
| CU-08 | Ver el registro "En vivo" y el indicador de conexión | Cliente | RF-08, RF-14 |
| CU-09 | Ver todos los pedidos, los más recientes primero | Administrador | RF-09 |
| CU-10 | Ver el conteo de pedidos por estado | Administrador | RF-10 |
| CU-11 | Filtrar los pedidos por estado | Administrador | RF-11 |
| CU-12 | Marcar un pedido como pagado | Administrador | RF-12, RN-01 |
| CU-13 | Enviar un pedido (solo si está `PAGADO`) | Administrador | RF-12, RN-02 |
| CU-14 | Cancelar un pedido | Administrador | RF-12, RN-03 |
| CU-15 | Registrar cada cambio como evento y llevarlo por Kafka a la vista de lectura | Sistema | RF-13, RNF-01 a RNF-03 |
| CU-16 | Difundir el cambio a todos los clientes abiertos por WebSocket | Sistema | RF-14, R1 |
| CU-17 | Avisar a inventario, facturación o logística por RabbitMQ | Sistema | RF-15, R2 |
| CU-18 | Rechazar operaciones que rompen una regla o datos inválidos | Sistema | RF-16, RF-17, RN-01 a RN-04 |

## Especificación de los casos principales

### CU-04 Crear un pedido

| | |
| --- | --- |
| **Actor** | Cliente |
| **Precondición** | El cliente escribió su nombre y tiene al menos un producto en el carrito |
| **Flujo principal** | 1. El cliente pulsa "Hacer pedido".<br>2. El servidor valida los datos.<br>3. Guarda el pedido en estado `CREADO` y su evento en el outbox, en una sola transacción.<br>4. Responde `202 Accepted`.<br>5. El evento viaja por Kafka y actualiza la vista de lectura.<br>6. RabbitMQ avisa a inventario y hace el broadcast.<br>7. Tienda y Panel muestran el pedido sin recargar. |
| **Flujo alterno** | 2a. Falta el nombre, no hay productos, la cantidad es menor que 1 o el precio no es mayor que 0 → el servidor responde `400` con el campo inválido y no se crea nada. |
| **Postcondición** | Existe un pedido `CREADO`; todos los clientes lo ven |
| **Requisitos** | RF-04, RF-13, RF-14, RF-15, RF-17 |

### CU-06 Pagar un pedido

| | |
| --- | --- |
| **Actor** | Cliente (o Administrador con CU-12) |
| **Precondición** | El pedido está en estado `CREADO` |
| **Flujo principal** | 1. El actor pulsa "Pagar".<br>2. El servidor cambia el estado a `PAGADO` (no hay pasarela real) y guarda el evento.<br>3. Facturación recibe el aviso por `q.facturacion`.<br>4. Todos los clientes ven `PAGADO`. |
| **Flujo alterno** | 2a. El pedido no está `CREADO` → `409` con un mensaje claro. |
| **Postcondición** | El pedido queda `PAGADO` |
| **Requisitos** | RF-06, RF-12, RF-15, RN-01, RN-07 |

### CU-13 Enviar un pedido

| | |
| --- | --- |
| **Actor** | Administrador |
| **Precondición** | El pedido está en estado `PAGADO` |
| **Flujo principal** | 1. El administrador pulsa "Enviar".<br>2. El servidor cambia el estado a `ENVIADO` y guarda el evento.<br>3. Logística recibe el aviso por `q.logistica`.<br>4. Todos los clientes ven `ENVIADO`. |
| **Flujo alterno** | 2a. El pedido no está `PAGADO` → `409` con un mensaje claro. |
| **Postcondición** | El pedido queda `ENVIADO` y ya no cambia |
| **Requisitos** | RF-12, RF-15, RN-02, RN-04 |

### CU-07 / CU-14 Cancelar un pedido

| | |
| --- | --- |
| **Actor** | Cliente o Administrador |
| **Precondición** | El pedido está `CREADO` o `PAGADO` |
| **Flujo principal** | 1. El actor pulsa "Cancelar".<br>2. El servidor cambia el estado a `CANCELADO` y guarda el evento.<br>3. Inventario recibe el aviso para devolver al stock.<br>4. Todos los clientes ven `CANCELADO`. |
| **Flujo alterno** | 2a. El pedido está `ENVIADO` o `CANCELADO` → `409` con un mensaje claro. |
| **Postcondición** | El pedido queda `CANCELADO` y ya no cambia |
| **Requisitos** | RF-07, RF-12, RF-15, RN-03, RN-04 |

### CU-16 Difundir el cambio

| | |
| --- | --- |
| **Actor** | Sistema |
| **Precondición** | La vista de lectura ya se actualizó con un evento nuevo |
| **Flujo principal** | 1. El servidor publica el evento en el exchange `ex.broadcast` (fanout).<br>2. Cada instancia del servidor recibe una copia en su cola propia.<br>3. Cada instancia envía la notificación a `/topic/pedidos` por WebSocket.<br>4. Los clientes conectados la reciben y se actualizan. |
| **Flujo alterno** | Si el servidor se cae, los clientes se reconectan solos cada 3 segundos (RNF-04). |
| **Postcondición** | Todos los clientes abiertos muestran el mismo estado |
| **Requisitos** | RF-14, RF-08, RNF-04, R1 |