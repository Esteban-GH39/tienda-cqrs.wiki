# Diagramas

Vistas de la arquitectura de **Tienda en vivo**. Cada diagrama dice qué requisitos ([Requerimientos](Requerimientos)) ayuda a verificar.

| Diagrama | Qué muestra | Requisitos |
| --- | --- | --- |
| [1. Despliegue](#1-diagrama-de-despliegue) | Dónde corre cada pieza, puertos y protocolos | RNF-07, R8, R9 |
| [2. Componentes del servidor](#2-componentes-del-servidor) | Paquetes y clases de Spring Boot | RF-13 a RF-18, R3, R4 |
| [3. Componentes de los clientes](#3-componentes-de-los-clientes-angular) | Tienda, Panel y código compartido | RF-01 a RF-12, R5 |
| [4. Secuencia de un pedido](#4-secuencia-crear-un-pedido) | Recorrido completo de un comando | RF-04, RF-13, RF-14, RF-15, R1, R2 |
| [5. Estados del pedido](#5-estados-de-un-pedido) | Transiciones permitidas | RF-06, RF-07, RF-12, RF-16, RN-01 a RN-04 |
| [6. Modelo de datos](#6-modelo-de-datos) | Tablas en PostgreSQL y documentos en MongoDB | R3, R8, R9, RNF-06 |
| [7. Mensajería](#7-mensajería-kafka-y-rabbitmq) | Tópico, exchanges y colas | RF-13, RF-15, RNF-03, R2 |

---

## 1. Diagrama de despliegue

Todo corre en Docker excepto la base de comandos, que está en Supabase (nube). Con `docker compose --profile app up -d --build` se levantan todos los contenedores.

```mermaid
flowchart LR
    subgraph NAV["Navegador del usuario"]
        direction TB
        T["Tienda<br/>Angular"]
        P["Panel de administración<br/>Angular"]
    end

    subgraph DOCKER["Docker Compose · red interna"]
        direction TB
        subgraph WEB["Contenedores web (nginx)"]
            direction LR
            TC["tienda-cliente<br/>:4200 → 80"]
            PC["panel-admin<br/>:4201 → 80"]
        end
        subgraph SRV["tienda-backend"]
            direction TB
            SB["Spring Boot 3.3 · Java 21<br/>:8080<br/>REST + WebSocket STOMP"]
        end
        subgraph MSG["Mensajería"]
            direction LR
            K["kafka<br/>apache/kafka 3.8<br/>:9092 externo · :19092 interno"]
            R["rabbitmq 3-management<br/>:5672 AMQP · :15672 panel"]
        end
        M[("mongo 7<br/>:27017<br/>base tienda · lado CONSULTAS")]
    end

    subgraph CLOUD["Nube"]
        PG[("Supabase<br/>PostgreSQL<br/>esquema comando · lado COMANDOS")]
    end

    T -- "HTTP" --> TC
    P -- "HTTP" --> PC
    T -- "REST :8080 · WebSocket /ws" --> SB
    P -- "REST :8080 · WebSocket /ws" --> SB
    SB -- "JDBC · SSL" --> PG
    SB -- "Spring Data MongoDB" --> M
    SB -- "Kafka producer/consumer" --> K
    SB -- "AMQP" --> R

    classDef cliente fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef servidor fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef broker fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef datos fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    class T,P,TC,PC cliente
    class SB servidor
    class K,R broker
    class M,PG datos
```

| Nodo | Tecnología | Puerto | Variables de entorno |
| --- | --- | --- | --- |
| Tienda | Angular + nginx | 4200 | `API_URL` (al construir) |
| Panel | Angular + nginx | 4201 | `API_URL` (al construir) |
| Servidor | Spring Boot | 8080 | `DB_URL`, `DB_USER`, `DB_PASSWORD`, `MONGO_URI`, `KAFKA_BOOTSTRAP`, `RABBIT_HOST`, `CORS_ORIGENES` |
| Kafka | KRaft, un solo nodo | 9092 / 19092 | – |
| RabbitMQ | Gestión incluida | 5672 / 15672 | `RABBIT_USER`, `RABBIT_PASSWORD` |
| MongoDB | Volumen `mongo-datos` | 27017 | – |
| PostgreSQL | Supabase | 5432 | `DB_URL`, `DB_USER`, `DB_PASSWORD` |

---

## 2. Componentes del servidor

El servidor es un solo proceso, pero las dos mitades de CQRS están separadas por paquetes y solo se comunican por eventos.

```mermaid
flowchart TB
    CLI["Clientes<br/>Tienda y Panel"]

    subgraph API["Capa de entrada"]
        direction LR
        CC["PedidoComandoController<br/>POST /api/comandos/pedidos"]
        QC["PedidoConsultaController<br/>GET /api/consultas"]
        EH["ManejadorErrores<br/>400 · 404 · 409"]
    end

    subgraph COMANDO["Paquete comando · ESCRITURA"]
        direction TB
        CS["PedidoComandoServicio<br/>transacción única"]
        PED["Pedido<br/>reglas de negocio"]
        OB["OutboxEvento<br/>OutboxRepositorio"]
        OP["OutboxPublicador<br/>cada 1 s"]
        CS --> PED
        CS --> OB
        OB --> OP
    end

    subgraph CONSULTA["Paquete consulta · LECTURA"]
        direction TB
        PK["ProyectorKafka<br/>grupo proyector-pedidos"]
        PS["ProyeccionServicio<br/>idempotente"]
        PV["PedidoVistaMongo<br/>pedido_vista · evento_aplicado"]
        PK --> PS
        PS --> PV
    end

    subgraph MENSAJERIA["Paquete mensajería"]
        direction TB
        PR["PublicadorRabbit"]
        TR["TrabajadoresRabbit<br/>inventario · facturación · logística"]
        BW["BroadcastWebSocket"]
        MC["MensajeriaConfig<br/>tópico, exchanges y colas"]
    end

    subgraph TRAZA["Paquete traza · Log del stack"]
        TS["TrazaServicio<br/>TrazaController"]
    end

    WS["WebSocketConfig<br/>/ws · /topic/pedidos · /topic/traza"]

    PG[("PostgreSQL<br/>Supabase")]
    MG[("MongoDB")]
    KF{{"Kafka<br/>pedidos.eventos"}}
    RB{{"RabbitMQ<br/>ex.pedidos · ex.broadcast"}}

    CLI --> CC
    CLI --> QC
    CC --> CS
    QC --> PV
    CC -.-> EH
    CS --> PG
    OP --> KF
    KF --> PK
    PV --> MG
    PK --> PR
    PR --> RB
    RB --> TR
    RB --> BW
    BW --> WS
    WS --> CLI
    CS -.-> TS
    OP -.-> TS
    PS -.-> TS
    TS -.-> WS

    classDef escritura fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef lectura fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef mensajes fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef datos fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    class CS,PED,OB,OP,CC escritura
    class PK,PS,PV,QC lectura
    class PR,TR,BW,MC,WS,TS mensajes
    class PG,MG,KF,RB datos
```

**Cómo leerlo:** las líneas continuas son el flujo principal de datos; las punteadas son el registro del Log del stack y el manejo de errores.

---

## 3. Componentes de los clientes (Angular)

Son dos aplicaciones independientes que comparten una librería interna (`projects/shared`).

```mermaid
flowchart TB
    subgraph TIENDA["Tienda · puerto 4200"]
        direction TB
        TA["AppComponent<br/>Comprar · Mis pedidos · Log"]
    end

    subgraph ADMIN["Panel · puerto 4201"]
        direction TB
        AA["AppComponent<br/>Pedidos · filtro por estado · Log"]
    end

    subgraph SHARED["projects/shared"]
        direction TB
        API["ApiService<br/>comandos POST · consultas GET"]
        RT["TiempoRealService<br/>STOMP · reconexión cada 3 s"]
        TZ["TrazaService"]
        LG["LogStackComponent"]
        PRE["presentacion.ts · models.ts · config.ts"]
    end

    SRV["Servidor :8080"]

    TA --> API
    TA --> RT
    TA --> LG
    AA --> API
    AA --> RT
    AA --> LG
    LG --> TZ
    RT --> TZ
    API --> SRV
    RT -- "/ws" --> SRV

    classDef app fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef lib fill:#f1f5f9,stroke:#475569,color:#0f172a
    classDef srv fill:#dcfce7,stroke:#15803d,color:#14532d
    class TA,AA app
    class API,RT,TZ,LG,PRE lib
    class SRV srv
```

| Función | Tienda | Panel |
| --- | --- | --- |
| Nombre del cliente guardado en el navegador (RF-01) | Sí | – |
| Catálogo y carrito (RF-02, RF-03) | Sí | – |
| Crear, pagar, cancelar (RF-04, RF-06, RF-07) | Sí | – |
| Mis pedidos (RF-05) | Sí | – |
| Registro en vivo e indicador de conexión (RF-08) | Sí | Sí |
| Todos los pedidos, resumen y filtro (RF-09 a RF-11) | – | Sí |
| Pagar, enviar, cancelar (RF-12) | – | Sí |

---

## 4. Secuencia: crear un pedido

Muestra la consistencia eventual: el comando responde `202` antes de que la vista de lectura se actualice.

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente (Tienda)
    participant API as Servidor · comandos
    participant PG as PostgreSQL
    participant OP as OutboxPublicador
    participant K as Kafka
    participant PY as Proyector
    participant MG as MongoDB
    participant RB as RabbitMQ
    participant WS as WebSocket
    actor A as Administrador (Panel)

    C->>API: POST /api/comandos/pedidos
    API->>API: Validar datos (RF-17)
    rect rgb(219, 234, 254)
        Note over API,PG: Una sola transacción
        API->>PG: INSERT pedido + pedido_item
        API->>PG: INSERT outbox_evento
    end
    API-->>C: 202 Accepted

    loop Cada segundo
        OP->>PG: Leer eventos pendientes
    end
    OP->>K: Publicar PEDIDO_CREADO (clave = id del pedido)
    K->>PY: Entregar al grupo proyector-pedidos
    PY->>MG: ¿Evento ya aplicado?
    PY->>MG: Insertar pedido_vista + evento_aplicado
    PY->>RB: ex.pedidos (pedido.creado)
    PY->>RB: ex.broadcast (fanout)
    RB->>RB: q.inventario ← pedido.creado
    RB->>WS: Copia del fanout
    WS-->>C: /topic/pedidos
    WS-->>A: /topic/pedidos
    C->>API: GET /api/consultas/pedidos?cliente=...
    A->>API: GET /api/consultas/pedidos
```

Si Kafka está caído, el evento sigue pendiente en `outbox_evento` y se reintenta (RNF-01). Si el mismo evento llega dos veces, `evento_aplicado` lo descarta (RNF-02).

---

## 5. Estados de un pedido

```mermaid
stateDiagram-v2
    [*] --> CREADO: crear pedido (RF-04)
    CREADO --> PAGADO: pagar (RN-01)
    CREADO --> CANCELADO: cancelar (RN-03)
    PAGADO --> ENVIADO: enviar (RN-02)
    PAGADO --> CANCELADO: cancelar (RN-03)
    ENVIADO --> [*]: estado final (RN-04)
    CANCELADO --> [*]: estado final (RN-04)

    note right of PAGADO
        Al pagar se avisa a facturación
    end note
    note right of ENVIADO
        Al enviar se avisa a logística
    end note
```

Cualquier otra transición responde `409` con un mensaje claro (RF-16).

---

## 6. Modelo de datos

Dos motores distintos (R9): el modelo de escritura es relacional y el de lectura es de documentos.

```mermaid
erDiagram
    PEDIDO ||--|{ PEDIDO_ITEM : contiene
    PEDIDO {
        varchar id PK
        varchar cliente
        numeric total
        varchar estado
        timestamptz creado_en
        timestamptz actualizado_en
    }
    PEDIDO_ITEM {
        bigint id PK
        varchar pedido_id FK
        varchar producto
        int cantidad
        numeric precio_unitario
    }
    OUTBOX_EVENTO {
        bigint id PK
        varchar event_id UK
        varchar clave
        varchar tipo
        text payload
        timestamptz creado_en
        boolean publicado
    }
    PEDIDO_VISTA {
        string _id PK
        string cliente
        decimal total
        string estado
        array items
        date creadoEn
        date actualizadoEn
    }
    EVENTO_APLICADO {
        string _id PK
        date aplicadoEn
    }
    PEDIDO ||--o{ OUTBOX_EVENTO : "genera (misma transacción)"
    OUTBOX_EVENTO }o..o| PEDIDO_VISTA : "Kafka proyecta"
    PEDIDO_VISTA ||..o{ EVENTO_APLICADO : "idempotencia"
```

| Motor | Dónde | Tablas o colecciones |
| --- | --- | --- |
| PostgreSQL (Supabase) | Esquema `comando` | `pedido`, `pedido_item`, `outbox_evento` |
| MongoDB | Base `tienda` | `pedido_vista`, `evento_aplicado` |

---

## 7. Mensajería: Kafka y RabbitMQ

```mermaid
flowchart LR
    OP["OutboxPublicador"] -- "clave = id del pedido" --> KT

    subgraph KAFKA["Kafka"]
        KT["Tópico pedidos.eventos<br/>3 particiones"]
    end

    KT --> PK["ProyectorKafka<br/>grupo proyector-pedidos"]
    PK --> PUB["PublicadorRabbit"]

    subgraph RABBIT["RabbitMQ"]
        direction LR
        EXT{{"ex.pedidos<br/>topic"}}
        EXF{{"ex.broadcast<br/>fanout"}}
        QI["q.inventario"]
        QF["q.facturacion"]
        QL["q.logistica"]
        QB["q.broadcast.UUID<br/>una por instancia"]
        EXT -- "pedido.creado<br/>pedido.cancelado" --> QI
        EXT -- "pedido.pagado" --> QF
        EXT -- "pedido.enviado" --> QL
        EXF --> QB
    end

    PUB --> EXT
    PUB --> EXF
    QI --> W1["Inventario<br/>reservar o devolver stock"]
    QF --> W2["Facturación<br/>generar factura"]
    QL --> W3["Logística<br/>despachar"]
    QB --> BW["BroadcastWebSocket"]
    BW --> WS["/topic/pedidos<br/>Tienda y Panel"]

    classDef kafka fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef rabbit fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef app fill:#dcfce7,stroke:#15803d,color:#14532d
    class KT kafka
    class EXT,EXF,QI,QF,QL,QB rabbit
    class OP,PK,PUB,W1,W2,W3,BW,WS app
```

---

## Trazabilidad: requisito → diagrama

| Requisito | Diagramas |
| --- | --- |
| RF-01 a RF-12 (clientes) | 3, 4, 5 |
| RF-13 (eventos por Kafka) | 2, 4, 7 |
| RF-14 (broadcast WebSocket) | 1, 2, 4, 7 |
| RF-15 (inventario, facturación, logística) | 2, 4, 7 |
| RF-16, RF-17 (reglas y validación) | 4, 5 |
| RF-18 (API de comandos y consultas separadas) | 2 |
| RNF-01 (outbox) | 4, 6 |
| RNF-02 (idempotencia) | 4, 6 |
| RNF-03 (orden por pedido) | 7 |
| RNF-04 (reconexión) | 3 |
| RNF-06 (Flyway) | 6 |
| RNF-07 (docker compose) | 1 |
| R1 a R9 | 1, 2, 3, 4, 6, 7 |