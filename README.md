\# RabbitMQ Order Processing



An event-driven order processing system designed to

demonstrate messaging patterns, asynchronous communication,

and reliable message processing.



\## Technology Stack



\### Currently implemented



\- RabbitMQ 4.x

\- Docker

\- Docker Compose



\### Planned



\- Java 17

\- Spring Boot

\- Spring AMQP

\- PostgreSQL

\- JUnit 5

\- Testcontainers



\## Architecture



The system uses a Topic Exchange to route order events

to independent queues based on business responsibilities.



Exchange: `orders.exchange`



| Queue | Binding Keys |

|---|---|

| inventory.queue | order.created, order.cancelled |

| notification.queue | order.payment.# |

| audit.queue | order.# |



\## Getting Started



\### Prerequisites



\- Docker

\- Docker Compose



\### Start RabbitMQ



```bash

docker compose up -d

```



\### RabbitMQ Management



\- URL: http://localhost:15672

\- Username: developer

\- Password: developer



These credentials are intended for local development only.



\### Stop RabbitMQ



```bash

docker compose down

```



\## Current Progress



\- \[x] Local RabbitMQ environment

\- \[x] Topic Exchange configuration

\- \[x] Queue and binding configuration

\- \[x] Manual message publishing

\- \[x] Manual message consumption

\- \[x] Message routing validation

\- \[ ] Spring Boot integration

\- \[ ] Automated topology declaration

\- \[ ] Database integration

\- \[ ] Retry and Dead Letter Queue

\- \[ ] Idempotent consumers

\- \[ ] Transactional Outbox

\- \[ ] Integration tests



\## Learning Objectives



\- Understand messaging fundamentals.

\- Implement event-driven communication.

\- Explore message delivery guarantees.

\- Handle failures and message redelivery.

\- Build reliable and scalable consumers.



