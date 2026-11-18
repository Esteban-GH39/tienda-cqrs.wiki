# Requerimientos

Qué debe hacer el sistema (requisitos funcionales), con qué calidad (no funcionales) y cómo se comprueba cada cosa. La justificación de cada tecnología está en [Arquitectura](Arquitectura) y en las páginas de [CQRS](CQRS), [Kafka](Kafka) y [RabbitMQ](RabbitMQ).

## Actores

| Actor | Quién es | Aplicación |
|---|---|---|
| Cliente | Persona que compra | **Tienda** (Angular, puerto 4200) |
| Administrador | Persona que cobra, despacha y supervisa | **Panel de administración** (Angular, puerto 4201) |
| Sistema | Procesos internos que reaccionan a los pedidos: inventario, facturación y logística | **Servidor** (Spring Boot, puerto 8080) |

```mermaid
flowchart LR
    C(["Cliente"]) --> T["Tienda"]
    A(["Administrador"]) --> P["Panel"]
    T --> S["Servidor"]
    P --> S
    S --> I["Inventario · Facturación · Logística"]
    S -. "broadcast en vivo" .-> T
    S -. "broadcast en vivo" .-> P
```

## Estados de un pedido

| Estado | Significado | Siguiente estado permitido |
|---|---|---|
| `CREADO` | El cliente hizo el pedido | `PAGADO` o `CANCELADO` |
| `PAGADO` | El pedido se cobró | `ENVIADO` o `CANCELADO` |
| `ENVIADO` | El pedido salió hacia el cliente | (final) |
| `CANCELADO` | El pedido se canceló | (final) |

## Requisitos funcionales

### Cliente (Tienda)

| Id | Requisito | Prioridad |
|---|---|---|
| RF-01 | El cliente escribe su nombre; la Tienda lo recuerda en el navegador y lo usa para filtrar sus pedidos. | Alta |
| RF-02 | El cliente ve un catálogo de productos con su precio. | Alta |
| RF-03 | El cliente agrega productos al carrito, quita unidades y ve el total calculado. | Alta |
| RF-04 | El cliente crea un pedido con los productos del carrito. El pedido nace en estado `CREADO`. | Alta |
| RF-05 | El cliente ve únicamente **sus** pedidos ("Mis pedidos"), con fecha, total y estado. | Alta |
| RF-06 | El cliente puede **pagar** un pedido `CREADO`. | Alta |
| RF-07 | El cliente puede **cancelar** un pedido `CREADO` o `PAGADO`. | Media |
| RF-08 | La Tienda muestra un registro "En vivo" con la actividad de **todos** los clientes y un indicador de si la conexión en vivo está activa. | Media |

### Administrador (Panel)

| Id | Requisito | Prioridad |
|---|---|---|
| RF-09 | El administrador ve **todos** los pedidos, los más recientes primero. | Alta |
| RF-10 | El administrador ve el conteo de pedidos por estado (resumen). | Alta |
| RF-11 | El administrador filtra los pedidos por estado. | Media |
| RF-12 | El administrador puede marcar un pedido como pagado, **enviarlo** (solo si está `PAGADO`) o cancelarlo. | Alta |

### Sistema (Servidor)

| Id | Requisito | Prioridad |
|---|---|---|
| RF-13 | Cada cambio de un pedido (crear, pagar, enviar, cancelar) se registra como un **evento** que viaja por Kafka y actualiza el modelo de lectura. | Alta |
| RF-14 | Cuando cualquier cliente cambia un pedido, **todos** los clientes abiertos (Tienda y Panel) lo ven al instante sin recargar (broadcast por WebSocket). | Alta |
| RF-15 | Al crear o cancelar un pedido se avisa a **inventario**; al pagarlo, a **facturación**; al enviarlo, a **logística** (colas de RabbitMQ). | Media |
| RF-16 | Una operación que rompe una regla de negocio se rechaza con un mensaje claro (por ejemplo, enviar un pedido que no está pagado). | Alta |
| RF-17 | El servidor valida los datos del pedido: nombre obligatorio (máx. 120 caracteres), al menos un producto, cantidad mínima 1 y precio mayor que 0. | Alta |
| RF-18 | El servidor expone una API de **comandos** (escribe) y otra de **consultas** (lee), separadas. | Alta |

## Reglas de negocio

| Id | Regla | Respuesta si se incumple |
|---|---|---|
| RN-01 | Solo se puede pagar un pedido en estado `CREADO`. | `409` con mensaje |
| RN-02 | Solo se puede enviar un pedido en estado `PAGADO`. | `409` con mensaje |
| RN-03 | Solo se puede cancelar un pedido `CREADO` o `PAGADO`. | `409` con mensaje |
| RN-04 | Un pedido `ENVIADO` o `CANCELADO` no cambia más. | `409` con mensaje |
| RN-05 | El total del pedido es la suma de cantidad × precio de cada ítem. | – |
| RN-06 | No existe autenticación: el nombre del cliente es solo un filtro. | – |
| RN-07 | "Pagar" no usa pasarela real: solo cambia el estado. | – |

## Requisitos de la asignatura

| Id | Requisito | Cómo se cumple | Dónde se ve |
|---|---|---|---|
| R1 | Conexiones *broadcast* | WebSocket (STOMP) alimentado por un exchange `fanout` de RabbitMQ | [Broadcast y WebSocket](Broadcast-y-WebSocket) |
| R2 | Pila de mensajería | Kafka (eventos entre comandos y consultas) y RabbitMQ (enrutamiento y broadcast) | [Kafka](Kafka), [RabbitMQ](RabbitMQ) |
| R3 | Implementar CQRS | Paquetes, API y base de datos distintos para escribir y para leer | [CQRS](CQRS) |
| R4 | Aplicación servidora | Servidor Spring Boot | [Arquitectura](Arquitectura) |
| R5 | Aplicaciones clientes aparte | Dos aplicaciones Angular independientes: Tienda y Panel | [Arquitectura](Arquitectura) |
| R6 | Código, requerimientos y wiki en GitHub | Este repositorio y su wiki | [Home](Home) |
| R7 | Justificar tecnológicamente cada tema | Tabla "dónde, por qué y sin él" de cada tecnología | `docs/REQUERIMIENTOS.md` §4 |
| R8 | PostgreSQL en la nube | Supabase, lado de comandos | [Base de datos Supabase](Base-de-datos-Supabase) |
| R9 | Dos motores de base de datos distintos | PostgreSQL (comandos) y MongoDB (consultas) | [Base de datos Supabase](Base-de-datos-Supabase) |

## Requisitos no funcionales

| Id | Requisito | Cómo se logra |
|---|---|---|
| RNF-01 | No perder eventos si Kafka está caído | Patrón *outbox*: el evento se guarda con el pedido y se publica después, con reintentos |
| RNF-02 | No aplicar dos veces el mismo evento | El proyector es idempotente (colección `evento_aplicado` en MongoDB) |
| RNF-03 | Mantener el orden de los eventos de cada pedido | La clave del mensaje de Kafka es el id del pedido |
| RNF-04 | Los clientes se reconectan solos si el servidor se cae | `reconnectDelay` de STOMP en el cliente |
| RNF-05 | Secretos fuera del código | Variables de entorno; `.env` está en `.gitignore` |
| RNF-06 | Esquema de base de datos reproducible | Migraciones Flyway versionadas |
| RNF-07 | Despliegue repetible | `docker compose` levanta Kafka, RabbitMQ, MongoDB, servidor y clientes |
| RNF-08 | Integración continua | Flujo de GitHub Actions (`.github/workflows/ci.yml`) |

## Consistencia eventual

Los comandos responden `202 Accepted`: el pedido ya está guardado, pero la vista de lectura se actualiza un instante después, cuando el evento pasa por Kafka. Por eso los clientes esperan el broadcast para refrescar.

## Trazabilidad: requisito → dónde está

| Requisito | Servidor | Cliente |
|---|---|---|
| RF-04, RF-06, RF-07, RF-12 | `PedidoComandoController`, `PedidoComandoServicio`, `Pedido` | `api.service.ts`, Tienda y Panel |
| RF-05, RF-09, RF-10, RF-11 | `PedidoConsultaController`, `PedidoVistaMongo` | `api.service.ts`, Tienda y Panel |
| RF-13 | `OutboxPublicador`, `ProyectorKafka`, `ProyeccionServicio` | – |
| RF-14, RF-08 | `BroadcastWebSocket`, `WebSocketConfig` | `tiempo-real.service.ts` |
| RF-15 | `PublicadorRabbit`, `TrabajadoresRabbit`, `MensajeriaConfig` | – |
| RF-16, RF-17 | `Pedido`, `CrearPedidoCmd`, `ManejadorErrores` | – |

## Criterios de aceptación

| Id | Requisito | Prueba | Resultado esperado |
|---|---|---|---|
| CA-1 | RF-04, RF-14 | Abrir la Tienda en dos pestañas y el Panel; crear un pedido en una | Aparece en la otra pestaña y en el Panel sin recargar |
| CA-2 | RF-06, RF-15 | Pagar el pedido | El log muestra `[FACTURACIÓN]` y todos los clientes ven `PAGADO` |
| CA-3 | RF-12 | En el Panel, enviar el pedido pagado | El log muestra `[LOGÍSTICA]` y todos ven `ENVIADO` |
| CA-4 | RF-16, RN-02 | Enviar un pedido sin pagar (llamada directa a la API) | Error `409` con mensaje claro |
| CA-5 | RF-17 | Crear un pedido sin productos (llamada directa a la API) | Error `400` con el campo inválido |
| CA-6 | RF-11 | Filtrar por estado en el Panel | Solo se listan los pedidos de ese estado |
| CA-7 | RNF-01 | Apagar Kafka, crear un pedido, encender Kafka | El pedido aparece al volver Kafka |
| CA-8 | RNF-02 | Prueba automática `ProyeccionServicioTest` | Un evento repetido no cambia la vista |
| CA-9 | R9 | Ver las tablas en Supabase y los documentos en MongoDB | Datos en `comando.pedido` y en la colección `pedido_vista` |

Cómo ejecutar las pruebas: [Pruebas](Pruebas). Cómo levantar todo: [Instalación y ejecución](Instalacion-y-ejecucion).

## Fuera del alcance

- Autenticación y usuarios reales.
- Pagos reales.
- Catálogo editable: los productos están definidos en la Tienda.
- Inventario, facturación y logística solo escriben en el log lo que harían.