# 🔧 DigitalFix - Backend Microservices Platform

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.x-brightgreen.svg?logo=springboot)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-17%20%2F%2021-orange.svg?logo=openjdk)](https://openjdk.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16--Alpine-blue.svg?logo=postgresql)](https://www.postgresql.org/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3--Cluster-FF6600.svg?logo=rabbitmq)](https://www.rabbitmq.com/)
[![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-7.5--Cluster-231F20.svg?logo=apachekafka)](https://kafka.apache.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose%20v2-2496ED.svg?logo=docker)](https://www.docker.com/)
[![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20API%20Gateway-FF9900.svg?logo=amazon-aws)](https://aws.amazon.com/)
[![Microsoft Entra ID](https://img.shields.io/badge/Auth-Microsoft%20Entra%20ID-0078D4.svg?logo=microsoftazure)](https://www.microsoft.com/security/business/identity-access/microsoft-entra-id)

Plataforma backend distribuida basada en arquitectura de **microservicios**, desarrollada con **Java** y **Spring Boot**. DigitalFix centraliza la gestión de solicitudes de soporte técnico, asignación y seguimiento de órdenes de mantención en terreno, inventario de repuestos y administración del catálogo de servicios técnicos, incorporando además comunicación asíncrona basada en eventos con **RabbitMQ** (notificaciones transaccionales con alta disponibilidad y manejo de errores) y **Apache Kafka** (bitácora de auditoría inmutable y streaming de alto rendimiento).

---

## 👨‍🏫 Guía Rápida para el Evaluador / Docente

Para evaluar este proyecto de forma inmediata en su máquina local, solo requiere **Docker** y **Git**:

### 1. Clonar y Configurar Variables de Entorno
```bash
git clone https://github.com/Fabian-Armijo/backend-digitalfix.git
cd backend-digitalfix
cp .env.example .env
```
*(En PowerShell de Windows puede usar `Copy-Item .env.example .env`)*.

> **Nota simple sobre conexión a RabbitMQ y Kafka:**
> - Si levanta todo en su **computador local** usando Docker, ajuste en `.env` las direcciones `RABBITMQ_ADDRESSES`, `KAFKA_BOOTSTRAP_SERVERS` y `KAFKA_ADVERTISED_HOST` usando `host.docker.internal` (para que los contenedores de los microservicios alcancen los puertos expuestos en su máquina) o su IP local/EC2.
> - Si lo despliega en **AWS EC2**, utilice la IP de su instancia EC2 correspondiente.

### 2. Levantar los Clústeres de Mensajería y los Microservicios

Primero levante **RabbitMQ** y **Apache Kafka**, y luego la plataforma principal de microservicios:

```bash
# 1. Levantar Clúster de RabbitMQ (3 nodos + HAProxy)
cd rabbitmq-cluster
docker compose up -d
cd ..

# 2. Levantar Clúster de Apache Kafka (Zookeeper + 2 Brokers + Kafka UI)
cd kafka-cluster
docker compose up -d
cd ..

# 3. Levantar PostgreSQL y los 5 Microservicios Java
docker compose up -d --build
```

### 3. Verificar que los Servicios Están Activos
```bash
docker compose ps
```
> Todos los contenedores deben aparecer con estado `Up` o `Up (healthy)`.

### 4. Puertos Expuestos para Evaluación

| Servicio | Contenedor | Puerto Local | Función Principal |
| :--- | :--- | :--- | :--- |
| **BFF / Gateway** | `ms-digitalfix-bff` | `8083` | Puerta de enlace segura con OAuth2/JWT |
| **Catálogo & Repuestos** | `ms-digitalfix-catalog` | `8082` | CRUD de Servicios Técnicos y Repuestos |
| **Órdenes de Mantención** | `ms-digitalfixworkorders` | `8081` | Ciclo de vida de órdenes y **Productor** de eventos (RabbitMQ y Kafka) |
| **Gestión de Técnicos** | `ms-digitalfix-technicians` | `8084` | Registro y disponibilidad de personal técnico |
| **Notificaciones & Admin** | `ms-digitalfix-notifications` | `8085` | **Consumidor** de notificaciones/auditoría y **API REST Admin** de RabbitMQ y Kafka |
| **Base de Datos** | `digitalfix-postgres` | `5432` | PostgreSQL 16 (BD Relacional central) |
| **Clúster RabbitMQ (HAProxy)** | `rabbitmq-haproxy` | `5672` (AMQP) / `15672` (Web) | Balanceador del clúster de 3 nodos. Panel web (`guest` / `guest`) |
| **Clúster Kafka (Brokers)** | `digitalfix-kafka-broker-1` / `2` | `9092`, `9093` (y `2181` Zookeeper) | Clúster Kafka de 2 brokers coordinados por Zookeeper |
| **Kafka UI (Panel Web)** | `digitalfix-kafka-ui` | `8086` | Interfaz web para inspeccionar tópicos, particiones y mensajes |

---

## 🏛️ Arquitectura del Sistema

La solución implementa el patrón **BFF (Backend For Frontend)** junto con un **API Gateway de entrada en AWS**, autenticación federada basada en tokens JWT con **Microsoft Entra ID (Azure AD)** y una arquitectura orientada a eventos desacoplada mediante **RabbitMQ** y **Apache Kafka**.

```mermaid
flowchart TD
    subgraph Frontend
        ClientApp["💻 Frontend Angular (SPA)"]
    end

    subgraph Cloud["AWS Academy Cloud"]
        APIGW["🌐 AWS API Gateway (HTTP API v2)\n[JWT Authorizer: Entra ID]"]

        subgraph EC2["AWS EC2 Instance (Docker Compose)"]
            BFF["🛡️ ms-digitalfix-bff :8083\n(Spring Cloud Gateway + Resource Server)"]

            subgraph Microservices["Microservicios Internos"]
                MS_CAT["📦 ms-digitalfix-catalog :8082\n(Servicios Técnicos y Repuestos)"]
                MS_ORD["📋 ms-digitalfixworkorders :8081\n(Órdenes + Productor RabbitMQ/Kafka)"]
                MS_TEC["👨‍🔧 ms-digitalfix-technicians :8084\n(Gestión de Técnicos)"]
                MS_NOTIF["🔔 ms-digitalfix-notifications :8085\n(Consumidor + API Admin RabbitMQ/Kafka)"]
            end

            DB[("🐘 PostgreSQL 16\n(digitalfix-postgres :5432)")]
        end

        subgraph RabbitCluster["🐰 Clúster RabbitMQ (rabbitmq-cluster)"]
            HAPROXY["⚖️ HAProxy (:5672 AMQP / :15672 Web)"]
            RMQ1["RabbitMQ Node 1"]
            RMQ2["RabbitMQ Node 2"]
            RMQ3["RabbitMQ Node 3"]
            HAPROXY --> RMQ1
            HAPROXY --> RMQ2
            HAPROXY --> RMQ3
        end

        subgraph KafkaCluster["⚡ Clúster Apache Kafka (kafka-cluster)"]
            ZK["🧭 Zookeeper :2181"]
            KB1["Kafka Broker 1 :9092"]
            KB2["Kafka Broker 2 :9093"]
            KUI["🖥️ Kafka UI :8086"]
            ZK --> KB1
            ZK --> KB2
            KB1 --> KUI
            KB2 --> KUI
        end
    end

    subgraph Identity["Proveedor de Identidad"]
        EntraID["🔑 Microsoft Entra ID\n(Tokens OAuth2 / JWT v2.0)"]
    end

    ClientApp -->|"1. Autenticación"| EntraID
    ClientApp -->|"2. Requests con JWT"| APIGW
    APIGW -->|"3. Proxy HTTP"| BFF
    BFF -->|"4. Routing Interno"| MS_CAT
    BFF -->|"4. Routing Interno"| MS_ORD
    BFF -->|"4. Routing Interno"| MS_TEC
    MS_CAT --> DB
    MS_ORD --> DB
    MS_TEC --> DB

    MS_ORD -->|"Publica eventos\n(workorders.exchange)"| HAPROXY
    HAPROXY -->|"Consume cola Quorum\n(ACK manual / DLQ)"| MS_NOTIF

    MS_ORD -->|"Publica auditoría y estrés\n(workorders.audit.events)"| KB1
    KB1 -->|"Consume auditoría\n(digitalfix-audit-group)"| MS_NOTIF
```

### ¿Para qué se usa cada uno? (RabbitMQ vs. Kafka en simple)

| Tecnología | Rol en DigitalFix | Explicación sencilla |
| :--- | :--- | :--- |
| **🐰 RabbitMQ** | **Notificaciones transaccionales** | Funciona como un "cartero": cuando una orden se crea, se asigna o cambia de estado, entrega el aviso a `ms-digitalfix-notifications` para enviar la notificación/correo. Si algo falla, reintenta y, si persiste el error, guarda el mensaje en una cola de respaldo (DLQ). |
| **⚡ Apache Kafka** | **Auditoría inmutable y alto volumen** | Funciona como una "caja negra" o libro de actas: registra en orden cada evento ocurrido sobre las órdenes (`workorders.audit.events`) para poder consultarlo después, y soporta ráfagas masivas de mensajes (`workorders.stress.test`). |

---

## 🐰 Mensajería Asíncrona con RabbitMQ

### Cómo funciona en DigitalFix
Cuando un usuario crea una orden, asigna un técnico o cambia el estado de una orden en `ms-digitalfixworkorders`, el servicio guarda el cambio en PostgreSQL y **publica un evento en segundo plano** hacia RabbitMQ (sin frenar la respuesta al cliente). Luego, `ms-digitalfix-notifications` escucha la cola y procesa la notificación por correo.

### Clúster de Alta Disponibilidad (`rabbitmq-cluster/`)
- **3 nodos en clúster:** `rabbitmq-node1`, `rabbitmq-node2` y `rabbitmq-node3` con recuperación automática ante particiones (`cluster_partition_handling = autoheal`).
- **Balanceador HAProxy (`rabbitmq-haproxy`):**
  - Puerto **`5672`**: balancea las conexiones AMQP de productores y consumidores usando `roundrobin`.
  - Puerto **`15672`**: expone el Panel Web de RabbitMQ (usuario: `guest`, contraseña: `guest`).

### Topología Configurada

| Elemento | Nombre | Tipo / Configuración | Descripción |
| :--- | :--- | :--- | :--- |
| **Exchange Principal** | `workorders.exchange` | `TopicExchange` (durable) | Recibe todos los eventos del ciclo de vida de órdenes |
| **Routing Keys emitidas** | `workorder.created`<br>`workorder.assigned`<br>`workorder.status.changed` | Suscripción con patrón `workorder.#` | Permite enrutar todos los eventos de órdenes hacia notificaciones |
| **Cola Principal** | `workorders.notifications.queue` | **Quorum Queue** (`x-queue-type: quorum`) | Cola replicada con algoritmo Raft entre los 3 nodos del clúster |
| **Dead Letter Exchange (DLX)** | `workorders.dlx` | `DirectExchange` (durable) | Canaliza los mensajes que no pudieron procesarse |
| **Dead Letter Queue (DLQ)** | `workorders.notifications.dlq` | Cola durable (key: `workorders.notifications.dlq.key`) | Almacena mensajes fallidos para revisión posterior |

### Confiabilidad y Manejo de Fallos (en simple)
El consumidor (`NotificationConsumer`) trabaja con **confirmación manual (`AcknowledgeMode.MANUAL`)**:
1. **Éxito (`ACK`):** Si el correo/notificación se procesa bien, confirma el mensaje (`basicAck`) y recién ahí se elimina de la cola.
2. **Error temporal (`NACK` con reencolado):** Si hay un fallo de red o SMTP, reencola el mensaje (`basicNack(..., requeue = true)`) hasta un máximo de **3 intentos** (`MAX_DELIVERY_ATTEMPTS = 3`). *(Tip de prueba: si el estado simulado es `REINTENTO_TEST` o `SIMULAR_ERROR_REINTENTO`, se fuerza este flujo).*
3. **Error definitivo o límite superado (`DLQ`):** Si el payload es inválido o se superan los 3 intentos, se rechaza sin reencolar (`basicNack(..., requeue = false)`) y RabbitMQ lo envía automáticamente a `workorders.notifications.dlq`.

### Endpoints de Administración REST (`ms-digitalfix-notifications` :8085)
- `GET /api/notifications/health` — Verifica estado del servicio y topología conectada.
- `POST /api/admin/queues` — Crea una cola (soporta `durable`, `exclusive`, `autoDelete`, `quorum` y `deadLetterExchange`).
- `GET /api/admin/queues/{name}` — Consulta métricas en tiempo real de una cola.
- `DELETE /api/admin/queues/{name}` — Elimina una cola (`?ifUnused=false&ifEmpty=false`).
- `POST /api/admin/queues/{name}/purge` — Vacía todos los mensajes de una cola.
- `POST /api/admin/exchanges` / `DELETE /api/admin/exchanges/{name}` — Crea o elimina exchanges.
- `POST /api/admin/bindings` — Vincula una cola a un exchange con una routing key.

---

## ⚡ Auditoría y Streaming con Apache Kafka

### Cómo funciona en DigitalFix
Cada acción importante sobre una orden de trabajo (`ORDER_CREATED`, `TECHNICIAN_ASSIGNED`, `STATUS_UPDATED`, `ORDER_UPDATED`, `ORDER_DELETED`) se envía como un registro inmutable a Apache Kafka desde `ms-digitalfixworkorders`. Por su parte, `ms-digitalfix-notifications` (bajo el grupo consumidor `digitalfix-audit-group`) lee esos eventos y conserva los **últimos 200 registros** en memoria para consultarlos por API REST.

### Clúster de Alta Disponibilidad (`kafka-cluster/`)
- **`digitalfix-zookeeper` (`:2181`):** Coordina la metadata y el estado del clúster.
- **`digitalfix-kafka-broker-1` (`:9092`) y `digitalfix-kafka-broker-2` (`:9093`):** Dos brokers con replicación entre sí (factor de replicación `2` y `3` particiones por defecto).
- **`digitalfix-kafka-ui` (`http://localhost:8086`):** Panel visual en el navegador para ver tópicos, particiones, consumidores y mensajes en tiempo real.

### Tópicos Principales

| Tópico | Particiones | Réplicas | Retención | Uso |
| :--- | :--- | :--- | :--- | :--- |
| `workorders.audit.events` | `3` | `2` | `7 días` / `1 GB` (`cleanup.policy=delete`) | Bitácora inmutable de auditoría de órdenes |
| `workorders.stress.test` | `3` | `2` | `24 horas` / `512 MB` (`cleanup.policy=delete`) | Tópico dedicado para pruebas de estrés y throughput |

### Optimización del Productor (`ms-digitalfixworkorders`)
Para lograr alta velocidad sin perder mensajes, el productor (`KafkaProducerConfig`) está ajustado con:
- **`batch.size=32768` (32 KB) + `linger.ms=10` (10 ms):** Agrupa varios mensajes en lotes antes de enviarlos por la red.
- **`compression.type=snappy`:** Comprime los lotes para reducir el tráfico de red con muy bajo uso de CPU.
- **`acks=all` + `enable.idempotence=true`:** Exige confirmación de las réplicas del clúster y evita mensajes duplicados en auditoría.

### Endpoints de Administración y Auditoría (`ms-digitalfix-notifications` :8085)
- `POST /api/admin/kafka/topics` — Crea un tópico indicando particiones, réplicas y configuraciones.
- `GET /api/admin/kafka/topics` — Lista los tópicos del clúster (`?includeInternal=false`).
- `GET /api/admin/kafka/topics/{name}` — Consulta particiones, réplicas y configuración de un tópico.
- `PUT /api/admin/kafka/topics/{name}` — Aumenta el número de particiones o cambia políticas (ej. `retention.ms`).
- `DELETE /api/admin/kafka/topics/{name}` — Elimina un tópico del clúster.
- `GET /api/admin/kafka/audit-logs` — Devuelve los últimos eventos de auditoría consumidos desde Kafka.

### Prueba de Estrés y Rendimiento
Puede medir la latencia y el throughput (mensajes por segundo) de dos formas:
- **Vía endpoint HTTP (`ms-digitalfixworkorders` :8081):**
  `POST http://localhost:8081/api/workorders/kafka/stress-test?count=2000&topic=workorders.stress.test`
- **Vía script PowerShell incluido (`kafka-cluster/stress-test-kafka.ps1`):**
  ```powershell
  .\kafka-cluster\stress-test-kafka.ps1 -Count 2000
  ```
  *(Verifica/crea el tópico vía API Admin, dispara la ráfaga de mensajes y muestra latencia promedio y rendimiento en `msgs/seg`).*

---

## 👥 Matriz de Roles y Responsabilidades (RBAC)

El control de acceso basado en roles se valida en el BFF mediante la extracción de claims del token JWT emitido por Microsoft Entra ID (`ROLE_ADMIN`, `ROLE_SUPERVISOR`, `ROLE_CLIENTE`).

| Rol | Responsabilidades en la Evaluación | Permisos en API |
| :--- | :--- | :--- |
| **`ADMIN`** | Administra servicios técnicos, inventario de repuestos y supervisa KPIs operacionales. | CRUD total en `/api/catalog/**`, lectura/borrado de órdenes, gestión de técnicos. |
| **`SUPERVISOR`** | Acepta órdenes, asigna técnicos a mantenciones, gestiona transiciones de estado y descuenta stock. | Asignación y estados en `/api/workorders/**`, técnicos en `/api/technicians/**`, descuento de repuestos. |
| **`CLIENTE`** | Crea solicitudes de mantención y realiza seguimiento de sus órdenes en tiempo real. | Creación (`POST`) y consulta (`GET`) de órdenes de trabajo en `/api/workorders`. |

---

## 🧪 Comandos cURL para Pruebas Inmediatas

Para evaluar la funcionalidad de cada microservicio directamente desde la terminal (sin necesidad de loguearse en Microsoft), puede ejecutar las siguientes peticiones contra los puertos locales:

### 1. Pruebas de Catálogo y Repuestos (Puerto 8082)

```bash
# A. Crear un nuevo servicio técnico (Rol Admin)
curl -X POST http://localhost:8082/api/catalog/services \
  -H "Content-Type: application/json" \
  -d '{"name": "Mantenimiento Preventivo de Notebook", "fee": 35000, "description": "Limpieza y cambio de pasta térmica"}'

# B. Listar los servicios disponibles
curl http://localhost:8082/api/catalog/services

# C. Registrar un nuevo repuesto en inventario
curl -X POST http://localhost:8082/api/catalog/spare-parts \
  -H "Content-Type: application/json" \
  -d '{"name": "SSD NVMe 1TB Kingston", "cost": 65000, "stock": 10}'

# D. Descontar stock de un repuesto (Rol Supervisor)
curl -X PATCH http://localhost:8082/api/catalog/spare-parts/1/reduce-stock
```

---

### 2. Pruebas de Órdenes de Trabajo y Ciclo de Vida (Puerto 8081)

```bash
# A. Crear una solicitud de mantención (Rol Cliente #1)
curl -X POST http://localhost:8081/api/workorders \
  -H "Content-Type: application/json" \
  -d '{"customerId": 1, "description": "Laptop Asus no da video tras corte de energía"}'

# B. Crear una solicitud de mantención (Rol Cliente #2)
curl -X POST http://localhost:8081/api/workorders \
  -H "Content-Type: application/json" \
  -d '{"customerId": 2, "description": "PC de escritorio recalienta y se apaga a los 10 minutos"}'

# C. Listar todas las órdenes registradas
curl http://localhost:8081/api/workorders

# D. Asignar técnico #1 a la orden #1 (Rol Supervisor - pasa a ASIGNADA)
curl -X PATCH http://localhost:8081/api/workorders/1/assign/1

# E. Técnico en desplazamiento al domicilio (pasa a EN_DESPLAZAMIENTO)
curl -X PATCH "http://localhost:8081/api/workorders/1/status?newStatus=EN_DESPLAZAMIENTO"

# F. Iniciar mantención en terreno (pasa a EN_EJECUCION)
curl -X PATCH "http://localhost:8081/api/workorders/1/status?newStatus=EN_EJECUCION"

# G. Finalizar y cerrar orden con éxito (pasa a CERRADA)
curl -X PATCH "http://localhost:8081/api/workorders/1/status?newStatus=CERRADA"
```

---

### 3. Pruebas de Personal Técnico (Puerto 8084)

```bash
# A. Registrar un nuevo técnico
curl -X POST http://localhost:8084/api/technicians \
  -H "Content-Type: application/json" \
  -d '{"firstName": "Rodrigo", "lastName": "Morales", "email": "rodrigo.m@digitalfix.com", "phone": "+56988776655", "specialty": "Microelectrónica", "status": "DISPONIBLE"}'

# B. Listar técnicos registrados
curl http://localhost:8084/api/technicians
```

---

### 4. Pruebas de Seguridad en el BFF Gateway (Puerto 8083)

```bash
# Intentar acceder al BFF sin Token JWT (Debe responder 401 Unauthorized)
curl -i http://localhost:8083/api/catalog/services
```
> El BFF intercepta y rechaza la petición si no incluye el header `Authorization: Bearer <TOKEN>` emitido por Microsoft Entra ID.

---

### 5. Pruebas de RabbitMQ y Notificaciones (Puerto 8085)

```bash
# A. Verificar salud del servicio de notificaciones y topología RabbitMQ
curl http://localhost:8085/api/notifications/health

# B. Consultar métricas de la cola principal de notificaciones
curl http://localhost:8085/api/admin/queues/workorders.notifications.queue

# C. Crear una cola de prueba desde el microservicio administrador
curl -X POST http://localhost:8085/api/admin/queues \
  -H "Content-Type: application/json" \
  -d '{"name": "demo.test.queue", "durable": true, "quorum": false}'

# D. Eliminar la cola de prueba
curl -X DELETE http://localhost:8085/api/admin/queues/demo.test.queue
```

---

### 6. Pruebas de Apache Kafka y Auditoría (Puertos 8085 y 8081)

```bash
# A. Listar los tópicos existentes en el clúster de Kafka
curl http://localhost:8085/api/admin/kafka/topics

# B. Consultar los últimos eventos de auditoría consumidos por Kafka
curl http://localhost:8085/api/admin/kafka/audit-logs

# C. Crear un tópico de prueba con 3 particiones y factor de replicación 2
curl -X POST http://localhost:8085/api/admin/kafka/topics \
  -H "Content-Type: application/json" \
  -d '{"name": "demo.audit.topic", "partitions": 3, "replicationFactor": 2}'

# D. Ejecutar prueba de estrés de 1.000 mensajes hacia Kafka
curl -X POST "http://localhost:8081/api/workorders/kafka/stress-test?count=1000&topic=workorders.stress.test"
```

---

## ☁️ Despliegue en Producción (AWS Academy Cloud)

El sistema se encuentra desplegado y operativo en la infraestructura cloud de **AWS Academy**:

* **AWS API Gateway (HTTP API v2):**  
  `https://9r69jol92c.execute-api.us-east-1.amazonaws.com`
  * Valida tokens JWT con el Authorizer de Microsoft Entra ID.
  * Gestiona políticas de CORS para el cliente web Angular.
  * Enruta el tráfico por proxy inverso seguro hacia la instancia EC2.
* **Instancia AWS EC2 (Ubuntu Linux):**
  * Ejecuta Docker Engine con los **6 contenedores** del `docker-compose.yml` principal (PostgreSQL, BFF, Catálogo, Órdenes, Técnicos y Notificaciones) en red interna aislada (`digitalfix-network`), conectados a los clústeres de **RabbitMQ** (`rabbitmq-cluster`) y **Apache Kafka** (`kafka-cluster`).
  * Los contenedores cuentan con la directiva `restart: unless-stopped` para tolerancia a reinicios del servidor.
* **Pipeline CI/CD (GitHub Actions):**
  * Ubicado en `.github/workflows/deploy.yml`.
  * Despliegue continuo automático a la EC2 en cada `git push origin main`.
  * Soporte para ejecución manual vía `workflow_dispatch`.

---

## 🛠️ Comandos Útiles para el Evaluador

```bash
# Ver logs en vivo de todos los servicios principales
docker compose logs -f

# Ver logs únicamente del BFF, Órdenes o Notificaciones (RabbitMQ / Kafka)
docker compose logs -f bff-service
docker compose logs -f workorders-service
docker compose logs -f notifications-service

# Detener los contenedores principales conservando los datos de la BD
docker compose down

# Reiniciar la base de datos limpia desde cero
docker compose down -v && docker compose up -d --build

# Detener o reiniciar los clústeres de mensajería
docker compose -f rabbitmq-cluster/docker-compose.yml down
docker compose -f kafka-cluster/docker-compose.yml down
```
