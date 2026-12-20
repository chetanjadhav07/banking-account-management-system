# Banking Account Management System

A Java 17 / Spring Boot microservices demo for customer and bank-account lifecycle operations. The transaction service coordinates internal transfers through the account service and publishes a Kafka event consumed by notification-service.

## Services

| Service | Port | Responsibility |
|---|---:|---|
| customer-service | 8081 | Create/list/find customers |
| account-service | 8082 | Open accounts, balances, deposits, withdrawals |
| transaction-service | 8083 | Transfer orchestration and Kafka event publishing |
| notification-service | 8084 | Consume transfer events (console demo) |

## Stack

Java 17, Spring Boot 3.3.5, Spring Web, Spring Data JPA, Bean Validation, PostgreSQL 16, Kafka 3.7, Maven, Docker Compose.

## Run locally

Prerequisites: JDK 17, Maven 3.9+, Docker Desktop.

```bash
docker compose up -d
```

Start each service in a separate terminal from this project root:

```bash
mvn -pl customer-service spring-boot:run
mvn -pl account-service spring-boot:run
mvn -pl transaction-service spring-boot:run
mvn -pl notification-service spring-boot:run
```

If your Maven version does not resolve the reactor parent from `-pl`, first run `mvn install -N`, then start the commands above.

## Sample API flow

Create customer:

```bash
curl -X POST http://localhost:8081/api/customers -H 'Content-Type: application/json' -d '{"fullName":"Asha Patil","email":"asha@example.com"}'
```

Open account (use the customer ID returned above):

```bash
curl -X POST http://localhost:8082/api/accounts -H 'Content-Type: application/json' -d '{"customerId":1,"accountNumber":"10000001","accountType":"SAVINGS","openingBalance":10000.00}'
```

Open a second account with an opening balance, then transfer:

```bash
curl -X POST http://localhost:8082/api/accounts -H 'Content-Type: application/json' -d '{"customerId":1,"accountNumber":"10000002","accountType":"CURRENT","openingBalance":500.00}'
curl -X POST http://localhost:8083/api/transfers -H 'Content-Type: application/json' -d '{"fromAccount":"10000001","toAccount":"10000002","amount":250.00}'
curl http://localhost:8082/api/accounts/10000001/balance
```

Check service health at `/actuator/health`. Notification service logs consumed events.

## Design notes / limitations

- The transfer service demonstrates synchronous orchestration plus Kafka notification. It is **not** an atomic distributed transaction: a debit may succeed while credit fails. A real implementation needs a Saga with compensating actions, durable workflow state, idempotency keys, and an outbox.
- `ddl-auto: update` is for local demos only; use Flyway/Liquibase migrations in production.
- Kafka notification delivery is at-least-once in typical configurations; consumers must be idempotent.
- No real authentication, authorization, PCI controls, or banking-grade audit is included.

## Suggested next enhancements

Add API Gateway, Eureka/Consul, Resilience4j, Testcontainers, Flyway, OpenAPI, JWT resource-server security, structured logs, tracing, and integration tests.
