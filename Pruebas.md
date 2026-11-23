# Pruebas

## Automáticas (servidor)

`mvn test` en `backend/`. Usan **H2 en modo PostgreSQL** para el lado de comandos y un **almacén en memoria** para el de consultas. No necesitan Kafka, RabbitMQ ni MongoDB.

| Clase | Qué comprueba |
| --- | --- |
| `PedidoComandoServicioTest` | Crear guarda pedido y evento; el flujo completo genera un evento por cambio; no se envía sin pagar; no se cancela uno enviado; pedido inexistente |
| `OutboxPublicadorTest` | Publica en orden y marca como publicado; si Kafka falla, el evento queda pendiente |
| `ProyeccionServicioTest` | Crea y actualiza la vista; un evento repetido se ignora; reprocesar un `PEDIDO_CREADO` no pisa un estado más nuevo; resumen y filtros |
| `TrazaServicioTest` | Guarda las líneas del log en orden y conserva solo las últimas 300 |

GitHub Actions ejecuta estas pruebas y compila los dos clientes en cada `push` (`.github/workflows/ci.yml`).

## Criterios de aceptación

Cada criterio de [Requerimientos](Requerimientos#criterios-de-aceptación) con la forma de comprobarlo. La columna **Evidencia** se llena al ejecutar la prueba (captura o texto del log).

| Id | Requisitos | Cómo se comprueba | Resultado esperado | Evidencia |
| --- | --- | --- | --- | --- |
| CA-1 | RF-04, RF-14 | Abrir la Tienda en dos pestañas y el Panel; crear un pedido en una | Aparece en la otra pestaña y en el Panel sin recargar | |
| CA-2 | RF-06, RF-15 | Pagar el pedido | El log muestra `[FACTURACIÓN]` y todos ven `PAGADO` | |
| CA-3 | RF-12 | En el Panel, enviar el pedido pagado | El log muestra `[LOGÍSTICA]` y todos ven `ENVIADO` | |
| CA-4 | RF-16, RN-02 | Enviar un pedido sin pagar (comando `curl` de abajo) | `409` con mensaje claro | |
| CA-5 | RF-17 | Crear un pedido sin productos (comando `curl` de abajo) | `400` con el campo inválido | |
| CA-6 | RF-11 | Filtrar por estado en el Panel | Solo se listan los pedidos de ese estado | |
| CA-7 | RNF-01 | Apagar Kafka, crear un pedido, encender Kafka | El pedido aparece al volver Kafka | |
| CA-8 | RNF-02 | `mvn test`, prueba `ProyeccionServicioTest` | Un evento repetido no cambia la vista | |
| CA-9 | R9 | Ver las tablas en Supabase y los documentos en MongoDB | Datos en `comando.pedido` y en la colección `pedido_vista` | |

### Comandos para CA-4 y CA-5

```bash
# CA-5: pedido sin productos → 400
curl -i -X POST http://localhost:8080/api/comandos/pedidos \
  -H "Content-Type: application/json" \
  -d '{"cliente":"Ana","items":[]}'

# CA-4: crear un pedido y enviarlo sin pagar → 409
curl -s -X POST http://localhost:8080/api/comandos/pedidos \
  -H "Content-Type: application/json" \
  -d '{"cliente":"Ana","items":[{"producto":"Mouse","cantidad":1,"precioUnitario":25}]}'
# copia el pedidoId de la respuesta y úsalo aquí:
curl -i -X POST http://localhost:8080/api/comandos/pedidos/PEGA_AQUI_EL_ID/enviar
```

## Demostración manual (todo encendido)

| # | Acción | Debe verse |
| --- | --- | --- |
| 1 | Abrir la Tienda en dos pestañas y el Panel | Los tres con "Conectado en vivo" |
| 2 | En la Tienda: nombre `Ana`, agregar productos, **Hacer pedido** | Aparece en Mis pedidos de ambas pestañas, en el Panel y en "En vivo" |
| 3 | Log del servidor | `[KAFKA] publicado`, `[PROYECTOR] aplicado`, `[RABBIT] publicado`, `[INVENTARIO] reservar`, `[WEBSOCKET] broadcast` |
| 4 | En el Panel: **Marcar pagado** | `[FACTURACIÓN]` en el log; `PAGADO` en todas las pantallas |
| 5 | En el Panel: **Enviar** | `[LOGÍSTICA]` en el log; `ENVIADO` en todas las pantallas |
| 6 | Intentar enviar un pedido `CREADO` con `curl` | Respuesta `409` |
| 7 | Detener Kafka (`docker stop kafka`), crear un pedido, volver a iniciarlo (`docker start kafka`) | El pedido aparece cuando Kafka vuelve |
| 8 | Supabase → Table Editor (esquema `comando`) | Datos en `pedido`, `pedido_item` y `outbox_evento` |
| 8b | `docker exec -it mongo mongosh tienda --eval "db.pedido_vista.find()"` | Los pedidos como documentos, con sus ítems adentro |
| 9 | Panel de RabbitMQ → Exchanges | `ex.pedidos` y `ex.broadcast` con sus enlaces |

## Limitación conocida

Las pruebas automáticas no levantan los brokers ni MongoDB, y no cubren la capa HTTP (validación y códigos `400` y `409`). Esas partes y la integración real con Kafka, RabbitMQ y MongoDB se verifican con la demostración manual.