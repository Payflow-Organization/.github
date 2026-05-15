# PayFlow

Payment processing platform implementing transactional outbox, idempotent 
Kafka consumers, and a double-entry ledger. Designed with patterns that solve real failure 
modes in financial systems.

## What it demonstrates
- **Dual-write elimination** via transactional outbox pattern
- **Exactly-once semantics** via idempotent Kafka consumers with 
  per-consumer-group deduplication
- **Isolation correctness** - SERIALIZABLE transactions on all 
  money-mutating operations
- **Full audit trail** via double-entry ledger stored as immutable 
  ledger entries
- **Operational readiness** - structured ECS logging, Micrometer 
  instrumentation, W3C trace propagation across async boundaries
- **Architectural discipline** - 15 ADRs documenting every major tradeoff

## Repositories

**[payflow-backend](https://github.com/Payflow-Organization/payflow-backend)**

Spring Boot 4 / Java 25 / Kafka / PostgreSQL / Redis — hexagonal 
architecture, CQRS, outbox, idempotency, analytics projections

**[payflow-frontend](https://github.com/Payflow-Organization/payflow-frontend)**

Next.js / TypeScript / shadcn / Recharts — banking operations, 
analytics dashboard, transaction management, backend scenarios

## Stack

Java 25 · Spring Boot 4 · Apache Kafka 3.9 (KRaft) · PostgreSQL 18 · 
Redis 8 · TimescaleDB · Micrometer · Testcontainers · GitHub Actions · 
SonarCloud

## Built by
[LakiiDev](https://github.com/lakiidev)
